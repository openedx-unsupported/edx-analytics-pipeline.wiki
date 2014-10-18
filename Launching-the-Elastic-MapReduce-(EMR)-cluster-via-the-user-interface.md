At Stanford we chose to launch a long-running EMR Hadoop cluster that we size up and size down as needed.  Note that edX launches fresh clusters for every run, using the custom ansible module found in the [Analytics configuration(https://github.com/edx/edx-analytics-configuration) repo.

Launching the cluster can be done via the AWS Web interface (Console), under the ElasticMapReduce service.

Since none of this is that secret, I'll just post screenshots of how we configure our cluster from the web console:

![EMR Console Part 1](https://s3-us-west-1.amazonaws.com/stanford-openedx-public/Screen+Shot+2014-10-17+at+8.44.56+PM.png)


![EMR Console Part 2](https://s3-us-west-1.amazonaws.com/stanford-openedx-public/Screen+Shot+2014-10-17+at+8.45.31+PM.png)

![EMR Console Part 3](https://s3-us-west-1.amazonaws.com/stanford-openedx-public/Screen+Shot+2014-10-17+at+8.45.58+PM.png)

![EMR Console Part 4](https://s3-us-west-1.amazonaws.com/stanford-openedx-public/Screen+Shot+2014-10-17+at+8.46.24+PM.png)

![EMR Console Part 5](https://s3-us-west-1.amazonaws.com/stanford-openedx-public/Screen+Shot+2014-10-17+at+8.46.35+PM.png)

### What is this EC2 Instance Profile "emr"?

You may have noticed the "emr" EC2 Instance Profile that cluster instances are launched with.  This is configured within the IAM service.

![Creating EC2 Instance Profile "emr"](https://s3-us-west-1.amazonaws.com/stanford-openedx-public/Screen+Shot+2014-10-17+at+9.05.30+PM.png)

For easy of copy-paste
```
{
  "Statement": [
    {
      "Action": [
        "cloudwatch:*",
        "dynamodb:*",
        "ec2:Describe*",
        "elasticmapreduce:Describe*",
        "rds:Describe*",
        "s3:*",
        "sdb:*",
        "sns:*",
        "sqs:*"
      ],
      "Effect": "Allow",
      "Resource": [
        "*"
         ]
}
]
}
```

### Configure Hadoop

The `mapred.max.map.failures.percent=10` configuration for Hadoop says that 10% of map jobs are allowed to fail, before the map-reduce job itself is considered failing.  That's probably a bit too lenient, so feel free to tune that.  The other arguments are there, I believe, to control memory leaks from the Hadoop task tracker web page.

### Installing Sqoop

Some of the tasks run by the analytics pipeline use [Apache Sqoop](http://sqoop.apache.org/) to import data from the edx-platform MySQL database into flat files (tab separated text files, I believe) on S3, so that the data can cross-referenced with logfile data.  So, Apache Sqoop needs to be installed on the Hadoop Cluster.

WRT the the "Custom Action" that installs Sqoop, 

The contents of `s3://.../install-sqoop` is available in the [edx-analytics-configuration repo](https://github.com/edx/edx-analytics-configuration/blob/master/batch/bootstrap/install-sqoop).

The current edition as of this writing is:
```bash
#!/bin/bash

APACHE_MIRROR=www.carfab.com
HADOOP_VERSION=1.0.0
BASE_PATH=$1

SQOOP_VERSION=1.4.5
SQOOP_RELEASE=sqoop-$SQOOP_VERSION.bin__hadoop-$HADOOP_VERSION
SQOOP_RELEASE_FILENAME=$SQOOP_RELEASE.tar.gz
SQOOP_HOME=/usr/lib/sqoop
SQOOP_LIB=$SQOOP_HOME/lib

MYSQL_CONNECTOR_RELEASE=mysql-connector-java-5.1.31
MYSQL_CONNECTOR_FILENAME=$MYSQL_CONNECTOR_RELEASE.tar.gz
MYSQL_CONNECTOR_S3_URL=$BASE_PATH/$MYSQL_CONNECTOR_FILENAME

wget http://$APACHE_MIRROR/apachesoftware/sqoop/$SQOOP_VERSION/$SQOOP_RELEASE_FILENAME
tar -xzf $SQOOP_RELEASE_FILENAME
sudo mv $SQOOP_RELEASE $SQOOP_HOME
hadoop dfs -get $MYSQL_CONNECTOR_S3_URL ./$MYSQL_CONNECTOR_FILENAME
tar -xzf $MYSQL_CONNECTOR_FILENAME
mkdir -p $SQOOP_LIB
cp $MYSQL_CONNECTOR_RELEASE/$MYSQL_CONNECTOR_RELEASE-bin.jar $SQOOP_LIB/
sudo ln -s /usr/lib/sqoop/bin/sqoop /usr/bin/sqoop
```

The argument of the install sqoop action is simply the location of an s3 "folder" containing the file `mysql-connector-java-5.1.31.tar.gz`.

### Machine size and important note

We find that running with a cluster of m1.medium machines does an adequate job of completing the jobs at a sensible cost.  Also, note that we are creating 1 each of **Master**, **Core**, and **Task** nodes.  We found it important to specify 1 **Task** node when creating the cluster, as this allows you to later size down the number of task instances to 0 but also size it back up as desired.  We had some trouble sizing up the number of task instances in clusters launched without them to start.