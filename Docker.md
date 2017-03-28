Docker
====================

# 容器
## 启动

* 根据镜像创建容器并运行容器
`docker run -it --name <container_name> -u <user_name/root> ubuntu:16.04`

* 用`my_ubuntu`镜像创建容器，并共享tmp到容器的`host_shared`目录
`docker run -it --name my_dev -v ~/tmp:/home/admin/host_shared my_ubuntu`

* 后台方式启动 `-itd`

* 进入后台容器：attach `docker attach <container_id>`

* 退出后台容器（并保持容器运行）detach `ctrl-p ctrl-q`

* 下次可以直接运行该容器：
`docker start -i <container_name>`

## 容器与Host交互

* 复制文件
`docker cp <container_id>:/file/path/within/container /host/path/target`

* 暴露端口
`docker run -p 6080:80 -p 63306:3306 -it --name <container_name> -u <user_name/root> ubuntu:16.04`

## 网络

```
sudo apt-get install arping # 通知局域网新网卡新地址加入
wget https://github.com/jpetazzo/pipework/archive/master.zip
unzip master.zip
cp pipework-master/pipework /usr/local/bin/ -a
docker run -it --name=<name>--net=none busybox
sudo pipework eth0 <name> 192.168.1.151/24@192.168.1.1 # 前面为ip 后面是网关，该ip从host不可访问，如需要访问可端口映射
```

## 容器管理

* 清理所有创建的容器
```
docker rm `docker ps --no-trunc -aq`
```

* 打包容器为新镜像
`docker commit <container_id> <new_image_name:version>`


## 删除
`docker rmi <image_name>`

# 导入导出

```
docker save <image_name> > <docker.tar>
docker load < image.tar.gz
```

## 镜像基础软件
```
sudo apt-get install gcc htop tmux vim sudo lsof wget software-properties-common build-essential telnet curl zip unzip openssh-server inetutils-ping
```

## 基础设置

```
sudo dpkg-reconfigure tzdata # 设置时区

# vim .bashrc
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
```