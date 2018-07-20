# Update version

- usually, you would like to update the version of the app before deploying it. We have [dedicated script](https://github.com/internetarchive/internet-archive-google-action/blob/master/bin/bump-version.sh) which could run as:

```shell
# just for a small patch (1.1.1 => 1.1.2)
./bin/bump-version

# for minor update
./bin/bump-version minor (1.1.1 => 1.2.0)

# and major update
./bin/bump-version major (1.1.1 => 2.0.0)
```

# Google Action

# Alex Skill
- AWS Lambda setup:
  - Function code / Handler should be `index-alexa.handler`
  - Environment variables / define env variable `DEBUG` to `ia:*`
- IAM:
  - AWS Lambda Role should have permission `AmazonDynamoDBFullAccess`
