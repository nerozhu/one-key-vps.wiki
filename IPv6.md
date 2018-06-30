### 阿里云添加IPv6
参考 https://jiandanxinli.github.io/2016-08-06.html
1. Hurricane Electric 注册并创建 IPv6 通道
2. 开启IPv6
```
vim /etc/sysctl.conf
net.ipv6.conf.all.disable_ipv6 = 0
net.ipv6.conf.default.disable_ipv6 = 0
net.ipv6.conf.lo.disable_ipv6 = 0
```
3. 添加6in4隧道
```
vim /etc/network/interfaces
auto lo                                                                                                                                             
iface lo inet loopback

auto eth0
iface eth0 inet dhcp

auto he-ipv6
iface he-ipv6 inet6 v4tunnel
address <He-IPv6>::2
netmask 64
remote <He-IPv4>
local <Ali-内网IPv4>
endpoint any
ttl 255
gateway <He-IPv6>::1
up ip -6 route add 2000::/3 via ::<He-IPv4> dev he-ipv6
up ip -6 addr add <He-IPv6>::1:1/128 dev he-ipv6
up ip -6 addr add <He-IPv6>::2:1/128 dev he-ipv6
down ip -6 route flush dev he-ipv6
```
4. 添加IPv6DNS
```
vim /etc/resolv.conf
nameserver 2001:4860:4860::8844
nameserver 2001:4860:4860::8888
```
5. 重启服务器, 执行ifup he-ipv6确认 IPv6 已启用

### Tips
#### 检查IPv6有没有被谷歌学术Ban掉IP
```
apt-get install w3m
w3m -6 scholar.google.com  //IPv6
w3m -4 scholar.google.com  //IPv4
```

#### 查询IPv6地址
```shell
dig @2001:4860:4860::8888 aaaa +noall +answer www.google.com
```
也可以用这个DNS服务器2001:4860:4860::8844。然后添加到/etc/hosts里面强制走IPv6。
也可以使用这个网站[CA](https://asm.ca.com/zh_cn/ping.php)查询ip，选一个最优的