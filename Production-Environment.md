## Production environment

The production server is managed by Newcastle Hospitals IT Service. It is running a RHEL10 (Red Hat Enterprise Linux 10) operating system.

### Access

Access is primarily through NUTH laptops. The current prod server is named 'nuth-vas353'. Methods to access this server may change, however a terminal connection should be provided as part of the server interface.

Example below.

![nuth-vas353.png](Images/nuth-vas353.png)

Clicking on this link gives access to a PuTTy launcher application which opens a terminal to the server `nuth-vas353-rmx@nuth-vas353`. 

![terminal.png](Images/Terminal.png)


From here change directory to the eprase folder.

```
cd /eprase
```

NB: the NUTH laptop must be connected to the Newcastle University network and show NUTH-AOV under the network settings.


<img src="Images/networks.png" width="250">


### File structure


```
eprase
    - .env
    - docker-compose.yml
    - nginx
        - Dockerfile
        - conf.d
            - strapi.conf
            - upstream.conf            
        - ssl
            - nuth.nhs.uk_ssl_certificate.cer
            - nuth.nhs.uk_ssl_certificate.key

```


For the application to run succesfully the files and sub-directories must have the same owner and group settings (nuth-vas353-rmx). These can be configured with the CHOWN and CHMOD commands.


![File-owner-groups.png](Images/File-owner-groups.png)


### Environment variables

The `.env` file contains extra variables to manage the versions of code releases for the front and back end. Both the `API_VERSION` and `CLIENT_VERSION` take the value of the current version of code deployed. The `IS_STAGING` variable is set to `false`, `NODE_ENV` is set to `production`. `BOOT_MODE` should be `normal` unless a data import is required.

```
NODE_ENV=production
BOOT_MODE=normal
IS_STAGING=false
API_VERSION=1.0.7
CLIENT_VERSION=3.1.7
```

#### docker-compose.yml

```
services:
  nginx:
    restart: always
    container_name: nginx
    build: ./nginx
    ports:
      - "80:80".      
      - "443:443"
    depends_on:
      - client
      - api
    networks:
     - api
     - public
    volumes:
     - ./nginx/conf.d:/etc/nginx/conf.d
     - ./nginx/ssl:/etc/nginx/ssl
  client:
    restart: unless-stopped
    container_name: client
    image: epraseregistry.azurecr.io/eprase-client:$CLIENT_VERSION
    networks:
      public:
    ports:
      - "8080:80"
    tty: true
    depends_on:
      - api
  api:
    restart: unless-stopped
    container_name: api
    image: epraseregistry.azurecr.io/eprase-strapi:$API_VERSION
    networks:
      api:
      public:
    depends_on:
     - database
    env_file:
      - .env
    ports:
      - "1337:1337"
  database:
    container_name: database
    image: postgres:17-bullseye
    ports:
     - "5432:5432"
    volumes:
     - eprase-data:/var/lib/postgresql/data
    env_file:
     - .env
    networks:
      api:
    restart: unless-stopped
volumes:

  eprase-data:
networks:
  api:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 193.168.12.0/25
          gateway: 193.168.12.1
  public:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 193.168.12.128/25
          gateway: 193.168.12.129
``` 

### Docker commands

Docker compose command `docker compose up -d`  must be preceeded by `sudo` or an authorisation error will be returned from the epraseregistry while attempting to pull new images.

```
docker compose build
docker compose up -d
docker compose down
docker compose down -v
```

Update the client only

```
docker pull epraseregistry.azurecr.io/eprase-client:3.1.7
docker compose pull
docker compose up -d --no-deps client
```





The docker-compose.yml sets up 4 containers : nginx, client, api and database. Pgadmin is not set-up in production for greater security.

Nginx handles the routing between the containers and external requests. It works with port 80 (http) and port 443 (https) for external connections. There are 2 networks created `api` and `public`. Nginx and api sit in both networks, client only in public, and database only in api network.

The containers are configure to restart automatically unless stopped manually by a docker command. The nginx container is slightly different in that it is set to `restart : always`, however this can be changed to `restart : no` if it errors for any reason and starts to loop indefinitely.

In this production environment, it was necessary to set network ranges on the docker networks which have been done using the config: subnet and gateway instructions. The set IP ranges ensure that the api and public networks don't run in overlapping IP address spaces. 


![docker-nginx-architecture-prod.png](Images/docker-nginx-architecture-prod.png)


