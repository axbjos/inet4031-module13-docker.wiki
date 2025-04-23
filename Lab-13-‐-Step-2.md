# Introduction to Python Flask

We are going to take a break from Containers for the moment and learn about a new Web Application development framework called "Flask."

The Flask "framework" using Python as it's programming language.

## Set Up a Flask Development Environment

To learn about Flask we are not going to use containers or virtual machines for that matter.

For all the steps that follow - you could do them on one of your Ubuntu Virtual Machines, but honestly just do the following on your Mac or Windows Laptop.

All instructions that follow are lifted directly from the Flask documentation.

## Install Flask

Earlier in the semester we made sure Python was installed on our Mac/Windows laptops and installed a Python package called "Jupyter" which implements a "notebook" style of computing environment for developing Python code.

The process for installing Python modules is largely the same for any module.

We will be following the directions located here on the Flask website:

https://flask.palletsprojects.com/en/stable/installation/

Open up a Terminal prompt.  Make sure you are in your home directory.  The following instruction will be showing Windows screenshots.  Remember if you can't translate from Windows to Mac and vice versa...you really should consider getting out of IT right now...

<img width="552" alt="image" src="https://github.com/user-attachments/assets/ef9be630-a23e-4d57-8f26-08f9d6782443" />

Create a new directory called "myproject"  Why "myproject"?  I dunno why not?  Seems like a good sample app name and it is what the Flask docs use for their examples too:

<img width="611" alt="image" src="https://github.com/user-attachments/assets/dc976324-4e0f-43dd-b884-9f4b80739424" />

Now at this point you have a decision to make.  The question you need to answer is whether to use a Python "Environment" or not.

Notice at the top of the Flask documentation page here:

https://flask.palletsprojects.com/en/stable/installation/

That is lists all of the "dependencies" (there's that word again) that will be installed when we install Flask.  Flask isn't just a "thing", like all software today it is a bunch of "things."

Sometimes the software "things" we install aren't compatible with one another.  You work long enough in IT and one day you will find yourself in a situation where you have some software installed, you install some additional software, and suddenly that prior software you had installed is now broken.  Something about the new software broke the previous software.

This happens more often than we'd like.

If you are a "power user" of Python - you will have lots of modules installed.  Maybe modules like numpy, scipy, matplotlib, jupyter.  And it is all working just fine.

But now you want to install Flask - which is going to also install some other non-trivial and scary looking modules (I mean one of the Flask module dependencies is literally named 'ItsDangerous').

I don't want these new and unfamiliar modules to break something I'm already using. 

We can circumvent this by creating a "Python Environment."  This "Environment" will be "blank."  Installed modules will only be installed into this "Environment" and won't disturb anything in our main Python installation.

Pro-Level Python coders use Environments all...the....time.

So lets do so here.  Make sure you are in the directory you created earlier and do this (again these instructions are lifted directly from the Flask documentation):

Mac/Unix/Linux
```
python3 -m venv .venv
```

Windows
```
py -3 -m venv .venv
```

You should see that the directory now has a .venv sub-directory.

<img width="413" alt="image" src="https://github.com/user-attachments/assets/f969bf63-87dd-4881-81cd-0cfda9fd8dce" />

Now activate the environment:

Mac/Unix/Linux
```
. .venv/bin/activate
```

Windows
```
.venv\Scripts\activate
```

Notice that your prompt is now changed to something like this:

<img width="397" alt="image" src="https://github.com/user-attachments/assets/635173d9-1ea7-41fa-8d78-01da8de25134" />

The "Environment" is now activated.  Everything we do from this point forward will have no impact on other Python Modules we may have installed on the system.

Now install Flask and its dependencies:

```
pip install Flask
```

You will notice a LOT of stuff scroll by. You should see all of Flask's dependencies installed as well.  This is a web development Framework - so what we just installed is a pretty hefty deal.

## Create Very Basic Flask Website

Now lets create very basic piece of code that implements a simple "Hello World" website.

Use Visual Studio Code (or whatever editor you want) to add a new file to your environment.  Name it hello.py

<img width="1144" alt="image" src="https://github.com/user-attachments/assets/c1c5a81a-4cc9-4f52-9a46-d6989b1b8469" />

Add this code to hello.py

```
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

Not much here, but there is a LOT going on. There is a lot of plumbing here that we don't see.

- First the code does an import of the Flask module.  Makes sense right?  We installed the Flask module and now the code is going to use it.
- The "app" variable will be loaded the with name of our app when we run it.  Yes this is weird. But this is how modern web frameworks are.  They tend to be very 'obfuscated' - the meaning of a code statement is not often clear.
- The @app.route("/") statement. In general programming parlance this is called a "decorator."  The function definition "def hello_world()" is decorated.  The decorator determines when this function will be invoked.  In past Python endeavors you invoked functions by calling them from within your code.  Not so here!  Instead this function will be invoked when a particular "route" is browsed using a browser.

Best to just try it out I think.

## Run the Simple Flask Web Site

Flask has a build-in webserver, so all we need to do is run the app.

```
flask --app hello run
```

To run a Flask application we must use the "flask" command.  This is more than just Python code.  This is an entire web development stack we're turning on.

You should see something like this:

<img width="865" alt="image" src="https://github.com/user-attachments/assets/87211aa7-92e5-4adb-bd40-078b8e4e95a2" />

Browse the website by putting that URL into your browser:

<img width="728" alt="image" src="https://github.com/user-attachments/assets/8f2c8883-fb19-49d1-a6e1-0a820877fc7b" />

# LAB 13 - STEP 2 - SUBMISSION ITEM #2

Submit a screenshot of your running simple Flask web page.

Answer the following Questions

# Question 1 - Why did Flask say to use 127.0.0.1 as the ip address?
# Question 2 - Why did Flask run the webserver on port 5000 versus the standard port 80?
# Question 3 - When you browsed 127.0.0.1 how did Flask know what web page to generate?

# LAB 13 - Step 2 - SUBMISSION ITEM #3

Update the hello.py file.

Make a change to the HTML code returned in the "hello" function.  Add another paragraph tag like this:

```
return "<p>Hello, World!</p><p>I really like instructor Joe. He taught me so much, I should appreciate him more.</p>"
```

Stop the server using CONTROL-C

Then restart it.

Refresh the web page and submit a screenshot showing the newly added text.

# LAB 13 - Step 2 - SUBMISSION ITEM #4

Add another route.

Modify the code so it looks like this (pay attention to the quotation marks used):

```
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return '<p>Hello, World!</p><p>I really like instructor Joe. He taught me so much. I should appreciate him more.</p><a href="/aboutme">About Me</a>'

@app.route("/aboutme")
def about_me():
    return '<p>I am a student at the University of Minnesota.  Welcome to my Flask Website!</p><a href="/">Home</a>'

```

Save the modified hello.py file.

Stop the server using CONTROL-C

Restart the Server.

Take and submit screenshots of what you see.  They should look like this:

Home page:

<img width="623" alt="image" src="https://github.com/user-attachments/assets/cdefcfe0-570d-46c3-abf3-51bc41edbef4" />

Click on the "About" link and you should get:

<img width="644" alt="image" src="https://github.com/user-attachments/assets/06edc696-60c8-4a0f-a411-113848464a30" />

Then click the "Home" link to go back the main page.

Just submit the home page and about page screenshots.

# Question 4 - Explain what you just did and why the code is doing what it is doing.

