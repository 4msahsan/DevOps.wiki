<pre>
<h1><b> Install and Configure Maven </b></h1> 
[root@jenkins maven]# wget https://dlcdn.apache.org/maven/maven-3/3.8.7/binaries/apache-maven-3.8.7-bin.tar.gz
--2023-01-29 00:35:09--  https://dlcdn.apache.org/maven/maven-3/3.8.7/binaries/apache-maven-3.8.7-bin.tar.gz
Resolving dlcdn.apache.org (dlcdn.apache.org)... 151.101.2.132, 2a04:4e42::644
Connecting to dlcdn.apache.org (dlcdn.apache.org)|151.101.2.132|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 8293440 (7.9M) [application/x-gzip]
Saving to: ‘apache-maven-3.8.7-bin.tar.gz’

apache-maven-3.8.7-bin.tar.gz          100%[===========================================================================>]   7.91M  9.68MB/s    in 0.8s

2023-01-29 00:35:10 (9.68 MB/s) - ‘apache-maven-3.8.7-bin.tar.gz’ saved [8293440/8293440]

[root@jenkins maven]# ls
apache-maven-3.8.7-bin.tar.gz
[root@jenkins maven]# tar -xzvf apache-maven-3.8.7-bin.tar.gz

[root@jenkins apache-maven-3.8.7]# cd bin
[root@jenkins bin]# ll
total 32
-rw-r--r-- 1 root root  228 Dec 24 11:07 m2.conf
-rwxr-xr-x 1 root root 5790 Dec 24 11:07 mvn
-rw-r--r-- 1 root root 6233 Dec 24 11:07 mvn.cmd
-rwxr-xr-x 1 root root 1601 Dec 24 11:07 mvnDebug
-rw-r--r-- 1 root root 2082 Dec 24 11:07 mvnDebug.cmd
-rwxr-xr-x 1 root root 1532 Dec 24 11:07 mvnyjp
[root@jenkins bin]# ./mvn -v
Apache Maven 3.8.7 (b89d5959fcde851dcb1c8946a785a163f14e1e29)
Maven home: /opt/maven/apache-maven-3.8.7
Java version: 11.0.18, vendor: Red Hat, Inc., runtime: /usr/lib/jvm/java-11-openjdk-11.0.18.0.10-2.el8_7.x86_64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.18.0-348.12.2.el8_5.x86_64", arch: "amd64", family: "unix"
[root@jenkins bin]# pwd
/opt/maven/apache-maven-3.8.7/bin
[root@jenkins bin]#

[root@jenkins bin]# find / -name jvm
/etc/jvm
/usr/lib/jvm
/usr/share/jvm
[root@jenkins bin]# cd /usr/lib/jvm
[root@jenkins jvm]# ls
java     java-11-openjdk                              java-openjdk  jre-11          jre-11-openjdk-11.0.18.0.10-2.el8_7.x86_64
java-11  java-11-openjdk-11.0.18.0.10-2.el8_7.x86_64  jre           jre-11-openjdk  jre-openjdk
[root@jenkins jvm]# ll
total 0
lrwxrwxrwx 1 root root 26 Jan 28 21:10 java -> /etc/alternatives/java_sdk
lrwxrwxrwx 1 root root 29 Jan 28 21:10 java-11 -> /etc/alternatives/java_sdk_11
lrwxrwxrwx 1 root root 37 Jan 28 21:10 java-11-openjdk -> /etc/alternatives/java_sdk_11_openjdk
drwxr-xr-x 7 root root 97 Jan 28 21:10 java-11-openjdk-11.0.18.0.10-2.el8_7.x86_64
lrwxrwxrwx 1 root root 34 Jan 28 21:10 java-openjdk -> /etc/alternatives/java_sdk_openjdk
lrwxrwxrwx 1 root root 21 Jan 28 21:10 jre -> /etc/alternatives/jre
lrwxrwxrwx 1 root root 24 Jan 28 21:10 jre-11 -> /etc/alternatives/jre_11
lrwxrwxrwx 1 root root 32 Jan 28 21:10 jre-11-openjdk -> /etc/alternatives/jre_11_openjdk
lrwxrwxrwx 1 root root 43 Jan 18 02:44 jre-11-openjdk-11.0.18.0.10-2.el8_7.x86_64 -> java-11-openjdk-11.0.18.0.10-2.el8_7.x86_64
lrwxrwxrwx 1 root root 29 Jan 28 21:10 jre-openjdk -> /etc/alternatives/jre_openjdk
[root@jenkins jvm]#


root@jenkins ~]# cat .bash_profile
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

# User specific environment and startup programs
M2_HOME=/opt/maven
M2=/opt/maven/bin
JAVA_HOME=/usr/lib/jvm/jre-11-openjdk-11.0.18.0.10-2.el8_7.x86_64



PATH=$PATH:$HOME/bin:$JAVA_HOME:$M2_HOME:$M2

export PATH

**issue need to add maven/meven/bin fixed the problem

[root@jenkins ~]# echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
[root@jenkins ~]# source .bash_profile
[root@jenkins ~]# echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin:/root/bin:/usr/lib/jvm/jre-11-openjdk-11.0.18.0.10-2.el8_7.x86_64:/opt/maven:/opt/maven/bin
[root@jenkins ~]#

root@jenkins bin]# cd
[root@jenkins ~]# vi .bash_profile
[root@jenkins ~]# source .bash_profile
[root@jenkins ~]# mvn -v
Apache Maven 3.8.7 (b89d5959fcde851dcb1c8946a785a163f14e1e29)
Maven home: /opt/maven/maven
Java version: 11.0.18, vendor: Red Hat, Inc., runtime: /usr/lib/jvm/java-11-openjdk-11.0.18.0.10-2.el8_7.x86_64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.18.0-348.12.2.el8_5.x86_64", arch: "amd64", family: "unix"
[root@jenkins ~]# echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin:/root/bin:/usr/lib/jvm/jre-11-openjdk-11.0.18.0.10-2.el8_7.x86_64:/opt/maven:/opt/maven/bin:/root/bin:/usr/lib/jvm/jre-11-openjdk-11.0.18.0.10-2.el8_7.x86_64:/opt/maven:/opt/maven/maven/bin
[root@jenkins ~]#

</pre>
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/01.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/02.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/03.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/04.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/05.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/06.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/07.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/08.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/09.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/10.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/11.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/12.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/13.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/14.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/15.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/16.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/17.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/18.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/19.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/20.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/21.png "msahsan@hotmail.com") 
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/22.png "msahsan@hotmail.com")
![Alt text](https://github.com/4msahsan/DevOps/blob/main/png-maven/23.png "msahsan@hotmail.com")
