## 解压zk-bin文件到/usr/local目录下 <br>
`tar -zxvf apache-zookeeper-3.5.8-bin.tar.gz` <br>
## 创建目录 <br>
`/temp/zookeeper/data` <br>
`/temp/zookeeper/log` <br>
## conf目录将zoo_sample.cfg改为zoo.cfg <br>
tickTime=2000 #zk心跳时间 <br>
initLimit=10 #投票选举新leader的初始化时间 <br>
dataDir=/temp/zookeeper/data #数据目录 <br>
dataLogDir=/temp/zookeeper/log #日志目录 <br>
clientPort=2181 #zookeeper对外服务端口 <br>
## 启动 <br>
`bin/zkServer.sh start` <br>
报错 Failed to bind to /0.0.0.0:8080 <br>
发现8080端口被占用，通过查阅Zookeeper3.5的官方文档，发现这是Zookeeper3.5的新特性，Zookeeper AdminServer，默认使用8080端口 <br>
## 我们可以修改在zoo.cfg中修改AdminServer的端口 <br>
`admin.serverPort=8888`
## 再次启动 <br>
## 查看进程 <br>
`jps -l` <br>
2725 org.apache.zookeeper.server.quorum.QuorumPeerMain