# Deploy a Node.js Application On AWS EC2 Server

### Team Lab Details:
* **Abbas Alshaikh https://github.com/Alshaikh1abbas/CS5551-ASE**
* **Claude Aloumon https://github.com/aloumon/CS5551-ASE**

### Lab 7: Requirements:
• How to Deploy a Node.js Application On AWS EC2 Server?
• Create a MongoDB and connect to it with local machine or EC2?

### Lab 8: Requirements:
1. Execute following command:<br>
• Sign up for MongoDB Atlas.<br>
• Cluster creation.<br>
• Cluster Connection.<br>
• Connection to application.<br>
• Creating Collection.<br>
• Database Creation.<br>
• creation of the API using post/get/ method.<br><br>

### Workflow (STEPS):
1. Create account on aws.
2. Launch an EC2 instance.
3. SSH into your instance.
4. Install Node.js.
5. Install Git and clone repository from GitHub.
6. Start the node.js app.
7. Keep App running using Pm2.
8. Follow the lab 8 steps.
<br>

## Step-By-Step: 

**Here is list of screenshot displaying steps & some results at end.**
1. Create account on aws.
- After creating the account and providing all the required information and fill the signup form we jump to next step.
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_7/p1.png)<br><br>

2. Launch an EC2 instance.
- We had  choose Amazon Machine Image for launching our instance.
- And Next Add Storage button.
- After generating the key pair we clicked on Launch Instances button.
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_7/p2.png)<br><br>

3. SSH into your instance.
- we used putty app to be connected with our EC2 remote server.
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_7/p3.png)<br><br>

4. Install Node.js.
- Then, we installed node by typing “node  -v ” on our terminal, and showed we on  v12.4.0 on terminal.
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_7/p4.png)<br><br>

5. Install Git and clone repository from GitHub.
- as we did in prevous labs we installed and git and clone from github too.
- Now the command to install was 'sudo apt-get install git'
- Then, CLONE APP ON SERVER.
'git clone https://aemwaqas60@bitbucket.org/aemwaqas60/node-basics.git'
- After cloning the repository, we run 'cd node-basics' command.  
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_7/p5.png)<br><br>

6. Start the node.js app.
- Now, we run the following command inside our project directory:
- 'npm install'
- 'node app.js'
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_7/p6.png)<br><br>

7. Keep App running using Pm2.
- Finally, access the web after typing those commands in same order.
- 'npm install pm2 -g'
- 'sudo pm2 start app.js'
- 'sudo pm2 startup'
- 'PM2 list'
![](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_7/P7.png)<br>
**Note: These pictures were ordered consecutively according to the above mentioned steps.** <br>

### For video check this link below:
[Click Here](https://www.youtube.com/watch?v=A-F-Qkx8lJ4&feature=youtu.be)

### Source Code:
[Click Here](https://github.com/Alshaikh1abbas/CS5551-ASE/blob/master/Lab_7/source%20code.txt)

### All other files:
[Click Here](https://github.com/Alshaikh1abbas/CS5551-ASE/tree/master/Lab_7)

### Close stpes on Lab 8: 'my partner wiki'.
[Click Here](https://github.com/aloumon/CS5551-ASE/wiki/Lab-8)


### Conclusion: 
In conclusion, Finally, I can access the app on my browser!! We were able to create and do Lab7 and was easy and was next step of lab 6. Also, we learned how to deploy a Node.js application On AWS EC2 Server and complete the lab 7 as asked.