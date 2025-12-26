# Examples
## Frps 服务端配置
> 更多配置请参考官方文档： https://gofrp.org/zh-cn/docs/reference/server-configures/

### frps.toml
```ini
bindAddr = '0.0.0.0'
bindPort = 7000
subdomainHost = 'frp.shaojie.fun'

# 客户端使用kcp无法连接，原因未知
kcpBindPort = 7003
# quicBindPor 需要和 bindPort 一直
quicBindPort = 7000
vhostHttpPort = 7000
vhostHttpsPort = 7000

[webServer]
password = '******'
port = 7002
user = 'root'

[auth]
method = 'token'
token = '******'

[log]
level = 'debug'
maxDays = 30
to = '/var/log/frps.log'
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
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $http_connection;
    proxy_pass http://127.0.0.1:7000;
  }
}
```

## Frpc 客户端配置
<img width="600" alt="image" src="https://github.com/user-attachments/assets/4252aacf-209c-4231-9593-3d484deae7d6" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/23461688-3595-413c-b7af-a39706ce4c24" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/c4ff75eb-2888-45ed-8fb1-37018a4aa8e2" />
<img width="600" alt="image" src="https://github.com/user-attachments/assets/56d2c52f-624d-40e1-8c45-d16838750b65" />

### 生成的 frpc.toml 文件
```toml
serverAddr = "frp.domain.com"
serverPort = 7000
user = "Frpc 客户端"
dnsServer = ""
start = [ "dev", "dev2", "dev3", "yican", "dev4", "dev6", "cocos", "sound-bird", "sound-bird-hot", "pi-ssh-p2p" ]
loginFailExit = true

[log]
level = "trace"

[transport]
protocol = "quic"
proxyURL = ""

[[proxies]]
name = "dev"
type = "http"
localIP = "127.0.0.1"
localPort = 3000
subdomain = "dev"

[proxies.transport]
useCompression = true
useEncryption = true

[[proxies]]
type = "http"
name = "dev2"
localPort = 5173
subdomain = "dev2"

[proxies.transport]
useCompression = true
useEncryption = true

[[proxies]]
type = "http"
name = "dev3"
subdomain = "dev3"
localPort = 5175

[proxies.transport]
useCompression = true
useEncryption = true

[[proxies]]
type = "http"
name = "yican"
subdomain = "yican"

[proxies.transport]
useCompression = true
useEncryption = true

[proxies.plugin]
type = "static_file"
localPath = "/Users/xxx/Desktop/code/xs/yican/dist"

[[proxies]]
type = "http"
name = "dev4"
localPort = 5174
subdomain = "dev4"
localIP = "localhost"

[proxies.transport]
useCompression = true
useEncryption = true

[[proxies]]
type = "http"
name = "dev6"
localPort = 8080
subdomain = "dev6"
hostHeaderRewrite = "localhost"

[proxies.transport]
useCompression = true
useEncryption = true

[[visitors]]
type = "xtcp"
name = "pi-ssh-p2p"
serverName = "p2p-ssh"
bindPort = 7001
serverUser = "csj-home"
secretKey = "p2p-ssh"

[visitors.transport]
useEncryption = true
useCompression = true

[auth]
method = "token"
token = "******"
```

### 启动成功后，可以访问以下地址
- ssh -p 7001 root@127.0.0.1
- https://dev.frp.domain.com
- https://dev2.frp.domain.com

