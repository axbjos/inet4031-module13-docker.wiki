# Containerize the "Geometry App"

Whew!  Afterall that icky code stuff in Step 2 and 3 let's get back to some infrastructure. Let's containerize the Geometry App.

We have been working with the app on our laptops and now need to deploy our code into "production" so that users can have access to it.

A "traditional" approach would look something like this:

- Running Ubuntu (or whatever Linux our company uses) server.
- Install Flask and it's dependencies like we did on our laptops.
- Deploy the Geometry App code. In other words copy it out to the server somehow.
- Run it.

We don't want the traditional approach. We want to use containers.

So instead we need to use our container development system we set up in Lab 12 and build a Geometry App container.

## Clone the Code to Your Ubuntu Docker VM

Login to your Ubuntu Docker VM created in Lab 12 (and that you used back in Step 1 of this assignment).

Clone the repository of the Geometry App you created in Step 3.  Use yours not the instructor's.

So should be something that resembles this:

<img width="674" alt="image" src="https://github.com/user-attachments/assets/1a1b18de-b1e2-48ec-9655-058a3493bdfa" />

Open up Visual Studio Code and connect it remotely to the Ubuntu Docker VM:

<img width="1137" alt="image" src="https://github.com/user-attachments/assets/72f8a66c-b9a2-4b58-871b-3c6d49523a39" />

Add a Dockerfile with the following code:

```
#dockerfile for flask calculator app

FROM python:3.8-slim-buster
RUN apt-get update -y

EXPOSE 5000

COPY . /app
COPY templates /app

WORKDIR /app

RUN pip3 install -r requirements.txt

CMD ["python3", "GeometryCalcWeb.py"]
```

So you should end up with something looking like this:

<img width="904" alt="image" src="https://github.com/user-attachments/assets/83085cdd-3e35-41de-9773-653c9aa0bc50" />


In you repo you should also notice a "requirements.txt" file.  We didn't use this file in Step 3 because on our laptops Flask installed all of its dependencies automatically.  Here we need to manually install them all.

Rather than run a command for each dependency, put them in a file, and have pip read from that file.

If you don't have a requirements.txt file in your repo, add one and put this in it:

```
click==8.0.1
Flask==2.0.1
itsdangerous==2.0.1
Jinja2==3.0.1
MarkupSafe==2.0.1
Werkzeug==2.0.1
```

Notice the "base container" we are using:  python:3.8-slim-buster

Similar to the php:8.2-apache base container we used for PHP Crude CRUD, here we are using a base container that comes directly from the Python org itself.  Here is a link to the Python group's page on Docker Hub:

https://hub.docker.com/_/python

Python provides lots of different containers that one could use as the base container for a project.

# LAB 2 - STEP 1 - SUBMISSION ITEM #7

Question:  Search the web to find out which Linux is the python "slim buster" based on?  This "base container" already has stuff installed like Python.  Which means it too must've been created with a Dockerfile.  See if you can find it on GitHub in Python's repo.

## Build the Container

Now right-click on the container and build it:

<img width="882" alt="image" src="https://github.com/user-attachments/assets/c0b86384-9db1-4c5e-9bf9-661ece1d237d" />

Pick out a "tag" to use.  Just version it as "latest".  Here is what the instructor did:

```
inet4031geometryappflask:latest
```

You should see the newly created container image:

<img width="815" alt="image" src="https://github.com/user-attachments/assets/54010726-1dbe-4546-8461-90ef9a39acb2" />


Now run it:

<img width="944" alt="image" src="https://github.com/user-attachments/assets/95253b42-7200-477b-bf06-71dfe7398f9d" />

Put the IP address of your Docker VM into a browser and add the default Flask port at the end.

<img width="737" alt="image" src="https://github.com/user-attachments/assets/1afe9c47-e6ff-4595-9bf8-413c7abdaab3" />

# LAB 2 - STEP 1 - SUBMISSION ITEM #7

Take a screenshot of similar to the one above showing the Geometry App running as a container on the Ubuntu VM.

Answer the following question:

Question: Why did you have to use the IP address of the VM.  Why wouldn't 127.0.0.1 work?







