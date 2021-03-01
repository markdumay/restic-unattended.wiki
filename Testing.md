It is recommended to test the services locally before deploying them in a production environment. Running the services with `docker-compose` greatly simplifies validating everything is working as expected. Below four steps will allow you to run the services on your local machine and validate they are working correctly.

* [Step 1 - Clone the Repository and Setup the Build Tool](#Step-1---Clone-the-Repository-and-Setup-the-Build-Tool)
* [Step 2 - Update the Environment Variables](#Step-2---Update-the-Environment-Variables)
* [Step 3 - Specify Storage Provider Credentials](#Step-3---Specify-Storage-Provider-Credentials)
* [Step 4 - Run Docker Container](#Step-4---Run-Docker-Container)

## Step 1 - Clone the Repository and Setup the Build Tool
The first step is to clone the repository to a local folder. Assuming you are in the working folder of your choice, clone the repository files with `git clone`. Git automatically creates a new folder `restic-unattended` and copies the files to this directory. Change your working folder to be prepared for the next steps. The code examples use Backblaze B2 as the storage provider. Be sure to replace the credentials with the correct ones.

```console
local:~$ git clone --recurse-submodules https://github.com/markdumay/restic-unattended.git
local:~$ cd restic-unattended
```

The repository uses [dbm](https://github.com/markdumay/dbm.git) to simplify the build and deployment process. Setup an alias to simplify the execution of dbm.
```console
local:~/restic-unattended$ alias dbm="dbm/dbm.sh"  
```
Add the same line to your shell settings (e.g. `~/.zshrc` on macOS or `~/.bashrc` on Ubuntu with bash login) to make the alias persistent.

## Step 2 - Update the Environment Variables
The `docker-compose.yml` file uses environment variables to simplify the configuration. You can use the sample file in the repository as a starting point.

```console
local:~/restic-unattended$ mv sample.env .env
```

*Restic-unattended* recognizes the various [environment variables](https://restic.readthedocs.io/en/latest/040_backup.html) supported by restic. On top of that, several variables with the suffix `_FILE` are introduced to support Docker secrets. Lastly, three additional variables are supported to simplify configuration and logging. The project [Wiki](https://github.com/markdumay/restic-unattended/wiki/Supported-Environment-Variables) gives an overview of all supported environment variables.

## Step 3 - Specify Storage Provider Credentials
Pending on your selected storage provider, you will need to specify the tokens and/or account credentials for restic to able to connect with the provider. You can either specify the credentials as environment variables or as Docker secrets. Docker secrets are a bit more secure and are more suitable for a production environment.

### Option 3a - Using Environment Variables
Backblaze B2 requires an account ID and account key to connect with the repository. Verify that the repository link in the `.env` file starts with the prefix `b2:`, followed by the correct repository name and `:/`. Finally, restic uses `RESTIC_PASSWORD` to encrypt your data. This means that the data cannot be viewed using the Backblaze web interface, but has to be restored using restic instead. Add the following lines to `docker/docker-compose.yml`:
```yml
[...]
services:
  restic:
    [...]
    environment:
      - RESTIC_REPOSITORY=${RESTIC_REPOSITORY}
      - RESTIC_PASSWORD=${RESTIC_PASSWORD}
      - B2_ACCOUNT_ID=${B2_ACCOUNT_ID}
      - B2_ACCOUNT_KEY=${B2_ACCOUNT_KEY}
```

Ensure the following variables are available in your `.env` file, replacing `XXX` with the real values:
```ini
# Restic settings
RESTIC_REPOSITORY=b2:XXXXX:/
RESTIC_PASSWORD=XXXXX

# Backblaze B2 credentials
B2_ACCOUNT_ID=XXXXXXXXXXXXXXXXXXXXXXXXX
B2_ACCOUNT_KEY=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

### Option 3b - Using Docker Secrets
As Docker Compose does not support external Swarm secrets, we will create local secret files for testing purposes. The credentials are stored as plain text, so this is not recommended for production. Add the secrets to `docker/docker-compose.yml` and `docker/docker-compose.dev.yml` to authorize the restic service. The various docker-compose.yml files are chained in the order of `docker-compose.yml`, `docker-compose.prod.yml`, and `docker-compose.dev.yml` to simplify debugging, building, and running of images and containers. Each file overrides the settings of previous files in the chain.
```yml
version: "3"

secrets:
  RESTIC_PASSWORD:
    file: ../secrets/RESTIC_PASSWORD
  B2_ACCOUNT_ID:
    file: ../secrets/B2_ACCOUNT_ID
  B2_ACCOUNT_KEY:
    file: ../secrets/B2_ACCOUNT_KEY

[...]

services:
  restic:
    [...]
    environment:
      - RESTIC_REPOSITORY=${RESTIC_REPOSITORY}
      - RESTIC_PASSWORD_FILE=/run/secrets/RESTIC_PASSWORD
      - B2_ACCOUNT_ID_FILE=/run/secrets/B2_ACCOUNT_ID
      - B2_ACCOUNT_KEY_FILE=/run/secrets/B2_ACCOUNT_KEY
    secrets:
      - RESTIC_PASSWORD
      - B2_ACCOUNT_ID
      - B2_ACCOUNT_KEY
```

Ensure the following variable is available in your `.env` file, replacing `XXX` with the real value:
```ini
# Restic settings
RESTIC_REPOSITORY=b2:XXXXX:/
```

Please note that the sensitive environment variables now have a `_FILE` suffix and all point to the location `/run/secrets/`. Docker mounts all secrets to this location by default. Now create the following file-based secrets:
```console
local:~/restic-unattended$ mkdir secrets
local:~/restic-unattended$ printf XXXXX > secrets/RESTIC_PASSWORD
local:~/restic-unattended$ printf XXXXXXXXXXXXXXXXXXXXXXXXX > secrets/B2_ACCOUNT_ID
local:~/restic-unattended$ printf XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX > secrets/B2_ACCOUNT_KEY
```

## Step 4 - Run Docker Container
The repository contains a helper script to run the Docker container. Use the below command to download an image for debugging (which has built-in shell support) and access the command line from within the container.
```console
local:~/restic-unattended$ dbm dev up -t
```

The script then validates the host machine, identifies the targeted image, and brings up the container and network. Running on a mac in the development mode `dev`, the output should look similar to this.
```console
Warn: env file not found
Validating environment
  Docker Engine: v20.10.0
  Docker Compose: v1.27.4
  Host: Darwin/amd64

Identifying targeted images
  restic_image="markdumay/restic-unprivileged:0.5.0-debug"

Bringing containers and networks up

Creating network "docker_restic" with the default driver
Creating docker_restic_1 ... done
```


#### Test the Environment Variables
From within the container, run the following command to validate the environment variables are properly initialized.
```console
container:~$ restic-unattended list
```

The output should look similar to this:
```console
VARIABLE            	SET	DESCRIPTION                                                                 
B2_ACCOUNT_ID_FILE  	Yes	Name of file containing the Account ID or applicationKeyId for Backblaze B2	
B2_ACCOUNT_KEY_FILE 	Yes	Name of file containing the Account Key or applicationKey for Backblaze B2 	
RESTIC_PASSWORD_FILE	Yes	Name of file containing the restic password                                	
RESTIC_REPOSITORY   	Yes	Location of the repository                                                     	
```

To review *all* supported environment variables instead, run `restic-unattended list -a`.

#### Making the First Backup
Now let's create some test data to test the backup functionality. Create a file `test.txt` in the folder `~/backup` and enter some sample text.

> The Docker volume `/data/backup` is mounted as read-only by default. Typically it is shared with another container that has full ownership of the volume. The UID and GID of the user running the container need to be the same.

```console
container:~$ mkdir -p ~/backup
container:~$ printf "This is a sample file to test restic backup and restore" > ~/backup/backup/test.txt
```

Now test the configuration by creating the first backup. Use the following command to create a backup on the spot and to init the remote repository if needed.
```console
container:~$ restic-unattended backup -p ~/backup --init
```

After some processing, the output should look similar to this.
```console
Starting backup operation of path '/home/restic/backup'
no parent snapshot found, will read all files

Files:           1 new,     0 changed,     0 unmodified
Dirs:            3 new,     0 changed,     0 unmodified
Added to the repo: 1.414 KiB

processed 1 files, 55 B in 0:07
snapshot xxxxxxxx saved
Finished backup operation of path '/home/restic/backup'
```

#### Restoring the First Backup
Now perform a restore operation to test if the backup did work. Use the following command to restore the data to the `/data/restore` folder, which has been created by Docker during initialization. Please note that restore uses the latest available snapshot by default, but can be instructed to use a specific snapshot instead. See `restic-unattended restore -h` and `restic-unattended snapshots -h` for more details.
```console
container:~$ restic-unattended restore /data/restore
```

The output should look similar to this.
```console
Starting restore operation for snapshot 'latest'
restoring <Snapshot XXXXXXXX of [/home/restic/backup] at DATE by USER> to /data/restore

Finished restore operation for snapshot 'latest'
```

Navigate to the `/data/restore` folder to verify the data has been restored correctly.


#### Scheduling an Unattended Backup
Test the scheduled backup functionality once the one-off backup is working correctly. *Restic-unattended* has a built-in scheduler capable of interpreting cron specifications. It supports several keywords and optional seconds too (emulating the alternative cron format provided by Quartz). See the [cron documentation][cron_usage] for more details. For testing purposes, we will instruct *restic-unattended* to perform a backup every minute at zero seconds, and a forget operation every minute at 30 seconds. The folder to backup is specified by the `-p` flag. It can also be configured as an environment variable instead. The forget operation instructs restic to remove old snapshots according to a policy. In this case, we instruct restic to keep the last 5 snapshots. See `restic-unattended forget -h` for more options.

The scheduler fires `backup` and `forget` jobs at the specified intervals. In this test, the data to be backed up is very small and the jobs are both expected to finish in less than 30 seconds. The scheduler processes one job at a time only, following a First In, First Out (FIFO) policy. If a current job is still running, the next job is delayed until the current job has finished. A maximum of 5 jobs is kept at any time. Additional jobs will be dropped when the maximum capacity has been reached. In practice, it is recommended to time the typical duration of your jobs and to set a realistic schedule for both types of jobs.

Test the scheduling functionality with the following command.

> Due to limitations of the used software libraries, the `~` expansion does not work when using `-p=~/backup`. Use a format without the `=` sign instead.

```console
container:~$ restic-unattended schedule '0 * * * * *' -p ~/backup --forget '30 * * * * *' --keep-last 5
```


The schedule job keeps on running until you hit `ctrl-c`. You should see logging output similar to the below example. The timestamps have been removed for brevity (and can also be omitted by using the flag `--logformat=default`). 

The first section displays several initialization messages.
```console
INFO   | Executing schedule command
INFO   | Scheduling job 'backup' with cron spec '0 * * * * *'
INFO   | First 'backup' job scheduled to run at 'TIME'
INFO   | Scheduling job 'forget' with cron spec '30 * * * * *'
INFO   | First 'forget' job scheduled to run at 'TIME'
```

The `forget` operation shows output similar to this once it started running.
```console
INFO   | Starting forget operation
INFO   | Applying Policy: keep 5 latest snapshots
INFO   | keep 3 snapshots:
INFO   | ID        Time  Host  Tags  Reasons        Paths
INFO   | -------------------------------------------------------
INFO   | XXXXXXXX  TIME  host        last snapshot  /data/backup
INFO   | YYYYYYYY  TIME  host        last snapshot  /data/backup
INFO   | ZZZZZZZZ  TIME  host        last snapshot  /data/backup
INFO   | -------------------------------------------------------
INFO   | 3 snapshots
INFO   | keep 4 snapshots:
INFO   | ID        Time  Host  Tags  Reasons        Paths
INFO   | -------------------------------------------------------
INFO   | WWWWWWWW  TIME  host        last snapshot  /data/backup
INFO   | XXXXXXXX  TIME  host        last snapshot  /data/backup
INFO   | YYYYYYYY  TIME  host        last snapshot  /data/backup
INFO   | ZZZZZZZZ  TIME  host        last snapshot  /data/backup
INFO   | -------------------------------------------------------
INFO   | 4 snapshots
INFO   | keep 1 snapshots:
INFO   | ID        Time  Host  Tags  Reasons        Paths
INFO   | -------------------------------------------------------
INFO   | ZZZZZZZZ  TIME  host        last snapshot  /data/backup
INFO   | -------------------------------------------------------
INFO   | 1 snapshots
INFO   | Finished forget operation
```

The `backup` operation shows output similar to this.
```console
INFO   | Starting backup operation of path '/home/restic/backup'
INFO   | Files:           0 new,     0 changed,     1 unmodified
INFO   | Dirs:            0 new,     2 changed,     0 unmodified
INFO   | Added to the repo: 342 B
INFO   | processed 1 files, 3.045 KiB in 0:03
INFO   | snapshot XXXXXXXX saved
INFO   | Finished backup operation of path '/home/restic/backup'
```

Hit `ctrl-c` to stop the scheduler.
```console
WARN   | Worker processing canceled
FATAL  | Error running schedule command error="Cron processing interrupted"
```

#### Stopping the Test
Stop execution of the container by entering `exit` on the container's command line. Dbm then automatically removes the created container and network.
```console
Stopping docker_restic_1 ... done
Removing docker_restic_1 ... done
Removing network docker_restic
Done.
```