[Restic](https://restic.net) is a fast and secure backup program. It supports  many backends for storing backups natively, including AWS S3, Openstack Swift, Backblaze B2, Microsoft Azure Blob Storage, and Google Cloud Storage. *Restic-unattended* is a helper utility written in Go to run restic backups with a built-in scheduler. Running as an unprivileged and hardened Docker container, *restic-unattended* simplifies the management of credentials and other sensitive data by using Docker secrets.

This Wiki maintains detailed documentation next to the README. The following topics are available:
* [Testing](https://github.com/markdumay/restic-unattended/wiki/Testing)
* [Deployment](https://github.com/markdumay/restic-unattended/wiki/Deployment)