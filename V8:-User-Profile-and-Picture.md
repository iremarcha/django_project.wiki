_users>models.py_ ==> `Profile(models.Model)`

Consola:

`python manage.py makemigrations`

`pip install Pillow`

`python manage.py makemigrations`

`python manage.py migrate`

Incluir la nueva entidad/modelo en el _users>admin.py_ importándolo, y registrándolo.

Consola:

En el _settings.py_, abajo del todo: `MEDIA_ROOT`, `MEDIA_URL`.

Modificar el _profile.html_ y el _urls.py_.

Para los usuarios cuyo perfil no tenga foto _django_project>media>default.jpg_

Para automatizar la creación de un perfil crear _users>signals.py_ y en _users>apps.py_: `def ready(self)`

