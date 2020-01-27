New urls on _**urls.py**_:
* password-reset
* password-reset/done
* password-reset-confirm/<uidb64>/<token>/

Nuevos archivos html en **_users>templates>users_**:
* _password_reset.html_, copiar de login.html
* _password_reset_done.html_, copiar de logout.html
* _password_reset_confirm.html_, copiar de password-reset.html
* _password_reset_complete.html_: password_reset_done.html

En _**settings.py**_ añadir: `EMAIL_BACKEND`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`

En **_login.html_**: añadir forgot password?
