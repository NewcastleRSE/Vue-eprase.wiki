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

There also needs to be an .env file created at the containing directory root with the following environment variables set. Contact a member of the RSE Eprase team for example values. 

# Change BOOT_MODE according to how Strapi should boot (and which bootstrap logic should execute)
# Values are normal|import|export - normal being the default
# JWT lasts 4 hours
# Sessions time out in 2 hours
# Sessions time out in 5 minutes for multi-user testing
# Refresh token (if used)

| Setting | Value |
| --- | --- | 
| HOST | 0.0.0.0 |
| PORT | 1337 |
| BOOT_MODE | normal, import, or export |
| NODE_ENV | development |
| CLIENT_DOMAIN | http://localhost:8084 |
| IS_STAGING | true on staging, false otherwise|
| APP_KEYS,API_TOKEN_SALT, ADMIN_JWT_SECRET,TRANSFER_TOKEN_SALT, JWT_SECRET | unique strings|
| JWT_LIFESPAN | 14400 |
| INACTIVITY_TIMEOUT | 7200000 |
| REFRESH_TOKEN_LIFESPAN | 604800 |
| DATABASE_HOST | Postgres docker container name|
| DATABASE_PORT | 5432 |
| DATABASE_NAME, DATABASE_USERNAME, DATABASE_PASSWORD | Postgres details |
| DATABASE_SSL | false |
| # Only used if above value true | |
| DATABASE_SSL_KEY, DATABASE_SSL_CERT, DATABASE_SSL_CA, DATABASE_SSL_CAPATH, DATABASE_SSL_CIPHER, DATABASE_SSL_REJECT_UNAUTHORIZED | currently unused settings|
| DATABASE_SCHEMA | public |
| # Postgres  | |
| POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB  | Postgres details | 
| PGADMIN_DEFAULT_EMAIL | pgadmin superuser email |
| PGADMIN_DEFAULT_PASSWORD | pgadmin superuser password |
| PGADMIN_CONFIG_SERVER_MODE | false |
| PGADMIN_CONFIG_MASTER_PASSWORD_REQUIRED | false |
| # Open/close the tool  ||
| APP_OPEN | true or false |
| SUPERUSER_NAME | Strapi superuser name (informal) |
| SUPERUSER_EMAIL | Strapi superuser email |
| SUPERUSER_USERNAME | Strapi superuser username |
| SUPERUSER_PASSWORD | Strapi superuser password |
| EDITOR1_PASSWORD | Strapi editor 1 password |
| EDITOR2_PASSWORD | Strapi editor 2 password |


### Running the backend application

Clone the https://github.com/NewcastleRSE/epraseStrapiStagingProd repository into the parent project directory. Rename the directory `eprase-strapi-backend`.

Change folder permissions in the eprase-strapi-backend directory by running these commands at root level.

```
find src -type f -exec chmod 666 {} \;
find src -type d -exec chmod 777 {} \;
find types -type f -exec chmod 666 {} \;
find types -type d -exec chmod 777 {} \;
find public -type f -exec chmod 666 {} \;
find public -type d -exec chmod 777 {} \;
find config -type f -exec chmod 666 {} \;
find config -type d -exec chmod 777 {} \;
```

Also at root level, install Strapi dependencies with the command

```
npm install
```

This create and populates the `node_modules` directory.

### Using Docker

The Eprase backend application must be built using docker compose. The `docker-compose.yml` file creates and controls multiple containers, with Strapi being the `api` (staging/production) or `eprase2-server-1` (local development) container. 

Docker commands needs to be run inside the eprase-strapi-backend containing directory (in this example, Eprase2).

 ### Build the backend application

```
docker compose build
```

Strapi builds with an empty database, default tables only.
Get the containers running and view them:

```
docker compose up -d
docker ps
```

The output should look similar to the image below showing the port mappings and other information.

![Docker-up.png](Images/Docker-up.png)

### Import data into a clean database

A clean dataset in the form of a Strapi import file exists in the `eprase-strapi-backend/database` directory. The version number of Strapi is important and must match/or be close to the version of strapi running inside the container, otherwise the import will fail. This file import runs core data into the application that is needed for the user registration to work properly. Currently the data import file is from Strapi version `5.40`.

The package.json file shows the Strapi version number.

```
    "@strapi/plugin-users-permissions": "5.40.0",
    "@strapi/strapi": "5.40.0",

```

Firstly change the environment variable `BOOT_MODE` to `import` in the .env file. 
Apply the changed environment variable with:

`source .env`

or 

`export $(xargs < .env)`


Import the data into the running container.

```
docker exec -it eprase2-server-1 npm run strapi import -- -f /opt/app/database/eprase_clean_strapi_5_40.tar.gz

```

The import should run successfully as shown below:

![strapi-import.png](Images/strapi-import.png)
 

### Reset to 'normal' strapi mode

Once the data is imported, reset Strapi back to normal operational mode. Stop the docker containers (`CTL-C` or `docker compose down`), and change the environment variable `BOOT_MODE` to `normal` in the .env file.

Apply the changed environment variable with:

`source .env`

or 

`export $(xargs < .env)`

Restart the containers

`docker compose up -d`


### Check the backend application is running

#### PgAdmin

You can check the database directly and data tables via the `pgadmin` interface. (Not available in production).

http://localhost:8000/

In the Object Explorer view expand - Servers -> ePRaSE -> Databases -> eprase -> Schemas -> public -> tables to see whether data has been imported correctly.

![pgadmin.png](Images/pgadmin.png)


#### Strapi admin portal

http://localhost:1337

If the admin users have been imported correctly the link above will redirect to http://localhost:1337/admin/auth/login and load with a login screen. 

![strapi-login-screen.png](Images/strapi-login-screen.png)

If a register page is displayed, the superadmin user has not been created correctly in the database and the set-up needs to be checked.


### Running the front-end application

Required: `Node.js` must be installed. In local development, the front-end is run separately from the Dockerised back-end.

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