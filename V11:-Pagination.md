**Part I**
1. _**Cargar json**_: incluir en la carpeta del proyecto el json.
2. _**views.py**_: incluir PostListView(...) paginate by 5
3. _**home.html**_: abajo, añadir 1 if principal y dentro 3 más:
   * if has_previous
   * for rango de páginas
   * if has_next

**Part II**
1. _**views.py**_: UserPostView(ListView) igual que PostListView. Dentro: 
   * cambiar template
   * añadir una función de una query (importar 2: get_object_or_404 y User)
2. _**urls.py**_: ('user|<str:username>', UserPostListView.as_view(), name='user-posts')
3. _**user_posts.html**_: copiar del home. Cambiar título #resultado de búsqueda. Cambiar el nombre del autor en home y en post_detail y en user_posts para que se redirija a los posts de user.


