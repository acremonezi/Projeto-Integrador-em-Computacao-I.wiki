# Project Start up:

1. Create Virtual Environment
    1. `python3 -m venv venv`

2. Activate Virtual Environment:
    1. `source venv/bin/activate`

3.  Install Django Library:
    1.  `pip install django`
    2.  ```
        Collecting django
        Downloading Django-3.2.8-py3-none-any.whl (7.9 MB)
            |████████████████████████████████| 7.9 MB 6.6 MB/s 
        Collecting asgiref<4,>=3.3.2
        Using cached asgiref-3.4.1-py3-none-any.whl (25 kB)
        Collecting pytz
        Using cached pytz-2021.3-py2.py3-none-any.whl (503 kB)
        Collecting sqlparse>=0.2.2
        Using cached sqlparse-0.4.2-py3-none-any.whl (42 kB)
        Installing collected packages: asgiref, pytz, sqlparse, django
        Successfully installed asgiref-3.4.1 django-3.2.8 pytz-2021.3 sqlparse-0.4.2
        ```

4. Create Django Base Project: Name Chosen **certification**
    1. `django-admin startproject certification .`

5. Editar Settings.py
    1. `LANGUAGE_CODE = 'pt-BR'`
    2. `TIME_ZONE = 'America/Sao_Paulo'`
    3.  ```
        STATIC_URL = '/static/'
        STATICFILES_DIRS = (os.path.join(BASE_DIR, 'templates/static'),)
        STATIC_ROOT = os.path.join('static')

        MEDIA_ROOT = os.path.join(BASE_DIR,'media')
        MEDIA_URL = '/media/'</code>
        ```
    4. `import os`
    5. `'DIRS': [os.path.join(BASE_DIR, 'templates')],`

6. Criar app usuários, responsável pela autenticação dos usuários.
    1. `python3 manage.py startapp usuarios`

7. Editar plataforma_cursos/urls.py
    1.  ```
        from django.conf import settings
        from django.conf.urls.static import static
        ```
    2.  ```
        urlpatterns += static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
        urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
        ```

8. Template base:
    1.  ```
        <!doctype html>
        <html lang="pt-BR">
        <head>
            <meta charset="utf-8">
            <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
            <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.0/dist/css/bootstrap.min.css">
            <title>{% block 'titulo'%}{% endblock %}</title>
            {% block 'head' %}{% endblock %}
        </head>
        <body>
            <nav class="navbar navbar-dark bg-dark">
                <a class="navbar-brand" href="#">&nbsp&nbspPythonando</a>
                
            </nav>
            <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"></script>
            <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.0/dist/js/bootstrap.bundle.min.js" ></script>
            {% block 'body'%}{% endblock %}
            
        
        </body>
        </html>
        ```

9. Template Cadastro:
    1.  ```
        {% extends 'base.html'%}

        {% block 'titulo'%}
        Cadastro

        {% endblock%}

        {% block 'body' %}
        <div class="container">
            
        <div class="row">
            <div class="col-md-3">

            </div>
            <div class="col-md">
                <br>
                <h1>Cadastre-se</h1>
                <hr>
                <form method="POST" action="#">
                    <label>Digite seu nome:</label>
                    <input class="form-control" type="text" placeholder="Nome..." name = "nome">
                    <br>
                    <label>Digite seu Email:</label>
                    <input class="form-control" type="text" placeholder="E-mail" name = "email">
                    <br>
                    <label>Digite seu senha:</label>
                    <input class="form-control" type="password" placeholder="Senha" name = "senha">
                    <br>
                    <input class="btn btn-success btn-lg" type="submit">
                    <a href="#" class="btn btn-info btn-lg">Logar</a>
                </form>
            </div>
            <div class="col-md-3">

            </div>
        </div>

        </div>
        {% endblock %}
        ```

10. Template Login:
    1.  ```
        {% extends 'base.html'%}

        {% block 'titulo'%}
        Logar

        {% endblock%}

        {% block 'body' %}
        <div class="container">

        <div class="row">
            <div class="col-md-3">

            </div>
            <div class="col-md">
                <br>
                <h1>Login</h1>
                <hr>
                <form method="POST" action="#">
                    <label>Digite seu Email:</label>
                    <input class="form-control" type="text" placeholder="E-mail" name = "email">
                    <br>
                    <label>Digite seu senha:</label>
                    <input class="form-control" type="password" placeholder="Senha" name = "senha">
                    <br>
                    <input class="btn btn-success btn-lg" type="submit">
                    <a href="#" class="btn btn-info btn-lg">Cadastre-se</a>
                </form>
            </div>
            <div class="col-md-3">

            </div>
        </div>

        </div>
        {% endblock %}
        ```

11. Cria Banco de Dados:
    1. `python3 manage.py makemigrations`
    2. `python3 manage.py migrate`

12. Criar SuperUser:
    1.  `python3 manage.py createsuperuser`