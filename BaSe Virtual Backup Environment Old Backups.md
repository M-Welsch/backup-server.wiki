The [[BaSe Virtual Backup Environment]] can create multiple old backups on the target in the [[BaSe Virtual HDD]]. 

These old backups reside inside the `local_backup_target` directory. Each old backup consists of a directory named e.g. `backup_2023_02_05-20_15_18`. The timestamps have a time-delta of one day.

We distinguish between
1. the most recent backup
2. all older backups

## The most recent backup
- may contain some fles from the source if specified
- contains a file `bulk` like all the others, see below

## all older backups
contain a file `bulk` which occupies some space. This can be used to simulate a hard-drive which may become full
