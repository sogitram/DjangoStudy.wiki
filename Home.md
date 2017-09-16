Welcome to the DjangoStudy wiki!

### [Django](https://www.djangoproject.com/)

##### virtual Envirnment
* virtualenv
<br>```sudo pip3 install virtualenv```
<br>```virtualenv ENV```
<br>```. env/bin/activate```
* [venv](https://docs.python.org/3/library/venv.html)
<br>```python -m venv myapp```
<br>
  ```
  python3.6 -m venv env --without-pip
  source env/bin/activate
  curl https://bootstrap.pypa.io/get-pip.py | python
  deactivate
  source env/bin/activate
  ```

  ##### start project
  * ```pip3 install django```
  * ```django-admin startproject mysite .```
  * ```python manage.py migrate```
  * ```python manage.py runserver```
  * app ```python manage.py startapp app-name```
  * [Model](https://docs.djangoproject.com/en/1.11/ref/models/)
  * add model ```python manage.py makemigrations app-name```
  * apply migrations ```python manage.py migrate app-name```

  ##### User
  * Create superuser ```python manage.py createsuperuser```
  * Delete superuser
  <br>```python manage.py shell``
  <br>```from django.contrib.auth.models import User```
  <br>```User.objects.get(username="yourname", is_superuser=True).delete()```

  ##### Ref Web
  * [Djanog Tutorial]((https://tutorial.djangogirls.org/ko/django_start_project/))
  * [Djangogirls](https://tutorial.djangogirls.org/ko/django_start_project/)
