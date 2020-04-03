
### Get started

If you don’t already have Node 6 or higher on your machine, you’ll need to do that first.

Install the serverless CLI:
```
npm install -g serverless
```

### AWS IAM policy
IAM -> Add user -> Username: 'Serverless, 'Programmatic Way' -> Select th
```
User : Serverless
Access key ID : ***
Secret access key : ***
```

enable AWS to access from Serverless
```
$ serverless config credentials --provider aws --key {액세스 키 ID} --secret {비밀 액세스 키}
```
if there is an error to config aws credential seeing the below message, please put the -o option at the end of the above command line.
```
Serverless: Setting up AWS...
Serverless: Failed! ~/.aws/credentials already has a "default" profile. Use the overwrite flag ("-o" or "--overwrite") to force the update

$ serverless config credentials --provider aws --key {액세스 키 ID} --secret {비밀 액세스 키} -o
```

Upgrade:
```
npm update -g serverless
```

### Create a Service
```
# Create a new Serverless Service/Project 
serverless create --template aws-nodejs --path my-service
# Change into the newly created directory 
cd my-service
```

### Deploy the service
Use this when you have made changes to your Functions, Events or Resources in serverless.yml or you simply want to 

deploy all changes within your Service at the same time.
```
serverless deploy -v
```

Deploy the Function:
Use this to quickly upload and overwrite your AWS Lambda code on AWS, allowing you to develop faster.
```
serverless deploy function -f hello
```

Successful message example
```
(albert) ~/_dev/_app/chatbot/navienserbot-dev $ sls deploy -v
Serverless: Packaging service...
Serverless: Excluding development dependencies...
Serverless: Creating Stack...
Serverless: Checking Stack create progress...
CloudFormation - CREATE_IN_PROGRESS - AWS::CloudFormation::Stack - lex-book-a-service-validation-dev
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_COMPLETE - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_COMPLETE - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_COMPLETE - AWS::CloudFormation::Stack - lex-book-a-service-validation-dev
Serverless: Stack create finished...
Serverless: Uploading CloudFormation file to S3...
Serverless: Uploading artifacts...
Serverless: Uploading service lex-book-a-service-validation.zip file to S3 (108.87 KB)...
Serverless: Validating template...
Serverless: Updating Stack...
Serverless: Checking Stack update progress...
CloudFormation - CREATE_COMPLETE - AWS::CloudFormation::Stack - lex-book-a-service-validation-dev
CloudFormation - UPDATE_IN_PROGRESS - AWS::CloudFormation::Stack - lex-book-a-service-validation-dev
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - IamRoleLambdaExecution
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - IntentsLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - IntentsLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - IamRoleLambdaExecution
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - IntentsLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::SubscriptionFilter - CloudWatchLogsSubscriptionFilterIntentsLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - EnterpriseLogAccessIamRole
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::SubscriptionFilter - CloudWatchLogsSubscriptionFilterIntentsLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::SubscriptionFilter - CloudWatchLogsSubscriptionFilterIntentsLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - EnterpriseLogAccessIamRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - IamRoleLambdaExecution
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - IntentsLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - EnterpriseLogAccessIamRole
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - IntentsLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - IntentsLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - IntentsLambdaVersionBqI7T08NJhS31YeifmCD5IXUVh6ngkiq9qTXx5tAo
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - IntentsLambdaVersionBqI7T08NJhS31YeifmCD5IXUVh6ngkiq9qTXx5tAo
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - IntentsLambdaVersionBqI7T08NJhS31YeifmCD5IXUVh6ngkiq9qTXx5tAo
CloudFormation - UPDATE_COMPLETE_CLEANUP_IN_PROGRESS - AWS::CloudFormation::Stack - lex-book-a-service-validation-dev
CloudFormation - UPDATE_COMPLETE - AWS::CloudFormation::Stack - lex-book-a-service-validation-dev
Serverless: Stack update finished...
Service Information
service: lex-book-a-service-validation
stage: dev
region: eu-west-1
stack: lex-book-a-service-validation-dev
resources: 8
api keys:
  None
endpoints:
  None
functions:
  intents: lex-book-a-service-validation-dev-intents
layers:
  None

Stack Outputs
IntentsLambdaFunctionQualifiedArn: arn:aws:lambda:eu-west-1:844126945093:function:lex-book-a-service-validation-dev-intents:1
EnterpriseLogAccessIamRole: arn:aws:iam::844126945093:role/lex-book-a-service-valida-EnterpriseLogAccessIamRo-16F0Z8H8GDQRU
ServerlessDeploymentBucketName: lex-book-a-service-valid-serverlessdeploymentbuck-k2p32a0iel50

Serverless: Publishing service to the Serverless Dashboard...
Serverless: Successfully published your service to the Serverless Dashboard: https://dashboard.serverless.com/tenants/hyungkyu/applications/lex-book-a-service-validation-app/services/lex-book-a-service-validation/stage/dev/region/eu-west-1
```

### Invoke Invoke the Function on AWS
Invokes an AWS Lambda Function on AWS and returns logs.
```
serverless invoke -f hello -l
```

Invoke the Function on your machine:
Invokes an AWS Lambda Function on your local machine and returns logs.
```
serverless invoke local -f hello -l
```

Fetch the Function Logs:
Open up a separate tab in your console and stream all logs for a specific Function using this command.
```
serverless logs -f hello -t
```

Remove the Service:
Removes all Functions, Events and Resources from your AWS account.

serverless remove
How to Install a Service:
This is a convenience method to install a pre-made Serverless Service locally by downloading the Github repo and unzipping it. Services are listed below.
```
serverless install -u https://github.com/your-url-to-the-serverless-service
```
