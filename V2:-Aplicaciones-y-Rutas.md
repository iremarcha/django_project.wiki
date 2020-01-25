### V2: Aplicaciones y Rutas

Dentro de la carpeta del proyecto 'django_project'

`python manage.py startapp blog`

`tree`

Abrimos ahora el archivo views.py y lo completamos con:
* importación de HttpResponse
* def home(request)

En la app 'blog' creamos el archivo urls.py y escribimos:
* django_project>urls.py
* blog>urls.py
* blog>views.py

En urls.py del proyecto indicamos qué otros archivos debe visitar para seguir navegando. En este caso urls.py de blog. Y en cada url indicamos: (url en el navegador, dirección del método que cargará la vista dentro del proyecto, name='dentro de los archivos .html')



