修改配置文件监听所有的IP地址<br/>
[root@iZ8vb39159pi4f9hurhnbyZ bin]# cd /usr/local/redis/bin <br/>
[root@iZ8vb39159pi4f9hurhnbyZ bin]# vi redis.conf <br/>
找到下面这一行<br/>
`bind 127.0.0.1`<br/>
注释掉<br/>
`#bind 127.0.0.1`<br/>

配置认证密码

在redis.conf文件中找到下面这一行<br/>
`#requirepass foobared`<br/>
去掉行前的注释，并修改密码为所需的密码,保存文件<br/>
`requirepass youpwd`<br/>

重启redis完成 <br/>
`systemctl restart redis.service`