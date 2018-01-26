### Development Environment
A few notes on setting up a Serverless Application Model (SAM) Local development environment. You'll need this to use the testing scripts included in the repo or if you want to check and iterate through changes to your function without uploading it to AWS Lambda.

#### Install SAM Local
There are lots of detailed guides available starting from the AWS Lambda Management Console Dashboard.

* [Introducing AWS SAM Local, a CLI tool to test AWS Lambda functions locally](https://aws.amazon.com/about-aws/whats-new/2017/08/introducing-aws-sam-local-a-cli-tool-to-test-aws-lambda-functions-locally/)

#### Quickstart
If you are impatient you can simply follow these steps to get a basic working install that should enable you to use the test scripts that are included.

You'll need to install Docker as SAM Local runs inside a Docker container.

```
sudo yum install docker
```

If you are running as a non-root user (e.g. <myDeploymentUser>) this user will require permission to access docker.

```
sudo usermod -a -G docker <myDeploymentUser>
```

Test.

```
docker run hello-world
```

Install SAM Local.

> If this fails check the last, well known issue. It worked for me.
> https://github.com/awslabs/aws-sam-local/issues/66

```
npm install -g aws-sam-local
```

Check the version.

```
# sam --version
sam version 0.2.4
#
```