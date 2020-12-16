一、安装gcc依赖
由于 redis 是用 C 语言开发，安装之前必先确认是否安装 gcc 环境（gcc -v），如果没有安装，执行以下命令进行安装<br/>
[root@localhost local]# yum install -y gcc <br/>

二、下载并解压安装包<br/>
[root@localhost local]# wget http://download.redis.io/releases/redis-5.0.3.tar.gz<br/>
[root@localhost local]# tar -zxvf redis-5.0.3.tar.gz<br/>

三、cd切换到redis解压目录下，执行编译<br/>
[root@localhost local]# cd redis-5.0.3<br/>
[root@localhost redis-5.0.3]# make<br/>

四、安装并指定安装目录<br/>
[root@localhost redis-5.0.3]# make install PREFIX=/usr/local/redis<br/>

五、启动服务<br/>
5.1前台启动<br/>
[root@localhost redis-5.0.3]# cd /usr/local/redis/bin/<br/>
[root@localhost bin]# ./redis-server<br/>

5.2后台启动<br/>
从 redis 的源码目录中复制 redis.conf 到 redis 的安装目录<br/>
[root@localhost bin]# cp /usr/local/redis-5.0.3/redis.conf /usr/local/redis/bin/<br/>
修改 redis.conf 文件，把 daemonize no 改为 daemonize yes<br/>

[root@iZ8vb39159pi4f9hurhnbyZ bin]# vi redis.conf<br/>

`################################# GENERAL #####################################`<br/>
<br/>
`# By default Redis does not run as a daemon. Use 'yes' if you need it.`<br/>
`# Note that Redis will write a pid file in /var/run/redis.pid when daemonized.`<br/>
`daemonize yes`
<br/>
后台启动<br/>
[root@iZ8vb39159pi4f9hurhnbyZ bin]# ./redis-server redis.conf<br/>
[root@iZ8vb39159pi4f9hurhnbyZ bin]# ps -ef|grep redis<br/>
root     30309     1  0 20:30 ?        00:00:00 ./redis-server 127.0.0.1:6379
root     30317 30258  0 20:30 pts/1    00:00:00 grep --color=auto redis
[root@iZ8vb39159pi4f9hurhnbyZ bin]# 
<br/>
六、设置开机启动<br/>
添加开机启动服务<br/>
[root@localhost bin]# vi /etc/systemd/system/redis.service<br/>
复制粘贴以下内容：<br/>

`[Unit]`<br/>
`Description=redis-server`<br/>
`After=network.target`<br/>
<br/>
`[Service]`<br/>
`Type=forking`<br/>
`ExecStart=/usr/local/redis/bin/redis-server /usr/local/redis/bin/redis.conf`<br/>
`PrivateTmp=true`<br/>
<br/>
`[Install]`<br/>
`WantedBy=multi-user.target`<br/>

注意：ExecStart配置成自己的路径<br/>
设置开机启动<br/>
[root@localhost bin]# systemctl daemon-reload<br/>
[root@localhost bin]# systemctl start redis.service<br/>
[root@localhost bin]# systemctl enable redis.service<br/>

创建redis命令软连接<br/>
[root@iZ8vb39159pi4f9hurhnbyZ redis]# ln -s /usr/local/redis/bin/redis-cli /usr/bin/redis<br/>
[root@iZ8vb39159pi4f9hurhnbyZ redis]# cd /root<br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# redis<br/>
127.0.0.1:6379> ping<br/>
PONG<br/>
127.0.0.1:6379><br/>

**服务操作命令**

* systemctl start redis.service   #启动redis服务

* systemctl stop redis.service   #停止redis服务

* systemctl restart redis.service   #重新启动服务

* systemctl status redis.service   #查看服务当前状态

* systemctl enable redis.service   #设置开机自启动

* systemctl disable redis.service   #停止开机自启动

七、设置密码 <br/>
Redis默认配置是不需要密码认证的，也就是说只要连接的Redis服务器的host和port正确，就可以连接使用。这在安全性上会有一定的问题，所以需要启用Redis的认证密码，增加Redis服务器的安全性。 <br/>

1. 修改配置文件 <br/>
Redis的配置文件默认在/etc/redis.conf，找到如下行：<br/>
 
#requirepass foobared  <br/>
去掉前面的注释，并修改为所需要的密码： <br/>

`requirepass myPassword` （其中myPassword就是要设置的密码） <br/>
2. 重启Redis <br/>
如果Redis已经配置为service服务，可以通过以下方式重启： <br/>

`service redis restart` <br/> 
如果Redis没有配置为service服务，可以通过以下方式重启： <br/>

`/usr/local/bin/redis-cli shutdown`
`/usr/local/bin/redis-server /etc/redis.conf`