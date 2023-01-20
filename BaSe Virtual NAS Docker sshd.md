- part of [[BaSe Virtual NAS]]
- based on https://github.com/corpusops/docker-sshd

## Notes on ssh server
```shell
git clone https://github.com/corpusops/docker-sshd
vi .env  #see below
docker run --env-file .env -v ~/.ssh/id_rsa.pub:/etc/authorized_keys/max 6fdc8447c2ff

# log in (on other terminal)
ssh 172.17.0.2  # worked!
```
