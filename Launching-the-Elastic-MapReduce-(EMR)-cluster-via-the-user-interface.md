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

![Creating EC2 Instance Profile "emr"]()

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
