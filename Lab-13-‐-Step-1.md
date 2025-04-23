# Step 1 - Containerize the PHP Crude CRUD application

In this activity you are going to containerize (yes that is a word in IT) the PHP Crud CRUD application.

## Review the Classic LAMP Stack Approach

In Lab 6 and 7 we worked with this application in a "classic" **LAMP** stack way.  

- We set up an Ubuntu Linux server (we used Ubuntu Linux because that's what Joe said, we could've used any Linux)
- Configured it (networking, server updates)  
- Installed the application dependencies like Apache, PHP, PHP MySQL Connector, Apache Module for Running PHP Code, etc.
- Deployed the application code - cloned the PHP Crude CRUD repo then copied all the files to /var/www/html
- Configured the application code - make sure that the database credentials used by the PHP code to access the database are correct.

In our Lab 9 "team" activity we did this all over again.  To deploy another PHP Crude CRUD application instance, we did all of the above steps all over all.

## Containerize PHP Crude CRUD

Here is the list of steps when using a containerized approach:

- Set up an Ubuntu Linux server
- Configure it (like make sure it has the correct network adapters
- Install Docker and make sure it works.

Those are the steps to preparing the server to run a containerize PHP Crude CRUD.

You did all of these steps in Lab 12.  If you did Lab 12 you should have an Ubuntu Server capable of running Docker managed containers.

These steps from our "classic" approach in Labs 6 and 7 are now going to be done very differently:

- Installed the application dependencies like Apache, PHP, PHP MySQL Connector, Apache Module for Running PHP Code, etc.
- Deployed the application code - cloned the PHP Crude CRUD repo then copied all the files to /var/www/html
- Configured the application code - make sure that the database credentials used by the PHP code to access the database are correct.

We are going to bundle all of this stuff into a "container." To deploy the PHP Crude CRUD app all we will need to do is deploy and run the container.

## Clone the Instructor's PHP Crude CRUD Docker Repo

Everything that follows assumes you successfully complete Lab 12!  Use  the same VM you created for Lab 12.

Clone the following repo to the VM you created in Lab 12. Log into the VM and clone it to you home directory:

https://github.com/axbjos/inet4031-phpcrudecrud-docker.git

Use the "git clone" command:

```
git clone https://github.com/axbjos/inet4031-phpcrudecrud-docker.git
```

In Lab 12 you learned how to connect Visual Studio Code to a remote server.  Open VS Code and open up the repo directory you just cloned:

![vscoderemotedocker](https://github.com/user-attachments/assets/a1a6cbbf-9fdd-4f73-a227-f434f37b0464)

This repository has all the same PHP Crude CRUD code as the one you used in Lab 7.

It include one additional file - the "Dockerfile"

Think of the Dockerfile as a list of instructions Docker will used to create our container. 

**Dockerfile Instructions**


