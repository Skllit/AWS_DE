SNS- simple notification service
subscriber Publisher Topic
event driven architecture

fully managed by aws

Architecture
service-->fails-->cloudwatch-->sns-->publish to subcriber


--------------------------------------------------------------------------------
Practical
--------------------------------------------------------------------------------
1. SNS 
   -->create topic-->name-->standard-->topic-->accesspolicy-->basic-->publisher-->evreyone-->sub-->everyone-->create topic
   -->Create subscription-->protocol-->email-->emailid-->create sub
   confirm in the email

   publish message-->subject-->message body-->publish message

--------------------------------------------------------------------------------
BUZZ
--------------------------------------------------------------------------------

bucket -->upload-->sns-->email

1. bucket
2. -->properties-->event notification-->create-->object creation-->put-->destinaton-->sns-->
   create topic-->use the topic-->save changes

   