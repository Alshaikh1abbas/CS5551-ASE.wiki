### Team Lab Details:
* **Abbas Alshaikh https://github.com/Alshaikh1abbas/CS5551-ASE**
* **Claude Aloumon https://github.com/aloumon/CS5551-ASE**

### Requirements:
1. Create AWS User. <br>
https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html
2. Install aws cli. <br>
https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html
3. Configure aws cli. <br>
https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html
4. (Optional) Create the AWS serverless backend following below steps. <br>
https://docs.aws.amazon.com/lambda/latest/dg/with-s3-example.html

### Workflow:
**Step 1:**<br>
• First we needed to create an IAM User in our AWS Account.<br>
And we did and here is screenshoot of user created. <br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_10/1_aws_account.png)<br><br>

**Step 2:**<br>
• Installing AWS CLI is needed for completing the lab 10.<br>
First we installed the **AWS CLI** and here is screenshoot of it. <br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_10/2_aws%20cli.png)<br>
Now, To make sure we installed we had to run this command 'C:\> aws --version' . <br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_10/2_aws%20cli2.png)<br>
As you see it says we have version 2.0.6 of AWS CLI.<br><br>

**Step 3:**<br>
• Now Quickly we had to do the Configuring of the AWS CLI. <br>
As the results here is the screenshoot of it. <br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_10/3_confgure_aws_cli.png)<br>
Also, here setting the profile to default with this command 'aws s3 ls '. <br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_10/3_profile_default.png)<br><br>

**Step 4:**<br>
• Finally, we do some of backend commands.<br>
Creating group named as "Lab10" with this command below: <br>
'aws iam create-group --group-name Lab10'.<br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_10/4_creating%20group.png)<br>
Here result on AWS website account appears of group created.<br>
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_10/4_prove-of_creating_group.png)<br>
and Perfectly Done!! <br><br>

### For video check this link below:
[Click Here](https://www.youtube.com/watch?v=d8LPbctur2g&feature=youtu.be)

### Source Code:
[Click Here](https://github.com/Alshaikh1abbas/CS5551-ASE/tree/master/Lab_9)

### Conclusion: 
In conclusion, we were able to do lab 10 and do AWS Lambda. and learn how to create AWS account and manage it from cmd on our machine, also learned how to do some of backend commands. The lab 10 is easy to preformed and wasn't hard at all just takes time to do.