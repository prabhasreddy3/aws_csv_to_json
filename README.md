Problem Statement:

Input data - S3 CSV file

Output Data - S3 JSON file

Soloution:

To enable this we are creating a AWS Glue job which will convert CSV to JSON
This will be triggered by a Lambda function

amazon S3 -> Buckets -> s3inputcsvbucket and s3outputjsonbucket

### Creating Glue pipeline:

  AWS Glue -> ETL jobs -> visual ETL -> source S3 bucket and target S3 bucket
  For input and output buckets choose respective buckets and configure the file format

  Job -> JObdetails -> Jobname: csv_to_json -> select created IAM role -> no of workers:2 
  Jobbookmark: True (if files are already converted we dont convert them again)

  Advanced properties:
  script location: gluejobscript bucket

### Adding IAM role for the bucket:

  Create new role -> usecase Glue 
  -> policies given:
  Amazons3fullaccess
  AWSLambda_fullaccess
  AWSGlueServiceRole
  AWSGlueConsoleFullaccess

  roleName: awsgluelamdapractical
  and create role 

### Creating a Lambda function

Lamda -> Create function -> 
function name: csv_to_json
Runtime: Python 3.12
-> create function

-> add trigger: 
source: s3
eventType: PUT
Suffix: .csv

-> when triggered it should run the glue function:
code: lambda_function file

-> configuration -> permissions -> attach policy
s3FullAccessPOlicy
AWSGlueServiceRole
AWSGlueConsoleFullAccess
AWSLambdaFullAccess

Limited access are given in real time

### Testing:

Now upload a file to S3 -> then Lambda -> monitor -> cloudwatch and also check the jobs in Glue, view the output file structure



