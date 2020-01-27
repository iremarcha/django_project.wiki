V7: Login and Logout System

En _django_project>urls.py_: importar las views de django.contrib.auth y crear 2 paths, el de login y el de logout.

En _users>templates>users>login.html_: copiamos el contenido del _register.html_

Da error al darle al Log In porque tiene configurada una url que aún no existe. Así que en el settings.py  configuramos `LOGIN_REDIRECT_URL='blog-home'` para redirigir.

En _users>templates>users>logout.html_: copiamos el contenido del _register.html_. Borramos lo de crispy.

En _blog>templates>blog>base.html_: añadir urls nuevas del login y del logout. Añadir condición de user.is_authenticated.

¡Restrictions! Cuando intentamos acceder a sitios que no podemos. Probamos creando una nueva vista: profile.
* copiamos y pegamos login.html en profile.html, lo vaciamos y mostramos sólo el nombre del user.
* lo añadimos en las urls del proyecto urls.py 
* lo añadimos en base.html

Para evitar que alguien no se haya autenticado p.e., accede al profile de orto, añadir la anotación o "decorator" en views.py: @login_required (importando previamente su librería).

¡OJO! Django expulsa, debido a esa anotación, al usuario a la página de login por defecto, y esa es 'account/login' pero da problemas, así que la reconfiguramos en _settings.py_, abajo: `LOGIN_URL='login'`


