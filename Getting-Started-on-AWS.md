# __WARNING:  This page has been superceded by [Using Elastic MapReduce on AWS](http://edx.readthedocs.io/projects/edx-installing-configuring-and-running/en/latest/insights/elastic_mapreduce.html).__  Please refer instead to that page. 

-----

# Provisioning

In order to start using edx-analytics-pipeline, you will need a [Hadoop](http://hadoop.apache.org/) cluster. The easiest way to obtain one is by using [AWS Elastic MapReduce](http://aws.amazon.com/elasticmapreduce/) since it handles a lot of the operational complexity associated with deploying and using Hadoop.

You can use the tools contained in the [edx-analytics-configuration](https://github.com/edx/edx-analytics-configuration) repository to make deploying an EMR cluster even easier. Before you do, however, you will need to ensure you have the following setup in your AWS account:

* An IAM user who can deploy EMR clusters and fully run the ec2.py [ansible](http://www.ansible.com/home) inventory script
* A VPC with at least one public subnet
* An IAM role for the nodes in the Hadoop cluster. This role will be used to access resources in S3 and perform all AWS actions on the cluster.
* An EC2 instance deployed into the VPC that can connect to machines in the public subnet or a VPN connection to the VPC that allows direct communication with the machines in the public subnet via private IP address.

Once all of that is setup, you can start using the scripts contained in edx-analytics-configuration.

1. Either connect to the VPN that is connected to your VPC, or SSH into the EC2 instance within your VPC that can connect to machines in the public subnet via their private IP address.
2. Setup edx-analytics-configuration.
   ```
   $ git clone https://github.com/edx/edx-analytics-configuration
   $ cd edx-analytics-configuration
   $ mkvirtualenv anconf
   ```

3. Provision a cluster:

   ```
   $ cat my_cluster_spec.yml
   {
     name: <CLUSTER_NAME>,
     keypair_name: <AWS_KEYPAIR_NAME>,
     role: <IAM_ROLE_FOR_CLUSTER>,
     task_instance_num: <NUM_INSTANCES>,
     task_instance_type: m1.medium,
     task_instance_bid: 0.03,
     core_instance_num: 1,
     core_instance_type: m1.medium,
     master_instance_type: m1.medium,
     vpc_subnet_id: <VPC_PUBLIC_SUBNET>,
     log_uri: "s3://<S3_LOG_BUCKET>",
     bootstrap_actions: {
       security: {
         path: "s3://<S3_LIB_BUCKET>/security.sh"
       },
       jobtrackerconfig: {
         path: "s3://elasticmapreduce/bootstrap-actions/configure-hadoop",
         args: [-m, "mapred.jobtracker.completeuserjobs.maximum=5", -m, "mapred.job.tracker.retiredjobs.cache.size=50", -m, "mapred.job.shuffle.input.buffer.percent=0.20"]
       }
     },
     steps: [
       { type: hive_install },
       {
         type: script,
         name: Install Sqoop,
         step_args: [ "s3://<S3_LIB_BUCKET>/install-sqoop", "s3://<S3_LIB_BUCKET>" ]
       }
     ],
     user_info: [
       { name: <GITHUB_USERNAME>, github: true, type: admin },
     ]
   }
   $ export EXTRA_VARS="@my_cluster_spec.yml"
   $ make provision.emr
   ```
   
   **Note**: The "install-sqoop" and "security.sh" scripts can be found in edx-analytics-configuration and should be uploaded to some S3 bucket that can be read by the IAM_ROLE_FOR_CLUSTER role.
   
   The output should look like:
   ```
   pip install -q -r requirements.txt
   ansible-playbook --connection local -i 'localhost,' batch/provision.yml -e "$EXTRA_VARS"
   
   PLAY [Provision cluster] ****************************************************** 
   
   TASK: [provision EMR cluster] ************************************************* 
   changed: [localhost]
   
   TASK: [add master to group] *************************************************** 
   ok: [localhost]
   
   TASK: [display master IP address] ********************************************* 
   ok: [localhost] => {
       "msg": "10.X.X.X"
   }
   
   TASK: [display job flow ID] *************************************************** 
   ok: [localhost] => {
       "msg": "j-XXXXXXXXXXX"
   }
   
   PLAY [Configure SSH access to cluster] **************************************** 
   
   TASK: [user | debug var=user_info] ******************************************** 
   ok: [10.X.X.X] => {
       "item": "", 
       "user_info": [
           {
               "github": true, 
               "name": "<GITHUB_USERNAME>", 
               "type": "admin"
           }
       ]
   }
   
   TASK: [user | create the edxadmin group] ************************************** 
   changed: [10.X.X.X]
   
   TASK: [user | ensure sudoers.d is read] *************************************** 
   changed: [10.X.X.X]
   
   TASK: [user | grant full sudo access to the edxadmin group] ******************* 
   changed: [10.X.X.X]
   
   TASK: [user | create the users] *********************************************** 
   changed: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | create .ssh directory] ****************************************** 
   changed: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | assign admin role to admin users] ******************************* 
   changed: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | copy github key[s] to .ssh/authorized_keys2] ******************** 
   changed: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | copy additional authorized keys] ******************************** 
   skipping: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | create bashrc file for normal users] **************************** 
   changed: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | create .profile for all users] ********************************** 
   changed: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | modify shell for restricted users] ****************************** 
   skipping: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | create bashrc file for restricted users] ************************ 
   skipping: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | create sudoers file from template] ****************************** 
   changed: [10.X.X.X]
   
   TASK: [user | change home directory ownership to root for restricted users] *** 
   skipping: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | create ~/bin directory] ***************************************** 
   skipping: [10.X.X.X] => (item={'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'})
   
   TASK: [user | create allowed command links] *********************************** 
   skipping: [10.X.X.X] => (item=[{'github': True, 'type': 'admin', 'name': '<GITHUB_USERNAME>'}, '/usr/bin/sudo'])
   
   PLAY RECAP ******************************************************************** 
   10.X.X.X                 : ok=17   changed=11   unreachable=0    failed=0   
   localhost                  : ok=4    changed=1    unreachable=0    failed=0   
   
   Finished: SUCCESS
   ```
   
4. Ensure you can SSH into the master node of the cluster.
   ```
   ssh-add /path/to/github_private_key
   ssh <GITHUB_USERNAME>@10.X.X.X
   ```
   
5. Prepare edx-analytics-pipeline:
   ```
   git clone https://github.com/edx/edx-analytics-pipeline.git
   cd edx-analytics-pipeline
   mkvirtualenv anpipe
   make install
   ```
   
6. Run "remote-task"
   ```
   remote-task --job-flow-name <CLUSTER_NAME> --user <GITHUB_USERNAME>...
   ```