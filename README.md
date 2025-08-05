# Fetch Data with AWS Lambda

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-lambda)

**Author:** Mahdi Ben  
**Email:** hocine.mohamed213@gmail.com

---

## Fetch Data with AWS Lambda

![Image](http://learn.nextwork.org/grateful_brown_glamorous_centaur/uploads/aws-compute-lambda_p9thryj2)

---

## Introducing Today's Project!

In this project, I will demonstrate how to build and connect the data tier of a three-tier architecture using AWS services. I'm doing this project to learn how to store, retrieve, and manage application data effectively using DynamoDB and how to access that data securely through Lambda functions. This is the third part of a larger series on building cloud-native applications, focusing on the data layer.

### Tools and concepts

Services I used were AWS Lambda and DynamoDB. Key concepts I learnt include Lambda functions, execution roles and permissions, how to connect Lambda with DynamoDB using the AWS SDK, and how to securely manage access with permission policies.

### Project reflection

This project took me approximately 50 minutes to complete. The most challenging part was setting up the correct permission policies for my Lambda function. It was most rewarding to see my Lambda function successfully retrieve data from DynamoDB after fixing those permissions.


I did this project today to deepen my understanding of how Lambda functions interact with DynamoDB and how to manage permissions securely.

---

## Project Setup

To set up my project, I created a database using Amazon DynamoDB. The partition key is `userId`, which means each item in the table is uniquely identified by a user ID. This allows efficient lookups and ensures that user data is organized and accessible based on this key.

In my DynamoDB table, I added a new item using the JSON view with attributes like `userId`, `name`, and `email`.

DynamoDB is schemaless, which means I didn't need to define the structure of these attributes ahead of time. The only required field was the primary key (`userId` in this case), and the rest of the attributes can vary from item to item. This flexibility makes it easy to evolve the data model as my application grows or changes.

![Image](http://learn.nextwork.org/grateful_brown_glamorous_centaur/uploads/aws-compute-lambda_a112c3d5)

### AWS Lambda

AWS Lambda is a serverless compute service that runs your code in response to events without requiring you to manage servers. I'm using Lambda in this project to retrieve data from my DynamoDB table whenever a user makes a request through the API.

---

## AWS Lambda Function

My Lambda function has an execution role, which is an IAM role that grants the function permission to access other AWS services. By default, the role grants basic permissions to write logs to CloudWatch, and I'll add permissions to allow the function to read data from the DynamoDB table.

**My Lambda function will** retrieve user data from a DynamoDB table based on a given `userId` and return it to the requester.

The code uses the **AWS SDK for JavaScript** to simplify communication with DynamoDB. It first attempts to fetch data using the provided `userId`, and if successful, returns the result. If an error occurs, it catches it and returns a meaningful error message. This setup makes the function both functional and user-friendly.

The code uses **AWS SDK**, which is a collection of tools that helps developers interact with AWS services more easily. My code uses the SDK to connect to DynamoDB and retrieve user data without writing low-level API calls.

![Image](http://learn.nextwork.org/grateful_brown_glamorous_centaur/uploads/aws-compute-lambda_a1b2c3d5)

---

## Function Testing

To test whether my Lambda function works, I created a test event in the Lambda console. The test is written in JSON format. If the test is successful, I'd see a response containing the user data retrieved from DynamoDB without any errors.

The test displayed a "success" because the function executed without crashing, **but the function's response was actually an "access denied" error**, because the Lambda execution role doesn't have permission to access the DynamoDB table yet.

![Image](http://learn.nextwork.org/grateful_brown_glamorous_centaur/uploads/aws-compute-lambda_u1v2w3x4)

---

## Function Permissions

To resolve the AccessDenied error I'm reviewing the error message again because it clearly shows which permissions my Lambda function is missing. This helps me pinpoint the problem and I'm always using these details to add the right permission policy to fix access issues quickly and accurately.

There were four DynamoDB permission policies I could choose from, but **I didn't pick `AWSLambdaDynamoDBExecutionRole` or `AWSLambdaInvocation-DynamoDB`** because **they don't include the `dynamodb:GetItem` permission** that my function needs to retrieve specific items from the table.

I also didn't pick `AWSLambdaDynamoDBExecutionRole` or `AWSLambdaInvocation-DynamoDB` because they don’t include the `dynamodb:GetItem` permission required to read individual items. `AmazonDynamoDBReadOnlyAccess` was the right choice because it provides all the necessary read permissions, including `GetItem`, without allowing unwanted write or delete access.

![Image](http://learn.nextwork.org/grateful_brown_glamorous_centaur/uploads/aws-compute-lambda_3ethryj2)

---

## Final Testing and Reflection

To validate my new permission settings, I re-ran the Lambda test. The results were successful because the function now has the right permissions to access and retrieve data from the DynamoDB table.

Web apps are a popular use case of using Lambda and DynamoDB. For example, I could build a user profile page that retrieves and displays personalized data stored in DynamoDB whenever a user logs in, all powered by Lambda functions.

![Image](http://learn.nextwork.org/grateful_brown_glamorous_centaur/uploads/aws-compute-lambda_p9thryj2)

---

## Enahancing Security

For my project extension, I challenged myself to replace the managed policy with a more secure inline policy. This will give my Lambda function access only to the `UserData` table, rather than all DynamoDB tables. It’s a best practice to apply the principle of least privilege and avoid unnecessary permissions.

To create the permission policy, I used **Visual Editor** because it makes it easier to specify actions and resources without writing JSON manually. It also helps avoid syntax errors and ensures I only grant the exact permissions needed for my Lambda function.

When updating a Lambda function's permission policies, you could risk accidentally **revoking critical access** it needs to run properly — like access to DynamoDB. I validated that my Lambda function still works by **re-running the test event** and confirming it successfully retrieved data from the `UserData` table.

![Image](http://learn.nextwork.org/grateful_brown_glamorous_centaur/uploads/aws-compute-lambda_1qthryj2)

---

---
