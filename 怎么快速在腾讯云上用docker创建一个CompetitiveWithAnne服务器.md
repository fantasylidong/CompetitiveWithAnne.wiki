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

## 系统防火墙放行
云服务器有2层防火墙，第一层是腾讯控制的，就是安全组，前面我们已经放行了，第二层是系统的防火墙，这一步就是打开系统的防火墙.
```bash
//Linux操作系统的防火墙，大部分用的都是iptables,假如我们要放行的端口是2330，命令如下：
iptables -I INPUT -p tcp --dport 2333 -j ACCEPT iptables -I INPUT -p udp --dport 2333 -j ACCEPT
//也可以用分号来放行多个连续端口
iptables -I INPUT -p tcp --dport 2330:2350 -j ACCEPT iptables -I INPUT -p udp --dport 2330:2350 -j ACCEPT
//这个只能不重启使用，想要重启后依然放行端口，安装iptables-persistent
apt-get install iptables-persistent
netfilter-persistent save 
netfilter-persistent reload
```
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
docker run --ulimit core=0 --net=host -e cloud=true -e TZ=Asia/Shanghai -e mysql_exists=true -e password="12345678" -e mysql="123.123.123.123" -e mysqlport="3306" -e mysqluser="root" -e mysqlpassword="test123" -e steamgroup="123123" -e PORT=2333 -e hostname="Anne电信云服#4" -e MAP="c2m1_highway" -e REGION=255 -e plugin="zone" -e steamid="STEAM_1:0:12345678" -e steam64="1234567891234567891" -v "/keep":"/map" --name anne2 --restart=always morzlee/l4d2:latest &
```
指令解释
```bash
--ulimit core=0 代表无限制使用cpu
--net=host 使用和本机一样的网络，不过桥接
-e cloud=true 是不是云服务器，会把服务器fps改为无限制，同步率改到0.03，这样修改是因为云服的性能不行，如果你觉得你服务器性能好，可以改为false
-e TZ=Asia/Shanghai 使用上海时区
-e password="你的rcon密码" 
-e mysqlexist="false" 如果你没有mysql数据库，加上这条，这条命令会把插件包必须需要mysql数据库的插件删除，如果有,就把这条命令删除
-e mysql="你的mysql数据库连接地址" 
-e mysqlport="你的数据连接端口" 
-e mysqluser="你的数据库连接用户名"
-e mysqlpassword="你的数据库连接密码"
-e steamgroup="你的steam组号" 
-e PORT=2332 服务器端口
-e hostname="你的服务器名字" 
-e MAP="c2m1_highway" 开服之后的默认地图
-e REGION=255 全世界可以匹配
-e plugin="zone" 插件包为zone插件包
-e steamid="你的steamid" 
-e steam64="你的stem64位id" 用来查看崩服原因，如果崩服可以到这网站：https://crash.limetech.org/ 查看崩服原因，不会解决发issue，发送mini_dump文件
-v "/keep":"/map" /keep为服务器的路径，/map为求生之路2容器内的路径，容器开启后，容器会把/map里的文件软链接到addons/文件夹，但是新增地图之后，需要重启docker后才能增加新地图
--name anne 容器的名字
--restart=always 开机启动
morzlee/l4d2:latest docker镜像名字
& 后台启动
如果需要多开，你就把docker run这一条命令复制换行粘贴后改一下port，hostname和--name的值就可以了
```
### 重启全部服务器脚本 restart.sh
#### 创建 && 给权限 && 编辑文件
```bash
touch restart.sh
chmod +x restart.sh
nano restart.sh
```

然后复制这段进去
```bash
#!/bin/bash
docker restart anne anne2 anne3 anne4
#PS:anne anne2 anne3 anne4表示你上面start.sh所包含的--name名字，开了几个全部写上
```
也可以单独重启 `docker restart 想重启的容器--name`
### 自动更新容器脚本 autoupdate.sh
#### 创建 && 给权限 && 编辑文件
```bash
touch autoupdate.sh
chmod +x autoupdate.sh
nano autoupdate.sh
```

然后复制这段进去
```bash
#!/bin/bash
docker stop anne anne2 anne3 anne4
docker rm anne anne2 anne3 anne4
docker image rm morzlee/l4d2:latest
docker pull morzlee/l4d2:latest
bash start.sh
#PS:anne anne2 anne3 anne4表示你上面start.sh所包含的--name名字，开了几个全部写上，一定要全部写上，否则docker会重复下载docker镜像占用服务器空间
```

### 命令介绍
PS：这些命令需要是root用户，且在/root/路径下使用
```bash
./start.sh
./restart.sh
./update.sh
```
开启服务器只要输入./start.sh就可以了

## 高级操作
### 进入容器内精细化修改
如果这些可定制的内容还不够，你还想修改其他东西，那就要求你自己进入docker容器内进行操作。
```bash
// 进入容器
docker exec -ti -u root anne bash 
ps: anne为你想要操作的容器名字
然后你就像操作linux一样，操作这个容器，修改完成后。
exit
输入exit退出容器返回正常服务器
```
### windows开服
你的电脑如果支持虚拟化，也是可以用windows开服的，我就不提供具体操作了，可以看看我曾经的视频和专栏
[怎么快速用Docker部署l4d2 anne药役服务器](https://www.bilibili.com/video/BV1kM4y1c7WX/)
[github项目文档](https://github.com/fantasylidong/l4d2-docker)
有一些坑需要你自己踩

### 修改advertisement文件
把原来项目addons/sourcemod/config/里 advertisement开头的两个文件上传到服务器/keep路径
然后修改好，就可以了，但是要求cloud环境变量为true

### 增加更多的管理员
把修改好后的admins_simple.ini文件放到/keep文件夹，docker重建之后会复制过去

### 不下载新docker手动更新
```bash
// 进入容器
docker exec -ti -u root anne bash 
ps: anne为你想要操作的容器名字
// 同步Anne包的github更新
git -C /home/louis/CompetitiveWithAnne/ pull
PS: 注意有没有更新成功
//删除已有插件包
rm -rf /home/louis/l4d2/left4dead2/addons/sourcemod/
exit
输入exit退出容器返回正常服务器
//重启容器安装更新后的插件包
docker restart anne
```
更新失败的输出
<img width="373" alt="image" src="https://user-images.githubusercontent.com/22582796/211453752-5ef06451-8fbc-4729-ac5b-2471ee8d36d7.png">

# 付费服务
如果你不想docker有镜像更新需要手动更新，可以联系qq：918899283, 增加docker自动更新功能，一年费用50.需要你自己完成上面步骤，如果全部我来做，会有部署费用
