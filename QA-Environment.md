## QA environment

The QA or staging environment is a dedicated Azure VM `eprase-staging`, part of the eprase resource group. While deployment was previously automated via GitHub workflows, staging also now has manual deployment. See [System-Architecture](https://github.com/NewcastleRSE/Vue-eprase/wiki/System-Architecture).



Since the staging site has open internet access it has been necessary to clearly label the site as a test site only and provide a link to the real production site.

![open-staging](Images/open-staging.png)

### Access

Access to the VM is through a terminal and ssh using a private key. The application is hosted on the server through the domain `https:eprase.ncldata.dev`. This is a sub-domain administered by the RSE team through Cloudflare. The IP of the server is 172.187.168.56 and the domain is configured for public access.


#### Connect via SSH

The main key used for connection is eprase-staging_key.pem, this must be supplied when accessing the server. The user account is 'staginguser'.

// example connection string

`ssh -i /Eprase2-keys/eprase-staging_key.pem staginguser@172.187.168.56`


To give another user access to the staging server, log onto the VM and go to '~/.ssh'
Type 'ls' to see the authorized_keys file, then 'cat authorized_keys' to see the public keys inside. You can add another public key by opening the file using nano or vi and pasting in another users public key.

While the key can be shared, it needs to have the correct permissions.

`chmod 0400 eprase-staging_key.pem`

### File structure

Unlike the production set up, the files for the application are simply at the staging user login home.

```
/ 
    - .env
    - docker-compose.yml
    - nginx  
        - Dockerfile
        - conf.d
            - strapi.conf
            - upstream.conf            
        - ssl
            - ncldata.dev.cert.pem
            - ncldata.dev.key.pem
```


### QA Nginx config

See [Nginx.conf-QA.md](Nginx.conf-QA.md)

### Environment variables

The `.env` file contains extra variables to manage the versions of code releases for the front and back end. Both the `API_VERSION` and `CLIENT_VERSION` take the value `latest`. The `IS_STAGING` variable is set to `true`, `NODE_ENV` is set to `development`.

```
NODE_ENV=development
IS_STAGING=true
API_VERSION=latest
CLIENT_VERSION=latest;
```

#### docker-compose.yml

Unlike the local development set-up, all parts of the application are run in Docker containers, including the front-end client.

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
      - pgadmin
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
  pgadmin:
    restart: unless-stopped
    container_name: pgadmin
    image: dpage/pgadmin4:latest
    env_file:
      - .env
    networks:
      api:
    ports:
      - "8000:80"
    depends_on:
      - database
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
  public:
```  

### Docker commands

```
docker compose build
docker compose up -d
docker compose down
docker compose down -v
```

Update the client only

```
docker pull epraseregistry.azurecr.io/eprase-client:latest
docker compose pull
docker compose up -d --no-deps client
```


The docker-compose.yml sets up 5 containers : nginx, client, api, pgadmin and database. 

Nginx handles the routing between the containers and external requests. It works with port 80 (http) and port 443 (https) for external connections. There are 2 networks created `api` and `public`. Nginx and api sit in both networks, client only in public, and database and pgadmin only in api network.

The containers are configure to restart automatically unless stopped manually by a docker command. The nginx container is slightly different in that it is set to `restart : always`, however this can be changed to `restart : no` if it errors for any reason and starts to loop indefinitely.


![docker-nginx-architecture-QA.png](Images/docker-nginx-architecture-QA.png)

## Reclaim server space

Running docker compose multiple times eventually uses up disk space. If docker starts behaving in an erractic manner it can be worth using:

```
docker system prune
```

This removes any dangling images and old containers.
