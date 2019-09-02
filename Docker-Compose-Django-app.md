## Compose Django in Docker
- reference [tutorial](https://docs.docker.com/compose/django/)
- [Docker compose official documentation](https://docs.docker.com/compose/)

### Add Dockerfile
Create a new file called Dockerfile in your project directory.
sample Dockerfile:
```
FROM python:3
ENV PYTHONUNBUFFERED 1
RUN mkdir /code
WORKDIR /code
COPY requirements.txt /code/
RUN pip install -r requirements.txt
COPY . /code/
```
- The parent image is modified by adding a new code directory. 
- The parent image is further modified by installing the Python requirements defined in the requirements.txt file.

### Setup requirements.txt
This file is used by the RUN pip install -r requirements.txt command in your Dockerfile.
sample requirements.txt:
```
Django>=2.0,<3.0
psycopg2>=2.7,<3.0
```

### Create docker-compose.yml
The docker-compose.yml file describes the services that make your app. 
sample docker-compose.yml file:
```
version: '3'

services:
  db:
    image: postgres
  web:
    build: .
    command: python manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/code
    ports:
      - "8000:8000"
    depends_on:
      - db
```
- The compose file also describes which Docker images these services use, how they link together, any volumes they might need mounted inside the containers. 
- Finally, the docker-compose.yml file describes which ports these services expose. 
- This file defines two services: The db service and the web service.

### Create a django project
```
sudo docker-compose run web django-admin startproject composeexample .
```
- This instructs Compose to run django-admin startproject composeexample in a container, using the web service’s image and configuration.
- includes two steps:
  - Build web images: Because the web image doesn’t exist yet, Compose builds it from the current directory, as specified by the build: . line in docker-compose.yml
  - Create a django app: Once the web service image is built, Compose runs it and executes the django-admin startproject command in the container. This command instructs Django to create a set of files and directories representing a Django project.

### Connect db
inside django project directory, edit settings.py:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'HOST': 'db',
        'PORT': 5432,
    }
}
```
- These settings are determined by the postgres Docker image specified in docker-compose.yml.

### Run docker compose
Run docker-compose up and Compose starts and runs your entire app.
run this command from the top level directory for your project:
```
$ docker-compose up
```
- need to modify `allowed_hosts` in settings.py
- the django app can be viewed from `http://localhost:8000`