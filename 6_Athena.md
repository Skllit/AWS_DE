AWS Athena-serverless query service to run sql on data in s3

architecture
s3-->catelogue-->athena-->sql-->result

benifits
serverless
pay per query
instant analytics
no data movement



--------------------------------------------------------------------------------
Practical
--------------------------------------------------------------------------------

1. Bucket
2. Crawler + IAM Role
3. Athena-> athena console-->datasource-->catelogue-->dabase-->table-->query
4. Query setting-->query location-->loaction bucket-->save
5. editor-->run query

without Crawler and catelogue
direct s3 query using Athena

1. Athena-->create tables and view-->s3 bucket-->table name-->create database-->dataformat-->column details-->Create Table
