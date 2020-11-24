WikiMiner use [Wikipediaminer toolkit](https://github.com/dnmilne/wikipediaminer) to work. This tool is older, so you need to use Hadoop v1.2.0 for everything to work properly.

If the follow steps don't work, you can try steps from [oficial hadoop docs](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html), or you can try [this tutorial](https://tasdikrahman.me/2015/09/10/Install-Hadoop-1.0.3-Single-Node-on-Ubuntu-14.04.2/).

# Configure Hadoop User

2. Create a dedicated Hadoop system user.
```bash
$ sudo addgroup hadoop_group
$ sudo adduser --ingroup hadoop_group hadoop_user
$ sudo adduser hadoop_user sudo
```
2. Configure SSH for hadoop user.
```bash
$ su – hadoop_user
$ ssh-keygen -t rsa -P ""
```
4. Enable SSH access to your local machine with the new ssh key.
```bash
$ cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys
```
5. Check if ssh is working
```bash
$ ssh localhost
```

# Configure Hadoop
1. Switch to your hadoop user.
```bash
$ su - hadoop_user
```
2. You can find hadoop v1.2.0 in the utils/ folder.
3. Setup environment variables for Hadoop by adding this to .bashrc file. Change HADOOP_HOME value accordingly to your path.
```bash
export HADOOP_HOME=/usr/local/hadoop
export PATH= $PATH:$HADOOP_HOME/bin
```
4. Change the file conf/hadoop-env.sh on the line that export HAVA_HOME accordingly to the java path on your computer.
```bash
# export JAVA_HOME=/usr/lib/j2sdk1.5-sun
```
5. Create a tmp folder for Hadoop
```bash
$ sudo mkdir -p /app/hadoop/tmp
$ sudo chown hduser:hadoop /app/hadoop/tmp
$ sudo chmod 750 /app/hadoop/tmp
```
6. In the conf/ folder, edit the following files (paste between tag <configuration>).
**core-site.xml**
```bash
<property>
    <name>hadoop.tmp.dir</name>
    <value>/app/hadoop/tmp</value>
    <description>A base for other temporary directories.</description>
</property>

<property>
    <name>fs.default.name</name>
    <value>hdfs://localhost:54310</value>
    <description>The name of the default file system.  A URI whose
    scheme and authority determine the FileSystem implementation.  The
    uri's scheme determines the config property (fs.SCHEME.impl) naming
    the FileSystem implementation class.  The uri's authority is used to
    determine the host, port, etc. for a filesystem.</description>
</property>
```

**mapred-site.xml**
```bash
<property>
<name>mapred.job.tracker</name>
    <value>localhost:54311</value>
    <description>The host and port that the MapReduce job tracker runs
    at.  If "local", then jobs are run in-process as a single map
    and reduce task.
    </description>
</property>
```

**hdfs-site.xml**
```bash
<property>
    <name>dfs.replication</name>
    <value>1</value>
    <description>Default block replication.
    The actual number of replications can be specified when the file is created.
    The default is used if replication is not specified in create time.
    </description>
</property>
```
7. Format HDFS file (run this command only once). Change the path accordingly to the hadoop path on your computer.
```bash
$ /usr/local/hadoop/bin/hadoop namenode –format
```

# Starting single-node cluster
1. Before start, give required permissions to the directory.
```bash
$ sudo chmod -R 777 /usr/local/hadoop
```
2. Start hadoop.
```bash
$ /usr/local/hadoop/bin/start-all.sh
```
3. To stop hadoop.
```bash
$ /usr/local/hadoop/bin/stop-all.sh
```