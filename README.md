# UL · UTEC LEARN

Plataforma de aprendizaje en línea (LMS) hecha con Django para la UTEC Tulancingo. Proyecto académico (2022), sin mantenimiento.

## Funciones

Hay tres tipos de usuario, cada uno con su panel:

- **Administrador:** alta y baja de usuarios y avisos.
- **Instructor:** tutoriales con video, apuntes, y cuestionarios con preguntas y respuestas.
- **Alumno:** consulta de cursos, tutoriales y apuntes, cuestionarios con resultados, y perfil.

Los modelos están en `elearn/models.py`: `User`, `Profile`, `Announcement`, `Course`, `Tutorial`, `Notes`, `Quiz`, `Question`, `Answer`, `Learner`, `Instructor`, `TakenQuiz` y `LearnerAnswer`.

## Estructura

```
lms/        configuración del proyecto Django
elearn/     aplicación: modelos, vistas, formularios y plantillas
static/     hojas de estilo, scripts y bibliotecas de terceros
media/      archivos subidos durante las pruebas
manage.py
```

## Instalar y ejecutar

Requiere Python 3 (probado con Django 3.2.16).

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Abre `http://127.0.0.1:8000`. La base de datos es SQLite (`db.sqlite3`, se crea al migrar).

El superusuario entra al panel de administrador. Instructores y alumnos se registran desde la página de inicio.

## Antes de publicarlo en un servidor

`lms/settings.py` está configurado para desarrollo: `DEBUG = True`, `ALLOWED_HOSTS = ['*']` y una `SECRET_KEY` escrita en el archivo. Para un despliegue real genera otra clave, léela de una variable de entorno, desactiva `DEBUG` y limita los hosts.

## Licencia

Apache-2.0. Ver [LICENSE](LICENSE).
