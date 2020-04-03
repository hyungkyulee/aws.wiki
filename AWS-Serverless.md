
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

Invoke the Function on AWS:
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
