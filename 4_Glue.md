AWS GLUE- Serverless ETL service
Extract,clean,load wihtout servers

core componenets
1. Glue Catelogue- metadatastore
2. Glue Crawler- scans data automatically detects scheme,create tables
3. Glue job -ELT code,uses apache spark,written in pyspark
4. glue Trigger-Runs glue job automatically

crawler scans the source data takes metadata and schema and stores in catelog and create a table
which is read by gluejob and does the ETL


Job Bookmark- check if data is proceessed alredy or not so less time to process
              Incremental processing

Transformations-
SQL QUERY Transformation
Scheme transformation - important to change scheme since all csv is string
COnditional Router transformation- is else
Aggregate Transformation
Derived Column Transformation-modifying or adding a colum using expression calculation etc
Concatenate Transformation-firstname-lastname = name
Array Transformation-split the arry to individual  record
Flatten Transformation -same like array but for KEY:Value pair

--------------------------------------------------------------------------------
Practical
--------------------------------------------------------------------------------
a. Crawler
1. GLUE have a s3 bucket with a file
2. Crawler
     -->create cralere-->name-->next-->notyet-->source s3-->file-->crawl all-->add-->custom classifier-->type of file-->name of classifier-->create-->use that classifier-->role create or use existing with glue ,s3 policiess-->db name-->create database-->crawler will store under this database-->schedule-->ondemand-->next -->create crawler

3. select the crawler -->run 

b.ELT jobs  
1. Visual ETL
2. Sources-->name-->sourcetype-->catelog-->select db-->crawled db table-->preview using iam role
3. target-->name-->format-->json-->targetlocation-->s3-->save
4. assign job name
5. automatic script is generated
6. job details-->attach policies to the selected IAM role(s3,glue)
7. save and Run the job manually

