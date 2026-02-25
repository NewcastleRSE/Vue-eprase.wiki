## Development Environment

The application consists of a Vue front-end (client) and Strapi backend. The usual method of running the application locally is to run the client run separately from the backend which is Dockerised and run in a containing directory. Not all the files are hosted on GitHub however. Vue-eprase can be pulled from GitHub at :[https://github.com/NewcastleRSE/Vue-eprase](https://github.com/NewcastleRSE/Vue-eprase) as can the contents of the eprase-strapi-backend directory, [https://github.com/NewcastleRSE/epraseStrapiStagingProd](https://github.com/NewcastleRSE/epraseStrapiStagingProd). The latter repository will need to be renamed 'eprase-strapi-backend'.

The 'database' and 'pgadmin' directories (and containing files) need to be created manually.


### Example file structure :

'Eprase2' is the containing directory for the whole backend infrastructure.

```
- code
    - vue-eprase (repo)
    - Eprase2
        - .env
        - database
            - Dockerfile
        - docker-compose.yml
        - eprase-strapi-backend (repo)
        - pgadmin
            - Dockerfile
            - pgpass
            - servers.json
```


The 'database' Dockerfile has very simple content:

```
FROM postgres:17
```

The 'pgadmin' folder has 3 files

#### Dockerfile

```
FROM dpage/pgadmin4:latest

USER root

WORKDIR /
COPY pgpass .
RUN chmod 600 pgpass

WORKDIR /pgadmin4
COPY servers.json .

EXPOSE 80

CMD ["dpage/pgadmin4"]%
```

#### pgpass & servers.json

Both files contain sensitive content in the form of DB credentials and should be obtained from the RSE Eprase project team.

#### .env

There also needs to be an .env file created with the following environment variables set. Contact a member of the RSE Eprase team for example values. 

```
HOST=0.0.0.0
PORT=1337
NODE_ENV=development
IS_STAGING=false
APP_KEYS=""
API_TOKEN_SALT=""
ADMIN_JWT_SECRET=""
TRANSFER_TOKEN_SALT=""
JWT_SECRET=""
DATABASE_HOST=
DATABASE_PORT=
DATABASE_NAME=
DATABASE_USERNAME=
DATABASE_PASSWORD=
DATABASE_SSL=
# Only used if above value true
DATABASE_SSL_KEY=tobemodified
DATABASE_SSL_CERT=tobemodified
DATABASE_SSL_CA=tobemodified
DATABASE_SSL_CAPATH=tobemodified
DATABASE_SSL_CIPHER=tobemodified
DATABASE_SSL_REJECT_UNAUTHORIZED=tobemodified
DATABASE_SCHEMA=public
# Postgres
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=
# pgAdmini
PGADMIN_DEFAULT_EMAIL=
PGADMIN_DEFAULT_PASSWORD=
PGADMIN_CONFIG_SERVER_MODE=
PGADMIN_CONFIG_MASTER_PASSWORD_REQUIRED=
# Open/close the tool
APP_OPEN=true
SUPERUSER_NAME=""
SUPERUSER_EMAIL=
SUPERUSER_USERNAME=
SUPERUSER_PASSWORD=
EDITOR1_PASSWORD=
EDITOR2_PASSWORD=
```

### Running the backend application

Firstly the application must be built using docker compose. This will create a version of Strapi with a clean database. Check that the Strapi version is 5.14, this can be upgraded later.

The package.json file shows the Strapi version number.

```
    "@strapi/plugin-cloud": "^5.9.0",
    "@strapi/plugin-users-permissions": "^5.9.0",
    "@strapi/strapi": "^5.14",

```

The following commands should be executed while inside the eprase-strapi-backend directory.

Install the node_modules first.

```
npm install
```

Build Strapi with a clean database.

```
docker compose builddocker
```

Then get the containers running and view them:

```
docker compose up -d
docker ps
```

The output should look similar to the image below showing the port mappings and other information.

![Docker-up.png](Images/Docker-up.png)


A clean dataset in the form of a Strapi import file must be copied from a local location into the server container `opt/app` directory. The version number of Strapi is important and must match the version of strapi running inside the container, otherwise the import will fail. This file import runs core data into the application that is needed for the user registration to work properly. Currently the data import file is from Strapi version `5.14`, so the destimation version of Strapi must match this. This version can then be upgraded once data has been imported.

Import the data. You need to be in the Eprase2 or higher level directory to do this.

```
docker cp eprase-strapi-backend/eprase_clean.tar.gz eprase2-server-1:/opt/app

docker exec -it eprase2-server-1  npm run strapi import -- -f ./eprase_clean.tar.gz
```

The import should run successfully as shown below:

![strapi-import.png](Images/strapi-import.png)

<img src="Images/Strapi-import-tables.png" width="350">

The tables populated by the import are also listed in the output generated. Once the data is imported, the version of Strapi can be upgraded to the latest version.

```
docker exec -it api npx @strapi/upgrade latest
```


NB EDITS required?

Once the database has been populated, it is necessary to bring the containers down and edit some of the code in the eprase-strapi-backend repository (index.ts) The lines below can be uncommented.

```
    // grantPermissions()
    // userWebhooks()
    // populatePatientDOBs()
```

### Check the backend application is running

#### PgAdmin

You can check the database directly  and data tables via the pgadmin interface. (Not available in production).

http://localhost:8000/

In the Object Explorer view expand - Servers -> ePRaSE -> Databases -> eprase -> Schemas -> public -> tables to see whether dtaa has been imported correctly.

![pgadmin.png](Images/pgadmin.png)


#### Strapi admin portal

http://localhost:1337

If the admin users have been imported correctly the link above will redirect to http://localhost:1337/admin/auth/login and load with a login screen. 

![strapi-login-screen.png](Images/strapi-login-screen.png)

If a register page is displayed, the superadmin user has not been created correctly in the database and the set-up needs to be checked.


### Running the front-end application

Required: `Node.js` must be installed and `Docker`.

#### Vue client

Vue requires a node_modules folder to be created as this is not stored on GitHub.
The command `npm install` will build a node_modules directory with the dependencies specified in the package.json files.

Once in the directory root, the Vue client can be started by the following commands:

```
# web server runs with hot reload 
npm run dev
```

The build output shows the application port location on localhost. In this example, `http:\\localhost:8084`.

![eprase-client-build-output.png](Images/eprase-client-build-output.png)

Loading the app in the browser should show the following welcome page. This may vary slightly depending upon some of the environment variables set in the backend. If the app is 'closed' then a closed banner will show instead.

![eprase-welcome.png](Images/Eprase-welcome.png)

To test whether the client is successfully connected to the Strapi back end, the best method is to click the register link and check to see whether a list of institutions appear in the 'Your NHS Trust' select drop down menu. As a caution, a hard load refresh may be needed to show the true state of the app.

![eprase-register.png](Images/Eprase-register.png)