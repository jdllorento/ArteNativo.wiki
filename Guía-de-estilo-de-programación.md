# Convenciones generales
  * PEP 8 como estándar de Python
  * black para formatear el código
  * isort para ordenar imports

# Estructura de directorios

Cada app tendrá su propia carpeta con la siguiente estructura

│── users/

│   ├── __init__.py

│   ├── admin.py

│   ├── models.py

│   ├── views.py

│   ├── urls.py

│   ├── tests.py

# Notaciones

## Imports ordenados

1. Librerías estándar de Python
2. Librerías de terceros
3. Módulos del proyecto

## Notaciones de declaración

* Los modelos y vistas se declaran con **PascalCase**
* Las variables y funciones se declaran con **snake_case**