- part of [[BaSe Virtual NAS]]
- based on https://github.com/corpusops/docker-sshd

## Run Standalone
maybe you need to tune it a little
```shell
docker run -e SSH_USERS=max -e MOTD="just fooling around" -e MAX_RETRY=255 -e SFTP_MODE=false -v ~/.ssh/id_rsa.pub:/etc/authorized_keys/max base_vnas/sshd

# log in (from other terminal). 
docker inspect base_vnas/sshd | grep IPA  # find ip
ssh 172.17.0.2  # use upper ip
```

## Additions
all (or hopefully most) of the stuff that I added to the original ssh
- [[BaSe Virtual NAS Docker sshd#Mockup for systemctl]]
- [[BaSe Virtual NAS Docker sshd#Bugfix]]

### Mockup for systemctl
needed to control start and stop of rsync-daemon from [[BaSe BCU]]. Docker itself doesn't run systemctl and it seems to be hacky to do it. Therefore I created a script with random contents and make it callable as `systemctl`.

add a file systemctl
```shell
#! /bin/sh
echo "no real systemctl here. I'm just echo and pretend to "
```

add to Dockerfile
```dockerfile
COPY systemctl /usr/bin
RUN chmod 777 /usr/bin/systemctl
```

this way, by issuing the command `systemctl stop base` we get the response `no real systemctl here ...` and no error.

### Bugfix
container couldn't start. See [[BaSe Debugging virtual NAS sshd]] for details
Remedy was to add the a line to `entry.sh`
```shell
# Generate Host keys, if required
if ls /etc/ssh/keys/ssh_host_* 1> /dev/null 2>&1; then
    echo ">> Host keys in keys directory"
    print_fingerprints /etc/ssh/keys
elif ls /etc/ssh/ssh_host_* 1> /dev/null 2>&1; then
    echo ">> Host keys exist in default location"
    # Don't do anything
    print_fingerprints
else
    echo ">> Generating new host keys"
    mkdir -p $VERBOSE /etc/ssh/keys
    ssh-keygen -A
    ssh-keygen -t dsa -f /etc/ssh/keys/ssh_host_dsa_key -N ""  # <-- this line was added
    echo ">>> Content of /etc/ssh"
    ls /etc/ssh
    mv $VERBOSE /etc/ssh/ssh_host_* /etc/ssh/keys/
    echo ">>> Content of /etc/ssh/keys"
    ls /etc/ssh/keys
    print_fingerprints /etc/ssh/keys
fi
```
