[[BaSe Virtual NAS]]

![[Pasted image 20230129145332.png|1000]]

Problem is: 
after starting with `docker run -v ~/.ssh/id_rsa.pub:/etc/authorized_keys/max -e SSH_USERS=max:100:101:test123:/home/max corpusops/sshd` it crashes with the following output:
`ssh-keygen: /etc/ssh/keys/ssh_host_dsa_key: No such file or directory`

I tried extending in `entry.sh` line 77 `ssh-keygen -A` with `-f /home` to specify a destination. That resulted in 
```shell
docker run -v ~/.ssh/id_rsa.pub:/etc/authorized_keys/max -e SSH_USERS=max:100:101:test123:/home/max testssh
frep /etc/ssh/sshd_config.in:/etc/ssh/sshd_config --overwrite
>> Generating new host keys
Could not save your private key in /home/etc/ssh/ssh_host_rsa_key.XXXXXXXXXX: No such file or directory
Could not save your private key in /home/etc/ssh/ssh_host_ecdsa_key.XXXXXXXXXX: No such file or directory
Could not save your private key in /home/etc/ssh/ssh_host_ed25519_key.XXXXXXXXXX: No such file or directory
ssh-keygen: generating new host keys: RSA ssh-keygen: generating new host keys: ECDSA ssh-keygen: generating new host keys: ED25519 mv: can't rename '/etc/ssh/ssh_host_*': No such file or directory
```
So ssh-keygen generates files in `/etc/ssh/`

But next line should copy these files to the location that is missing at the beginning ...
```
mv $VERBOSE /etc/ssh/ssh_host_* /etc/ssh/keys/
```

with modificatin (around line 77 in entry.sh)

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
    echo ">>> Content of /etc/ssh"
    ls /etc/ssh
    mv $VERBOSE /etc/ssh/ssh_host_* /etc/ssh/keys/
    echo ">>> Content of /etc/ssh/keys"
    ls /etc/ssh/keys
    print_fingerprints /etc/ssh/keys
fi
```
rebuild and run ...
```shell
(base) max@max-ubuntu:~/docker-sshd$ docker run -v ~/.ssh/id_rsa.pub:/etc/authorized_keys/max -e SSH_USERS=max:100:101:test123:/home/max testssh
frep /etc/ssh/sshd_config.in:/etc/ssh/sshd_config --overwrite
>> Generating new host keys
ssh-keygen: generating new host keys: RSA ECDSA ED25519 
>>> Content of /etc/ssh
keys
keys.in
moduli
ssh_config
ssh_host_ecdsa_key
ssh_host_ecdsa_key.pub
ssh_host_ed25519_key
ssh_host_ed25519_key.pub
ssh_host_rsa_key
ssh_host_rsa_key.pub
sshd_config
sshd_config.in
>>> Content of /etc/ssh/keys
ssh_host_ecdsa_key
ssh_host_ecdsa_key.pub
ssh_host_ed25519_key
ssh_host_ed25519_key.pub
ssh_host_rsa_key
ssh_host_rsa_key.pub
>>> Fingerprints for dsa host key
ssh-keygen: /etc/ssh/keys/ssh_host_dsa_key: No such file or directory
```
seems like only the dsa key isnt being generated

probieren mit

```shell
ssh-keygen -t dsa -f /etc/ssh/keys/ssh_host_dsa_key3 -N ""
```