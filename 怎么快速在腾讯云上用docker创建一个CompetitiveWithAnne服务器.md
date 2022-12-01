> CompetitiveWithAnne插件包只支持Linux，很多人不怎么会操作，我这里有一个集成好的docker，可以很轻松的更改服务器名字，端口，数据库连接信息，10分钟内就能通过docker开好一个安装好了CompetitiveWithAnne的服务器
# 服务器设置
## 服务器购买
> 腾讯云轻量服务器在最新版本插件包下，1核能负载一个服务器，但是还需要根据带宽来决定开多少个，大概2mbps可以提供4-6个人满负荷100tick传输，限制旁观到30tick，应该能勉强能开2个服务器。
根据上面的要求，你可以以此来判断你要购买什么服务器（或根据你的服务器配置来判断开多少个服），最好用新用户在活动时候年付，就很便宜，最便宜那款也能勉强开2个100tick服（限制人数）
## 服务器系统
选择基础Docker镜像，如下图：
![image](https://user-images.githubusercontent.com/22582796/205078073-8ccda458-6ff8-4155-9fe4-70c8524cf7d0.png)

然后设置好登录密码.

## 安全组放行
放行你想要放行的某些端口的tcp和udp协议（all也可以），参考腾讯云的文档：https://cloud.tencent.com/document/product/213/15377

## 登录服务器
登录用户名：ubuntu
登录密码为你购买时设置的密码

## 切换到root用户
因为应用时长镜像的docker需要root用户才能使用，所以先要切换到root用户
`sudo su -`
上面的代码执行完毕后，你就是root用户，切当前路径为/root/
创建第三方图的地址/keep/ 并给予 777权限方便docker操作，如果不准备从docker复制文件出来，可以不改权限
```bash
mkdir /keep/
chmod -R 777 /keep/
```
## 下载镜像
`docker pull morzlee/l4d2:latest`
这一步是把docker下载下来，比较大，因为包含了求生之路2服务器端，所以有5个多g，但是腾讯云有docker镜像，下载大概只需要5-8分钟，远比steamcmd下载要快，而且不会断联

# 部署
> 上面的步骤全部做完之后，我们就完成了初始的全部步骤，接下来就很轻松了，一条命令就能开服，但是为了方便自己的管理，我还是建议使用下面的脚本来管理，免得以后自己更新服务器的时候还要重新来找，麻烦。
## 创建脚本
### 部署脚本start.sh
#### 创建 && 给权限 && 编辑文件
```bash
touch start.sh
chmod +x start.sh
nano start.sh
```
PS：如果没有nano 命令，使用 `apt update && apt install nano` 进行安装

然后复制这段进去
```bash
#!/bin/bash
docker run --ulimit core=0 --net=host -e cloud=true -e TZ=Asia/Shanghai -e password="你的rcon密码" -e mysql="你的mysql数据库连接地址" -e mysqlport="你的数据连接端口" -e steamgroup="你的steam组号" -e PORT=2332 -e hostname="你的服务器名字" -e MAP="c2m1_highway" -e REGION=255 -e plugin="zone" -e steamid="你的steamid" -e steam64="你的stem64位id" -v "/keep":"/map" --name anne --restart=always morzlee/l4d2:latest &
docker run --ulimit core=0 --net=host -e cloud=true -e TZ=Asia/Shanghai -e password="12345678" -e mysql="123.123.123.123" -e mysqlport="3306" -e steamgroup="123123" -e PORT=2333 -e hostname="Anne电信云服#4" -e MAP="c2m1_highway" -e REGION=255 -e plugin="zone" -e steamid="STEAM_1:0:12345678" -e steam64="1234567891234567891" -v "/keep":"/map" --name anne2 --restart=always morzlee/l4d2:latest &
```
