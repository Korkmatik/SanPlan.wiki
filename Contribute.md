# Setting up a development environment

First of all clone the repository:

`git clone https://github.com/Korkmatik/SanPlan.git`

Next build the docker images:

`docker-compose up --build`

After the build has finished you should create the database tables. For this run the following command:

`docker-compose run web sh -c "python manage.py makemigrations && python manage.py migrate"`

Now you can navigate to the `localhost:8000` and you should see the web page.

To create a Python virtualenv you should have `pipenv` installed. Go into the `web` directory inside the `SanPlan` project:

`cd web`

Now run the following `pipenv` command:

`pipenv install`

This will create a virtualenvironment and install all the requirements inside the `requirements.txt`

# Creating an admin user

To create an admin user you should be in the `web` folder of the `SanPlan` project:

`cd web`

Now you can run the following command:

`docker-compose run web python manage.py createsuperuser`

After that the dialog will guide you through the creation of the admin user. With this user you can log into the web app and you can also log into the Djano admin page which is under `/admin`