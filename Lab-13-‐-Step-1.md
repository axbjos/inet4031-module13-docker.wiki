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