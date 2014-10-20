### Background

The analytics tasks are batch jobs that ingest lots of data (>GB) from the tracking logs and the edx-platform database.  As such, they can take hours to run, so a scheduler is needed to kick off the jobs to generate fresh data.  At Stanford, we use Jenkins for this, because 1) it provides a UI for running parameterized shell scripts 2) it offers a scheduler 3) it offers OAuth authentication against GitHub, which is how we do our authentication.

The tasks themselves are basically shell scripts that wrap the "remote-task" command line script that gets installed by this repo (see steps below).  The wrapping takes care of things like loading the correct credentials and correctly sizing the Hadoop clusters.

### (Preamble) Setting up Jenkins on AWS
* Install an AMI with Ubuntu 14.04LTS (or 12.04LTS)
* `sudo apt-get install jenkins`
* Load the Web UI of Jenkins (http://<yourhostname:8080)
* Install the GitHub OAuth plugin (Manage Jenkins -> Manage plugins)
* Setup the Jenkins security to use github (Manage Jenkins -> Configure Global Security)

### Installing the edx-analytics-pipeline repo on Jenkins

The edx-analytics-pipeline contains both the luigi task code that run on the hadoop cluster, _and_ the distribution code (using ansible) that installs the task code on the cluster machines.  (The self-replication kind of reminds me of a virus =).  That's obviously a joke!  The code is the furthest thing from harmful!)

So, all one needs to do to bootstrap the repo is to install it on the Jenkins box.  I decided to do this by hand at Stanford, with something like the following set of commands on the Jenkins box:

```sh
mkdir /edx
mkdir /edx/app
mkdir /edx/app/edx-analytics-pipeline
cd /edx/app/edx-analytics-pipeline
sudo chown jenkins:jenkins /edx/app/edx-analytics-pipeline
sudo su jenkins # make everything else owned by jenkins
virtualenv venv
git checkout https://github.com/edx/edx-analytics-pipeline.git
cd edx-analytics-pipeline
make install
```

### Adding Tasks
We currently run 4 periodic tasks for Stanford, covering the answer distribution report, course enrollment, course demographics, and user activity.

Each task is created with "New Task" -> "Freestyle Project"

### Answer Distribution Task:
This one is run daily.  I'll just reflect the 

