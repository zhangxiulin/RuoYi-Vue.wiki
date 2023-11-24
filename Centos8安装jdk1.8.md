**1.在/user/local目录下新建java文件夹** <br/>
[root@iZ8vb39159pi4f9hurhnbyZ local]# pwd <br/>
/usr/local <br/>
[root@iZ8vb39159pi4f9hurhnbyZ local]# `mkdir java` <br/>

**2.将jdk拷贝到 /usr/local/java 目录下** <br/>
[root@iZ8vb39159pi4f9hurhnbyZ java]# ls <br/>
jdk-8u191-linux-x64.tar.gz <br/>

**3.解压：使用tar -zxvf 文件名进行解压** <br/>
[root@iZ8vb39159pi4f9hurhnbyZ java]# `tar -zxvf jdk-8u191-linux-x64.tar.gz` <br/>
[root@iZ8vb39159pi4f9hurhnbyZ java]# ls <br/>
jdk1.8.0_191  jdk-8u191-linux-x64.tar.gz <br/>
解压之后得到 jdk1.8.0_191 <br/>

**4.配置环境变量** <br/>
[root@iZ8vb39159pi4f9hurhnbyZ java]# `vi /etc/profile` <br/>
将以下内容添加进文件，保存并退出 <br/>
`#java` <br/>
`export JAVA_HOME=/usr/local/java/jdk1.8.0_191` <br/>
`export PATH=$JAVA_HOME/bin:$PATH` <br/>
`export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib` <br/>
`source /etc/profile` <br/>

**5.验证** <br/>
[root@iZ8vb39159pi4f9hurhnbyZ ~]# `java  -version` <br/>
java version "1.8.0_191" <br/>
Java(TM) SE Runtime Environment (build 1.8.0_191-b12) <br/>
Java HotSpot(TM) 64-Bit Server VM (build 25.191-b12, mixed mode) <br/>


