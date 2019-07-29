Let's check that our environment conforms with minimal system requirements.
1. First of all you should have installed Java JDK 8 or more fresh.
Check that by running
```
c:\programs\projects>java -version
java version "1.8.0_201"`
Java(TM) SE Runtime Environment (build 1.8.0_201-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.201-b09, mixed mode)
```
2. In your favorite IDE you have to install Lombook plugin that generates getters & setters for pojo entities.

3.  We will use gradle as dependency management tool. 

* Download the latest Gradle distribution: https://gradle.org/releases

* Unpack to some folder and add that folder to your path variables (In case of issues check instructions at https://gradle.org/install/)

* Ensure that gradle is installed properly
```
gradle -v

------------------------------------------------------------
Gradle 5.5
------------------------------------------------------------

Build time:   2019-06-28 17:36:05 UTC
Revision:     83820928f3ada1a3a1dbd9a6c0d47eb3f199378f

Kotlin:       1.3.31
Groovy:       2.5.4
Ant:          Apache Ant(TM) version 1.9.14 compiled on March 12 2019
JVM:          1.8.0_201 (Oracle Corporation 25.201-b09)
OS:           Windows 10 10.0 amd64
```

4. Sure you should have git client installed. 
* TortoiseGit is a good choice if you're on Windows. https://tortoisegit.org/download/
* Verify installation:
```
git --version
git version 2.21.0.windows.1
```

5. At some point we will need Apache Kafka installed to issue and distribute events in our project
* For Kafka you also need Apache Zookeper: download and instract in some folder: http://zookeeper.apache.org/releases.html#download
* Please be sure to download "bin" file version like: apache-zookeeper-xxx-bin.tar.gz (not apache-zookeeper-xxx.tar.gz)
* Zookeper doesn't have configuration file by example, you should locate and rename zoo_sample.cfg to zoo.cfg* 
* Add Zookeper bin folder to your path variables
* Check that it is installed properly run 'zkserver':
```
zkserver

C:\programs\projects>call "c:\programs\java\jdk180_201"\bin\java "-Dzookeeper.log.dir=c:\programs\apache-zookeeper-3.5.5\bin\..\logs" 
...
2019-07-14 17:22:02,804 [myid:] - INFO  [main:ZooKeeperServer@166] - Created server with tickTime 2000 minSessionTimeout 
2019-07-14 17:22:03,544 [myid:] - INFO  [main:ContextHandler@855] - Started 
2019-07-14 17:22:03,948 [myid:] - INFO  [main:NIOServerCnxnFactory@686] - binding to port 0.0.0.0/0.0.0.0:2181
...
```
* As you see, server is listening at port 2181
6. Now you can download Apache Kafka from: https://www-eu.apache.org/dist/kafka/
* Extract to some local folder
* Now you should go to Kafka config folder and edit “server.properties”
* Find log.dirs and repelace after “=/tmp/kafka-logs” to “=C:\\kafka-logs” (or any other folder which will contain kafka internal state)
* To run Kafka you should go to install folder and run
```
.\bin\windows\kafka-server-start.bat .\config\server.properties

...
INFO Kafka version: 2.3.0 (org.apache.kafka.common.utils.AppInfoParser)
INFO [KafkaServer id=0] started (kafka.server.KafkaServer)
```