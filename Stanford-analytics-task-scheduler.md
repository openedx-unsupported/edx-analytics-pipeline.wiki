## Background

The analytics tasks are batch jobs that ingest lots of data (>GB) from the tracking logs and the edx-platform database.  As such, they can take hours to run, so a scheduler is needed to kick off the jobs to generate fresh data.  At Stanford, we use Jenkins for this, because 1) it provides a UI for running parameterized shell scripts 2) it offers a scheduler 3) it offers OAuth authentication against GitHub, which is how we do our authentication.

The tasks themselves are basically shell scripts that wrap the "remote-task" command line script that gets installed by this repo (see steps below).  The wrapping takes care of things like loading the correct credentials and correctly sizing the Hadoop clusters.

## (Preamble) Setting up Jenkins on AWS
* Install an AMI with Ubuntu 14.04LTS (or 12.04LTS)
* `sudo apt-get install jenkins`
* Load the Web UI of Jenkins (http://<yourhostname:8080)
* Install the GitHub OAuth plugin (Manage Jenkins -> Manage plugins)
* Setup the Jenkins security to use github (Manage Jenkins -> Configure Global Security)

## Installing the edx-analytics-pipeline repo on Jenkins

The edx-analytics-pipeline contains both the luigi task code that run on the hadoop cluster, _and_ the distribution code (using ansible) that installs the task code on the cluster machines.  (Self-replicating code!)

So, all one needs to do to bootstrap the repo is to install it on the Jenkins box.  I decided to do this by hand at Stanford, with something like the following set of commands on the Jenkins box:

```sh
mkdir /edx
mkdir /edx/app
mkdir /edx/app/edx-analytics-pipeline
cd /edx/app/edx-analytics-pipeline
sudo chown jenkins:jenkins /edx/app/edx-analytics-pipeline
sudo su jenkins # make everything else owned by jenkins
virtualenv venv
. venv/bin/activate
git clone https://github.com/edx/edx-analytics-pipeline.git
cd edx-analytics-pipeline
make install
launch-task # This is just to test that make install worked.  It should error but print out a bunch of task names.
```
## Install supporting software/credentials on Jenkins

Because of the way we manage upsizing/downsize the Hadoop cluster, we also need to install the AWS ElasticMapReduce command line tool on the Jenkins instance.  We install this in the home directory for `jenkins` as the jenkins user (`sudo su jenkins`).  We followed the instructions from http://docs.aws.amazon.com/ElasticMapReduce/latest/DeveloperGuide/emr-cli-install.html

Note:  You'll need to install `rvm` and the correct version of Ruby (1.8.7-p374).

## Adding Tasks
We currently run 4 periodic tasks for Stanford, covering the answer distribution report, course enrollment, course demographics, and user activity.

Each task is created with "New Task" -> "Freestyle Project"

## Override.cfg
Some of the task configuration parameters get passed via their own command-line flag, others get put together into an `override.cfg` file (whose location is specified in the `--override-config` command line argument.  Here's the `override.cfg` that Stanford uses:

```
[database-export]
database = analytics
credentials = s3://<secrets bucket>/analytics-db-data1-creds

[database-import]
database = edxprod
destination = s3://<bucket for intermediate hadoop products>/intermediate/database-import
credentials = s3://<secrets bucket>/edxapp_prod_ro_mysql_creds

[event-logs]
expand_interval = 2 days
pattern = .*tracking.log-(?P<date>[0-9]+).*
source = s3://<bucket to where all tracking logs are synched>/tracking/

[hive]
warehouse_path = s3://<bucket for intermediate hadoop products>/warehouse/hive/

[manifest]
path = s3://<bucket for intermediate hadoop products>/user-activity-file-manifests/manifest
lib_jar = s3://<secrets bucket>/oddjob-1.0.1-standalone-modified.jar
input_format = oddjob.ManifestTextInputFormat

[enrollments]
blacklist_date = 2001-01-01
blacklist_path = s3://<bucket for intermediate hadoop products>/enrollments-blacklist/  # this file is empty

[answer-distribution]
valid_response_types = customresponse,choiceresponse,optionresponse,multiplechoiceresponse,numericalresponse,stringresponse,formularesponse
```

## Answer Distribution Task:

This one is run daily.  I'll just reflect the shell we use and make comment regarding it inline.  Note that this one script runs 2 tasks, `AnswerDistributionToMySQLTaskWorkflow` and `AnswerDistributionOneFilePerCourseTask`.  Since the 2 share intermediate products, the second task runs in much less time than the first.

### Parameters

* **JOB_FLOW_ID**: Job Flow Id for remote-task from EMR	
* **TASK_GROUP_ID**: group identifier for the EMR Task instances.  You can get this value from the emr command line tool
* **NUM_TASK_INSTANCES**: Number of m1.medium task instances to use	
* **BRANCH**: analytics tasks branch (default: origin/release)
* **TASK_NAME**: name of this task run (default: daily)
* **OUTPUT_ROOT**: The s3 bucket path where the answer dist csvs end up (which should be the same place that the edx-platform grade reports are configured to be stored, as well)
* **NUM_REDUCE_TASKS**: Should be about NUM_TASK_INSTANCES+1	
* **MANIFEST_FILE**: Manifest file (a location to store the generated list of tracking log files to be included). Used to overcome hadoop limitation on number of files passed on command line.	
* **MYSQL_CREDS**: s3 location for mysql creds for prod-data RDS MySQL

### Script
```sh
now=$(date +%s)
src=s3://<your bucket>/tracking/
dest=s3://<your bucket>/intermediate/answer_dist/$now
export PYTHONUNBUFFERED=1

. /edx/app/edx-analytics-pipeline/venv/bin/activate

# Activate the correct ruby
. $(/var/lib/jenkins/.rvm/bin/rvm 1.8.7-p374 do rvm env --path)

# size-up task cluster
/var/lib/jenkins/elastic-mapreduce-cli/elastic-mapreduce \ 
  --jobflow $JOB_FLOW_ID \
  --modify-instance-group $TASK_GROUP_ID \
  --instance-count $NUM_TASK_INSTANCES

# remove intermediate artifacts so luigi runs
/edx/app/edx-analytics-pipeline/venv/bin/pip install awscli
aws s3 rm --recursive $dest || true
aws s3 rm $MANIFEST_FILE || true

# add ssh credentials to allow login
eval `/usr/bin/ssh-agent -s`
/usr/bin/ssh-add /var/lib/jenkins/.ssh/id_rsa  # You need to add an ssh-key that allows you to login to the hadoop master instance (as user `hadoop`)

remote-task AnswerDistributionToMySQLTaskWorkflow \
  --job-flow-id $JOB_FLOW_ID \
  --log-path $WORKSPACE/build0/ \
  --wait \
  --branch $BRANCH \ 
  --remote-name jenkins \ 
  --local-scheduler \ 
  --src $src --dest $dest \
  --include '*tracking.log-2014*' \
  --name $TASK_NAME \
  --n-reduce-tasks $NUM_REDUCE_TASKS \
  --user hadoop \
  --manifest $MANIFEST_FILE \
  --base-input-format "oddjob.ManifestTextInputFormat" \
  --lib-jar "s3://<some bucket of yours>/oddjob-1.0.1-standalone-modified.jar" \
  --credentials $MYSQL_CREDS \
  --override-config /edx/app/edx-analytics-pipeline/edx-analytics-pipeline/override.cfg


echo '====== Luigi Output AnswerDistributionToMySQLTaskWorkflow ======='
cat $WORKSPACE/build0/stdout || true

echo '====== Luigi Error AnswerDistributionToMySQLTaskWorkflow ======='
cat $WORKSPACE/build0/stderr || true

echo '====== edx_analytics.log AnswerDistributionToMySQLTaskWorkflow ======'
cat $WORKSPACE/build0/edx_analytics.log || true



remote-task AnswerDistributionOneFilePerCourseTask \
  --job-flow-id $JOB_FLOW_ID \
  --log-path $WORKSPACE/build1/ \
  --wait \
  --branch $BRANCH \
  --remote-name jenkins \
  --local-scheduler \
  --src $src \
  --dest $dest \
  --include '*tracking.log-2014*' \
  --name $TASK_NAME \
  --output-root $OUTPUT_ROOT \
  --n-reduce-tasks $NUM_REDUCE_TASKS \ 
  --user hadoop  \
  --manifest $MANIFEST_FILE \
  --base-input-format "oddjob.ManifestTextInputFormat" \
  --lib-jar "s3://<some bucket of yours>/oddjob-1.0.1-standalone-modified.jar" \
  --override-config /edx/app/edx-analytics-pipeline/edx-analytics-pipeline/override.cfg

# stop the ssh agent
/usr/bin/ssh-agent -k

# size-down task cluster
/var/lib/jenkins/elastic-mapreduce-cli/elastic-mapreduce \
  --jobflow $JOB_FLOW_ID \
  --modify-instance-group $TASK_GROUP_ID \
  --instance-count 0


echo '====== Luigi Output AnswerDistributionOneFilePerCourseTask ======='
cat $WORKSPACE/build1/stdout || true

echo '====== Luigi Error AnswerDistributionOneFilePerCourseTask ======='
cat $WORKSPACE/build1/stderr || true

echo '====== edx_analytics.log AnswerDistributionOneFilePerCourseTask ======'
cat $WORKSPACE/build1/edx_analytics.log || true
```