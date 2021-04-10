## 下载 <br>
http://kafka.apache.org/downloads <br>
## 解压 <br>
`tar -zxvf kafka_2.12-2.7.0.tgz -C /usr/local` <br>
## 初始化配置config/server.properties <br>
broker.id=0 #broker的编号，如果集群中有多个broker，每个编号需设置不同 <br>
listeners=PLAINTEXT://9092 #broker对外提供的服务入口地址 <br>
log.dir=/temp/kafka/log #设置存放消息日志文件的地址 <br>
zookeeper.connect=localhost:2181 #kafka所需zookeeper集群地址 <br>
## 后台启动 <br>
`nohup ./bin/kafka-server-start.sh ./config/server.properties &`
## 查看进程 <br>
`jps -l`