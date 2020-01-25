### V5: Database, Migraciones y Creación de modelos

Vamos a _models.py_ de la app 'blog' y definimos el modelo 'Post'

En consola:

`python manage.py makemigrations`

`python manage.py sqlmigrate blog 0001`

`python manage.py migrate`

`python manage.py shell`

En _views.py_ en app _blog_, ahora podremos recoger los objetos de base de datos, y meterlos en la variable 'context' de la siguiente manera:

`'posts': Post.objects.all()`

Añadimos este nuevo modelo en el archivo _admin.py_ de nuestra app _blog_ así: admin.site.register(Post)