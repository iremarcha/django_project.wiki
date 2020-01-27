Para usar las plantillas por defecto de Django para dar forma a las vistas que conocemos (vista de lista, de detalles, de creación, de eliminación, ...) en vez de usar las funciones `def home(...)` crearemos clases y heredaremos la funcionalidad de las vistas predefinidas de Django que importaremos. Clases que crearemos en _blog>views.py_:
* class PostListView(ListView)
* class PostDetailView(DetailView)
* class PostCreateView(LoginRequiredMixin, CreateView) (Mixin sirve para evitar que entremos en la vista sin estar logueados).

**PARTE I**
1. _**urls.py**_: en los paths, las functions que se les pasa como 2º parámetro: className.as_view(). Lo demás permanece igual. Si es Details, hay que pasar un id, luego, el primer argumento: 'post|<int:pk>'. Si es create, nada nuevo.
2. _**post_detail.html**_: copiar de home.html cambiar el objeto 'post' por 'object'. Eliminar for. Añadir botón de update y delete.
3. _**home.html**_: añadir el link en el nombre de cada post.
4. _**post_form.html:**_ copiado de register.html
5. _**post_confirm_delete.html**_: cancel o confirm
6. _**base.html**_: añadir link de crear post.
7. _**models.py**_: def get_absolute_url(self) //import reverse para que cuando crees el post sepa volver a su vista detallada.

**PARTE II**

_**urls.py**_:
* update -> post|<int:pk>|update|,... asView(), ...)
* delete -> post|<int:pk>|delete|,... asView(), ...)




