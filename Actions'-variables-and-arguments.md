# Actions' variables and arguments

This page contains description for each action. For each action you can see its variables for configuration file and CLI arguments as well.

## syncdown

Rsync abstract action for syncing remote directories to local environment.


### Config variables

**RSYNC_REMOTE_ROOT_PATH** = *string*

Path to project root on remote server from where will be RSYNC_REMOTE_PATHS synced.

```
RSYNC_REMOTE_ROOT_PATH="/var/www/"
```

**RSYNC_REMOTE_PATHS** = *array*

Definition of path to be synced

```
RSYNC_REMOTE_PATHS=(
    "galleries"
    "media/files"
    "media/images"
)
```

**RSYNC_EXCLUDE__{path}** = *array*

Definition of directories/files to be excluded from sync

```
RSYNC_EXCLUDE__GALLERIES=(
    "/cache/*"
    "/cache_backup"
)

# for paths containing slash just omit the slash
RSYNC_EXCLUDE__MEDIAFILES=(
    "/cache/*"
    "/cache_backup"
)
```

**RSYNC_FORCE_LOCAL__{path}** = *array*

Definition of directories/files to be excluded from sync if they exist on localhost

```
RSYNC_FORCE_LOCAL__GALLERIES=(
    "/thumbs.config"
)

# for paths containing slash just omit the slash
RSYNC_FORCE_LOCAL__MEDIAFILES=(
    "/thumbs.config"
)
```

### CLI arguments

`-n` Dry run, perform a trial run with no changes made