[[Backup Server (BaSe)]]

This page shall also be a todo list for the automatic installation script

# Startup

add `export PYTHONPATH=${PYTHONPATH}:${HOME}/base-bcu` to `~/.bashrc`

## Enable mouting the Backup HDD
- connect your HDD
- look via `dmesg` which device node it has (likely `sda`)
run
```shell
udevadm info -an /dev/sda | grep ATTRS{wwid}
#outputs something like. May be way longer with whitespace in the middle and stuff ...
ATTRS{wwid}=="090422F51101FYG0PWBB"
```
- create udev-rule:
```shell
sudo vi /etc/udev/rules.d/99-backup-server.rules
# create content like (second line makes bananpi's gpio pins accessible for the user)

ATTRS{wwid}=="090422F51101FYG0PWBB", SYMLINK+="BACKUPHDD"
SUBSYSTEMS=="mem", MODE="0666"
```
- add line to fstab
```shell
echo "/dev/BACKUPHDD /media/BackupHDD ext4 noauto,users 0 0" | sudo tee -a /etc/fstab > /dev/null
```

## Backup via SSH

### On Base

- add your nas to `.ssh/config` to ease login process. Replace HostName and user to your needs. That is optional, but the next steps build on that.

```
Host nas
HostName 192.168.0.2
user root
```

- create ssh key if you don't have any yet: `ssh-keygen -t rsa`
- exchange key `ssh-copy-id -i ~/.ssh/id/id_rsa.pub nas` (if you didn't do the entry in ssh/config, replace 'nas' with user@host)

### On NAS

paste the following into `/etc/rsyncd.conf`

```
use chroot = true
hosts allow = 192.168.0.0/24

transfer logging = true
log file = /var/log/rsyncd.log
log format = %h %o %f %l %b

[backup_data_source]
comment = Location of the data to be backed up by BaSe
path = /root/rsync_share
read only = yes
list = yes
uid = root
gid = root
```

paste this into `/etc/systemd/system/base-rsync-daemon.service`

```sh
[Unit]
Description=Rsync Daemon Instance Backup Server (BaSe)
 
[Service]
Type=simple
ExecStart=rsync --config=/etc/rsyncd.conf --daemon --no-detach
 
[Install]
WantedBy=default.target
```

```shell
systemctl daemon-reload
```

with that, BaSe can start and stop the rsync-daemon

### Test
```shell
# login to nas should work without passwort prompt
ssh nas

# when logged in
systemctl start base-rsync-daemon

# logout
exit

# Probe 
rsync 192.168.0.2::  # replace IP with that of your NAS
> backup_data_source	Location of Data to be backed up by BaSe
```

## Backup via NFS
### On NAS
```shell
apt install nfs-kernel-server
systemctl enable --now nfs-server
```

paste the following into `/etc/exports`
```
/mnt 192.168.0.0/24(ro,sync,no_subtree_check)
```
replace `/mnt` with your backup datasource location

append the following to `/etc/fstab`
```
192.168.0.2:/mnt	/media/NASHDD	nfs4	defaults,user,exec	0 0
```

### On BaSe
  - open `/etc/fstab`
  - add line, replace given IP Address with the one from your NAS

```
//192.168.0.2/Backup /media/NASHDD cifs credentials=/etc/nas-smb-credentials,noauto,users
```

```shell
sudo exportfs -arv
```