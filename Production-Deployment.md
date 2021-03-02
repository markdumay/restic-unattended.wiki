The steps for deploying in production are slightly different than for local testing. The next four steps highlight the changes.

* Step 1 - Clone the Repository (unchanged)
* [Step 2 - Update the Environment Variables](#Step-2---Update-the-Environment-Variables)
* [Step 3 - Specify Storage Provider Credentials](#Step-3---Specify-Storage-Provider-Credentials)
* [Step 4 - Run Docker Service](#Step-4---Run-Docker-Service)

## Step 2 - Update the Environment Variables
The sample configuration writes log messages and errors with a timestamp to the standard output. It also defines several constraints following recommendations from the [Docker Bench for Security](https://github.com/docker/docker-bench-security). Finally, the production image defines a `RESTIC_CMD` to enable unattended backups. Ensure the `docker-compose.prod.yml` file captures the following settings.


```yml
services:
  restic:
    [...]
    environment:
      - RESTIC_LOGLEVEL=${RESTIC_LOGLEVEL}
      - RESTIC_LOGFORMAT=${RESTIC_LOGFORMAT}
      - RESTIC_TIMESTAMP=${RESTIC_TIMESTAMP}
    command: "${RESTIC_CMD}"

deploy:
      [...]
      resources:
        limits:
          cpus: "${RESTIC_LIMIT_CPU}"
          memory: "${RESTIC_LIMIT_MEM}"
        reservations:
          cpus: "${RESTIC_RESERVATION_CPU}"
          memory: "${RESTIC_RESERVATION_MEM}"
```

Adjust the logging settings and the deployment configuration for the CPU and allocated memory in the `.env` file as needed. The defined command runs a scheduled backup every 15 minutes and removes obsolete snapshots following a policy every day at 01:00 am.

```ini
RESTIC_LOGLEVEL=info
RESTIC_LOGFORMAT=pretty
RESTIC_LIMIT_CPU='0.25'
RESTIC_LIMIT_MEM='100M'
RESTIC_RESERVATION_CPU='0.05'
RESTIC_RESERVATION_MEM='6M'
RESTIC_CMD=restic-unattended schedule '0/15 * * * *' -p=/data/backup --forget='0 1 * * *' --keep-last=5 --keep-daily=7 --keep-weekly=13 --sustained
```

## Step 3 - Specify Storage Provider Credentials
### Option 3a - Using Environment Variables
*Unchanged*

### Option 3b - Using Docker Secrets
Instead of file-based secrets, you will now create more secure secrets. Docker secrets can be easily created using pipes. Do not forget to include the final `-`, as this instructs Docker to use piped input. Update the tokens as needed.

```console
local:~/restic-unattended$ printf XXXXX | docker secret create RESTIC_REPOSITORY -
local:~/restic-unattended$ printf XXXXX | docker secret create RESTIC_PASSWORD -
local:~/restic-unattended$ printf XXXXXXXXXXXXXXXXXXXXXXXXX | docker secret create B2_ACCOUNT_ID -
local:~/restic-unattended$ printf XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX | docker secret create B2_ACCOUNT_KEY -
```

If you do not feel comfortable copying secrets from your command line, you can use the wrapper `create_secret.sh`. This script prompts for a secret and ensures sensitive data is not displayed on your console. The script is available in the folder `/docker-secret` of your repository.

```console
local:~/restic-unattended$ ./docker-secret/create_secret.sh RESTIC_REPOSITORY
local:~/restic-unattended$ ./docker-secret/create_secret.sh RESTIC_PASSWORD
local:~/restic-unattended$ ./docker-secret/create_secret.sh B2_ACCOUNT_ID
local:~/restic-unattended$ ./docker-secret/create_secret.sh B2_ACCOUNT_KEY
```

## Step 4 - Run Docker Service
Pending your choice to use environment variables or Docker secrets, you can deploy your service using Docker Compose or Stack Deploy.

### Option 4a - Using Environment Variables
*Unchanged, however, use `dbm prod up -d` to run the production container in the background. Be aware that the production version of restic-unattended has no built-in shell support.*

### Option 4b - Using Docker Secrets
Docker Swarm is needed to support external Docker secrets. As such, the services will be deployed as part of a Docker Stack in production. Deploy the stack using `docker-compose` as input. This ensures the environment variables are parsed correctly. The helper script `dbm` generates the configuration using the applicable `.yml` files and deploys the services to the stack `restic-unattended`. The provided `docker-compose.yml` does not invoke the schedule command yet, nor does it support a shell terminal. For testing purposes, deploy a development container `dev` first.

```console
local:~/restic-unattended$ dbm prod deploy
```

Run the following command to inspect the status of the Docker Stack.

```console
local:~/restic-unattended$ docker stack services restic-unattended
```

You should see the value `1/1` for `REPLICAS` for the restic service if the stack was initialized correctly. It might take a while before the services are up and running, so simply repeat the command after a few minutes if needed.

```console
ID  NAME                      MODE        REPLICAS  IMAGE                                      PORTS
*** restic-unattended_restic  replicated  1/1       markdumay/restic-unprivileged:0.5.0-debug   
```

Docker Swarm assigns a unique name to its deployed services. Retrieve the ID of the service by running `docker ps`.
```console
CONTAINER ID  IMAGE                                      COMMAND                 NAMES
ID            markdumay/restic-unprivileged:0.5.0-debug  "/bin/sh -c 'trap : …"  restic-unattended_restic.1.***
```

With the obtained ID, run the following command to validate the environment variables within the service are properly set.
```console
local:~/restic-unattended$ docker exec -it ID restic-unattended list
```

If the service is running as expected, remove the debug service as such.
```console
local:~/restic-unattended$ docker stack rm restic-unattended
```

Add a `schedule` command to the production image 'docker-compose.prod.yml` to ensure restic-unattended is running as daemon. See the <a href="#usage">next paragraph</a> for examples. Once done, deploy the production version of the image with the following command.
```console
local:~/restic-unattended$ dbm prod deploy
```

You can view the service logs with `docker service logs restic-unattended_restic` once the service is up and running. Debugging swarm services can be quite tedious. If for some reason your service does not initiate properly, you can get its task ID with `docker service ps restic-unattended_restic`. Running `docker inspect <task-id>` might give you some clues to what is happening. Use `docker stack rm restic-unattended` to remove the Docker stack entirely.