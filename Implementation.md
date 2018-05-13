# Preparation
## 1. Create linux account: hadoop
<pre>
[root@baron ~]# useradd hadoop
[root@baron ~]# passwd hadoop
su hadoop
cd ~
</pre>

## 2. JDK1.8 installation
<pre>
Installation of the 64-bit JDK on Linux Platforms

This procedure installs the Java Development Kit (JDK) for 64-bit Linux, using an archive binary file (.tar.gz).

These instructions use the following file:
jdk-8uversion-linux-x64.tar.gz


1.Download the file.

Before the file can be downloaded, you must accept the license agreement. The archive binary can be installed by anyone (not only root users), in any location that you can write to. However, only the root user can install the JDK into the system location.


2.Change directory to the location where you would like the JDK to be installed, then move the .tar.gz archive binary to the current directory.


3.Unpack the tarball and install the JDK.
% tar zxvf jdk-8uversion-linux-x64.tar.gz


The Java Development Kit files are installed in a directory called jdk1.8.0_version in the current directory.


4.Delete the .tar.gz file if you want to save disk space.

</pre>

## 3. ANT1.9
<pre>
[hadoop@baron ~]$ ant -version
Apache Ant version 1.7.1 compiled on April 26 2010
</pre>

## 4. Hadoop2.5.0
Reference:
[Hadoop 2.5.2 Single node setup guide](https://hadoop.apache.org/docs/r2.5.2/hadoop-project-dist/hadoop-common/SingleCluster.html)

Download binary from: [Hadoop 2.5.0](https://archive.apache.org/dist/hadoop/core/hadoop-2.5.0/)

Change hadoop-env.sh
<pre>
[hadoop@baron ~]$ tar zxvf download/hadoop-2.5.0.tar.gz

Unpack the downloaded Hadoop distribution. In the distribution, edit the file etc/hadoop/hadoop-env.sh to define some parameters as follows:

vi /home/hadoop/hadoop-2.5.0/etc/hadoop/hadoop-env.sh

  # set to the root of your Java installation
  export JAVA_HOME=/home/hadoop/jdk/jdk1.8.0_162

  # Assuming your installation directory is /usr/local/hadoop
  export HADOOP_PREFIX=/home/hadoop/hadoop-2.5.0/

Try the following command:

  $ bin/hadoop

This will display the usage documentation for the hadoop script.

[hadoop@baron bin]$ ./hadoop version
Hadoop 2.5.0
Subversion http://svn.apache.org/repos/asf/hadoop/common -r 1616291
Compiled by jenkins on 2014-08-06T17:31Z
Compiled with protoc 2.5.0
From source with checksum 423dcd5a752eddd8e45ead6fd5ff9a24
This command was run using /home/hadoop/hadoop-2.5.0/share/hadoop/common/hadoop-common-2.5.0.jar


Now you are ready to start your Hadoop cluster in one of the three supported modes:
•Local (Standalone) Mode
•Pseudo-Distributed Mode
•Fully-Distributed Mode

</pre>

Setup environment variables so that you can run Hadoop everywhere
<pre>
export HADOOP_HOME=/home/hadoop/hadoop-2.5.0
export PATH=$PATH:$HADOOP_HOME/bin

source ~/.bashrc
</pre>

## 5. Download project MR-EFS
<pre>
[hadoop@baron MR-EFS-master]$ pwd
/home/hadoop/AI_PROJ/MR-EFS-master
[hadoop@baron MR-EFS-master]$ ls
bin  build.xml  datasets  lib  Model.jar  README.md  src
</pre>

To run the project, please refer:[https://github.com/ainsy/MR-EFS/blob/master/README.md](README.md)

## 6. Run the project
Environment variables
<pre>
export HADOOP_HOME=/home/hadoop/hadoop-2.5.0
export PATH=$PATH:$HADOOP_HOME/bin
source ~/.bashrc
</pre>

Login as hadoop
<pre>
cd ~/AI_PROJ/MR-EFS-master
</pre>

Create descriptor
<pre>
rm -rf ~/AI_PROJ/MR-EFS-master/datasets/page-blocks-5-fold/page-blocks.info
hadoop jar Model.jar org.apache.mahout.classifier.df.tools.Describe -p  datasets/page-blocks-5-fold/page-blocks-5-3tra.data  -f  datasets/page-blocks-5-fold/page-blocks.info -d  10 N L
</pre>

Do feature selection
<pre>
rm -rf ~/AI_PROJ/MR-EFS-master/output-FS-pageblocks
cd ~/AI_PROJ/MR-EFS-master
hadoop jar Model.jar org.apache.mahout.classifier.feature_selection.mapreduce.FeatureSelectionModel -Dmapred.max.split.size=55411 -d datasets/page-blocks-5-fold/page-blocks-5-3tra.data  -he datasets/page-blocks-5-fold/page-blocks.header  -ds datasets/page-blocks-5-fold/page-blocks.info  -o output-FS-pageblocks
</pre>

Construct new dataset for classification
<pre>
rm -rf ~/AI_PROJ/MR-EFS-master/output-FSconstructor
hadoop jar Model.jar org.apache.mahout.classifier.feature_selection.mapreduce.FSconstructor -i datasets/page-blocks-5-fold/page-blocks-5-2tra.data -fs output-FS-pageblocks/seleccionadas.txt -ds datasets/page-blocks-5-fold/page-blocks.info -he datasets/page-blocks-5-fold/page-blocks.header -o output-FSconstructor
</pre>