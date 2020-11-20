**1.使用yum安装nginx** <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `yum install nginx -y` <br/>

**2.查看nginx安装目录** <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `whereis nginx` <br/>
nginx: /usr/sbin/nginx /usr/lib64/nginx /etc/nginx /usr/share/nginx /usr/share/man/man3/nginx.3pm.gz /usr/share/man/man8/nginx.8.gz <br/>
由上述信息可知，配置文件位置为 /etc/nginx

**3.到/etc/nginx下备份并修改配置文件**<br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `cd /etc/nginx/` <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `cp nginx.conf nginx.conf.bak`  <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `vi nginx.conf ` <br/>
在 server 节点内添加如下配置 <br/>
`location / {` <br/>
            `root /home/ruoyi/projects;` <br/>
            `index hello.html;` <br/>
        `}` <br/>

**4.启动nginx**  <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `systemctl restart nginx.service`  <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `ps -ef|grep nginx`  <br/>

_配置location proxy_pass 后面的url加与不加 / 的区别。_<br/>
场景： 我们请求的地址为 http://x.x.x.x/prod-api/a <br/>
nginx配置文件如下： <br/>
`server{  ` <br/>
`port  80, ` 

`location /prod-api{` 
`proxy_pass  http://localhost:8080;` 
`}` 

`location /prod-api{` 
`proxy_pass  http://localhost:8080/` 
`}` 

`location /prod-api/{`
`proxy_pass  http://localhost:8080`
`}`

`location /prod-api/{`
`proxy_pass  http://localhost:8080/`
`}` <br/>
`}` <br/>
第一种：location后没有/      转发网站没有/  <br/> <br/>
最后网址经过nginx转向到的网址是 http://x.x.x.x:8080/prod-api/a <br/>

第二种：location后没有/      转发网站有/  <br/> <br/>
最后网址经过nginx转向到的网址是 http://x.x.x.x:8080/a <br/>

第三种：location后有/      转发网站没有/  <br/> <br/>
最后网址经过nginx转向到的网址是 http://x.x.x.x:8080/prod-api/a <br/>

第四种：location后有/      转发网站有/  <br/> <br/>
最后网址经过nginx转向到的网址是 http://x.x.x.x:8080/a <br/>