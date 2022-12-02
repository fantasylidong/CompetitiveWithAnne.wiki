> 如果有多个服务器，还是有数据库方便一点，手动安装mysql麻烦，所以依旧使用docker来完成,全程root用户操作
# 下载镜像
```bash
docker pull mysql:5.7-debian
//创建mysql配置文件夹
mkdir ~/mysql
```

#部署镜像
## 部署脚本 mysql.sh
创建 && 给权限 && 编辑文件
```bash
touch mysql.sh
chmod +x mysql.sh
nano mysql.sh
```
然后把这段复制进去
```bash
#!/bin/bash
docker run -m 1024m -e MYSQL_ROOT_PASSWORD=你的root密码 -v /root/mysql/:/etc/mysql/conf.d  --net=host --name=mysql --restart=always mysql:5.7-debian &
```

## 数据库配置调优
### 首先进入mysql容器
```bash
// 进入容器
docker exec -ti -u root mysql bash 
//ps: anne为你想要操作的容器名字
nano /etc/mysql/conf.d/mysqld.cnf
先用ctrl + k 把文件内容全部删除完，然后把[这页面](https://github.com/fantasylidong/CompetitiveWithAnne/wiki/mysql-optimization-config)的内容复制过去
复制完成后ctrl + x保存并退出
```

### 允许外网访问（可选）
PS：如果允许访问最好修改默认端口，设置复杂密码，而且还有放行系统端口，安全组也要放行，修改默认端口请自己找教程
```bash
// 进入容器，如果还没退出，这一步不执行
docker exec -ti -u root mysql bash 
//ps: anne为你想要操作的容器名字
mysql -u root -p
然后输入你设置好的root密码登录
选择mysql数据库：
use mysql;
增加允许远程访问的用户或者允许现有用户的远程访问。
给root授予在任意主机（%）访问任意数据库的所有权限。
update user set host='%' where user='root' and host='localhost';
退出mysql：
exit
退出容器：
exit
重启数据库容器：
docker restart mysql
```
### 系统防火墙放行（可选）
云服务器有2层防火墙，第一层是腾讯控制的，就是安全组，前面我们已经放行了，第二层是系统的防火墙，这一步就是打开系统的防火墙.
```bash
//Linux操作系统的防火墙，大部分用的都是iptables,mysql默认端口是3306，命令如下：
iptables -I INPUT -p tcp --dport 3306 -j ACCEPT iptables -I INPUT -p udp --dport 3306 -j ACCEPT
//这个只能不重启使用，想要重启后依然放行端口，安装iptables-persistent
apt-get install iptables-persistent
netfilter-persistent save 
netfilter-persistent reload
```
# 创建数据库表
> 上面的步骤全部做完之后，我们就能在家里连接我们的数据库了，推荐使用[heidisql](https://www.heidisql.com/download.php)
## 连接数据库
![image](https://user-images.githubusercontent.com/22582796/205201366-763033ef-36d0-4765-866f-7413d8664c9d.png)
连接信息大概如图，记得端口，用户名，用户密码，和ip填写正确

## 执行创表sql
可以参考这个[网页](https://blog.csdn.net/weixin_42670810/article/details/109592424)，加载项目里的mysqlinit.sql

# 最后
不要忘记修改start脚本里的mysql连接信息

