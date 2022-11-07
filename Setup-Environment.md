# Setup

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

## Django welcome page

![image](https://user-images.githubusercontent.com/28626390/200238960-9d9416db-e736-495d-83ca-1d3c646469b1.png)


# The Django auth app

Django automatically installs the auth app when a new project is created. Look in the django_project/settings.py file under INSTALLED_APPS and you can see auth is one of several built-in apps Django has installed for us.

## django_project/settings.py


    INSTALLED_APPS = [

    "django.contrib.admin",

    "django.contrib.auth",  # Yoohoo!!!!

    "django.contrib.contenttypes",

    "django.contrib.sessions",

    "django.contrib.messages",

    "django.contrib.staticfiles",

    ] 

To use the auth app we need to add it to our project-level urls.py file. Make sure to add include on the second line. I've chosen to include the auth app at accounts/ but you can use any url pattern you want.

# django_project/urls.py

    from django.contrib import admin
    from django.urls import path, include # new

    urlpatterns = [
        path("admin/", admin.site.urls),
        path("accounts/", include("django.contrib.auth.urls")),  # new
    ]
The auth app we've now included provides us with several [authentication views](https://docs.djangoproject.com/en/4.0/topics/auth/default/#module-django.contrib.auth.views) and URLs for handling login, logout, and password management.

The URLs provided by auth are:

    accounts/login/ [name='login']
    accounts/logout/ [name='logout']
    accounts/password_change/ [name='password_change']
    accounts/password_change/done/ [name='password_change_done']
    accounts/password_reset/ [name='password_reset']
    accounts/password_reset/done/ [name='password_reset_done']
    accounts/reset/<uidb64>/<token>/ [name='password_reset_confirm']
    accounts/reset/done/ [name='password_reset_complete']

There are associated auth views for each URL pattern, too. That means we only need to create a template to use each!

## Login Page

Let's make our login page! Django by default will look within a templates folder called registration for auth templates. The login template is called login.html.

Create a new directory called templates and within it another directory called registration.

    (.venv) > mkdir templates
    (.venv) > mkdir templates/registration

Then create a templates/registration/login.html file with your text editor and include the following code:

    <!-- templates/registration/login.html -->
    <h2>Log In</h2>
    <form method="post">
      {% csrf_token %}
      {{ form.as_p }}
      <button type="submit">Log In</button>
    </form>

This is a standard Django form using POST to send data and {% csrf_token %} tags for security concerns, namely to prevent a [CSRF Attack](https://www.netsparker.com/blog/web-security/csrf-cross-site-request-forgery/). The form's contents are outputted between paragraph tags thanks to {{ form.as_p }} and then we add a "submit" button.

Next update the settings.py file to tell Django to look for a templates folder at the project level. Update the DIRS setting within TEMPLATES as follows. This is a one-line change.

# django_project/settings.py
    TEMPLATES = [
        {
            ...
            'DIRS': [BASE_DIR / "templates"],
            ...
        },
    ]

Our login functionality now works but to make it better we should specify where to redirect the user upon a successful login. In other words, once a user has logged in, where should they be sent on the site? We use the LOGIN_REDIRECT_URL setting to specify this route. At the bottom of the settings.py file add the following to redirect the user to the homepage.

# django_project/settings.py
LOGIN_REDIRECT_URL = "/"
We're actually done at this point! If you now start up the Django server again with python manage.py runserver and navigate to our login page at http://127.0.0.1:8000/accounts/login/ you'll see the following.

![image](https://user-images.githubusercontent.com/28626390/200241200-7821d0d0-222d-46b1-bf23-e7f8a73eae74.png)

## Step by Step Login Process

1. Home Page

![image](https://user-images.githubusercontent.com/28626390/200242198-37a6bce1-fda9-4486-8e02-160357f336d9.png)

2. Click "Login in" with admin username & password 

![image](https://user-images.githubusercontent.com/28626390/200242305-ca79198b-757a-462a-aca5-528f774cae5b.png)

3. See the logged in page

![image](https://user-images.githubusercontent.com/28626390/200242428-9651b13d-c84f-43e4-beef-53903fad75d1.png)

4. Log out 

5. Go to Admin page http://localhost:8000/admin/login/?next=/admin/ 

![image](https://user-images.githubusercontent.com/28626390/200242608-463b92bc-7440-4110-a21f-4780f1520026.png)

6. Login with credentials 

6. See the administration portal

![image](https://user-images.githubusercontent.com/28626390/200242803-9c9dc165-7c66-4c59-964f-0e59c5cb7089.png)

7. Add new user

![image](https://user-images.githubusercontent.com/28626390/200242932-16ae0997-7ed6-48bd-974b-c2511869f430.png)

8. Give more user details

![image](https://user-images.githubusercontent.com/28626390/200243059-c884d85a-8568-422f-81b2-567664e0006e.png)



