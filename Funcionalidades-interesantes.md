# Login diferenciado para usuarios base y usuarios completos

Esta funcionalidad se describe como una subdivisión en los tipos de usuarios, uno con solo username y contraseña para uso básico de inspeccionar productos y agregarlos al carrito, luego el usuario completo se le habilita la función de generar órdenes y pagar las compras.

### Código:

  * users/models.py: Se define el modelo de usuario con rol de administrador o cliente.
  * users/forms.py: Se definen los dos formularios de registro: Básico y completo.
  * users/views.py: Se define la lógica de las vistas para ambos registros, asignación de rol (cliente) y el guardado en la base de datos.


# Agregar reviews

En la vista de detalle de un producto si un usuario está logeado puede agregar una review al producto correspondiente con un comentario y un rating.

### Código:

  * products/models.py: Se define el modelo review.
  * products/views.py: Línea 28, se usa un decorador para requerir estar logeado para la vista de agregar una review.
  * products/views.py: Línea 23, en esta vista se muestra la lista de todas las reviews asociadas al producto.

# Ordenar por mejor valorados

En la vista de la lista de todos los productos a la venta está la opción para ordenar los productos en orden descendente basado en su promedio de valoración en reviews.

### Código:

  * products/models.py: Se definen los modelos Product y Review además de su relación.
  * products/views.py: Línea 8, la vista de mostrar productos, aquí está la lógica para sacar el promedio de rating y reorganizar el atributo products dependiendo de ese promedio.

# Filtrado por categoría

En la vista de la lista de todos los productos a la venta está la opción de mostrar solamente los productos que tengan la categoría especificada.

### Código:

  * products/models.py: Se define el modelo de Category y su relación en Product.
  * products/views.py: Línea 8, en la misma vista, se establecen las opciones del dropdown y se obtiene el seleccionado para mostrar en la template.

# Generación de factura

Esta funcionalidad se implementa usando la librería reportlab para Python, con la que se sustituye la pantalla de información de la compra luego de pagar y en su lugar se hace un HttpResponse que descarga automáticamente el documento .pdf con la información de los productos y demás.

### Código

  * orders/utils.py: Se importan las dependencias y se define la función de generación del PDF.
  * orders/views.py: Se hace el response para descargar el documento luego de pagar.

# Seguridad en passwords

Esta funcionalidad es implementada usando la utilidad prefabricada de Django UserCreationForm, la cual viene con amenidades para la creación de usuarios, como validar requisitos de la contraseña, como que no sea muy similar al usuario, longitud mínima, etc. Además, al guardarse este campo en la tabla de la base de datos, se guarda encriptada.

### Código:

  * users/forms.py: Línea 12 en adelante, se declaran los formularios implementando UserCreationForm

