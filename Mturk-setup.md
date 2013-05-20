# OSX 10.8.3
* Set up [AWS account] (https://aws-portal.amazon.com/gp/aws/developer/registration/index.html)
* Set up [MTurk Requester account] (http://requester.mturk.com/)
* Make sure you have set up an [access key] (https://portal.aws.amazon.com/gp/aws/securityCredentials).
* Download [Unix Command Line Tools](http://mturk.s3.amazonaws.com/CLTSource/aws-mturk-clt.tar.gz) and unpack in your development folder. We will be working in a folder called `~/dev/`. The current command line tools version we will be using is 1.3.1. Therefore, the resultant folder will be `~/dev/aws-mturk-clt-1.3.1`. If you choose to install in a different path, substitute as necessary in this documentation.
* Edit `~/dev/aws-mturk-clt-1.3.1/bin/mturk.properties` and set your access and secret keys.
* Run the following on the command line : `cd $HOME && if [ ! e .bashrc] ; then echo "$SHELL" > bashrc ; fi && echo "`cat .bashrc` ; export MTURK_CMD_HOME=\"$HOME\"/dev/aws-mturk-clt-1.3.1\nexport JAVA_HOME=`which java`" > .bashrc`
