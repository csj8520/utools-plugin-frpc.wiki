# Examples
## Frps 服务端配置
> 更多配置请参考官方文档： https://gofrp.org/docs/reference/server-configures/

### frps.ini
```ini
[common]
bind_addr = 0.0.0.0
bind_port = 7000
token = passwprd

kcp_bind_port = 7000
vhost_http_port = 7000
vhost_https_port = 7000

bind_udp_port = 7001

dashboard_port = 7002
dashboard_user = username
dashboard_pwd = password
subdomain_host = frp.domain.com

; allow_ports = 7000-8000

log_file = /var/log/frps.log
log_level = info
log_max_days = 7
```

### nginx
```conf
server {
  server_name frp.domain.com;
  listen 80;
  listen [::]:80;

  # https 配置不需要可以不配置
  listen 443 ssl http2;
  listen [::]:443 ssl http2;
  ssl_certificate /root/.ssl/domain.com/fullchain.cer;
  ssl_certificate_key /root/.ssl/domain.com/domain.com.key;
  # https end

  location / {
    proxy_pass http://127.0.0.1:7002;
  }
}
server {
  server_name *.frp.domain.com;
  listen 80;
  listen [::]:80;

  # https 配置不需要可以不配置
  listen 443 ssl http2;
  listen [::]:443 ssl http2;
  ssl_certificate /root/.ssl/domain.com/fullchain.cer;
  ssl_certificate_key /root/.ssl/domain.com/domain.com.key;
  # https end


  location / {
    proxy_ssl_server_name on;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    # proxy_set_header Host $host:$server_port;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $http_connection;
    proxy_pass http://127.0.0.1:7000;
  }
}
```

## Frpc 客户端配置
![image](https://user-images.githubusercontent.com/39072685/196844826-7cd01866-db80-4a15-b6fa-d7a64ff6440d.png)
![image](https://user-images.githubusercontent.com/39072685/196844849-57bae007-8175-4b9e-9e7f-cce557855054.png)

### 生成的 frpc.ini 文件
```ini
[common]
server_addr=frp.domain.com
server_port=7000
token=password
user=Frpc 客户端

[ssh]
type=tcp
local_ip=192.168.8.5
local_port=22
use_encryption=true
use_compression=true
remote_port=8888

[jenkins]
type=http
local_ip=192.168.8.5
local_port=8080
use_compression=true
use_encryption=true
subdomain=jenkins

[dev]
type=http
local_ip=127.0.0.1
local_port=5173
use_encryption=true
use_compression=true
subdomain=dev
```

### 启动成功后，以下地址可以在局域网外访问
- ssh -p 8888 root@frp.domain.com
- https://jenkins.frp.domain.com
- https://dev.frp.domain.com

