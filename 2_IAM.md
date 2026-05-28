IAM - Identity and access management
who can access what and which services

benifits

create user
limit permisissons
protect accound
best security

core componenets
1. User  - person or user or emplaoyee
2. Group - group of team which need only some permissions / collection of users ,devs,support,test
3. Policy - types of permissions ,permission document what service,what resource to use
4. Role - whose uses those permissions,temporary permission to access services  ,no password or username  communication between the servives 

group has policies  to which a user can be added directly
policies can be attached to user directly too


--------------------------------------------------------------------------------
Practical
--------------------------------------------------------------------------------

1. search IAM
2. User
     -Create User-->name-->access to console-->custom password -->can chaange password?
     -->can add to group-->attach policy here -->create User
     login using the username and password

3. group
     - userGroups-->name-->attach policies --> create group
     can add user to this group and he gets all the policy in that group

4. Role - temp access while communicating with services
        -IAM role-->create Role-->awsservice-->usecase(related to project)-->policies-->rolename-->
        -->create role

--------------------------------------------------------------------------------
Buzz
--------------------------------------------------------------------------------
Ques: s3-->glue-->rds (lambda)
data in s3 copied to rds using glue and lambda triggers the glue

sol: 1. create a role (s3ToRds)
     2. create a bucket
    