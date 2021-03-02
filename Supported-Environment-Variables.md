*Restic-unattended* recognizes the various [environment variables](https://restic.readthedocs.io/en/latest/040_backup.html) supported by restic. On top of that, several variables with the suffix `_FILE` are introduced to support Docker secrets. The below groups of variables are supported.

* [Default restic variables](#Default-restic-variables)
* [Additional variables](#Additional-variables)
* [Additional deployment variables](#Additional-deployment-variables)
* [Amazon S3 compatible](#Amazon-S3-compatible)
* [OpenStack Swift (keystone v1)](#OpenStack-Swift-keystone-v1)
* [OpenStack Swift (keystone v2/v3)](#OpenStack-Swift-keystone-v2v3)
* [OpenStack Swift (keystone v3)](#OpenStack-Swift-keystone-v3)
* [OpenStack Swift (credentials)](#OpenStack-Swift-credentials)
* [OpenStack Swift (token)](#OpenStack-Swift-token)
* [Backblaze B2](#Backblaze-B2)
* [Microsoft Azure Blob Storage](#Microsoft-Azure-Blob-Storage)
* [Google Cloud Storage](#Google-Cloud-Storage)
* [rclone Settings](#rclone-Settings)

## Default restic variables
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| RESTIC_REPOSITORY                     | *      | Location of repository (replaces -r) |
| RESTIC_REPOSITORY_FILE                | Yes    | Name of file containing the repository location |
| RESTIC_PASSWORD                       | *      | The actual password for the repository |
| RESTIC_PASSWORD_FILE                  | Yes    | Name of file containing the restic password |
| RESTIC_PASSWORD_COMMAND               |        | Command printing the password for the repository to stdout |
| RESTIC_KEY_HINT                       |        | ID of the key to try decrypting first, before other keys |
| RESTIC_CACHE_DIR                      |        | Location of the cache directory |
| RESTIC_PROGRESS_FPS                   |        | Frames per second by which the progress bar is updated |

## Additional variables
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| RESTIC_BACKUP_PATH                    |        | Local path to backup |
| RESTIC_HOST                           |        | Hostname to use in backups (defaults to `$HOSTNAME`) |
| RESTIC_LOGLEVEL                       |        | Level of logging to use: panic, fatal, error, warn, info, debug, trace |
| RESTIC_LOGFORMAT                      |        | Log format to use: default, pretty, json (schedule defaults to pretty) |
| RESTIC_TIMESTAMP                      |        | Add timestamp prefix (RFC3339) to logs: true, false |

## Additional deployment variables
*Supported by the Docker host only, see the [Docker Compose reference](https://docs.docker.com/compose/compose-file/compose-file-v3/#resources) for more details*
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| RESTIC_LIMIT_CPU                      |        | CPU constraint for the container, defined as fraction of a single core |
| RESTIC_LIMIT_MEM                      |        | Memory constraint for the container, with 6MB as minimum |
| RESTIC_RESERVATION_CPU                |        | CPU reservation for the container, defined as fraction of a single core |
| RESTIC_RESERVATION_MEM                |        | Memory reservation for the container, with 6MB as minimum |


## Amazon S3 compatible
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| AWS_ACCESS_KEY_ID                     | *      | Amazon S3 access key ID |
| AWS_ACCESS_KEY_ID_FILE                | Yes    | Name of file containing the Amazon S3 access key ID |
| AWS_SECRET_ACCESS_KEY                 | *      | Amazon S3 secret access key |
| AWS_SECRET_ACCESS_KEY_FILE            | Yes    | Name of file containing the Amazon S3 secret access key |
| AWS_DEFAULT_REGION                    |        | Amazon S3 default region |

## OpenStack Swift (keystone v1)
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| ST_AUTH                               |        | Auth URL for keystone v1 authentication |
| ST_USER                               | *      | Username for keystone v1 authentication |
| ST_USER_FILE                          | Yes    | Name of file containing the Username for keystone v1 authentication |
| ST_KEY                                | *      | Password for keystone v1 authentication |
| ST_KEY_FILE                           | Yes    | Name of file containing the Password for keystone v1 authentication |

## OpenStack Swift (keystone v2/v3)
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| OS_AUTH_URL                           |        | Auth URL for keystone authentication |
| OS_REGION_NAME                        |        | Region name for keystone authentication |
| OS_USERNAME                           | *      | Username for keystone authentication |
| OS_USERNAME_FILE                      | Yes    | Name of file containing the Username for keystone authentication |
| OS_PASSWORD                           | *      | Password for keystone authentication |
| OS_PASSWORD_FILE                      | Yes    | Name of file containing the Password for keystone authentication |
| OS_TENANT_ID                          | *      | Tenant ID for keystone v2 authentication |
| OS_TENANT_ID_FILE                     | Yes    | Name of file containing the Tenant ID for keystone v2 authentication |
| OS_TENANT_NAME                        | *      | Tenant name for keystone v2 authentication |
| OS_TENANT_NAME_FILE                   | Yes    | Name of file containing the Tenant name for keystone v2 authentication |

## OpenStack Swift (keystone v3)
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| OS_USER_DOMAIN_NAME                   | *      | User domain name for keystone authentication |
| OS_USER_DOMAIN_NAME_FILE              | Yes    | Name of file containing the User domain name for keystone authentication |
| OS_PROJECT_NAME                       | *      | Project name for keystone authentication |
| OS_PROJECT_NAME_FILE                  | Yes    | Name of file containing the Project name for keystone authentication |
| OS_PROJECT_DOMAIN_NAME                | *      | Project domain name for keystone authentication |
| OS_PROJECT_DOMAIN_NAME_FILE           | Yes    | Name of file containing the Project domain name for keystone authentication |

## OpenStack Swift (credentials)
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| OS_APPLICATION_CREDENTIAL_ID          | *      | Application Credential ID (keystone v3) |
| OS_APPLICATION_CREDENTIAL_ID_FILE     | Yes    | Name of file containing the Application Credential ID (keystone v3) |
| OS_APPLICATION_CREDENTIAL_NAME        | *      | Application Credential Name (keystone v3) |
| OS_APPLICATION_CREDENTIAL_NAME_FILE   | Yes    | Name of file containing the Application Credential Name (keystone v3) |
| OS_APPLICATION_CREDENTIAL_SECRET      | *      | Application Credential Secret (keystone v3) |
| OS_APPLICATION_CREDENTIAL_SECRET_FILE | Yes    | Name of file containing the Application Credential Secret (keystone v3) |

## OpenStack Swift (token)
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| OS_STORAGE_URL                        |        | Storage URL for token authentication |
| OS_AUTH_TOKEN                         | *      | Auth token for token authentication |
| OS_AUTH_TOKEN_FILE                    | Yes    | Name of file containing the Auth token for token authentication |

## Backblaze B2
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| B2_ACCOUNT_ID                         | *      | Account ID or applicationKeyId for Backblaze B2 |
| B2_ACCOUNT_ID_FILE                    | Yes    | Name of file containing the Account ID or applicationKeyId for Backblaze B2 |
| B2_ACCOUNT_KEY                        | *      | Account Key or applicationKey for Backblaze B2 |
| B2_ACCOUNT_KEY_FILE                   | Yes    | Name of file containing the Account Key or applicationKey for Backblaze B2 |

## Microsoft Azure Blob Storage
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| AZURE_ACCOUNT_NAME                    | *      | Account name for Azure |
| AZURE_ACCOUNT_NAME_FILE               | Yes    | Name of file containing the Account name for Azure |
| AZURE_ACCOUNT_KEY                     | *      | Account key for Azure |
| AZURE_ACCOUNT_KEY_FILE                | Yes    | Name of file containing the Account key for Azure |

## Google Cloud Storage
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| GOOGLE_PROJECT_ID                     | *      | Project ID for Google Cloud Storage |
| GOOGLE_PROJECT_ID_FILE                | Yes    | Name of file containing the Project ID for Google Cloud Storage |
| GOOGLE_APPLICATION_CREDENTIALS        |        | Application Credentials for Google Cloud Storage (e.g. $HOME/.config/gs-secret-restic-key.json) |

## rclone Settings
| Variable                              | Secret | Description |
|---------------------------------------|--------|-------------|
| RCLONE_BWLIMIT                        |        | rclone bandwidth limit |