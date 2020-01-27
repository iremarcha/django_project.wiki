Console:

`python manage.py startapp users`

Copiar del archivo _apps.py_ y pegar en el archivo _settings.py_, en el apartado, INSTALLED_APPS, lo siguiente:

`user.apps.UsersConfig`

Abrir _views.py_ of de la app _users_ y definir la función register:

`def register(request):`
    `...`

Creamos en _django_project>users>templates>users>register.html_. A esta archivo se le pasa el form de la función register definida en el paso anterior, en el archivo _views.py_ de la app _users_

NOTA: Añadir token a cada form de TODO el proyecto por seguridad.

_urls.py_ del proyecto ==> incluir ahí la dirección de la función register()

¿Cómo almacenarlos en la database? En el _users>views.py>_`register()`

Añadimos un if-else para postear o generar un formulario en función del REQUEST_METHOD, y si se trata de un POST, validar y save() en la database.

cleaned_data ==> validated form data

Importamos messages de Django para mostrarlos si ha habido éxito.

Importamos redirect.

f ==> de python 3.6

¿Cómo añadirle más campos al registro?

Redefinimos el UserCreationForm en _users>forms.py>_`UserRegisterForm`
class Meta para redefinir los atributos de un User.  

users>views.py ==> cambiamos los formularios predefinidos de Django por los nuevos que acabamos de crear.

En la consola:

`pip install django-crispy-forms`

En _django_project>settings.py>_`INSTALLED_APPS` añadir: `crispy_forms` y al final del archivo: `CRISPY_TEMPLATE_PACK='bootstrap4'`

En _register.html_: 
{% load crispy_forms_tags %}
{{ form|crispy }}
                  








