We recommend updating KIS only after completing all currently ongoing projects, where KIS is used, for the
following reasons:

1. The new version of KIS might use an updated database model, which differs from the currently deployed database
model. Although KIS tries to automatically patch the deployed database model to the latest available version, patching might
still fail.
2. In Kali, tools regularly update their command line arguments as well as their output formats. Such updates must be
incorporated into KIS as well so that KIS is able to successfully execute the respective commands as well as correctly
parse their outputs. As a result, updating KIS during an engagement might lead to inconsistencies where already
executed commands are executed again or the outputs of already collected data cannot be re-analyzed anymore
due to the updated output parser.

Therefore, the following activities should be performed before [updating the Docker image](https://hub.docker.com/r/chopicalqui/kali-intelligence-suite) to ensure
that the current state can be restored:

1. We create a backup of our current KIS database by executing the following commands. Note that we have to set
the Bash variable `database_backup_file` to a persistent file path (e.g. `~/.kis/kis_before-update.sql`):
   ```
   database_backup_file=TODO
   docker exec -t kaliinteldb pg_dumpall -c -U kis > $database_backup_file
   ```
2. We create a backup of our current KIS docker image. Note that we have to set the Bash variable `docker_backup_file`
to a persistent file path (e.g. `~/.kis/kis_docker.img`)
   ```
   docker_backup_file=TODO
   docker save chopicalqui/kali-intelligence-suite > $docker_backup_file
   ```

Next, we pull the new Docker image:

```
docker pull chopicalqui/kali-intelligence-suite:latest
```

Finally, we stop and remove the currently running Docker container and start the updated Docker image:
```
docker stop kaliintelsuite
docker container rm kaliintelsuite
docker-compose --file ~/.kis/docker-compose.yml run -d --name kaliintelsuite kaliintelsuite
```
