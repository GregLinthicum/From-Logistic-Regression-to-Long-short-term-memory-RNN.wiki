## CLI AWS Glue

https://docs.anaconda.com/anaconda-scale/howto/spark-basic/

aws glue start-job-run --job-name my-job   

## Using Python in Lambda (layer)

[Create an AWS Lambda Layer for Python Runtime](https://aws.plainenglish.io/creating-aws-lambda-layer-for-python-runtime-1d1bc6c5148d)


## Accessing Python Packages from AWS Glue

[Wheel on Web](https://aws.amazon.com/blogs/big-data/building-python-modules-from-a-wheel-for-spark-etl-workloads-using-aws-glue-2-0/)

[Wheel from the S3 bucket](https://aws.amazon.com/blogs/big-data/building-python-modules-from-a-wheel-for-spark-etl-workloads-using-aws-glue-2-0/)

{
"--additional-python-modules" : "psutil==5.7.2,scikit-learn==0.23.1,geopy==2.0.0,Shapely==1.7.1,googleads==25.0.0,nltk==3.5",
"--python-modules-installer-option" : "--no-index --find-links=http://MY-BUCKET.s3-website-us-east-1.amazonaws.com/wheelhouse --trusted-host MY-BUCKET.s3-website-us-east-1.amazonaws.com"
}

[S3fs with wheel]()

[using INDEX.html](https://stackoverflow.com/questions/36022867/if-we-want-use-s3-to-host-python-packages-how-can-we-tell-pip-where-to-find-the)
pip install awesomepy rattlesnake==0.1.1 --extra-index-url=<s3 Endpoint> --trusted-host=<s3 Endpoint without http>

The following command uploads a requirements.txt file to an Amazon S3 bucket.

aws s3 cp requirements.txt s3://YOUR_S3_BUCKET_NAME/requirements.txt

You can use S3 console instead

--------------------------------

>>> get current directory.  os.getcwd()

>>> import os.path

>>> file1 = open("PythonWrittenName.txt", "w")

>>> toFile = raw_input("Write what you want into the field")

>>> file1.write("content to be written by Python")

>>> file1.close()

>>> ^Z

--------------------------------------------------

Debian 9 and Ubuntu 16.04 or newer:

[sudo apt install s3fs](https://github.com/s3fs-fuse/s3fs-fuse)

https://medium.com/spritle-software/mounting-an-s3-bucket-using-fuse-1c1d3cc594c4


--------------------------------------------

https://s3fs.readthedocs.io/en/latest/install.html     https://github.com/fsspec/s3fs

>>> import s3fs

>>> fs = s3fs.S3FileSystem(anon=True)

>>> fs.ls('my-bucket')

>>> with fs.open('my-bucket/my-file.txt', 'rb') as f:
             print(f.read())
b'Hello, world'

---------------------------------------------------


## BDD & TDD

[Testing data products: BDD for data engineers](https://www.mikulskibartosz.name/bdd-for-data-engineers/)

[Specs2 for Scala](https://etorreborre.github.io/specs2/)

[BDD with Scala](https://dzone.com/articles/putting-bdd-in-practice-using-scala) [BDD with Scala](https://www.baeldung.com/scala/bdd-testing)

[Apache Spark with Cucumber for Behavioral-Driven Development](https://databricks.com/blog/2017/06/02/integrating-apache-spark-cucumber-behavioral-driven-development.html)

[Testing strategies for Apache Spark based projects](https://sysgears.com/articles/testing-strategies-for-apache-spark-based-projects/)

[Test Driven Development in Grok](http://www.grokcode.com/439/test-driven-development-and-the-meaning-of-done/)

[Test-Driven Development (TDD) tests with ScalaTest](https://docs.scala-lang.org/overviews/scala-book/sbt-scalatest-bdd.html)

[Scala SBT TDD](https://docs.scala-lang.org/overviews/scala-book/sbt-scalatest-tdd.html)

[AWS Glue offers an optimized Apache Parquet writer](https://aws.amazon.com/blogs/big-data/load-data-incrementally-and-optimized-parquet-writer-with-aws-glue/)

[Glue::  l'extraction-l'enrichissement- le chargement et l'organisation](https://aws.amazon.com/fr/glue/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc) [DataBrew](https://aws.amazon.com/fr/glue/features/databrew/)

[Python Shell for Glue](https://lakeformation.workshop.aws/glue-basics/glue-etl/python-container.html)

[PyGreSQL](http://www.pygresql.org/about.html)

[PySpark Cheat Sheet](https://www.analyticsvidhya.com/blog/2020/08/essential-functionalities-to-guide-you-while-using-aws-glue-and-pyspark/)

[Amazon EMR to run a PySpark job using Python 3.x](https://aws.amazon.com/premiumsupport/knowledge-center/emr-pyspark-python-3x/)

[Cribl: grok-patterns-library ](https://docs.cribl.io/docs/grok-patterns-library) [Cribl on AWS](https://cribl.io/amazon-web-services/)

[whats-new-elasticsearch-7-12](https://www.elastic.co/blog/whats-new-elasticsearch-7-12-0-put-a-search-box-on-s3?utm_content=&utm_medium=social&utm_source=twitter)

[logstash-grok-tutorial](https://coralogix.com/blog/logstash-grok-tutorial-with-examples/)

[plugins-filters-grok](https://www.elastic.co/guide/en/logstash/current/plugins-filters-grok.html)

[introduction-to-logstash-grok-patterns](http://svops.com/blog/introduction-to-logstash-grok-patterns/)

[Dates in Scala on Spark](https://aws.plainenglish.io/simple-tutorial-for-handling-date-and-time-in-scala-apache-spark-481d1e49763d)

[Glue ETL Scala:: gluecontext](https://docs.aws.amazon.com/glue/latest/dg/glue-etl-scala-apis-glue-gluecontext.html) [, AWS](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-libraries.html)

[EMR vs AWS Glue](https://fathomtech.io/blog/aws-emr-versus-glue/)

[AWS Lake Formation Workshop](https://lakeformation.aworkshop.io/10-intro.html)

[ShiftLeft for Scala](https://docs.shiftleft.io/ngsast/analyzing-applications/scala)

[Akka (PaaS)](https://akka.io/blog/news/2021/05/26/akka-grpc-2.0.0-released)

[gRPC vs REST](https://doc.akka.io/docs/akka-grpc/current/whygrpc.html?_ga=2.265705355.589083428.1630257685-1000049424.1630257685#grpc-vs-rest)

[gRPC on AWS](https://aws.amazon.com/blogs/opensource/the-versatility-of-grpc-an-open-source-high-performance-rpc-framework/)

[Cucumber Open](https://cucumber.io/tools/cucumber-open/)

[Scala jobs go with Cats, Cats-Effect, Akka, Kafka, Spark ](https://scalajobs.dev/companies/cleverbase)

[AWS Glue examples](https://github.com/aws-samples/aws-glue-samples)

[Creating a PySpark project with pytest, pyenv, and egg files](https://mrpowers.medium.com/creating-a-pyspark-project-with-pytest-pyenv-and-egg-files-d2709eb1604c)

 [FAQs](https://aws.amazon.com/fr/glue/faqs/)  Les cibles pour Glue Elastic Views actuellement prises en charge sont Amazon Redshift, Amazon S3 et Amazon OpenSearch Service (successeur d'Amazon Elasticsearch Service). Amazon Aurora, Amazon RDS et Amazon DynamoDB seront prochainement pris en charge.

##  Testing

[Testing PySpark DataFrame transformations](https://towardsdatascience.com/testing-pyspark-dataframe-transformations-d3d16c798a84)



## Streaming

[« connectionType » : « dynamodb » comme collecteur](https://docs.aws.amazon.com/fr_fr/glue/latest/dg/aws-glue-programming-etl-connect.html#aws-glue-programming-etl-connect-dynamodb) [Migrating to DynamoDB using Parquet and Glue](https://dev.to/lukaszbudnik/migrating-to-dynamodb-using-parquet-and-glue-21h9)
  
[DynamoDB Hybrid](https://docs.aws.amazon.com/fr_fr/amazondynamodb/latest/developerguide/bp-hybrid.html)

[ Apache Kafka-> Glue -> Redshift](https://docs.aws.amazon.com/glue/latest/dg/add-job-streaming.html)

[AWS Amplify, Pinpoint and Kinesis Firehose-> AWS Glue -> Spark ETL -> AWS Athena](https://www.xerris.com/insights/creating-an-aws-data-lake-and-real-time-pipeline-for-mobile-app-analytics/)

[IBM ETL vs ELT](https://www.ibm.com/cloud/learn/elt)

[scipt](https://awscli.amazonaws.com/v2/documentation/api/2.0.34/reference/glue/create-crawler.html) [cspan](https://metacpan.org/pod/Paws::Glue::CreateCrawler)  [Boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/glue.html#Glue.Client.delete_crawler)

[PySpark write/read to JSON file](https://towardsdatascience.com/spark-essentials-how-to-read-and-write-data-with-pyspark-5c45e29227cd)

[Glue Jupyter](https://www.youtube.com/watch?v=vT9vu3NMsk4) [Glue Jupyter](https://www.youtube.com/watch?v=_C8kWso4ne4) [Glue Jupyter](https://aws-dojo.com/workshoplists/workshoplist8/)


## ETL

[Oracle to PostgreSQL](https://www.youtube.com/watch?v=cwT4_uT7OHw)

[Oracle to DynamoDB (Financial Ledger and Accounting Systems Hub (FLASH))](https://d1.awsstatic.com/whitepapers/modernizing-amazon-database-infrastructure.pdf?dbd_how1). The Financial Ledger and Accounting Systems Hub (FLASH) is a suite of microservices that ingests these financial transactions, performs complex and business-critical functions to substantiate the general ledger, and generates financial statements such as balance sheet, cash flow, and income. ( moved from 90 instances of Oracle to a managed DynamoDB).

[MySQL to DynamoDB](https://aws.amazon.com/fr/blogs/big-data/near-zero-downtime-migration-from-mysql-to-dynamodb/)

[DynamoDB to DynaamoDB](https://docs.aws.amazon.com/fr_fr/prescriptive-guidance/latest/dynamodb-full-table-copy-options/src-sink.html)  [CLI](https://docs.aws.amazon.com/fr_fr/amazondynamodb/latest/developerguide/SampleData.LoadData.html)

[Relating AWS Schema Conversion Tool to AWS Glue ETL](https://docs.aws.amazon.com/fr_fr/SchemaConversionTool/latest/userguide/CHAP-converting-aws-glue.html) Actuellement, seules les conversions Oracle ETL, Microsoft SSIS et Teradata BTEQ vers AWS Glue sont pris en charge.

[Evaluation of Fault Finding Ability of Assertions](https://www.cs.colostate.edu/etl/papers/Thesis.pdf)
[[https://github.com/GregLinthicum/Attachments/blob/main/ETL%20Standard%20Functional%20Analysis.PNG]]

[SQL-Based ETL with Apache Spark on Amazon EKS Implementation Guide](https://docs.aws.amazon.com/fr_fr/solutions/latest/sql-based-etl-with-apache-spark-on-amazon-eks/sql-based-etl-with-apache-spark-on-amazon-eks.pdf)



## Recent

[ReInvent 2020: Glue Studio, Partition Indexes, Custom Connectors, DataBrew, Schema Registry](https://www.youtube.com/watch?v=pT5lAYTCYJ4)

[AWSLabs - Glue on Ubuntu](https://github.com/awslabs/aws-glue-libs)

[Desarrollo y pruebas locales de scripts de ETL mediante la biblioteca de ETL de AWS Glue](https://docs.aws.amazon.com/es_es/es_es/glue/latest/dg/aws-glue-programming-etl-libraries.html)

pip3 install --upgrade boto3 pytz  tzlocal

pip show boto3

PS C:\Users\Greg> gh repo clone awslabs/aws-glue-libs
fatal: destination path 'aws-glue-libs' already exists and is not an empty directory.
exit status 128


================

https://issueexplorer.com/issue/awslabs/aws-glue-libs/100

I installed each prerequisites and still getting No module named 'awsglue' error.

    AWS Glue version 3.0,
    Apache Maven from the following location: https://aws-glue-etl-artifacts.s3.amazonaws.com/glue-common/apache-maven-3.6.0-bin.tar.gz
    AWS Glue version 3.0: https://aws-glue-etl-artifacts.s3.amazonaws.com/glue-3.0/spark-3.1.1-amzn-0-bin-3.2.1-amzn-3.tgz
    SPARK_HOME is setup
    run glue-setup.sh from \\wsl$\Ubuntu-20.04\home\my_user\aws_ds\glue_libs\aws-glue-libs\bin

Please help on debbuging this as I don't know where to start else.
marcin2x4 wrote this answer on 2021-10-23

Working solution:

- Make sure your Glue script is ran in the aws-glue-libs folder
- Sync jar files between `jarsv1` in `aws-glue-libs` and `jars` in `your_spark_folder` (`quava` jar may have two versions, leave latest one)
re:
et Spark on WSL2: https://phoenixnap.com/kb/install-spark-on-ubuntu
Remember to run `glue-setup.sh` from `aws-glue-libs\bin` as a last step of [Setting up Glue locally](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-libraries.html?fbclid=IwAR1W7HHsqlHUIg_Ic-SfV1IdnxaIllR2yTQOb5DS8zzdMXffYnB1PWCMRMA#develop-local-python)


where the content of `glue-setup.sh` is here https://github.com/awslabs/aws-glue-libs/blob/master/bin/glue-setup.sh
and rub from git bash is >$ bash glue-setup.sh

================
Glue in Docker (once again ) https://www.youtube.com/watch?v=2-zOXnSDdZ0

===================  [Policy for AWS Glue to access S3](https://docs.aws.amazon.com/glue/latest/dg/glue-dg.pdf)    ========================

{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Effect": "Allow",
 "Action": [
 "glue:*",
 "s3:GetBucketLocation",
 "s3:ListBucket",
 "s3:ListAllMyBuckets",
 "s3:GetBucketAcl",
 "ec2:DescribeVpcEndpoints",
 "ec2:DescribeRouteTables",
 "ec2:CreateNetworkInterface",
 "ec2:DeleteNetworkInterface",
 "ec2:DescribeNetworkInterfaces",
 "ec2:DescribeSecurityGroups",
 "ec2:DescribeSubnets",
 "ec2:DescribeVpcAttribute",
 "iam:ListRolePolicies",
 "iam:GetRole",
 "iam:GetRolePolicy",
 "cloudwatch:PutMetricData"
 ],
 "Resource": [
 "*"
 ]
 },
 {
 "Effect": "Allow",
 "Action": [
 "s3:CreateBucket",
 "s3:PutBucketPublicAccessBlock"
 ],
 "Resource": [
 "arn:aws:s3:::aws-glue-*"
 ]
 },
 {
 "Effect": "Allow",
 "Action": [
 "s3:GetObject",
 "s3:PutObject",
 "s3:DeleteObject"
 ],
 "Resource": [
 "arn:aws:s3:::aws-glue-*/*",
 "arn:aws:s3:::*/*aws-glue-*/*"
 ]
 },
 {
 "Effect": "Allow",
 "Action": [
 "s3:GetObject"
 ],
 "Resource": [
 "arn:aws:s3:::crawler-public*",
 "arn:aws:s3:::aws-glue-*"
 ]
 },
 {
 "Effect": "Allow",
 "Action": [
 "logs:CreateLogGroup",
 "logs:CreateLogStream",
 "logs:PutLogEvents",
 "logs:AssociateKmsKey"
 ],
 "Resource": [
 "arn:aws:logs:*:*:/aws-glue/*"
 ]
 },
 {
 "Effect": "Allow",
 "Action": [
 "ec2:CreateTags",
 "ec2:DeleteTags"
 ],
 "Condition": {
 "ForAllValues:StringEquals": {
 "aws:TagKeys": [
 "aws-glue-service-resource"
 ]
 }
 },
 "Resource": [
 "arn:aws:ec2:*:*:network-interface/*",
 "arn:aws:ec2:*:*:security-group/*",
 "arn:aws:ec2:*:*:instance/*"
 ]
 }
 ]
}

===================  IAM Role for AWS Glue   ======================

To create an IAM role for AWS Glue
1. Sign in to the AWS Management Console and open the IAM console at https://
console.aws.amazon.com/iam/.
2. In the left navigation pane, choose Roles.
3. Choose Create role.
4. For role type, choose AWS Service, find and choose Glue, and choose Next: Permissions.
5. On the Attach permissions policy page, choose the policies that contain the required permissions;
for example, the AWS managed policy AWSGlueServiceRole for general AWS Glue permissions
and the AWS managed policy AmazonS3FullAccess for access to Amazon S3 resources. Then choose
Next: Review.


===========================================================

{
 "Version":"2012-10-17",
 "Statement":[
 {
 "Effect":"Allow",
16
AWS Glue Developer Guide
Step 3: Attach a Policy to IAM Users That Access AWS Glue
 "Action":[
 "kms:Decrypt"
 ],
 "Resource":[
 "arn:aws:kms:*:account-id-without-hyphens:key/key-id"
 ]
 }
 ]
}

=====================================================





