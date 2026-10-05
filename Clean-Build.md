## Build a clean production environment 

There are various steps needed to prepare the application for a new yearly launch.

1. Take down the existing docker stack in production
2. Rebuild the application with basic user/role data
3. Add data from the staging platform with a clean Strapi import file
4. Set the application to open 

###  Take down the existing docker stack

```
docker compose down -v
```

This destroys the database volume and wipes any previous user entered data and core system data. On a docker rebuild the application will only do a minimum of database data entry. An asynchronous bootstrap process happens as the api (Strapi) part of the application builds. https://github.com/NewcastleRSE/epraseStrapiStagingProd/blob/main/src/index.ts. This should create a Strapi superadmin user with credentials defined in the local .env file and two editor roles designed for NHS admin. It also adds 'reporter' roles to the Strapi back-end. 

The application state is controlled by environment variables: BOOT_MODE and APP_OPEN.

APP_OPEN has values `true|false`. If set to `false` a banner will be shown to indicate the tool is closed to all users. This is superficially true although admin users can navigate to the login page and will be allowed to login.

BOOT_MODE has values `normal|import|export`. A `normal` value indicates that the app is in basic running mode and is not open to import or export data. 

### Build the application with minimal system data

The environment variables CLIENT_VERSION and API_VERSION should be set to the latest tagged releases for the client and API code. BOOT_MODE should be set to `normal`. Use  the command `export $(xargs < .env)` to apply the environment variables, `printenv` to check.

Bring the application up with: 

```
sudo docker compose up -d
```

The `sudo` command is needed here so docker can authenticate against the eprase container registry and pull down any new images needed for the yearly launch. Pulling new images takes a few minutes after which all the containers should be running and can be tested with: 

```
docker ps
```

NB `Docker` and `docker compose` are separate applications. Docker is an engine that builds and runs individual containers, while Docker Compose is a multi-container manager that lets you orchestrate and run complex applications with a single command.



#### Check that Strapi has built correctly

Check to see if the strapi superadmin user has built correctly by accessing the Strapi back-end at : https://eprase.nuth.nhs.uk/admin/auth/login. The Strapi admin should load with a login screen.

![strapi-login-screen.png](Images/strapi-login-screen.png)

If a full adminuser registration screen is shown, the superadmin user has not been built correctly, check the .env variables and rebuild the docker stack. 

## Import the rest of the core system data

Once the back end has been tested, the rest of the core application must be imported into Strapi. Import data from a clean Strapi back-up file (.tar.gz formatted file). Currently the only method of passing a clean import file is through a Teams account accessible on the NUTH laptop. Files dropped into a Teams shared folder can be downloaded onto the NUTH laptop file system and then transferred to nuth-vas353 via WinSCP. This will pass the import file from the local download folder to the user 'home' directory of nuth-vas353, where it will need to be moved (using the `mv` command) to the 'eprase' application directory. 

Bring the stack down with `docker compose down` but without the `-v` flag to retain the data. Change the BOOT_MODE to `import` and apply the variables again. Bring the stack back up with `sudo docker compose up -d`. The containers should be running before a data import is attempted. Use the following command to import the data into the running database container.

```
docker exec -it api npm run strapi import -- -f /opt/app/database/eprase_clean_strapi_example.tar.gz
```

This should run successfully and import the rest of the core data. Now edit '.env' to set BOOT_MODE to `normal` again and set APP_OPEN to `true` to make it ready for a launch.  This ensures that the correct Strapi bootstrap logic runs on the next restart. At this point there should be a complete set of ePRaSE data in postgres, the reporter users should be created and permissions for all roles set. This can be checked by viewing data via the Strapi admin panel and also by visiting the live app registration page and checking to see if the institution selection dropdown menu is working correctly.