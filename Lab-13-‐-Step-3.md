# Introduction to a Sample Flask Application - the "Geometry App"

Now lets take a look at a more "fully formed" Flask web application.

The big change here will be how we have Flask serve up web pages.  Instead of little snippets we return, we are going to define HTML templates.

Before proceeding make sure to stop any running instances of Flask.

## Clone the Instructor's Geometry App Repo

Open up a new terminal prompt and from within your home directory clone this repo:

```
git clone https://github.com/axbjos/inet4031-geometryapp-flask.git
```

Should look something like this:

<img width="719" alt="image" src="https://github.com/user-attachments/assets/35f7b632-7527-4544-aca6-a2b60820e92d" />


Change into the newly created directory:

<img width="480" alt="image" src="https://github.com/user-attachments/assets/a7fbd9ab-48a5-4e12-a030-ac0e95ab7fb9" />

List the files:

<img width="524" alt="image" src="https://github.com/user-attachments/assets/bc627eb1-b911-43d4-bd2f-a86aa8ac96ce" />

Notice that there is a sub-directory named "templates"   List the contents of templates.  Use "dir" or "ls" on Windows.  "ls" on Mac.

<img width="531" alt="image" src="https://github.com/user-attachments/assets/c21e58c7-1511-4e1e-99d0-7d4f07f36550" />


## Open Up the Geometry App in Visual Studio Code

Open up the folder in VS Code. GeometryCalcWeb.py is the "main" application file.

<img width="1193" alt="image" src="https://github.com/user-attachments/assets/52879fa8-c15d-411a-9e7b-b9fc1acea35f" />

## Run the Geometry App and Try It Out

Run the app.

Go back to your terminal prompt where you are in the inet4031-geometryapp-flask directory.

Remember that back in Step 2 we did not install Flask system-wide.  We installed it in an "Environment" so that it wouldn't impact other installed Python modules.  Let's do the same thing here:

Create a Virtual Environment.  Use the instruction provided here:

https://flask.palletsprojects.com/en/stable/installation/#virtual-environments

Or go back and look at Step 2.

Here is the instructor's example using Windows:

<img width="940" alt="image" src="https://github.com/user-attachments/assets/1091ba0e-9138-453b-9549-53f949c7622b" />

Let'r rip tater chip:

```
flask --app GeometryCalcWeb.py run
```

<img width="478" alt="image" src="https://github.com/user-attachments/assets/8698487a-c130-478a-936b-65b9183bc9e4" />


