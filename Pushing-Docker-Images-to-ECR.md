AWS CLI can be installed from here probably:
https://aws.amazon.com/cli/

I followed this guide to configure the AWS CLI to use my kjk0027 IAM account:
https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html

In my case, I had to create a profile that isn't the default profile and named it capstone. This probably won't be the case for everyone else, I just had to do it because my work laptop's default profile was already set. 

Once the AWS CLI is set up and logged into your account, run the push commands that ECR shows you.





To pull the image, I created an IAM user called ecr-user and gave it full admin access (very bad, need to change). In the future we should probably use a role instead and only give privs that allow it to authenticate with ECR (not sure how to do that rn). Anyway I configured the AWS CLI instance within the EC2's terminal to use the ecr-user IAM user as its default profile. I then ran the first push command from the ECR push commands (the one that authenticates with docker login) and after that I was able to use `docker pull` along with the uri to get the image pulled onto the instance. poggies