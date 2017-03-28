Linux
================

# 用户：

* root：禁止使用
* admin：公共运维账号（所有的服务，应用部署账号, 也可以叫 `deploy`）
* <user_name>: 员工账号，仅供查看log、数据等

# 目录：

* /home/admin/apps: java tomcat
* /home/admin/env: 基础环境、如activemq, mycat, jdk
* /home/admin/bin: docker或者系统级用户脚本，如初始化docker内所有服务，停止，系统清理（交付客户）
* /home/admin/tmp: 用户级临时目录

# 网络：
没有GUI的情况下这样配置网络

sudo vim /etc/resolvconf/resolv.conf.d/base

```
nameserver 223.5.5.5
```

sudo resolvconf -u

sudo vim /etc/network/interfaces

```
auto enp2s0
iface enp2s0 inet static
address 192.168.1.150
netmask 255.255.255.0
gateway 192.168.1.1
```
sudo /etc/init.d/networking restart
