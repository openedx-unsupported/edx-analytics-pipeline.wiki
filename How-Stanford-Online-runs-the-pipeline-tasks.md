# Broad Steps

### Setup a new AWS VPC (This step is optional, so you don't have to follow along if you don't want to).
Stanford is running an entire AWS VPC devoted to analytics, which hosts:
  - the analytics report, API application, and dashboard application databases, 
  - the ElasticMapReduce cluster, 
  - the task scheduler (which we use Jenkins for), 
  - the API servers, and 
  - the dashboard app servers.

Our data VPC also has a peering connection to our prod VPC, so that the EMR cluster machines can get access to our production RDS read-replica, needed for some of the analytics tasks.

### Launch a ElasticMapReduce (EMR) Cluster.

Stanford keeps a long running cluster around (1 m3.medium master node and 1 m3.medium core node) and sizes up/down the number of task instances with each task run.  This is somewhat different than edx.org, which provisions a new EMR clusters (see https://github.com/edx/edx-analytics-configuration/blob/master/automation/run-automated-task.sh) with every task run.  See the specific article for more details.

### Setup the analytics report, API application and dashboard application MySQL databases.

It's pretty much standard RDS, but make sure your RDS security groups for the reports database (written to by the code in edx-analytics-pipeline and read by the code in edx-analytics-data-api) allow access by all the master and slave cluster machines (there are Security Groups associated with EMR-Master and EMR-Slave that were created for us when we launched an EMR cluster), and all the data api servers.  The data API and dashboard (edx-analytics-dashboard) django apps also need databases to function, and we just use the same DB server for these 3 databases.

### Setup the tasks scheduler

The reports db is filled periodically by the luigi tasks, so a scheduler is needed.  We set up a Jenkins box because it provides a nice interface to allows us to schedule jobs periodically (and to view the console output) but also run them on demand.  We did a vanilla `sudo apt-get install jenkins` on a Ubuntu server.  However, the edx-analytics-pipeline needs to be checked out and installed on this jenkins box, because the executable python script `remote-task` supplied by the install is what kicks off the luigi tasks on the EMR cluster.