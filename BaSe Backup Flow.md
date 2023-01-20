[[BaSe Software Architektur]]

## NFS
- source is located on NAS in directory `/mnt/HDD/backup_source` this directory is shared over NFS
- on the BaSe there's a directory `/media/NASHDD` which is the mount target for the upper source

a file `/mnt/HDD/backup_source/file.ext` appears as `/media/NASHDD/file.ext` on BaSe