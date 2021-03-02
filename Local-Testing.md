It is recommended to test the services locally before deploying them in a production environment. Running the services with `docker-compose` greatly simplifies validating everything is working as expected. Below four steps will allow you to run the services on your local machine and validate they are working correctly.

* [Step 1 - Clone the Repository and Setup the Build Tool](#Step-1---Clone-the-Repository-and-Setup-the-Build-Tool)
* [Step 2 - Update the Environment Variables](#Step-2---Update-the-Environment-Variables)
* [Step 3 - Specify Storage Provider Credentials](#Step-3---Specify-Storage-Provider-Credentials)
* [Step 4 - Run Docker Container](#Step-4---Run-Docker-Container)

## Step 1 - Clone the Repository and Setup the Build Tool
The first step is to clone the repository to a local folder. Assuming you are in the working folder of your choice, clone the repository files with `git clone`. Git automatically creates a new folder `restic-unattended` and copies the files to this directory. Change your working folder to be prepared for the next steps.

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
The `docker-compose.yml` file uses environment variables to simplify the configuration. You can use the sample file in the repository as a starting point. The provided sample configuration applies to the production environment. The project [Wiki](https://github.com/markdumay/restic-unattended/wiki/Supported-Environment-Variables) gives an overview of all supported environment variables.

```console
local:~/restic-unattended$ mv sample.env .env
```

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
As Docker Compose does not support external Swarm secrets, we will create local secret files for testing purposes. The credentials are stored as plain text, so this is not recommended for production. Add the secrets to `docker/docker-compose.yml` and `docker/docker-compose.dev.yml` to authorize the restic service. The `docker-compose.dev.yml` extends the base file `docker-compose.yml` to simplify the debugging, building, and running of Docker images.

#### Define the Base Configuration
Ensure the following configuration settings are defined in `docker-compose.yml`. Please note that the sensitive environment variables now have a `_FILE` suffix and point to the location `/run/secrets/`. Docker mounts secrets to this location within the container by default.

```yml
version: "3.7"

secrets:
  RESTIC_REPOSITORY:
    external: true
  RESTIC_PASSWORD:
    external: true
  B2_ACCOUNT_ID:
    external: true
  B2_ACCOUNT_KEY:
    external: true
[...]

services:
  restic:
    [...]
    environment:
      - RESTIC_REPOSITORY_FILE=/run/secrets/RESTIC_REPOSITORY
      - RESTIC_PASSWORD_FILE=/run/secrets/RESTIC_PASSWORD
      - B2_ACCOUNT_ID_FILE=/run/secrets/B2_ACCOUNT_ID
      - B2_ACCOUNT_KEY_FILE=/run/secrets/B2_ACCOUNT_KEY
    secrets:
      - RESTIC_REPOSITORY
      - RESTIC_PASSWORD
      - B2_ACCOUNT_ID
      - B2_ACCOUNT_KEY
```

#### Define the Development Configuration
The development configuration overrides the base configuration defined in the previous section. Point to the file-based secrets with the below configuration in `docker-compose.dev.yml`.

```yml
secrets:
  RESTIC_REPOSITORY:
    file: secrets/RESTIC_REPOSITORY
    external: false
  RESTIC_PASSWORD:
    file: secrets/RESTIC_PASSWORD
    external: false
  B2_ACCOUNT_ID:
    file: secrets/B2_ACCOUNT_ID
    external: false
  B2_ACCOUNT_KEY:
    file: secrets/B2_ACCOUNT_KEY
    external: false
```

#### Create the File-based Docker Secrets
The final step is to create the file-based secrets themselves. Replace the `XXX` values with your credentials. 

```console
local:~/restic-unattended$ mkdir secrets
local:~/restic-unattended$ printf XXXXX > secrets/RESTIC_REPOSITORY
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
  restic_image="markdumay/restic-unprivileged:0.5.1-debug"

Bringing containers and networks up

Creating network "restic" with the default driver
Creating restic_1 ... done
```

