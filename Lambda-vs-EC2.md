# AWS Basic


## What is AWS Lambda?
a function-as-a-service by AWS. Over time, AWS Lambda has changed the way we used to create, architect and run our applications.

1) agile solutions 
- the computing resources can scale and descends automatically based on real-time demands.
- no operations teams who had to allocate the resources based on the forecasting of cpu/mem overflow
2) For an application in multiple manner or back-end as a service.
3) serverless architecture

## What is EC2?
a virtual cloud infrastructure service(IaaS) offered by AWS
1) the form of instances which are scalable in terms of computing memory and processing power.
2) multi-model multi-tenant architecture
3)  the facility of provisioning virtual machines as per your applications’ requirements
4) billed as per their consumption of resources.

## An evolution: From EC2 to AWS Lambda
Initial Issues
 - sudden outage, 
 - multi-tenant model per machine, 
 - failure in scheduled provisioning and disappearance of virtual machines at all

Elestic Beanstalk
 - facilities in a pretty package
 - easily upload their code to the virtual machine itself through the AWS console.
 - still log into the AWS console and manually configure or tweak the allocation of instances.

Thanks to IaaS
,infrastructure management has been removed
BUT, provisioning and capacity planning is still a major issue

FaaS(AWS Lambda)
 - upload your code packages directly to your functions
 - infrastructure is not available entirely (unlike EB)

## AWS Lambda vs EC2: Infrastructure Management

###Setup
Lambda
- No spin up or provision containers
- Auto scaling

EC2
- need to install and configure all the required software in a manner

### Security
Lambda
- good protection against DDOS attacks
- facilitated by auto-scaling functionality
- care of by AWS along with OS patches and system maintenance.

EC2
- instance level security
- tiresome and a work of trial and error for creating policy

## AWS Lambda vs EC2: Performance Comparison
## AWS Lambda vs EC2: Cost Comparison
## Use cases: When to use AWS Lambda?
## Use cases: When to use EC2?