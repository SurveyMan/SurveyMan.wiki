# OSX 10.8.3
* Set up [AWS account] (https://aws-portal.amazon.com/gp/aws/developer/registration/index.html)
* Set up [MTurk Requester account] (http://requester.mturk.com/)
* Make sure you have set up an [access key] (https://portal.aws.amazon.com/gp/aws/securityCredentials).
* Download [Unix Command Line Tools](http://mturk.s3.amazonaws.com/CLTSource/aws-mturk-clt.tar.gz) and unpack in your development folder. We will be working in a folder called `~/dev/`. The current command line tools version we will be using is 1.3.1. Therefore, the resultant folder will be `~/dev/aws-mturk-clt-1.3.1`. If you choose to install in a different path, substitute as necessary in this documentation.
* Edit `~/dev/aws-mturk-clt-1.3.1/bin/mturk.properties` and set your access and secret keys.
* Edit `~/dev/aws-mturk-clt-1.3.1/bin/mturk.properties` and change service_url to use https instead of http.
* Run the contents of the linked [gist](https://gist.github.com/etosch/1f8092efe1cd3767d9db)  on the command line (try clicking "view raw").
* The contents of your .bash_profile file should look like:
``export MTURK_CMD_HOME=/Users/jnewman/dev/aws-mturk-clt-1.3.1 ; export JAVA_HOME=/Library/Java/Home``