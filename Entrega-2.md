# Aspectos relevantes

Esta página está destinada a dar una explicación o contextualización de los puntos requeridos en la entrega

## Implementación en dos idiomas

Se usó i18n con dos idiomas: Español (por defecto) e inglés, de la siguiente manera:

- Habilitación de internacionalization en el proyecto
- Inclusión de middleware en settings
- Generación de archivos de traducción (.po)
- Uso de gettext_lazy para marcar todos los strings vistos por el usuario como traducibles
- Uso de i18n para marcar los textos traducibles en templates
- Asignación de las traducciones a cada string marcado
- Generación de archivos .mo, usados por Django para el renderizado

## Tests unitarios

Se implementaron tres tests sencillos (prueban componentes únicos de código) en la app Products, de la siguiente manera:

En products/tests.py:
- Creación de categoría y correcta asignación de nombre
- View de listado de productos con código 200
- View de listado de productos usa el template correcto

![image](https://github.com/user-attachments/assets/97b8c570-2f38-4dba-bd25-2245458b0b61)
