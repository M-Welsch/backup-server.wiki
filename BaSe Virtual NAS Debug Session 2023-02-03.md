[[2023-02-03]]
[[BaSe Virtual NAS]]

Overview

| test                  | params              | result                         | Comment          | link                                                                                                              |
| --------------------- | ------------------- | ------------------------------ | ---------------- | ----------------------------------------------------------------------------------------------------------------- |
| environmnent_creation | 1-1-0, 1-1-1        | fail                           |                  | [[BaSe Virtual NAS Debug Session 2023-02-03#test_virtual_backup_environment - params 1-1-0 1-1-1: fails]]         |
| environmnent_creation | all                 | 1-1-0, 1-1-1 fail, others pass | die x-1-x failen | [[BaSe Virtual NAS Debug Session 2023-02-03#test_virtual_backup_environment - alle parameter: 1-1-0, 1-1-1 fail]] |
| environmnent_creation | 1-1-0, 1-1-1, 0-0-0 | 1-1-0, 1-1-1 fail, 0-0-0 pass  |  die x-1-x failen                | [[BaSe Virtual NAS Debug Session 2023-02-03#test_virtual_backup_environment - params 1-1-0 1-1-1 0-0-0]]         |
|                       |                     |                                |                  |                                                                                                                   |

## test_virtual_backup_environment - params 1-1-0 1-1-1: fails
`test_virtual_env_creation` fails when 1-1-0 and 1-1-1 are ran isolated
![[Pasted image 20230203205204.png]]

```
Found orphan containers (base_virtual_nas_testfile_generator) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up.
Starting base_virtual_nas_nfs ... 
Starting base_virtual_nas_ssh ... 
Starting base_virtual_nas_rsync_daemon ... 
Starting base_virtual_nas_router       ... 
Starting base_virtual_nas_router       ... done
Starting base_virtual_nas_nfs          ... done
Starting base_virtual_nas_rsync_daemon ... done
Starting base_virtual_nas_ssh          ... done
Cleaning up after last time
Creating 1 files a 1024 into /mnt/backup_source
1+0 records in
1+0 records out
1024 bytes (1.0 kB, 1.0 KiB) copied, 3.3981e-05 s, 30.1 MB/s
mount virtual hard drive with mount test/utils/backup_environment/virtual_hard_drive
mount nfs with mount /tmp/base_nfs_mntdir
unmount nfs with: umount /tmp/base_nfs_mntdir
unmount VHD with umount test/utils/backup_environment/virtual_hard_drive
base_virtual_nas_nfs
base_virtual_nas_ssh
base_virtual_nas_router
base_virtual_nas_rsync_daemon
base_virtual_nas_testfile_generator
FAILED
test/integration/testsuite/test_virtual_Backup_environment.py:33 (test_virtual_backup_environment_creation[1-1-0])
0 != 1

Expected :1
Actual   :0
<Click to see difference>

amount_files_in_source = 1, amount_old_backups = 1
amount_preexisting_source_files_in_latest_backup = 0

    @pytest.mark.parametrize(
        "amount_files_in_source, amount_old_backups, amount_preexisting_source_files_in_latest_backup",
        [(0, 0, 0) , (1, 0, 0), (1, 1, 0), (1, 1, 1), (0, 0, 0)],
    )
    def test_virtual_backup_environment_creation(
        amount_files_in_source: int, amount_old_backups: int, amount_preexisting_source_files_in_latest_backup: int
    ) -> None:
        with BackupTestEnvironment(
            protocol=Protocol.NFS,
            backup_source_directory_on_nas=(backup_source_path := Path("/mnt/backup_source")),
        ) as vbec:
            vbec.prepare_sink(
                amount_old_backups=amount_old_backups,
                bytesize_of_each_old_backup=0,
                amount_preexisting_source_files_in_latest_backup=amount_preexisting_source_files_in_latest_backup,
            )
            vbec.prepare_source(amount_files_in_source=amount_files_in_source, bytesize_of_each_sourcefile=1024)
            vbec.mount_all()
            sleep(1)  # give the OS some time
            assert f"{environment_directories.NFS_MOUNTPOINT}" in subprocess.check_output("mount").decode()
            source_directory = environment_directories.NFS_MOUNTPOINT
            assert len(list(source_directory.glob("testfile*"))) == amount_files_in_source
            target_directory = vbec._sink
>           assert len(list(target_directory.glob("*"))) == amount_old_backups
E           AssertionError: assert 0 == 1
E            +  where 0 = len([])
E            +    where [] = list(<generator object Path.glob at 0x7f5bd8977920>)
E            +      where <generator object Path.glob at 0x7f5bd8977920> = <bound method Path.glob of PosixPath('/tmp/base_tmpfs_mntdir/backup_target')>('*')
E            +        where <bound method Path.glob of PosixPath('/tmp/base_tmpfs_mntdir/backup_target')> = PosixPath('/tmp/base_tmpfs_mntdir/backup_target').glob

test/integration/testsuite/test_virtual_Backup_environment.py:57: AssertionError
```

## test_virtual_backup_environment - alle parameter: 1-1-0, 1-1-1 fail

1-1-0
```
            target_directory = vbec._sink
>           assert len(list(target_directory.glob("*"))) == amount_old_backups
E           AssertionError: assert 0 == 1
E            +  where 0 = len([])
E            +    where [] = list(<generator object Path.glob at 0x7faf62f8f370>)
E            +      where <generator object Path.glob at 0x7faf62f8f370> = <bound method Path.glob of PosixPath('/tmp/base_tmpfs_mntdir/backup_target')>('*')
E            +        where <bound method Path.glob of PosixPath('/tmp/base_tmpfs_mntdir/backup_target')> = PosixPath('/tmp/base_tmpfs_mntdir/backup_target').glob

test/integration/testsuite/test_virtual_Backup_environment.py:57: AssertionError
```
1-1-1
```
            target_directory = vbec._sink
>           assert len(list(target_directory.glob("*"))) == amount_old_backups
E           AssertionError: assert 0 == 1
E            +  where 0 = len([])
E            +    where [] = list(<generator object Path.glob at 0x7faf62e607b0>)
E            +      where <generator object Path.glob at 0x7faf62e607b0> = <bound method Path.glob of PosixPath('/tmp/base_tmpfs_mntdir/backup_target')>('*')
E            +        where <bound method Path.glob of PosixPath('/tmp/base_tmpfs_mntdir/backup_target')> = PosixPath('/tmp/base_tmpfs_mntdir/backup_target').glob

test/integration/testsuite/test_virtual_Backup_environment.py:57: AssertionError
```

both fail because no old backups are in place

## Comparing start up between good and bad runs:

### Good
```
mount virtual hard drive with mount test/utils/backup_environment/virtual_hard_drive
mount nfs with mount /tmp/base_nfs_mntdir
unmount nfs with: umount /tmp/base_nfs_mntdir
unmount VHD with umount test/utils/backup_environment/virtual_hard_drive
base_virtual_nas_nfs
base_virtual_nas_ssh
base_virtual_nas_router
base_virtual_nas_rsync_daemon
base_virtual_nas_testfile_generator
Found orphan containers (base_virtual_nas_testfile_generator) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up.
Starting base_virtual_nas_nfs ... 
Starting base_virtual_nas_ssh ... 
Starting base_virtual_nas_rsync_daemon ... 
Starting base_virtual_nas_router       ... 
Starting base_virtual_nas_rsync_daemon ... done
Starting base_virtual_nas_ssh          ... done
Starting base_virtual_nas_router       ... done
Starting base_virtual_nas_nfs          ... done
```

### Bad
```
mount nfs with mount /tmp/base_nfs_mntdir
unmount nfs with: umount /tmp/base_nfs_mntdir
Cleaning up after last time
Creating 1 files a 1024 into /mnt/backup_source
mount virtual hard drive with mount test/utils/backup_environment/virtual_hard_drive
mount nfs with mount /tmp/base_nfs_mntdir
unmount nfs with: umount /tmp/base_nfs_mntdir
unmount VHD with umount test/utils/backup_environment/virtual_hard_drive
base_virtual_nas_nfs
base_virtual_nas_ssh
base_virtual_nas_router
base_virtual_nas_rsync_daemon
base_virtual_nas_testfile_generator
Found orphan containers (base_virtual_nas_testfile_generator) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up.
Starting base_virtual_nas_router ... 
Starting base_virtual_nas_nfs    ... 
Starting base_virtual_nas_ssh    ... 
Starting base_virtual_nas_rsync_daemon ... 
Starting base_virtual_nas_router       ... done
Starting base_virtual_nas_nfs          ... done
Starting base_virtual_nas_ssh          ... done
Starting base_virtual_nas_rsync_daemon ... done
1+0 records in
1+0 records out
1024 bytes (1.0 kB, 1.0 KiB) copied, 5.9234e-05 s, 17.3 MB/s
```


## test_virtual_backup_environment - params 1-1-0 1-1-1 0-0-0
![[Pasted image 20230203210537.png]]


# Investigation

no pre-existing files in `backup_target` (=`/tmp/base_tmpfs_mntdir/backup_target`) why??
