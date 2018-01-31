### Pipeline

A few notes on setting up a Pipeline in Jenkins.

### Jenkinsfile

Added a basic 'Hello World' Jenkinsfile to the repo as the basis for configuring the Pipeline.

### SCM Trigger

Used the SCM polling option from Jenkins scheduled every 3 minutes (H/3 * * * *) as this works as a 'pull' from the Jenkins server. The GitHub hook trigger is actually a push from repo as a service defined in Git. This is OK if you have a static name for your Jenkins server but not if you are using EC2 without Elastic IP.

* Not working at the moment. Changes to the Jenkinsfile and README.md are just ignored.
