# create draft skill
- `ask clone --skill-id <skill-id>` [more](https://developer.amazon.com/docs/smapi/ask-cli-command-reference.html#clone-command)
- create skill
  - ask init
  - ask deploy # it will create dedicated skill
- Add DynamoDB permission to your Lambda function
  - [connect to AWS Console](https://console.aws.amazon.com/iam/home?region=us-east-1#/roles)
  - add attach `AmazonDynamoDBFullAccess`
- What is the right way to create draft/dev copy of production skill?

# Setup env

# Deploy draft
- [setup AWS credentials](https://developer.amazon.com/docs/smapi/set-up-credentials-for-an-amazon-web-services-account.html)
- Could I use a local server with [ngrok](http://ngrok.io/) without deploying to Amazon clouds?

# Test

