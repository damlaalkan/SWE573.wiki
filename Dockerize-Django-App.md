Dockerize Django App

Install Docker
The first step is to install the desktop Docker app for your local machine:

[Docker for Mac](https://docs.docker.com/docker-for-mac/install/)
[Docker for Windows](https://docs.docker.com/docker-for-windows/install/)
[Docker for Linux](https://docs.docker.com/install/)

Create Tocker file

$ touch Dockerfile

# Pull base image
FROM python:3.10.2-slim-bullseye

# Set environment variables
ENV PIP_DISABLE_PIP_VERSION_CHECK 1
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Set work directory
WORKDIR /code

# Install dependencies
COPY ./requirements.txt .
RUN pip install -r requirements.txt

# Copy project
COPY . .


Create dockerignore

.venv
.git
.gitignore


Create docker-compose.yml

version: "3.9"
services:
  web:
    build: .
    ports:
      - "8000:8000"
    command: python manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/code  

Migrate database to postgreSQL

# django_project/settings.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "postgres",
        "USER": "postgres",
        "PASSWORD": "postgres",
        "HOST": "db",  # set in docker-compose.yml
        "PORT": 5432,  # default postgres port
    }
}


Run following code:

$ docker-compose up -d --build

$ docker-compose exec web python manage.py migrate

$ docker-compose exec web python manage.py createsuperuser

$ docker-compose down