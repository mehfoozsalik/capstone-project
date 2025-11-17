Follow these steps to install

</br> python -m venv env
</br> .\env\Scripts\activate
</br> pip install django djangorestframework mysqlclient djoser mypy
</br> pipenv shell
</br> cd .\littlelemon\
</br> python manage.py makemigrations
</br> python manage.py migrate
</br> python manage.py createsuperuser
</br> python manage.py runserver
