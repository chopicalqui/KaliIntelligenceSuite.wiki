One of the integral parts of KIS is its database model to store all collected information in a structured manner. As
we constantly integrate new tools and collection techniques into KIS, this sometimes require updating the existing
database model as well. Such updates lead to situations where KIS' new database model is not compatible with the
currently deployed database model anymore. After updating the KIS Docker container to the latest version, KIS usually 
detects such incompatibility and tries to automatically patch the currently deployed database to the latest version.
Nevertheless, if automatic patching of the database fails, then KIS outputs a message like the following:

```bash
kismanage -l                                                 
the currently deployed database model is outdated and must be updated to the latest available version. do you want to
update to the current database model now? (yes/no): yes
applying patch: /opt/kaliintelsuite/kis/database/patches/v0.3.0.sql
applying the patch failed.

the database model version in the postgresql database is outdated and is not supported by KIS anymore. before you can
continue, you have to update KIS' postgresql database model. for more information, refer to the following wiki page:
https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/Updating-the-KIS-database
```

In this case, we have one of the following options:


## Option 1 - Drop Docker PostgreSQL data volume

If we do not need the data in the KIS database anymore, then this is the easiest approach to update the database
model to the latest version by executing the following steps:

1. First, we might want to create a backup of the current database:
   ```bash
   docker exec -t kaliinteldb pg_dumpall -c -U kis > $backup_file
   ```

2. We stop and remove KIS' Docker containers, drop the PostgreSQL's data volume `kaliintelsuite_db_data` , and start
the KIS Docker containers again:

   ```bash
   # Stop all KIS containers
   docker stop kaliinteldb kaliintelsuite

   # Remove all KIS containers
   docker container rm kaliinteldb kaliintelsuite

   # Remove the KIS database volume
   docker volume rm kaliintelsuite_db_data

   # Start all KIS docker containers again
   docker-compose --file ~/.kis/docker-compose.yml run -d --name kaliintelsuite kaliintelsuite
   ```

3. Finally, we initialize and verify the KIS database:

   ```bash
   docker exec -it kaliintelsuite kismanage database --init
   docker exec -it kaliintelsuite kismanage database --version
   Deployed database version:     v0.3.0
   ```


# Option 2 - Try manually patching the database

The output of `kismanage -l` above shows the list and order in which KIS tried to patch the current database. We can
try applying this patches manually by executing the following command:

```bash
cat $patch_file1 | docker exec -i kaliinteldb psql -U kis -d kis
```

This will usually fail as KIS' automatic patch attempt failed as well. Nevertheless, it will provide information why
patching failed. Based on this information, we might be able to fix the patch file or
[file a bug report](https://github.com/chopicalqui/KaliIntelligenceSuite/issues/new/choose).


# Option 3 - Restore original Docker image

If we performed a Docker image update and the update failed, but we still need to continue working on a project with
our current KIS project data, then the best solution is to restore everything to the status prior to the Docker image
update. This restore is described by this option.

If we followed the [official update instructions](https://hub.docker.com/r/chopicalqui/kali-intelligence-suite), then
we created a backup of the database and the Docker image prior to the update. With these two files, we are able to
restore the original state by executing the following steps:

1. We delete the current PostgreSQL data volume:
   ```bash
   # Stop all KIS containers
   docker stop kaliinteldb kaliintelsuite

   # Remove all KIS containers
   docker container rm kaliinteldb kaliintelsuite

   # Remove the KIS database volume
   docker volume rm kaliintelsuite_db_data

   # Start the KIS database again
   docker-compose --file docker-compose.yml run -d --name kaliinteldb db
   ```

2. We restore the KIS database backup:

   ```bash
   database_backup_file=TODO
   cat $database_backup_file | docker exec -i kaliinteldb psql -U kis -d kis
   ```

3. We restore the KIS docker image:
   ```bash
   docker_backup_file=TODO
   cat $docker_backup_file | docker load
   ```
