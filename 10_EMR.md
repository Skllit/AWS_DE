EMR - elastic map reduce
      process large amount of data using frameworks like hadoop,spark..

has cluster == collection of machines (master machine + worker machine)nodes

Parallel execution

we can pyspark jobs,sql,hivequeries in the EMR

Distributed processing


machines are EC2 instances
cluster of group of instances


workflow

1. master starts the sparkdriver
2. read from s3
3. split
4. send to workers
5. process in parallel
6. results combined
7. output is shown

types of EMR

1. EMR on EC2  - we manage
2. EMR serverless - aws manages
3. EMR on EKS - runs on kubernetes


--------------------------------------------------------------------------------
Practical
--------------------------------------------------------------------------------

setup--
EMR
   -->create cluster-->name-->emr release-->appbundle-->needed sw-->os -->linux-->cluster config-->
   primary-->instance type-->
   core-->same
   task--> same
   EBS root volume-->default
   network-->default
   manual termination of cluster 1 hour
   keypair-->create-->.ppk-->create
   IAM role-->create or existing-->
   security group-->default
   create instance profile
   all s3  write access
   create cluster

   to connect we need to allow our ip so
   cluster-->instance hardware-->primary-->EC2 instance id-->click-->select the instace-->security-->security groups-->inboundrules-->edit-->add-->ssh-->myip-->saverules



   select cluster-->connect primary using ssh-->putty-->install-->open-->hostname-->ssh-->auth-->credential-->provatekey-->keypair-->open


   --------------------------------------------------------------------------------
   ATTACH notebook

   EMR-->emr studio-->create-->custom-->name-->s3 location for workspace-->IAmrole-->workspace name-->IAM-->network-->vpc-->subnets-->Trick(Emr-->cluster-->subnets)use the same as cluster-->create  attach policy properly to IAM role
   Launch workspace-->studio-->url-->workspcr-->jupytar lap-->attach cluster-->emr compute on left side-->emr on ec2-->select cluster-->attach

   
