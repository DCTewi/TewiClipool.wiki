## Quick Deployment from Release

> A possible deployment procedure on Ubuntu 20.04 LTS

### Pre-deploy

1. Environment

```shell
cd ~
# dotnet core runtime
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update; \
  sudo apt install -y apt-transport-https && \
  sudo apt update && \
  sudo apt install -y aspnetcore-runtime-5.0
# sqlite3
sudo apt install sqlite3
# nginx
sudo apt install nginx
sudo service nginx start
```

### Deploy application

2. Download newest [release](https://github.com/DCTewi/TewiClipool/releases) and unzip `TewiClipool.zip` to `~/TewiClipool`

```shell
~
|- TewiClipool
   |- app
   |  |- ...
   |  |- appsettings.Production.json
   |  |- ...
   |
   |- certs
   |- TewiClipool.db
```

3. Put your SSL Certificate (`.crt`, `.key` and `.pfx` with password) to `~/TewiClipool/certs/`

```shell
~
|- TewiClipool
   |- ...
   |- certs
   |  |- your.domain.crt
   |  |- your.domain.key
   |  |- your.domain.pfx
   |
   |- ...
```

4. Complete `~/TewiClipool/app/appsettings.Production.json`

```json
// ~/TewiClipool/app/appsettings.Production.json
{
  "DatabasePath": "/home/<username>/TewiClipool/TewiClipool.db",
  "Domain": "https://your.domain/",
  "IdentityServer": {
    "Key": {
      "Type": "File",
      "FilePath": "/home/<username>/TewiClipool/certs/your.domain.pfx",
      "Password": "<your pfx file password>"
    }
  }
}
```

5. Test deployment

```shell
cd ~/TewiClipool
dotnet app/TewiClipool.Server.dll
```

then you can see several infomation line if your deployment is ok.

### Configure reverse proxy

6. Add (or replace all if you don't know how) to `/etc/nginx/sites-available/default`

```nginx
server {
    listen   80 default_server;
    # listen [::]:80 default_server deferred;
    return   444;
}
server {
        listen          80;
        server_name     <your.domain>;
        location / {
        proxy_pass         http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection keep-alive;
        proxy_set_header   Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        }
}
```

7. Add `/etc/nginx/proxy.conf`

```nginx
proxy_redirect          off;
proxy_set_header        Host $host;
proxy_set_header        X-Real-IP $remote_addr;
proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header        X-Forwarded-Proto $scheme;
client_max_body_size    10m;
client_body_buffer_size 128k;
proxy_connect_timeout   90;
proxy_send_timeout      90;
proxy_read_timeout      90;
proxy_buffers           32 4k;
```

8. Add (or replace all) events and http configuration in `/etc/nginx/nginx.conf`

```nginx
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;

events {
        worker_connections 768;
}
http {
    include        /etc/nginx/proxy.conf;
    limit_req_zone $binary_remote_addr zone=one:10m rate=5r/s;
    server_tokens  off;

    sendfile on;
    keepalive_timeout   29; # Adjust to the lowest possible value that makes sense for your use case.
    client_body_timeout 10; client_header_timeout 10; send_timeout 10;

    upstream tewiclipool{
        server localhost:5000;
    }

    server {
        listen     80;
        return     301 https://$host$request_uri;
    }
    server {
        listen                    443 ssl;
        server_name               your.domain *.your.domain;
        ssl_certificate           /home/<username>/TewiClipool/certs/your.domain.crt;
        ssl_certificate_key       /home/<username>/TewiClipool/certs/your.domain.key;
        ssl_protocols             TLSv1.1 TLSv1.2;
        ssl_prefer_server_ciphers on;
        ssl_ciphers               "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";
        ssl_ecdh_curve            secp384r1;
        ssl_session_cache         shared:SSL:10m;
        ssl_session_tickets       off;
        ssl_stapling              on; #ensure your cert is capable
        ssl_stapling_verify       on; #ensure your cert is capable

        add_header Strict-Transport-Security "max-age=63072000; includeSubdomains; preload";
        add_header X-Content-Type-Options nosniff;
        add_header X-Frame-Options "SAMEORIGIN";

        location / {
            proxy_pass http://tewiclipool;
            limit_req  zone=one burst=1024 nodelay;
        }
    }
}
```

9. Reload nginx configuration

```shell
sudo nginx -t
sudo nginx -s reload
```



### Configure daemon

9. Create service `/etc/systemd/system/tewiclipool.service`

```ini
[Unit]
Description=TewiClipool

[Service]
WorkingDirectory=/home/<username>/TewiClipool/app
ExecStart=/usr/bin/dotnet /home/<username>/TewiClipool/app/TewiClipool.Server.dll
Restart=always
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=tewi-clipool
User=<username>
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=DOTNET_PRINT_TELEMETRY_MESSAGE=false

[Install]
WantedBy=multi-user.target
```

10. Enable and start daemon

```shell
sudo systemctl enable tewiclipool.service
sudo systemctl start tewiclipool.service
sudo systemctl status tewiclipool.service
```

and push `q` to shell.

### Done !

Just visit your domain to create an admin account !