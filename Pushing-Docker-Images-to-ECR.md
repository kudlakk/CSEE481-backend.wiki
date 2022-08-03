AWS CLI can be installed from here probably:
https://aws.amazon.com/cli/

I followed this guide to configure the AWS CLI to use my kjk0027 IAM account:
https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html

In my case, I had to create a profile that isn't the default profile and named it capstone. This probably won't be the case for everyone else, I just had to do it because my work laptop's default profile was already set. 

Once the AWS CLI is set up and logged into your account, run the push commands that ECR shows you.
