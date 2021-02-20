## 1.下载activiti-6.0.0.zip <br/>
## 2.web服务部署<br/>
* 把 wars下的3个war包（activiti-admin.war、activiti-app.war、activiti-rest.war）放到 Tomcat的webapps下面 <br/>
* 把mysql驱动放到Tomcat的lib目录下 <br/>
* 运行Tomcat <br/>
## 3.web访问地址 <br/>
activiti-app 在线流程设计发布应用 http://localhost:8080/activiti-app admin/test <br/>
activiti-admin 流程平台管理应用，用于查看流程平台运行详情 http://localhost:8080/activiti-admin admin/admin <br/>
activiti-rest rest-api接口应用 http://localhost:8080/activiti-rest kermit/kermit <br/>
## 4.修改activiti-admin配置 <br/>
## 5.修改数据库连接配置 <br/>
activiti-app默认使用的数据库是内存数据，如果想把数据保留下来，就要配置MySQL等数据库。 <br/>
必须切记要mysql5.7+ <br/>
## 问题记录 <br/>
Tomcat启动时报错Table name pattern can not be NULL or empty <br/>
解决：mysql5.7对应的jdbc版本从6改为5（mysql-connector-java-5.1.35）<br/>