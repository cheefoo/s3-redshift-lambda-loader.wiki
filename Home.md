Welcome to the s3-redshift-lambda-loader wiki!

![](https://s3.amazonaws.com/temitayo-shared/redloader2.png)

The above gives a visual understanding of what this project sets to achieve. A secured way of managing our connection details when using Lambda to persist data from S3 bucket into a a redshift database. 

To use and or test out this you must have an AWS account. To register for an AWS account please refer to https://aws.amazon.com/getting-started/

After you have registered an AWS account. In order to run the example provided in this project you will need to have some understanding of the following services:

1. S3 - http://docs.aws.amazon.com/AmazonS3/latest/gsg/GetStartedWithS3.html
2. Dynamodb - http://docs.aws.amazon.com/amazondynamodb/latest/gettingstartedguide/Welcome.html
3. Lambda - http://docs.aws.amazon.com/lambda/latest/dg/getting-started.html
4. RedShift - http://docs.aws.amazon.com/redshift/latest/gsg/getting-started.html
5. KMS - http://docs.aws.amazon.com/kms/latest/developerguide/getting-started.html

Redshift S3 Files Lambda Loader with KMS Encryption

Requirements:

 1. Create a RedShift cluster and a redshift table in your cluster
 2. Create a Dynamodb table as specified below
 3. Create a KMS Key that will be use to encrypt your credentials in the S3 bucket.
 4. Create an S3 bucket to house your configuration details as will be detailed in below documentation.
   

    Encrypt your database userid, password, access key and secret key using the tool (ConfigKeysGenerator.java) provided to create the configuration file. A file redl0ader_ciphertext.txt is created in the root directory

    Create an S3 bucket with below prefixes (config, incoming, processed, failed): All files will come into the incoming folder and the Lambda function is configured to watch this S3 prefix and will trigger on arrival of files into this location. Processed files are swept into the processed S3 prefix while failed files are swept into the failed S3 prefix.\

    Upload the configuration file (redl0ader_ciphertext.txt) created from 1 above to an S3 bucket location

    Clone the repository git clone

    Create a dynamodb table

    Make appropriate changes to the Loader class: replace the following with your own values

a. Loader.BUCKET_NAME

b. Loader.CONFIG_PREFIX

c. Loader.KEY_ARN

d. DDBHelper.TABLE_NAME

e. DBConnection.DB_URL

    Compile and create a deployment package by following the link below

    Upload deployment package to create a Lambda function

    Test your Lambda function


  