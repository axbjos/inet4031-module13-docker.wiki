# Step 1 - Containerize the PHP Crude CRUD application

In this activity you are going to containerize (yes that is a word in IT) the PHP Crud CRUD application.

## Review the Classic LAMP Stack Approach

In Lab 6 and 7 we worked with this application in a "classic" **LAMP** stack way.  

- We set up an Ubuntu Linux server (we used Ubuntu Linux because that's what Joe said, we could've used any Linux)
- Configured it (networking, server updates)  
- Installed the application dependencies like Apache, PHP, PHP MySQL Connector, Apache Module for Running PHP Code, etc.
- Deployed the application code - cloned the PHP Crude CRUD repo then copied all the files to /var/www/html
- Configured the application code - make sure that the database credentials used by the PHP code to access the database are correct.

In our Lab 9 "team" activity we did this all over again.  To deploy another PHP Crude CRUD application instance, we did all of the above steps all over again.

## Containerize PHP Crude CRUD

Here is the list of steps to set up the server when using a containerized approach:

- Set up an Ubuntu Linux server
- Configure it (like make sure it has the correct network adapters
- Install Docker and make sure it works.

Those are the steps to preparing the server to run a containerized PHP Crude CRUD.

You did all of these steps in Lab 12.  If you did Lab 12 you should have an Ubuntu Server capable of running Docker managed containers.

These steps from our "classic" approach in Labs 6 and 7 are now going to be done very differently:

- Installed the application dependencies like Apache, PHP, PHP MySQL Connector, Apache Module for Running PHP Code, etc.
- Deployed the application code - cloned the PHP Crude CRUD repo then copied all the files to /var/www/html
- Configured the application code - make sure that the database credentials used by the PHP code to access the database are correct.

We are going to bundle all of this stuff into a "container." To deploy the PHP Crude CRUD app all we will need to do is deploy and run the container.

## Clone the Instructor's PHP Crude CRUD Docker Repo

Everything that follows assumes you successfully complete Lab 12!  Use  the same VM you created for Lab 12.

Clone the following repo to the VM you created in Lab 12. Log into the VM and clone it to your home directory:

https://github.com/axbjos/inet4031-phpcrudecrud-docker.git

Use the "git clone" command:

```
git clone https://github.com/axbjos/inet4031-phpcrudecrud-docker.git
```

In Lab 12 you learned how to connect Visual Studio Code to a remote server.  Open VS Code and open up the repo directory you just cloned:

![vscoderemotedocker](https://github.com/user-attachments/assets/a1a6cbbf-9fdd-4f73-a227-f434f37b0464)

This repository has all the same PHP Crude CRUD code as the one you used in Lab 7.

It includes one additional file - the "Dockerfile"

Think of the Dockerfile as a list of instructions Docker will use to create a container. 

**Dockerfile Instructions**

**FROM** - tells Docker what Base Container you want to use. Docker will download it from Docker Hub automatically. We could use a plain Ubuntu container and install Apache and PHP inside, but in the Container world chances are somebody already has a Base Container on Docker Hub that we can use that has PHP and Apache already installed.  Indeed the PHP folks themselves do, so we will use one of their containers.   Their container php:8.2-apache is not base on Ubuntu. It is based on another Linux - Alpine Linux. A very "lightweight" Linux often used as a base container.

Containers with PHP pre-installed can be viewed on Docker Hub here:  https://hub.docker.com/_/php

Click on "tag" and filter on "apache" to view info about our container.  You'll notice that 8.2 is not the most current base container.  That's fine.

**EXPOSE** - Since the container is going to be running a Web Application we need to "expose" TCP port 80

**RUN** - this section tells Docker which identifies which dependencies to install. In other words what should we "run" inside the container to install and configure the stuff we need.  Notice this different from what we did in Lab 7 where we did things like "sudo apt install php-mysql"  Instead we are running scripts inside the container.  And remember we are using Alpine Linux here so the process is different.  How did the instructor know what to do here?  Web search, look at the PHP Apache container folk's documentation.

COPY - This instruction tells Docker which Application files to copy to the container. Docker will looks for files in the current directory. We're going to copy all of our application files out to the container. So here we indicate to copy all files (hence the star "*") to the directory /var/www/html on the container.  This is similar to what we did in Lab 7. 

These instructions will result in:

- pulling the base container from Docker Hub
- the container will be a lightweight Alpine Linux container with PHP and Apache already installed
- configure the container for port 80
- install dependencies like the php mysql connector
- copy our PHP Crude CRUD app web application code into the container.

We will use these instructions to create a "just enough OS" virtualized container that bundles our application and it's dependencies together. 

## Build the Container

We could run the build command on the command line but lets have VS Code make it easy for us.

Right-click on the Dockerfile and select "build"

<img width="1129" alt="image" src="https://github.com/user-attachments/assets/e4e5d81a-5b9c-48af-89b3-ded2346b951f" />

VS Code / Docker will ask how you want to "tag" the container.  Typical syntax here is "container name" "colon" "container version.  

By default Docker will just use what ever the directory name is and tag the container as the latest - like this:

inet4031phpcrudecruddocker:latest

You can change the name:release to whatever you want though:

phpcrudecrud:1.0.0

The format for containername:version is very open.  Your future organization at work will have naming and release version rules.
Once complete then click on the "Docker" icon on the left (the whale with shipping "containers")

For the purpose of these instructions, the instructor is going to tag the container:

phpcrudecrud:1.0.0

As the container is being built you should be able to see the output in VS Code's terminal.  It will show the actual command line command VS Code used to build the container.  Here is the one for the instructor's container:

```
docker build --pull --rm -f 'Dockerfile' -t 'phpcrudecrud:1.0.0' '.'
```

So VS Code used the docker build command.   --pull means pull the base container if needed (php:8.2-apache)  -f means to use the Dockerfile format (there are others). -t to tag the image as phpcrudecrud:1.0.0

Now click on the Docker "container whale" icon on the left in VS Code:

<img width="813" alt="image" src="https://github.com/user-attachments/assets/b226c356-475b-47eb-8a64-950be3a2825d" />

In the "Images" sections you should see your tagged container.  Click the drop down to see the version of the container.

**Multiple Versions**

Let's pretend we make a change to the code and want to "version up" the container to 1.0.1.

Build the container again and indicate you want to tag it as version 1.0.1.

phpcrudecrud:1.0.1

You should now see to versions of your container image:

<img width="935" alt="image" src="https://github.com/user-attachments/assets/4ea5d84e-b262-4ed2-8cab-c776bc23348b" />

Now that our container is built, let's run it.

## Run the PHP Crud CRUD Container

Right click on one of the versions of the container and "Run" it.

<img width="1004" alt="image" src="https://github.com/user-attachments/assets/2bfb8193-d3ca-48f6-97df-6c6f4c1dc553" />

You only need to "Run" it.

"Run Interactive" would also log you into the container as "root".  You would only need to do this to troubleshoot a complex issue.

You should now see the running container:

<img width="997" alt="image" src="https://github.com/user-attachments/assets/1164bb51-73ce-41b8-ae9e-a6a745e635cd" />

Now put the IP address of your Docker VM into a browser:

<img width="676" alt="image" src="https://github.com/user-attachments/assets/09621036-83cc-4298-b1ed-d0093dfe2a95" />

Obviously we've only containerized the Web Application side of the PHP Crude CRUD app.  We have done nothing with the database side.

We start getting a little bit outside the scope of the course when talking about the database side.  Database architecture is a complex topic that could be a course all of it's own.

Databases are sometimes containerized. Sometimes not.  An application might have a containerized web "frontend" like we just build here, while the database might still be running non-containerized on Virtual Machines or even directly on hardware.

# LAB 13 - STEP 1 - SUBMISSION ITEM #1

Submit the following screenshots by putting them into a Word or Google Doc that you will share with the instructor.

- Screenshot of VS Code showing your running container and the contents of the Dockerfile (similar to what you see above in the examples)
- Screenshot of the browser displaying the PHP Crude CRUD home page.

