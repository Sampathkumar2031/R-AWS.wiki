# what happens when an instance stops running?

Using AMI we can prevent re-setup for our environment and data.

To create images--

Right click on EC2 instanceID -> select Image and Template-> Create Image. 

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/EC2%20Image%20create.jpeg)

Note, during this process EC2 instance is going to be shut down.

After a few minutes, your AMI is prepared to place it into use. Click on “Image” => “AMIs”

You can see your just created AMI is there.

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/EC2%20Image%20create.jpeg)



Click on "Launch" to launch a new instance with the AMI. This instance can be added to the existing security group. Now we can access this instance through the ssh terminal after a few minutes setting up the instance.

Then use docker run -dp 3000:3000 kbyrosu/r-aws command to run the image.

