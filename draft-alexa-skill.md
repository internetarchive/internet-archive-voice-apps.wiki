# create draft skill
- `ask clone --skill-id <skill-id>` [more](https://developer.amazon.com/docs/smapi/ask-cli-command-reference.html#clone-command)
- create skill
  - ask init
  - ask deploy # it will create dedicated skill (only works for small projects)
- Add DynamoDB permission to your Lambda function
  - [connect to AWS Console](https://console.aws.amazon.com/iam/home?region=us-east-1#/roles)
  - add attach `AmazonDynamoDBFullAccess`
- What is the right way to create draft/dev copy of production skill?

# Running locally
- TODO: [read](https://github.com/alexa/alexa-skills-kit-sdk-for-nodejs/issues/73) could use [ngrok](http://ngrok.io/) + Express.js
- Based on BST simulation
```bash
AWS_REGION=us-east-1 DEBUG=ia:* npm run start:alexa
```

# Setup env
- ask init
- choose `Yes. Set up the AWS credentials.` option
- set your `AWS Access Key ID` and `AWS Secret Access Key`
- Choose the vendor ID for the skills you want to manage

# Deploy draft
- [setup AWS credentials](https://developer.amazon.com/docs/smapi/set-up-credentials-for-an-amazon-web-services-account.html)
- create zip file
- upload to s3 (https://aws.amazon.com/sdk-for-node-js/)
- set to lambda url to zip file
- define link to module + handle function [more information about node.js in lambda](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-handler.html)
  _TODO: maybe it could be implemented in pipeline script_

# Test
- [automatic tests](https://medium.com/@hayk.gharagyozyan95/automating-alexa-skill-dialog-testing-a8ea96c6ba7d). it uses [bespoke cli](https://bespoken.io/features/#cli) and  