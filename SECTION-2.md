# DEMONSTRATION OF APPLICATION


Application is deployed on Aws using EC2 instance and user's images are uploaded to S3 bucket.

1. Create ec2 instance using AWS console-

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/EC2%20instance.PNG)

2. Connect to the instance using Putty


![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/putty.PNG)

3. Pull image from docker-hub into ec2 instance using command

sudo docker pull sampathkumar2031/aws

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/docker%20pull.PNG)

4. Run Docker image using the command.

sudo docker run -dp 3000:3000 sampathkumar2031/aws

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/sudo%20run.PNG)


5. Navigate to 54.183.42.176:3000/user/index to display all user's

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/WhatsApp%20Image%202022-03-01%20at%203.04.33%20AM.jpeg)

6. Click on Users to Display each individual profile.
Profile-1

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/profile%201.PNG)

Profile-2

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/profile2.PNG)


S3 Bucket and Code to implement images from bucket:
![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/Screenshot%20(219).png)


