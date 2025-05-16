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

## Actualización Diagrama Arquitectura.
![MVC](https://github.com/user-attachments/assets/ec60bfdb-fbb4-42e3-9e5c-a583026f8409)

## Tests unitarios

Se implementaron tres tests sencillos (prueban componentes únicos de código) en la app Products, de la siguiente manera:

En products/tests.py:
- Creación de categoría y correcta asignación de nombre
- View de listado de productos con código 200
- View de listado de productos usa el template correcto

![image](https://github.com/user-attachments/assets/97b8c570-2f38-4dba-bd25-2245458b0b61)

## Inversión de dependencias

Se implementó inversión de dependencias en el método de products/views.py para serializar los datos y mostrarlos en json, del siguiente modo:

Estado inicial:

- El método serialize_products hacía directamente el query a la base de datos
- Usaba el serializer que recibe estructuras de tipo Product
- Alta dependencia de este método con herramientas de Django
- Solo se reciben datos de un origen

Solución:

- Se hizo un archivo datasources, en el cual se define el método abstracto (interfaz)
- Se hizo un método que hace el query a la base de datos (se ciñe al método abstracto)
- Se hizo un método que retorna una lista de mocks con la estructura de Product para simular otra fuente de datos
- El serializer recibe de la misma forma
- Se modificó el serialize_products de views.py para que no haga el query sino que saque los datos usando el método abstracto que tiene el parámetro del origen de los datos

Resultado:

- Bajo acoplamiento
- Flexibilidad, se pueden agregar diferentes orígenes de datos
- Por default se usa el parámetro del query a la DB, pero se pueden usar otros
- Se elimina la dependencia de serialize_products hacia un elemento concreto, ahora depende de una interfaz