# Reglas Generales
* Código limpio y formateado con black e isort.
* Uso de PEP 8 como estándar de codificación.
* Uso de nombres descriptivos en variables, métodos y clases.

# Reglas para Modelos (models.py)
* Todos los modelos deben heredar de models.Model o AbstractUser si extienden User.
* Cada modelo debe implementar __str__() para una mejor visualización en el Django Admin.
* Los modelos deben incluir class Meta para definir opciones avanzadas.

# Reglas para Rutas (urls.py)
* Cada ruta debe estar asociada a una vista o un ViewSet.
* Las rutas deben organizarse por app, y no deben estar todas en el urls.py del proyecto.
* Usar nombres de rutas (name="nombre") para facilitar el uso con reverse() y redirect().
* Evitar hardcodear URLs en los templates, usar {% url "nombre" %} en su lugar.

# Reglas para Templates (templates/)
* Todas las vistas HTML deben extender de base.html.
* Los templates deben estar organizados en carpetas dentro de la app correspondiente.

# Reglas para Autenticación y Autorización
* Distinguir usuarios administradores (is_staff=True) de clientes (is_customer=True).
* Toda vista de administrador debe estar protegida con @staff_member_required o permisos en DRF.