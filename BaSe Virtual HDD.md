part of [[BaSe Virtual Backup Environment]]

it is the file `test/utils/backup_environment/virtual_hard_drive`. It must be generated once with root-rights. 
- Thats because one cannot create files in its root directory with user rights. 
- Therefore a subdirectory is to be created and `chown`ed over to the user that runs this test

Moreover this file has to be statically in the aforesaid place, because it needs an entry in `/etc/fstab` - which can only be edited as root.