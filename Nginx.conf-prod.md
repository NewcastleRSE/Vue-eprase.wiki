### Nginx production environment

The two files used for routing by nginx are strapi.conf and upstream.conf

Nginx listens for request on port 80 and 443, redirecting http requests to https. Its SSL certificates are listed in the SSL config section. These are supplied by Newcastle Hospitals IT service who have a centralised system for certificate management.

Routing is done through the combination of specifying a `location` which refers to the request URL and a nested `proxy_pass` which redirects the request to a subdomain. e.g. requests to the root of the domain (/) will automatically route to the http://client, which will then be mapped by the upstream.conf file to the docker service container 'client' on port 8080. 

#### strapi.conf

```
server {
    # Listen HTTP
    listen 80;
    server_name default_server;

    # Redirect HTTP to HTTPS                                                                                                
    return 301 https://$host$request_uri;
}

server {
    # Listen HTTPS
    listen 443 ssl;
    server_name default_server;

    # SSL config
    ssl_certificate /etc/nginx/ssl/nuth.nhs.uk_ssl_certificate.cer;
    ssl_certificate_key /etc/nginx/nuth.nhs.uk_ssl_certificate.key;

    # Static Root
    location / {
        proxy_pass http://client;
	proxy_http_version 1.1;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_pass_request_headers on;
    }

    # Strapi API and Admin
    location /strapi/ {
        rewrite ^/strapi/?(.*)$ /$1 break;
        proxy_pass http://strapi;
        proxy_http_version 1.1;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_pass_request_headers on;
    }

}
```

#### upstream.conf

Nginx uses a central upstream file to store an alias to allow for easier management, load balancing, and failover in the case of muliple servers or services. 

In the file below, 'strapi' and 'client' are aliases mapped to docker container names and ports.


```
upstream strapi {
    # Container name in docker-compose.yml is 'api'
    server api:1337;
}

upstream client {
    # Container name in docker-compose.yml is 'client'
    server client:8080;
}


```

