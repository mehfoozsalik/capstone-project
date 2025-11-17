Follow these steps to install

--> python -m venv env
--> .\env\Scripts\activate
--> pip install django djangorestframework mysqlclient djoser mypy
--> pipenv shell
--> cd .\littlelemon\
--> python manage.py makemigrations
--> python manage.py migrate
--> python manage.py createsuperuser
--> python manage.py runserver
