## Build a clean production environment 

There are various steps needed to prepare the application for a new yearly launch.

1. Take down the existing docker stack in production
2. Rebuild the application with core system data
3. Import any changes from the staging platform
4. Set the application to open 

###  Take down the existing docker stack

```
docker compose down -v
```

This destroys the database volume and wipes any previous user entered data and core system data. On a docker rebuild the application will only do a minimum of database data entry. An asynchronous bootstrap process happens as the api (Strapi) part of the application builds. https://github.com/NewcastleRSE/epraseStrapiStagingProd/blob/main/src/index.ts. This should create a Strapi superadmin user with credentials defined in the local .env file and two editor roles designed for NHS admin. It also adds 'reporter' roles to the Strapi back-end. 

The application state is controlled by environment variables: BOOT_MODE and APP_OPEN.

APP_OPEN has values `true|false`. If set to `false` a banner will be shown to indicate the tool is closed to all users. This is superficially true although admin users can navigate to the login page and will be allowed to login.

BOOT_MODE has values `normal|import|export`. A `normal` value indicates that the app is in basic running mode and is not open to import or export data. 

### Rebuild the application with core system data

The environment variables CLIENT_VERSION and API_VERSION should be set to the latest tagged releases for the client and API code. BOOT_MODE should be set to `normal`.

Bring the application up with: 

```
sudo docker compose up -d
```

The `sudo` command is needed here so docker can authenticate against the eprase container registry and pull down any new images needed for the yearly launch. Pulling new images takes a few minutes after which all the containers should be running and can be tested with: 

```
docker ps
```

Check to see if the strapi superadmin user has built correctly by accessing the Strapi back-end at : https://eprase.nuth.nhs.uk/admin/auth/login. The Strapi admin should load with a login screen.


![strapi-login-screen.png](Images/strapi-login-screen.png)

If a adminuser registration screen is shown, the superadmin user has not been built correctly.