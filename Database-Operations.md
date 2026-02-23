## Access to the staging server data

See [QA-Environment.md](QA-Environment.md)

## Access to the production server data

See [Production-Environment.md](Production-Environment.md)

### List all the containers

Once logged in at a terminal and in the correct directory, docker containers can be explored - `docker ps` will list all the container ids. You can explore a container using it's id and the bash shell.

```
docker exec -it <container-id> /bin/bash
```

### Use psql to open a connection to the database container

To see the state of data in the database use:

```
docker exec -it <container-name> psql -U eprase eprase
```

It will open a connection that allows you to use SQL queries.

To see all tables: `\dt`

To select table data: `select * from users`

Quit the database: `\q`


