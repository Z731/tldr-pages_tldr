# route

## English

> Manually manipulate the routing tables.
> Necessitates to be root.
> More information: <https://www.manpagez.com/man/8/route/>.

- Add a route to a destination through a gateway:

`sudo route add "{{destination_ip_address}}" "{{gateway_address}}"`

- Add a route to a /24 subnet through a gateway:

`sudo route add "{{subnet_ip_address}}/24" "{{gateway_address}}"`

- Run in test mode (does not do anything, just print):

`sudo route -t add "{{destination_ip_address}}/24" "{{gateway_address}}"`

- Remove all routes:

`sudo route flush`

- Delete a specific route:

`sudo route delete "{{destination_ip_address}}/24"`

- Lookup and display the route for a destination (hostname or IP address):

`sudo route get "{{destination}}"`

## 中文

> 手动操作路由表。
> 需要 root 权限。
> 更多信息：<https://www.manpagez.com/man/8/route/>.

- 通过网关向目标添加路由：

`sudo route add {{路由 ip 地址}} {{网关地址}}`

- 通过网关向 子网 / 24 添加路由：

`sudo route add {{子网 ip}}/24 {{网关地址}}`

- 在测试模式下运行（不做任何操作，只打印）：

`sudo route -t add {{路由 ip 地址}}/24 {{网关地址}}`

- 删除所有路由：

`sudo route flush`

- 删除特定路由：

`sudo route delete {{路由 ip 地址}}/24`

- 查找并显示目标的路由（主机名或 IP 地址）：

`sudo route get {{目标}}`
