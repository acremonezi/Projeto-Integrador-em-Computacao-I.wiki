# Python-Django-PyStack-Week
Application using: Python, Django and MySQL

1. Criação do ambiente virtual:
    1. `python3 -m venv venv`

2. Ativar o ambiente virtual:
    1. `source venv/bin/activate`

3.  Instalar as Bibliotecas:
    1. `pip install django pillow`

4. Criar a estrutura base do projeto Django:
    1. `django-admin startproject {nome_do_projeto} .`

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