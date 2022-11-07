#Setup

Start by creating a new Django project. This code can live anywhere on your computer.  We can do all of the normal configuration from the command line:

create a new django_auth directory for our code on the Desktop
create a new virtual environment called .venv and activate it
install Django
create a new Django project called django_project
create a new Sqlite database with migrate
run the local server
Here are the commands to run:

* # Windows
* > cd onedrive\desktop\
* > mkdir django_auth
* > cd django_auth
* > python -m venv .venv
* > .venv\Scripts\Activate.ps1
* (.venv) > python -m pip install django~=4.0.0
* (.venv) > django-admin startproject django_project .
* (.venv) > python manage.py migrate
* (.venv) > python manage.py runserver

If you navigate to http://127.0.0.1:8000 or https://localhost:8000 you'll see the Django welcome screen. 

Django welcome page

![image](https://user-images.githubusercontent.com/28626390/200238960-9d9416db-e736-495d-83ca-1d3c646469b1.png)
