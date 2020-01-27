1. _**forms.py**_
   * `UserRegisterForm` 
   * `UserUpdateForm` (sólo se podrá editar editar el password)
   * `ProfileUpdateForm` (sólo se podrá editar una imagen) (importar Profile from _.models_)
2. _**views.py**_
   * importar los dos Forms
   * dentro de `profile()`, crear `vars form` -> `context` -> `render( , , context)`
   * dentro de los forms (instance... para enumerar los valores)
3. _**profile.html**_: coger la parte central de _register.html_ y pegar (`enctype` en el form!!)
4. _**models.py**_: `save(self)` -> cambiar size de la imagen antes de guardar el modelo.
5. _**home.html**_: añadir imagen de los users en los posts -> `<img src="...">`
