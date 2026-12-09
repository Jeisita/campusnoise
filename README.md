# CampusNoise

### Plataforma de registro de ruido y ocupación en espacios universitarios

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0.4-092E20?logo=django)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-7952B3?logo=bootstrap&logoColor=white)

## Descripción del proyecto

CampusNoise es una aplicación web académica orientada a la consulta y gestión de espacios universitarios, mediante el registro de niveles de ruido, ocupación y disponibilidad de conexión WiFi.

Su objetivo es facilitar la identificación de espacios adecuados para estudiar, trabajar en equipo o realizar actividades académicas.

La aplicación utiliza Django como framework de desarrollo backend, SQLite para la persistencia de datos y Bootstrap para la interfaz gráfica.

## Funcionalidades principales

- Registro y consulta de espacios universitarios.
- Edición y eliminación de lugares.
- Visualización de información detallada de cada espacio.
- Registro de reportes de ruido.
- Registro de niveles de ocupación.
- Registro de disponibilidad de conexión WiFi.
- Consulta de reportes asociados a cada lugar.
- Administración de registros mediante Django Admin.
- Validación de formularios.
- Pruebas automatizadas.

## Tipos de espacios

La aplicación permite registrar diferentes espacios universitarios:

- Bibliotecas.
- Cafeterías.
- Aulas.
- Zonas de estudio.
- Laboratorios.
- Auditorios.
- Salas de trabajo grupal.
- Terrazas.

## Tecnologías utilizadas

| Categoría | Tecnologías |
|---|---|
| Lenguaje | Python |
| Backend | Django 6.0.4 |
| Base de datos | SQLite |
| Frontend | HTML, CSS, Bootstrap 5.3.3 |
| Arquitectura | MVT (Model-View-Template) |
| Acceso a datos | Django ORM |
| Formularios | Django ModelForm |
| Pruebas | Django TestCase |
| Control de versiones | Git y GitHub |
| Servidor WSGI | Gunicorn |

## Arquitectura del sistema

CampusNoise utiliza el patrón arquitectónico MVT de Django, separando los modelos de datos, las vistas y las plantillas de presentación.

```mermaid
flowchart TD
    A[Usuario] --> B[URLconf]
    B --> C[Vistas genéricas de Django]
    C --> D[Modelos y ORM]
    D <--> E[(SQLite)]
    C --> F[Plantillas HTML y Bootstrap]
    F --> A
```

## Modelo de base de datos

El sistema cuenta con dos entidades principales: Lugar y ReporteRuido.

Un lugar puede tener múltiples reportes asociados mediante una relación uno a muchos.

```mermaid
erDiagram
    LUGAR ||--o{ REPORTE_RUIDO : tiene

    LUGAR {
        int id PK
        string nombre
        string edificio
        string tipo_espacio
        text descripcion
    }

    REPORTE_RUIDO {
        int id PK
        int lugar_id FK
        string nivel_ruido
        int ocupacion
        boolean wifi
        datetime fecha
    }
```

## Operaciones disponibles

| Operación | Descripción |
|---|---|
| Create | Registrar nuevos lugares y reportes. |
| Read | Consultar lugares, detalles y reportes asociados. |
| Update | Modificar la información de los lugares. |
| Delete | Eliminar lugares y sus reportes asociados. |

Los reportes también pueden gestionarse mediante el panel administrativo de Django.

## Estructura del proyecto

```text
campusnoise/
├── campus_project/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── campusnoise/
│   ├── migrations/
│   ├── templates/
│   ├── admin.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── .gitignore
├── build.sh
├── manage.py
├── requirements.txt
├── runtime.txt
└── README.md
```

## Requisitos

- Python 3.12 o posterior.
- Git.
- Pip.

## Instalación local

Clonar el repositorio:

```bash
git clone https://github.com/Jeisita/campusnoise.git
cd campusnoise
```

Crear un entorno virtual:

```bash
python -m venv venv
```

Activar el entorno virtual en Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

En Linux o macOS:

```bash
source venv/bin/activate
```

Instalar las dependencias:

```bash
python -m pip install -r requirements.txt
```

Aplicar las migraciones:

```bash
python manage.py migrate
```

## Ejecutar la aplicación

```bash
python manage.py runserver
```

Abrir en el navegador:

http://127.0.0.1:8000/

## Panel administrativo

Crear un usuario administrador:

```bash
python manage.py createsuperuser
```

Acceder al panel administrativo:

http://127.0.0.1:8000/admin/

Desde este panel es posible administrar los lugares y reportes almacenados en la base de datos.

## Pruebas automatizadas

El proyecto incluye pruebas relacionadas con:

- Creación de registros mediante modelos.
- Respuesta HTTP de la página principal.
- Validación del formulario de reportes.

Para ejecutar las pruebas:

```bash
python manage.py test
```

## Despliegue

El proyecto incluye una configuración inicial para su despliegue mediante Gunicorn.

El archivo build.sh contiene instrucciones para instalar las dependencias, recopilar archivos estáticos y aplicar las migraciones.

Antes de utilizar la aplicación en producción, es necesario configurar las variables de entorno y los parámetros de seguridad de Django.

## Limitaciones y posibles mejoras

- Los niveles de ruido y ocupación dependen de los reportes registrados por los usuarios.
- No utiliza sensores físicos para medir automáticamente el ruido.
- No implementa actualización automática de datos en tiempo real.
- Incorporar autenticación y permisos para los usuarios.
- Ampliar la validación de los datos ingresados.
- Incorporar filtros de búsqueda y consulta de espacios.
- Configurar una base de datos persistente para producción.

## Autora

Ángela Jei Ramírez Loaiza

[Perfil de GitHub](https://github.com/Jeisita)

---

Proyecto académico de Ingeniería de Software orientado al desarrollo de aplicaciones web mediante Django.
