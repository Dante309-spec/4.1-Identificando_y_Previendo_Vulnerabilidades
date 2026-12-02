# 4.1-Identificando_y_Previendo_Vulnerabilidades


# Seguridad Web - Django

## Descripción

Proyecto académico desarrollado con Django para demostrar la prevención
de vulnerabilidades SQL Injection y Cross-Site Scripting (XSS).

La aplicación permite buscar películas almacenadas en SQLite.

## Tecnologías utilizadas

- Python
- Django
- SQLite
- HTML5
- Bootstrap 5
- Django ORM

## Requisitos

- Python instalado.
- Visual Studio Code (opcional).
- Navegador web.

## Instalación

Clonar o descomprimir el proyecto.

Entrar a la carpeta:

    cd seguridad_web

Crear el entorno virtual:

    python -m venv venv

Activar el entorno virtual en Windows:

    .\venv\Scripts\Activate

Instalar dependencias:

    pip install -r requirements.txt

## Preparar la base de datos

Ejecutar:

    python manage.py migrate

## Cargar películas de prueba

Ejecutar:

    python manage.py cargar_peliculas

## Crear administrador

Ejecutar:

    python manage.py createsuperuser

## Iniciar el servidor

Ejecutar:

    python manage.py runserver

Abrir:

    http://127.0.0.1:8000/

Panel administrativo:

    http://127.0.0.1:8000/admin/

## Medidas de seguridad

### Validación de entradas

Archivo: peliculas/forms.py

Se valida que el término sea obligatorio y tenga entre 2 y 100 caracteres.

### Consultas parametrizadas

Archivo: peliculas/views.py

Se utiliza Django ORM:

    Pelicula.objects.filter(titulo__icontains=termino)

### Escapado HTML

Archivo: templates/peliculas/buscar.html

Se utiliza:

    {{ termino }}

Django aplica escapado automático.

## Ejecutar pruebas automatizadas

    python manage.py test peliculas

## Evidencias

Las capturas se encuentran en la carpeta capturas/.

- 01_entrada_valida.png
- 02_entrada_invalida.png
- 03_busqueda_coincidencias.png
- 04_sin_coincidencias.png
- 05_escapado_xss.png
- 06_sql_injection.png

## Documentación

Consultar DOCUMENTACION_SEGURIDAD.md.

Proyecto académico de Seguridad en Aplicaciones Web.
