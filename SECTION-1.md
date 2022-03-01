# INTRO AND PURPOSE EVALUATION

A.Intro to Project: This is simple Ruby on Rails project to create an application that implements only a LITTLE of a Photo Sharing site --specifically the comments section--with data that you pre-enter into a SQL-Lite database.

B.how to deploy such an application to AWS EC2. You will also set up an S3 bucket and store your photo files there which are then referenced inside your database entries appropriately.

**Docker**: Docker is an open-source containerization platform. It enables developers to package applications into containers—standardized executable components combining application source code with the operating system (OS) libraries and dependencies required to run that code in any environment. Steps to create Docker images:

1. Create Dockerfile that builds a Docker image. The image contains all the dependencies that the application requires.

2. Build an image by using the following command

docker build -t r_aws.

3. Run container on 3000 port.

docker run -dp 3000:3000 r_aws


![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/docker%20build%20and%20run.PNG)



4. Push the image to docker-hub by following commands.

docker tag r_aws SVANAJAVAKA/r-aws

docker commit "72712e043adc" "SVANAJAVA"/r-aws

docker push "SVANAJAVA"/r-aws

![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/push%20to%20hub.png)



5. Check Docker-Hub Profile.


![](https://github.com/Sampathkumar2031/R-AWS/blob/main/wiki%20images/docker%20profile.PNG)


