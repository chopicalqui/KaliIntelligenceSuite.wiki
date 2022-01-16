# Introduction
A central component of KIS is its PostgreSQL database, which manages all collected data. As new collection techniques are constantly added to KIS, such updates might require updating the structure of the KIS database as well. Depending on the changes (e.g., adding new database table), this can lead to situations where the newly updated KIS' Docker image (code) is not compatible with KIS' currently deployed PostgreSQL database anymore. Therefore, it is highly advised to perform the following checks before doing a Docker update:

 1. Check the [latest available KIS version](https://github.com/chopicalqui/KaliIntelligenceSuite/releases), which is always published at [Docker.com](https://hub.docker.com/r/chopicalqui/kali-intelligence-suite) as a Docker image
 2. Compare the latest KIS version (see Point 1) with the currently deployed database version by running the following command:

    ```bash
    docker exec -it kaliintelsuite kismanage database --version    
    KIS' current code version:     v0.3.0
    Deployed database version:     v0.3.0
    
    the versions match and KIS is able to successfully operate.
    ```

 3. If the versions of Point 1 and 2 mismatch, then KIS might not successfully operate after the Docker update. Check also the release notes of the latest version; it provides information whether the KIS database structure was updated. If it was, then we complete our current operation with the current KIS version and update afterwards.

# Upgrading KIS database

## Option 1 - Drop database before update
The easiest way of updating the database is by dropping the KIS database using `kismanage`. Nevertheless, before doing so, we might want to update the current database:
```bash
docker exec -t kaliinteldb pg_dumpall -c -U kis > $backup_file
```

Afterwards, the KIS database can be dropped using the following command:
```bash
docker exec -it kaliintelsuite kismanage database --drop
```

## Option 2 - Drop Docker PostgreSQL data volume
If we run the following command and see a version mismatch, then we already updated the Docker container and Option 1 might not work anymore.
```bash
kismanage database --version
KIS' current code version:     v0.3.0
Deployed database version:  <= v0.2.3

there is a version mismatch and KIS might not work.
```

Like in Option 1, we create a backup of the current database first:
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
KIS' current code version:     v0.3.0
Deployed database version:     v0.3.0

the versions match and KIS can successfully operate.
```

## Option 3 - Patching the current database structure
In future versions, KIS will automatically patch the currently deployed database structure so that Options 1 and 2 become obsolete. Nevertheless, this feature has not been implemented yet.