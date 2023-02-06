[[BaSe Software]]

## Core Commands

### Preparation of increment
```shell
cp -al <most_recent_backup_directory>/. <new_backup_directory>

# e.g.
cp -al /mnt/BackupHDD/backup_2023_02_06-21_43_22/. /mnt/BackupHDD/backup_2023_02_13-20_13_23
```

### Backup
Backup over rsync-daemon
```shell
rsync <nas-ip>::<share_name>/* /mnt/BackupHDD/backup_<timestamp>.<status> --port=1234 --delete --stats -aH --info=progress2

# e.g.
rsync 192.168.0.2::backup_source/* /mnt/BackupHDD/backup_2023_02_06-21_43_22.unfinished --port=1234 --delete --stats -aH --info=progress2
```

Backup over nfs
```shell
rsync /mnt/NASHDD/<path_to_backupsource>/* /mnt/BackupHDD/backup_<timestamp>.<status> --port=1234 --delete --stats -aH --info=progress2

# e.g.
rsync /mnt/NASHDD/shares/* /mnt/BackupHDD/backup_2023_02_06-21_43_22.unfinished --port=1234 --delete --stats -aH --info=progress2
```

Some explainations to the rsync parameters
```
--archive, -a            archive mode is -rlptgoD (no -A,-X,-U,-N,-H)
	--recursive, -r          recurse into directories
	--links, -l              copy symlinks as symlinks
    --perms, -p              preserve permissions
    --times, -t              preserve modification times
    --group, -g              preserve group
    --owner, -o              preserve owner (super-user only)
    -D                       same as --devices --specials
      --devices                preserve device files (super-user only)
      --specials               preserve special files
--hard-links, -H         preserve hard links
--delete                 delete extraneous files from dest dirs
--stats                  give some file-transfer stats
--info=FLAGS             fine-grained informational verbosity
--info=progress2 option that outputs  statistics based  on the whole transfer, rather than individual files
--port=PORT              listen on alternate port number
```
Hint: we use an alternate port because the default is <1000, which means we have to be `superuser` to operate on that.