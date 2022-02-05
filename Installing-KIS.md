# Installing KIS

This wiki page provides information about possibilities to install KIS.

### Installation via DockerHub (recommended)
The latest version of KIS is available at
[Docker.com](https://hub.docker.com/r/chopicalqui/kali-intelligence-suite). Follow the installation and update
instructions [there](https://hub.docker.com/r/chopicalqui/kali-intelligence-suite).

### Manual installations (developers Only)

Note that Kali Intelligence Suite (KIS) only runs on [Docker](https://hub.docker.com/r/chopicalqui/kali-intelligence-suite)
or on official releases of Kali Linux. Before starting with the manual installation, clone the KIS repository to the
directory `/opt/kaliintelsuite`:

```bash
sudo git clone https://github.com/chopicalqui/KaliIntelligenceSuite.git /opt/kaliintelsuite
```

#### Build and run Docker

In order to use KIS in a Docker environment, follow the following configuration steps:

 - **[mandatory]** After cloning the KIS repository (see above), create and store a secret in the file
   `/opt/kaliintelsuite/postgres.txt`:

    ```bash
    sudo su -
    pwgen -s 30 -N1 > /opt/kaliintelsuite/postgres.txt
    chmod 400 /opt/kaliintelsuite/postgres.txt
    ```

    This file is used by [docker-compose.yml](docker-compose.yml) to set the password for the PostgresSQL user.

 - **[optional]** Specify your API keys of Burp Suite Professional, censys.io, hunter.io, etc. in
   the respective sections of the configuration file [api.config](kis/configs/api.config).

 - **[mandatory]** Navigate to the local KIS Git repository, pull/build the Docker images, and launch the Docker
   containers postgres and kaliintelsuite:

    ```bash
    cd /opt/kaliintelsuite
    docker-compose run -d --name kaliintelsuite kaliintelsuite
    ```

 - **[mandatory]** Initialize the database.

    ```bash
    docker exec -it kaliintelsuite kismanage database --init --drop
    ```

 - **[optional]** Check KIS setup to determine potential issues:

    ```bash
    docker exec -it kaliintelsuite kismanage database --test
    check os
    Linux 161047b3acca 5.10.0-kali8-amd64 #1 SMP Debian 5.10.40-1kali1 (2021-05-31) x86_64    [supported]

    check tools (see section 'file_paths' in: /opt/kaliintelsuite/configs/collectors.config)
    postgresql                                                                                [installed]
    kiscollect                                                                                [installed]
    kisreport                                                                                 [installed]
    enum4linux                                                                                [installed]
    gobuster                                                                                  [installed]
    medusa                                                                                    [installed]
    [...]
    ```

    Review the command's output; there should not be any red entries marked as `[missing]` or `[unsupported]`.

 - **[optional]** Remove unused Docker data to free up space:

    ```bash
    docker system prune
    ```

#### Manual installation on Kali Linux

This setup requires an official
[Kali Linux](https://www.kali.org/docs/introduction/download-official-kali-linux-images/) release with the following
minimum system requirements:
 - 2 CPUs
 - 4096 MB RAM

In order to manually install KIS, the following configuration steps must be executed:

 - **[mandatory]** After cloning the SFH repository (see above), navigate to the local KIS Git repository, install
    the required Python3 packages, and launch a virtual environment:

    ```bash
    kali@kali: ~ $ sudo su -
    root@kali: ~ # cd /opt/kaliintelsuite
    root@kali: /opt/kaliintelsuite # export POETRY_VIRTUALENVS_IN_PROJECT=true
    root@kali: /opt/kaliintelsuite # export POETRY_VIRTUALENVS_PATH=/opt/kaliintelsuite/.venv/
    root@kali: /opt/kaliintelsuite # poetry install --no-root --no-dev
    root@kali: /opt/kaliintelsuite # poetry shell
    ```

    Note that it is important that the virutal environment is created in directory `/opt/kaliintelsuite/.venv/` as
    KIS uses this full path to access Python3.

 - **[mandatory]** Run the setup script:

    ```bash
    root@kali: /opt/kaliintelsuite # /opt/kaliintelsuite/kis/kismanage.py database --setup
    ```

    Use argument `--setup-dbg` instead of `--setup` to review the setup OS commands first.

 - **[optional]** Specify your API keys of Burp Suite Professional, censys.io, hunter.io, etc. in
   the respective sections of the configuration file [api.config](kis/configs/api.config).

 - **[optional]** Manually install Aquatone, Crobat, Kiterunner, and Slurp as they are not part of the Kali Linux
   distribution (refer to the [Dockerfile](Dockerfile) for additional information):

 - **[mandatory]** Check KIS setup to determine potential issues:

    ```bash
    root@kali: /opt/kaliintelsuite # kismanage database --test
    check os
    Linux kali 5.8.0-kali2-amd64 #1 SMP Debian 5.8.10-1kali1 (2020-09-22) x86_64              [supported]

    check tools (see section 'file_paths' in: /opt/kaliintelsuite/kis/configs/collectors.config)
    postgresql                                                                                [installed]
    kiscollect                                                                                [installed]
    kisreport                                                                                 [installed]
    enum4linux                                                                                [installed]
    gobuster                                                                                  [installed]
    medusa                                                                                    [installed]
    [...]
    ```

    Review the command's output; there should not be any red entries marked as `[missing]` or `[unsupported]`.


# Updating KIS

We recommend updating KIS only after completing all currently ongoing projects, where KIS is used, for the
following reasons:

1. The new version of KIS might use an updated database model, which differs from to the currently deployed database
model. Although KIS tries to automatically patch the deployed database model to the latest available version, patching might
still fail.
2. In Kali, tools regularly update their command line arguments as well as their output formats. Such updates must be
incorporated into KIS as well so that KIS is able to successfully execute the respective commands as well as correctly
parse their outputs. As a result, updating KIS during an engagement might lead to inconsistencies where already
executed commands are executed again or the outputs of already collected data cannot be re-analyzed anymore
due to the updated output parser.

Therefore, the following activities should be performed before updating the Docker image to ensure
that the current state can be restored:

1. We create a backup of our current KIS database by executing the following commands. Note that we have to set
the Bash variable `database_backup_file` to a persistent file path (e.g. `~/.kis/kis_before-update.sql`):
   ```bash
   database_backup_file=TODO
   docker exec -t kaliinteldb pg_dumpall -c -U kis > $database_backup_file
   ```
2. We create a backup of our current KIS docker image. Note that we have to set the Bash variable `docker_backup_file`
to a persistent file path (e.g. `~/.kis/kis_docker.img`)
   ```bash
   docker_backup_file=TODO
   docker save chopicalqui/kali-intelligence-suite > $docker_backup_file
   ```

Finally, we pull the new Docker image:

```bash
docker pull chopicalqui/kali-intelligence-suite:latest
```