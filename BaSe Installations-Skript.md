---
up: 
---

Für rev3b

```bash
0. !/bin/sh

sudo apt-get install python3-pip nginx

0. install RPi.GPIO for BPi
git clone https://github.com/LeMaker/RPi.GPIO_BP -b bananapi
sudo apt-get install python3-dev
cd RPi.GPIO_BP
python3 setup.py install
sudo python3 setup.py install
cd ~

0. install other python dependencies
sudo pip3 install schedule smbus flask gunicorn serial
sudo apt-get install python3-paramiko

0. sysdmanager
sudo apt install dbus libdbus-glib-1-dev libdbus-1-dev
pip3 install dbus-python
git clone https://github.com/emlid/systemd-manager.git
cd systemd-manager
sudo python3 setup.py install
cd ~

0. setting up webapp
sudo touch /etc/systemd/system/base-webapp.service
sudo echo "[Unit]
Description=BaSe Webapp
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/home/maxi/base/webapp
ExecStart=/usr/bin/gunicorn3 --workers 3 --bind unix:/tmp/base-webapp.sock wsgi

[Install]
WantedBy=multi-user.target" > /etc/systemd/system/base-webapp.service

sudo touch /etc/nginx/sites-available/base-webapp
sudo echo "upstream app_server {
0. fail_timeout=0 means we always retry an upstream even if it failed
0. to return a good HTTP response

0. for UNIX domain socket setups
server unix:/tmp/base-webapp.sock fail_timeout=0;

0. for a TCP configuration
0. server 192.168.0.7:8000 fail_timeout=0;
}


server {
0. use 'listen 80 deferred;' for Linux
0. use 'listen 80 accept_filter=httpready;' for FreeBSD
listen 84 default_server;
client_max_body_size 4G;

0. set the correct host(s) for your site
server_name _;

keepalive_timeout 5;

0. path for static files
root /home/maxi/base/webapp/;

location / {
0. checks for static file, if not found proxy to app
try_files $uri @proxy_to_app;
}

location @proxy_to_app {
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header Host $http_host;
0. we don't want nginx trying to do something clever with
0. redirects, we set the Host: header above already.
proxy_redirect off;
proxy_pass http://app_server;
}

error_page 500 502 503 504 /500.html;
location = /500.html {
root /path/to/app/current/public;
}
}" > /etc/nginx/sites-available/base-webapp

sudo ln -s /etc/nginx/sites-available/base-webapp /etc/nginx/sites-enabled/base-webapp

sudo systemctl restart nginx
```