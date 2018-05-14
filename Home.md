Requisition

Assume that following tools are installed properly in your machine

Environment: Linux Redhat 6.5
1. JDK1.7
2. Hadoop-2.5.0 or above
3. Python 3.6.2

Step 1. Download dataset

http://labs.criteo.com/2014/09/kaggle-contest-dataset-now-available-academic-use/

Step 2. Upload source code

Create project folder
<pre>
cd ~
mkdir FS_FTRL
cd FS_FTRL
mkdir dataset
</pre>

Unzip dataset into ~/FS_FTRL/dataset folder

copy FS_FTRL.py, FTRL.py, mapper.py, reducer.py, train.py to ~/FS_FTRL

Step 3. Run

<pre>
cd ~/FS_FTRL
hadoop  jar ~/hadoop-2.5.0/share/hadoop/tools/lib/hadoop-streaming-2.5.0.jar -mapper mapper.py -reducer reducer.py -input ./dataset/hdfs/train.txt -output ./fs-output
</pre>
