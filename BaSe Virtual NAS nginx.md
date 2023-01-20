- part of [[BaSe Virtual NAS]]
- based on https://hub.docker.com/_/nginx, https://github.com/nginxinc/docker-nginx

### Notes
- All containers shall answer on the same IP (but different ports)
- Every container has its own IP
- a router (based on nginx) shall redirect requests to the corresponding ips

Added this to the default `nginx.conf`. Environment variables are set in `compose.yml`. Source: https://unix.stackexchange.com/questions/290223/how-to-configure-nginx-as-a-reverse-proxy-for-different-port-numbers?rq=1
```nginx
stream {
  upstream ssh {
    server $IP_ADDRESS_SSH_SERVER:22;
  }
  upstream rsyncd {
    server $IP_ADDRESS_RSYNC_SERVER:$RSYNC_DAEMON_PORT;
  }
  upstream nfs {
    server $IP_ADDRESS_NFS_SERVER:2049;
  }
  server {
    listen 22;
    proxy_pass ssh;
  }
  server {
    listen $RSYNC_DAEMON_PORT;
    proxy_pass rsyncd;
  }
  server {
    listen 2049;
    proxy_pass nfs;
  } 
}
```