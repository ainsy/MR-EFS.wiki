# Preparation
## 1. Create linux account: hadoop
<pre>
[root@baron ~]# useradd hadoop
[root@baron ~]# passwd hadoop
su hadoop
cd ~
</pre>

## 2. jdk1.7
<pre>
java -version
</pre>

## 3. ant1.9
<pre>
[hadoop@baron ~]$ ant -version
Apache Ant version 1.7.1 compiled on April 26 2010
</pre>

## 4. hadoop2.5.0
Reference:
[Hadoop 2.5.2 Single node setup guide](https://hadoop.apache.org/docs/r2.5.2/hadoop-project-dist/hadoop-common/SingleCluster.html)

Download binary from: [Hadoop 2.5.0](https://archive.apache.org/dist/hadoop/core/hadoop-2.5.0/)
