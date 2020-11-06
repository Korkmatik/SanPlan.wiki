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