AWS LAMBDA - serverless compute service 
             trigger events
             runs code automactically
serverless- we dont manage serever but aws manage the server
            we just code

lambda fucnction - stateless piece of code in py,js,java...,execute in short time

lambda runs in container,has limited cpu and memory ,temp storage

lambda runs only when events happen,triggered ,can be scheduled

uses
s3 file processing
DE orchestration - not big etl,but can start glue which has ETL
automation jobs -clean move logics
monitor and alerts

for big Processing dont use this use  emr,glue,redshift...

has limited run duration of 15 min so cant do big jobs
--------------------------------------------------------------------------------
Practical
--------------------------------------------------------------------------------
1. Lambda
2. create function-->blueprint-->funname-->python-->create new role with lambda permissiom-->
   code editor will be displayed-->in configuration -->role -->attch policies if needed-->monitor -->u can monitior the code -->code editor-->depoly-->test

   Trigger
   upload to S3-->trigger--> transform and send to --->s3

   a.create bucket
   b.lambda-->function-->scratch-->name-->python-->create IamROle-->usecase(lambda)-->permission-->lambdaexecute,-->rolename-->create Role-->back tolambda -->use existing role-->
   create lambda-->addTrigger-->source(s3)-->select bucket-->put event-->acknoledge-->add
   c. add print event in code editor
   d. watch cloudwatch in monitor of the lambdafunction


--------------------------------------------------------------------------------
BUZZ
--------------------------------------------------------------------------------
 s3upload-->trigger-->removedup-->rename-->upload to s3

 a. 2 bucktes src and dst
 b. create role -- access of lambda,s3
 c. create lambda-->name-->existing role-->trigger-->select bucket-->put-->in code editor add the logic to rename and remove dup-->and upload to s3 dst

 

