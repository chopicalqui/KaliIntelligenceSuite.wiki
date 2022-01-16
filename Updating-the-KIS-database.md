# Introduction
A central component of KIS is its PostgreSQL database, which manages all collected data. As new collection techniques are constantly added to KIS, such updates might require updating the model of the KIS database as well. Depending on the changes (e.g., adding new database table), this can lead to situations where the newly updated KIS' Docker image (code) is not compatible with KIS' currently deployed PostgreSQL database anymore. Therefore, it is highly advised to perform the following checks before doing a Docker update:

 1. Check the release notes of the [latest available KIS version](https://github.com/chopicalqui/KaliIntelligenceSuite/releases), which is always published at [Docker.com](https://hub.docker.com/r/chopicalqui/kali-intelligence-suite) as a Docker image. The release notes always contain the latest version of the database structure.
 2. Compare the database structure version (see Point 1) with the currently deployed database version by running the following command:

    ```bash
    docker exec -it kaliintelsuite kismanage database --version    
    Deployed database version:     v0.3.0
    ```

 3. If the versions of Point 1 and 2 mismatch, then KIS will not successfully operate after the Docker update. In this case, we update KIS only after we completed the current intelligence gathering operation.


# Upgrading KIS database

## Option 1 - Drop database before Docker update
The easiest way of updating the database is by dropping the KIS database using `kismanage`. Nevertheless, before doing so, we might want to backup the current database:
```bash
docker exec -t kaliinteldb pg_dumpall -c -U kis > $backup_file
```

Afterwards, the KIS database can be dropped using the following command:
```bash
docker exec -it kaliintelsuite kismanage database --drop
```

If dropping the database fails, then we have to continue with Option 2.


## Option 2 - Drop Docker PostgreSQL data volume
If we start interacting with KIS using `kiscollect`, `kismanage`, or `kisreport`, KIS always checks whether it supports the currently deployed Postgres database model. If it does not, then the following message is displayed:
```bash
kismanage workspace -a test
the database model version in the postgresql database is outdated and is not supported by KIS anymore. Before you can continue, you have to update KIS' postgresql database model. For more information, refer to the following Wiki page (see Option 2): https://github.com/chopicalqui/KaliIntelligenceSuite/wiki/Updating-the-KIS-database
```

As suggested by the error message, we have to update database before we can continue. In this case, we can try Option 1 first but it might not work (e.g., if a new database table was introduced by the new KIS version). Nevertheless, if Option 1 does not work, then we continue with the following steps.

First, we might want to create a backup of the current database:
```bash
docker exec -t kaliinteldb pg_dumpall -c -U kis > $backup_file
```

Afterwards, we stop and remove KIS' Docker containers, drop the PostgreSQL's data volume `kaliintelsuite_db_data` , and start the KIS Docker containers again:
```bash
docker stop kaliinteldb kaliintelsuite
docker container rm kaliinteldb kaliintelsuite
docker volume rm kaliintelsuite_db_data
docker-compose --file ~/.kis/docker-compose.yml run -d --name kaliintelsuite kaliintelsuite
```

Finally, we initialize and verify the KIS database:
```bash
docker exec -it kaliintelsuite kismanage database --init
docker exec -it kaliintelsuite kismanage database --version
Deployed database version:     v0.3.0
```

## Option 3 - Patching the current database structure
In future versions, KIS will automatically patch the currently deployed database structure so that Options 1 and 2 become obsolete. Nevertheless, this feature has not been implemented yet.