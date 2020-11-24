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
# Hadoop-related environment variables
export HADOOP_HOME=/usr/local/hadoop
# Add Hadoop bin/ directory to PATH
export PATH= $PATH:$HADOOP_HOME/bin
```