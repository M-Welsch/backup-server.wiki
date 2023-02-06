[[Backup Server (BaSe)]]

# Startup

add `export PYTHONPATH=${PYTHONPATH}:${HOME}/base-bcu` to `~/.bashrc`

## Backup via SSH (steps also required for SMB)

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

## Backup via SMB (deprecated)
### On NAS
- make sure samba is installed
- create a samba share that contains all locations that require backup
  - Open `/etc/samba/smb.conf`
  - add the following lines

```
[Backup]
        path=/path/to/your/data
        public = no
        browsable = yes
        writable = no
        valid users = base

```

- create a linux user named "base" and a samba user "base" and restart samba daemon with

```sh
useradd base
smbpasswd -a base  # remember that password!
testparm /etc/samba/smb.conf  # check if smb.conf is fine
systemctl restart smbd
```

### On BaSe

- create credentials-file

```sh
vi /etc/nas-smb-credentials
```

- fill with content (domain might be different)

```
username=base
password=password you chose before when typing 'smbpasswd -a base' 
domain=WORKGROUP
```

- restrict permissions

```sh
chmod 404 /etc/nas-smb-credentials
```

- make `/media/NASHDD` mountable as user (not root)
  - open `/etc/fstab`
  - add line, replace given IP Address with the one from your NAS

```
//192.168.0.2/Backup /media/NASHDD cifs credentials=/etc/nas-smb-credentials,noauto,users
```

### Test

Command should work fine: `mount /media/NASHDD`

