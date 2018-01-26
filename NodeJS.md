### Development Environment

A few notes on setting up a NodeJS development environment. You need this if you are going to make a custom NodeJS deployment for use with AWS Lambda...

#### Requisites

>You'll need to create a new EC2 instance in the correct region (not all are available for use with Alexa). I chose Ireland. I also selected the first suggested free tier Amazon Machine Image (AMI). It looks like it's RHEL based.

#### Install NodeJS

There are plenty of guides available. I found the following but it's pretty old.

http://iconof.com/blog/how-to-install-setup-node-js-on-amazon-aws-ec2-complete-guide

#### Quickstart

If you are impatient you can simply follow these steps to install.

```
sudo yum -y install gcc-c++ make
sudo yum -y install openssl-devel
sudo yum -y install git
git clone git://github.com/nodejs/node.git
cd node
```

> I decided to install Node at 6.10 because that was the AWS Lambda runtime version but the latest versions are already at v9.x.

https://nodejs.org/download/release/

```
git checkout v6.10.3
./configure
make
make install
```

Takes a while ... Then check the versions.

```
# node -v
v6.10.3
#
# npm -v
3.10.10
#
```

#### Test

Test your installation with a simple `Hello World` example. There's a Node CLI.

```
# node
>
> console.log('Hello World');
Hello World
undefined
```

Or as a basic script.

```
# cat hello.js
console.log('Hello World');
#
# node hello.js
Hello World
```