# acme.sh

## English introduction

> Shell script implementing ACME client protocol, an alternative to certbot.
> See also `acme.sh dns`.
> More information: <https://github.com/acmesh-official/acme.sh>.

## 中文介绍

> 实现了 ACME 客户端协议的 shell 脚本，是 certbot 的替代品。
> 另见 `acme.sh dns`。
> 更多信息：<https://github.com/acmesh-official/acme.sh>.

## Command examples

- EN: Issue a certificate using webroot mode:

`acme.sh --issue --domain {{example.com}} --webroot {{/path/to/webroot}}`

- 中文：使用网站根目录模式签发证书：

`acme.sh --issue --domain {{example.com}} --webroot {{/路径/到/网站根目录}}`

- EN: Issue a certificate for multiple domains using standalone mode using port 80:

`acme.sh --issue --standalone --domain {{example.com}} --domain {{www.example.com}}`

- 中文：使用独立模式和 80 端口为多个域名签发证书：

`acme.sh --issue --standalone --domain {{example.com}} --domain {{www.example.com}}`

- EN: Issue a certificate using standalone TLS mode using port 443:

`acme.sh --issue --alpn --domain {{example.com}}`

- 中文：使用独立 TLS 模式和 443 端口签发证书：

`acme.sh --issue --alpn --domain {{example.com}}`

- EN: Issue a certificate using a working Nginx configuration:

`acme.sh --issue --nginx --domain {{example.com}}`

- 中文：使用运行中的 Nginx 的配置来签发证书：

`acme.sh --issue --nginx --domain {{example.com}}`

- EN: Issue a certificate using a working Apache configuration:

`acme.sh --issue --apache --domain {{example.com}}`

- 中文：使用运行中的 Apache 的配置来签发证书：

`acme.sh --issue --apache --domain {{example.com}}`

- EN: Issue a wildcard (\*) certificate using an automatic DNS API mode:

`acme.sh --issue --dns {{dns_cf}} --domain {{*.example.com}}`

- 中文：使用自动 DNS API 模式签发一个通配符（\*）证书：

`acme.sh --issue --dns {{dns_cf}} --domain {{*.example.com}}`

- EN: Install certificate files into the specified locations (useful for automatic certificate renewal):

`acme.sh --install-cert -d {{example.com}} --key-file {{/path/to/example.com.key}} --fullchain-file {{/path/to/example.com.cer}} --reloadcmd {{"systemctl force-reload nginx"}}`

- 中文：将证书文件安装到指定位置（对自动更新证书很有用）：

`acme.sh --install-cert -d {{example.com}} --key-file {{/路径/到/example.com.key}} --fullchain-file {{/路径/到/example.com.cer}} --reloadcmd {{"systemctl force-reload nginx"}}`
