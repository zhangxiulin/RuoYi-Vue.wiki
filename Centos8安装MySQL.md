1 下载并安装MySQL官方的 Yum Repository <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `wget -i -c http://dev.mysql.com/get/mysql57-community-release-el7-10.noarch.rpm` <br/>
使用上面的命令就直接下载了安装用的Yum Repository，大概25KB的样子，然后就可以直接yum安装了。<br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `yum -y install mysql57-community-release-el7-10.noarch.rpm` <br/>
之后就开始安装MySQL服务器。 <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `yum -y install mysql-community-server` <br/>
如果这一步报错： <br/>
No match for argument: mysql-community-server <br/>
Error: Unable to find a match: mysql-community-server <br/>
请尝试运行 yum module disable mysql <br/>
然后在尝试 yum install mysql-community-server 命令即可 <br/>

至此MySQL就安装完成了，然后是对MySQL的一些设置 <br/>

2 MySQL数据库设置<br/>
首先启动MySQL<br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `systemctl start  mysqld.service` <br/>
查看MySQL运行状态<br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `systemctl status mysqld.service` <br/>
● mysqld.service - MySQL Server <br/>
   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; vendor pre> <br/>
   Active: active (**running**) since Tue 2020-11-10 22:20:01 CST; 49s ago   <br/>
此时MySQL已经开始正常运行，不过要想进入MySQL还得先找出此时root用户的密码，通过如下命令可以在日志文件中找出密码 <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `grep "password" /var/log/mysqld.log`  <br/>
`2020-11-10T14:19:59.485593Z 1 [Note] A temporary password is generated for root@localhost: iFtOmukis5-j`  <br/>
如下命令进入数据库 <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `mysql -uroot -p` <br/>
输入初始密码（是上面最后面的 iFtOmukis5-j），此时不能做任何事情，因为MySQL默认必须修改密码之后才能操作数据库 <br/>
`ALTER USER 'root'@'localhost' IDENTIFIED BY 'new password';`  <br/>
其中‘new password’替换成你要设置的密码，注意:密码设置必须要大小写字母数字和特殊符号（,/';:等）,不然不能配置成功 <br/>
如果要修改为root这样的弱密码，需要进行以下配置： <br/>
 修改密码策略<br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `vi /etc/my.cnf` <br/>
添加validate_password_policy配置<br/>
选择0（LOW），1（MEDIUM），2（STRONG）其中一种，选择2需要提供密码字典文件<br/>
`#添加validate_password_policy配置`<br/>
`validate_password_policy = 0`<br/>
`#关闭密码策略`<br/>
`validate_password = off`<br/>
重启mysql服务使配置生效<br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `systemctl restart mysqld` <br/>
然后就可以修改为弱密码啦<br/>

3 开启mysql的远程访问<br/>
执行以下命令开启远程访问限制（注意：下面命令开启的IP是 192.168.0.1，如要开启所有的，用%代替IP）：<br/>
在MySQL里执行<br/>
mysql> `grant all privileges on *.* to 'root'@'192.168.0.1' identified by 'password' with grant option;` <br/>
然后再输入下面两行命令 <br/>
`flush privileges; ` <br/>
`exit; `<br/>

4 为firewalld添加开放端口   （阿里云的话记得在控制台也放开常用端口）<br/> 
添加mysql端口3306 <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `firewall-cmd --zone=public --add-port=3306/tcp --permanent`  <br/>
然后再重新载入  <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `firewall-cmd --reload`  <br/>

5 修改mysql的字符编码（不修改会产生中文乱码问题） <br/>
显示原来编码： <br/>
`show variables like '%character%';` <br/>
mysql> show variables like '%character%'; <br/>
+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8                       |
| character_set_connection | utf8                       |
| character_set_database   | latin1                     |
| character_set_filesystem | binary                     |
| character_set_results    | utf8                       |
| character_set_server     | latin1                     |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
8 rows in set (0.00 sec) <br/>
修改/etc/my.cnf <br/>

`[mysqld]` <br/>
`character_set_server = utf8` <br/>
`init_connect = 'SET NAMES utf8'` <br/>

<br/>
重启数据库 <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `systemctl restart mysqld` <br/>
mysql> show variables like '%character%'; <br/>
+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8                       |
| character_set_connection | utf8                       |
| character_set_database   | utf8                       |
| character_set_filesystem | binary                     |
| character_set_results    | utf8                       |
| character_set_server     | utf8                       |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
8 rows in set (0.00 sec)