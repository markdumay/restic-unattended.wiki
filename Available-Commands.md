Restic-unattended supports the following commands. Several [Global Flags](#Global-Flags) are supported too. The documentation can also be inspected by using either `restic-unattended -h` or `restic-unattended <command> -h` form the command line.

* [Backup](#Backup)
* [Check](#Check)
* [Forget](#Forget)
* [Help](#Help)
* [List](#List)
* [Restore](#Restore)
* [Schedule](#Schedule)
* [Snapshots](#Snapshots)
* [Version](#Version)

## Backup
Creates a backup of the specified path and its subdirectories and stores it in a repository. The repository can be stored locally, or on a remote server. Backup connects to a previously initialized repository only, unless the flag `--init` is added.

```console
Usage:
  restic-unattended backup <path> [flags]

Flags:
  -h, --help          help for backup
  -H, --host string   hostname to use in backups (defaults to $HOSTNAME)
      --init          initialize the repository if it does not exist yet
```

## Check
The "check" command tests the repository for errors and reports any errors it finds. By default, the "check" command will always load all data directly from the repository and not use a local cache.

```console
Usage:
  restic-unattended check [flags]

Flags:
  -h, --help   help for check

Global Flags:
      --config string      config file (default is $HOME/.restic-unattended.yaml)
  -f, --logformat string   Log format to use: default, pretty, json (default "default")
  -l, --loglevel string    Level of logging to use: panic, fatal, error, warn, info, debug, trace (default "info")
```

## Forget
Forget removes old backups according to a rotation schedule. It both flags snapshots for removal as well as deletes (prunes) the actual old snapshot from the repository.

```console
Examples:
restic-unattended forget --keep-last 5
Keep the 5 most recent snapshots

restic-unattended forget --keep-daily 7
Keep the most recent backup for each of the last 7 days

Usage:
  restic-unattended forget [flags]

Flags:
      --keep-last int          never delete the n last (most recent) snapshots
      --keep-hourly int        for the last n hours in which a snapshot was made, keep only the last snapshot for each hour
      --keep-daily int         for the last n days which have one or more snapshots, only keep the last one for that day
      --keep-weekly int        for the last n weeks which have one or more snapshots, only keep the last one for that week
      --keep-monthly int       for the last n months which have one or more snapshots, only keep the last one for that month
      --keep-yearly int        for the last n years which have one or more snapshots, only keep the last one for that year
      --keep-tag stringArray   keep all snapshots which have all tags specified by this option (can be specified multiple times)
      --keep-within string     keep all snapshots which have been made within the duration of the latest snapshot
  -h, --help                   help for forget
```

## Help
Help provides help for any command in the application. Simply type `restic-unattended help [path to command]` for full details.

```console
Usage:
  restic-unattended help [command] [flags]

Flags:
  -h, --help   help for help
```

## List
*Restic-unattended* supports several environment variables on top of the default variables supported by restic. The additional variables typically end with a "_FILE" suffix. When initialized, *restic-unattended* reads the value from the specified variable file and maps it to the associated variable. This allows the initialization of Docker secrets as regular environment variables, restricted to the current process environment. Typically Docker secrets are mounted to the `/run/secrets` path, but this is not a prerequisite.

```console
Usage:
  restic-unattended list [flags]

Flags:
  -a, --all    Display all available variables
  -h, --help   help for list
```

## Restore
Restores a backup stored in a restic repository to a local path.

```console
Usage:
  restic-unattended restore <path> [flags]

Flags:
  -h, --help              help for restore
      --snapshot string   ID of the snapshot to restore (default "latest")
```

## Schedule
Schedule sets up a backup job that is repeated following a cron schedule. It optionally removes old snapshots using a policy too. The cron notation supports optional seconds. The following expressions are supported:

| Field name   | Mandatory? | Allowed values      | Allowed special characters |
| ----------   | ---------- | ------------------  | -------------------------- |
| Seconds      | No         | `0-59`              | `* / , -`                  |
| Minutes      | Yes        | `0-59`              | `* / , -`                  |
| Hours        | Yes        | `0-23`              | `* / , -`                  |
| Day of month | Yes        | `1-31`              | `* / , - ?`                |
| Month        | Yes        | `1-12` or `JAN-DEC` | `* / , -`                  |
| Day of week  | Yes        | `0-6` or `SUN-SAT`  | `* / , - ?`                |

### Special characters
* **Asterisk ( * )** - The asterisk indicates that the cron expression will match for all values of the field; e.g., using an asterisk in the 5th field (month) would indicate every month.

* **Slash ( / )** - Slashes are used to describe increments of ranges. For example 3-59/15 in the 1st field (minutes) would indicate the 3rd minute of the hour and every 15 minutes thereafter. The form "*\/..." is equivalent to the form "first-last/...", that is, an increment over the largest possible range of the field. The form "N/..." is accepted as meaning "N-MAX/...", that is, starting at N, use the increment until the end of that specific range. It does not wrap around.

* **Comma ( , )** - 
Commas are used to separate items of a list. For example, using "MON,WED,FRI" in the 5th field (day of week) would mean Mondays, Wednesdays, and Fridays.

* **Hyphen ( - )** - 
Hyphens are used to define ranges. For example, 9-17 would indicate every hour between 9am and 5pm inclusive.

* **Question mark ( ? )** - 
Question mark may be used instead of '*' for leaving either day-of-month or day-of-week blank.

### Predefined schedules
The following predefined schedules may be used instead of the common cron fields:
`@yearly` (or `@annually`), `@monthly`, `@weekly`, `@daily` (or `@midnight`), and `@hourly`.

```console
Examples:
restic-unattended schedule '0 0,12 * * *'
Runs a scheduled backup at midnight and noon every day.

restic-unattended schedule '30 5 * * * *' --forget '0 0 * * *' --keep-daily 7
Runs a scheduled backup at minute 5 and 30 seconds of every hour. Recent 
backups are kept for each of the last 7 days, determined at 00:00 every day.

restic-unattended schedule '@weekly'
Runs a scheduled backup once a week at midnight on Sunday.

Usage:
  restic-unattended schedule <cron> [flags]

Flags:
      --forget string          remove old snapshots according to rotation schedule
  -h, --help                   help for schedule
  -H, --host string            hostname to use in backups (defaults to $HOSTNAME)
      --init                   initialize the repository if it does not exist yet
      --keep-daily int         for the last n days which have one or more snapshots, only keep the last one for that day
      --keep-hourly int        for the last n hours in which a snapshot was made, keep only the last snapshot for each hour
      --keep-last int          never delete the n last (most recent) snapshots
      --keep-monthly int       for the last n months which have one or more snapshots, only keep the last one for that month
      --keep-tag stringArray   keep all snapshots which have all tags specified by this option (can be specified multiple times)
      --keep-weekly int        for the last n weeks which have one or more snapshots, only keep the last one for that week
      --keep-within string     keep all snapshots which have been made within the duration of the latest snapshot
      --keep-yearly int        for the last n years which have one or more snapshots, only keep the last one for that year
  -p, --path string            local path to backup
      --sustained              sustain processing of scheduled jobs despite errors
```

## Snapshots
The "snapshots" command lists all snapshots stored in the repository.

```console
Usage:
  restic-unattended snapshots [flags]

Flags:
  -h, --help   help for snapshots
```

## Version
The "version" command displays information about the version of this software.

```console
Usage:
  restic-unattended version [flags]

Flags:
  -h, --help   help for version
```

## Global Flags
The following flags apply to all commands.
```console
Global Flags:
      --config string     config file (default is $HOME/.restic-unattended.yaml)
  -f, --logformat string  Log format to use: default, pretty, json (default "default")
  -l, --loglevel string   Level of logging to use: panic, fatal, error, warn, info, debug, trace (default "info")
```