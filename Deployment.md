# Update version

- should have [`git-generate-changelog` installed](https://github.com/github-changelog-generator/github-changelog-generator#installation)
- [generate github-token for git-generate-changelog](https://github.com/github-changelog-generator/github-changelog-generator#github-token)
- should have `origin` equal to the original repository (git@github.com:internetarchive/internet-archive-google-action.git)
- should have writing permition to the master branch
- usually, you would like to update the version of the app before deploying it. We have [dedicated script](https://github.com/internetarchive/internet-archive-google-action/blob/master/bin/bump-version.sh) which could run as:

```shell
# just for a small patch (1.1.1 => 1.1.2)
./bin/bump-version

# for minor update minor (1.1.1 => 1.2.0)
./bin/bump-version minor

# and major update major (1.1.1 => 2.0.0)
./bin/bump-version major
```

☝️should be run from the root directory of the repository

# Google Action

```shell
npm run deploy
```

# Alex Skill
- AWS Lambda setup:
  - Function code / Handler should be `index-alexa.handler`
  - Environment variables / define env variable `DEBUG` to `ia:*`
- IAM:
  - AWS Lambda Role should have permission `AmazonDynamoDBFullAccess`
