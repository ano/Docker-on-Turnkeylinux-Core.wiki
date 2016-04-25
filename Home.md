#Prerequisites
+ Google Chrome + Simple Docker UI extension
+ TKLBAM (S3/AWS) API Key (will be provided)
+ TurnkeyLinux LAPP

#Introduction

## Why do it? 
Speed up the process from development to deployment

##How to do this?
Bring development environment as close as possible with the production environment.

##What you'll need to do?

- Connect to a Docker host
- Pull in an image from the registry
- Spin Up a Container from the image
- Spin down a container
- Use git to pull in a customized container

#Overview of Workshop
#Instructions

Open up Google Chrome 
Download and Install Simple Docker UI extension
Use Simple Docker UI extension to do the following

# Pull in an Image
Here we'll pull in a docker image for use in our Docker Host
- Got to **Settings**, put http://159.203.224.179:2375 into the address bar. Click Verify and then Save.
- Go to **Images**, search for ***TurnkeyLinux/LAPP-14.1***, click on the star to "pull" the image in to your docker host for usage

#Spin Up a Container
- In **Images** click on the ***TurnkeyLinux/LAPP-14.1*** image link
- Click **Deploy Container** to deploy the container onto the Docker Host, leave the defaults and click RUN. The container will now be available on your Docker Host
- Click containers to check what containers are running, take note of the ports being mapped. The format is HOST PORT->CONTAINER PORT
- As an example, To SSH into the container with the port mappings below you would SSH into port 32797
```	
32797->22
32796->2375
32795->12320
32794->12321
```
Exercise:
1. Spin up Another based on the same image
2. Stop a Container
3. Remove a Container



