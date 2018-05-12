# Preparation
## 1. Create linux account: hadoop
<pre>
[root@baron ~]# useradd hadoop
[root@baron ~]# passwd hadoop
su hadoop
cd ~
</pre>

## 2. JDK1.7
<pre>
java -version
</pre>

## 3. ANT1.9
<pre>
[hadoop@baron ~]$ ant -version
Apache Ant version 1.7.1 compiled on April 26 2010
</pre>

## 4. hadoop2.5.0
Reference:
[Hadoop 2.5.2 Single node setup guide](https://hadoop.apache.org/docs/r2.5.2/hadoop-project-dist/hadoop-common/SingleCluster.html)

Download binary from: [Hadoop 2.5.0](https://archive.apache.org/dist/hadoop/core/hadoop-2.5.0/)

<pre>
[hadoop@baron ~]$ tar zxvf download/hadoop-2.5.0.tar.gz

Unpack the downloaded Hadoop distribution. In the distribution, edit the file etc/hadoop/hadoop-env.sh to define some parameters as follows:

  # set to the root of your Java installation
  export JAVA_HOME=/usr/java/latest

  # Assuming your installation directory is /usr/local/hadoop
  export HADOOP_PREFIX=/usr/local/hadoop

Try the following command:

  $ bin/hadoop

This will display the usage documentation for the hadoop script.

Now you are ready to start your Hadoop cluster in one of the three supported modes:
•Local (Standalone) Mode
•Pseudo-Distributed Mode
•Fully-Distributed Mode

</pre>