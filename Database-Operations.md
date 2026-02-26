## Access to the staging server data

See [QA-Environment.md](QA-Environment.md)

## Access to the production server data

See [Production-Environment.md](Production-Environment.md)

### List all the containers

Once logged in at a terminal and in the correct directory, docker containers can be explored - `docker ps` will list all the container ids. You can explore a container using its id and the bash shell or its name.

```
docker exec -it <container-id> /bin/bash

or 

docker exec -it database /bin/bash
```

### Use psql to open a connection to the database container

To see the state of data in the database use:

```
docker exec -it database psql -U eprase eprase
```

It will open a connection shell `eprase=#` that allows you to use SQL queries.

To see all tables: `\dt`

To see the structure of a single table: `\d tablename`

To see what views (virtual tables) have been created: `\dv`

To select table data: `select * from users`

Quit the database: `\q`

Use `exit;` to quit the terminal or leave a container shell.

#### Save table contents to CSV

From outside the docker container you can also pipe the output from any table into a csv file e.g.

```
docker exec -it database psql -U eprase -d eprase -c "COPY (SELECT * FROM users) TO STDOUT CSV" > users.csv
```

#### Generate reports in CSV format

In a directory on production called csv_exports there's a shell script called export_csv_files.sh, which generates reports that Ellie uses to make graphs in PowerBI. That script wipes out the previous CSV files and then makes new ones. It's run manually about once a week, but could be added as a cron job. It contains the following commands, each of which selects from a postgresql view rather than an actual table (see SQL.md for the underlying queries that the views represent):

```DATEVAR=`date +'%Y%m%d'`
rm -f ./*.csv

docker exec -t database psql -U eprase -d eprase -c "COPY (SELECT * FROM assessment_summary) TO STDOUT WITH (FORMAT CSV, HEADER)" > assessments_summary_$DATEVAR.csv;

docker exec -t database psql -U eprase -d eprase -c "COPY (SELECT * FROM scenario_summary) TO STDOUT WITH (FORMAT CSV, HEADER)" > scenario_data_$DATEVAR.csv;

docker exec -t database psql -U eprase -d eprase -c "COPY ( SELECT * FROM mitigation_summary ) TO STDOUT WITH (FORMAT CSV, HEADER)" > mitigation_percentages_$DATEVAR.csv;

docker exec -t database psql -U eprase -d eprase -c "COPY ( SELECT * FROM config_summary ) TO STDOUT WITH (FORMAT CSV, HEADER)" > config_error_data_$DATEVAR.csv;

docker exec -t database psql -U eprase eprase -c "COPY (SELECT * FROM system_summary) TO STDOUT WITH (FORMAT CSV, HEADER)" > system_data_$DATEVAR.csv;

docker exec -t database psql -U eprase eprase -c "COPY ( SELECT * FROM optout_summary) TO STDOUT WITH (FORMAT CSV, HEADER)" > opt_outs_$DATEVAR.csv;

docker exec -t database psql -U eprase eprase -c "COPY (SELECT * FROM mitigation_by_scenario ) TO STDOUT WITH (FORMAT CSV, HEADER)" > mitigations_by_scenario_$DATEVAR.csv;

docker exec -t database psql -U eprase eprase -c "COPY ( SELECT * FROM mitigation_by_category ) TO STDOUT WITH (FORMAT CSV, HEADER)" > mitigations_by_category_$DATEVAR.csv;

docker exec -t database psql -U eprase eprase -c "COPY ( SELECT * FROM category_risk_report ) TO STDOUT WITH (FORMAT CSV, HEADER)" > category_risk_report_$DATEVAR.csv;

docker exec -t database psql -U eprase eprase -c "COPY ( SELECT * FROM scenario_risk_report ) TO STDOUT WITH (FORMAT CSV, HEADER)" > scenario_risk_report_$DATEVAR.csv;
```

#### Download CSV files from the staging server


CSV files can be downloaded into a suitable local directory using the Secure Copy (SCP) protocol. You need to use a new terminal window as the scp command uses the staging public key and logs in automatically.  e.g.

```
scp -i eprase-staging_key.pem staginguser@172.187.168.56:/home/staginguser/users.csv ~/Downloads/Eprase2

```

You will see the output of any files downloaded in the terminal.

![file-download.png](Images/file-download.png)

#### Download CSV files from the production server

This command will prompt you for the password and then download all CSV files in the given directory:

```scp root@192.168.241.18:/root/csv_exports/*.csv ~/Downloads```


## Backing up and restoring database content (from 11/08/2025)

Two lines have been added to the Dockerfile in this repo to set up a crontab for user 'node'.  This will run the Strapi export 
command once a day, also removing any such export file older than 7 days, in order to save space on staging.  These cron jobs 
will run within the 'api' container on staging and will create a back-up file with a name of the form export_YYYYMMDDhhmmss.tar.gz.  
This is created in the top-level '/opt/app' directory within the container. [Reference](https://docs.strapi.io/cms/data-management/export)

`0 1 * * * npm run strapi export -- --no-encrypt
0 2 * * * find /opt/app -name export_* -mtime +7 -delete`

Obviously the back-up file will persist only as long as the container is up, so it needs to be copied to a safe location outside 
of the docker container so it can be restored when necessary.  

On staging itself, the following crontab has been set up for staginguser to copy the latest export file from the 'api'
container to the host directory '/home/staginguser/strapi_db_backups':

`
DATEVAR=`date '+%Y%m%d%H%M%S'`
0 3 * * * docker cp api:/opt/app/export_$DATEVAR.tar.gz /home/staginguser/strapi_db_backups
0 4 * * * find /home/staginguser/strapi_db_backups -name export_* -mtime +7 -delete
`

It can be viewed with:

`crontab -l`

and edited in nano with:

`crontab -e`

To restore database content (this will *DELETE EVERYTHING*) so be very careful! Check the size of the back-up files in /home/staginguser/strapi_db_backups;
if one looks suspiciously smaller than the others, or is zero length, *DO NOT* attempt to use it!

On staging, logged in as staginguser, copy the selected database export file from /home/staginguser/strapi_db_backups to the 'api' container using:

`docker cp <name_of_backup> api:/<name_of_backup>`

To grab a dump of the entire postgres database and save it to your local machine, you can use:

```ssh root@192.168.241.18 "docker exec database pg_dump -U eprase eprase" > ~/Downloads/eprase_dump.sql```

You'll be prompted for the password. Modify the destination path and filename to suit your local machine/preferences.
