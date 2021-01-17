# Introduction
This is a solution consisting of Lambda, Kinesis, Stepfunction, SQS, KMS, Secret Manager, and other services to sync s3 objects between different AWS partition.

## Entry Point
Stepfunction as the entry point of this solution will accept the input as bellow:  
```
{  
    "sourceBucket": string, 
    "targetBucket": string, 
    "sourceRegion": string,   
    "targetRegion": string,   
    "isCheck": bool,   
    "isInitial": bool,
    "notificationStack": string,
    "isSync": bool,
    "samePartiton": bool
}
```
