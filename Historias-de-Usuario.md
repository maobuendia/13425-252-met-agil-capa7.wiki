> **Historia de Usuario 1 – Registro y autenticación con 2FA**

Como usuario nuevo,
quiero registrarme con mi correo, teléfono o redes sociales e iniciar sesión con verificación en dos pasos (2FA),
para acceder de forma segura a mi cuenta y proteger mi información personal.

Criterios de aceptación:

- El registro debe permitir email, teléfono y redes sociales.
- El inicio de sesión debe solicitar código de verificación 2FA enviado por SMS o email.
- La recuperación de contraseña debe funcionar mediante enlace seguro.
- Las contraseñas deben almacenarse cifradas con bcrypt.

---

> **Historia de Usuario 2 – Búsqueda y filtro de comercios**

Como cliente,
quiero buscar comercios por nombre, categoría o ubicación y aplicar filtros por tipo de producto, rango de precios, ofertas y tiempo de entrega,
para encontrar rápidamente las opciones que mejor se adapten a mis necesidades.

Criterios de aceptación:

- La búsqueda debe responder en menos de 3 segundos.
- Los filtros deben poder aplicarse de forma combinada.
- Debe mostrar lista de comercios con nombre, foto, calificación y tiempo estimado.
- La lista debe actualizarse en tiempo real al cambiar filtros.

---

> **Historia de Usuario 3 – Creación y seguimiento de pedidos**

Como cliente,
quiero crear un pedido seleccionando dirección y método de pago, y poder seguir su estado en tiempo real,
para saber exactamente cuándo recibiré mi compra.

Criterios de aceptación:

- El flujo debe permitir seleccionar dirección guardada y método de pago configurado.
- El sistema debe mostrar estados: en preparación, en camino, entregado.
- El mapa debe mostrar ubicación del repartidor con latencia ≤ 5 segundos.
- Debe permitir repetir pedidos anteriores.

---

> **Historia de Usuario 4 – Gestión de entregas para repartidores**

Como repartidor,
quiero recibir, aceptar o rechazar pedidos y navegar con mapas integrados,
para optimizar mis rutas y cumplir con las entregas en el menor tiempo posible.

Criterios de aceptación:

- El sistema debe notificar nuevos pedidos disponibles en tiempo real.
- Debe permitir aceptar o rechazar pedidos con un clic.
- La navegación debe integrarse con mapa interactivo.
- El repartidor debe poder cambiar estado de pedido (recogido, en camino, entregado).

---

> **Historia de Usuario 5 – Panel de administración (Backoffice)**

**Como** administrador,
**quiero** gestionar usuarios, comercios y repartidores, controlar inventario y precios, y monitorear pedidos en tiempo real,
**para** garantizar un correcto funcionamiento de la plataforma.

Criterios de aceptación:

- El panel debe permitir CRUD de usuarios, comercios y repartidores.
- Debe incluir reportes de ventas y rendimiento exportables.
- El inventario y precios deben poder actualizarse en tiempo real.
- Debe cumplir con medidas de seguridad y acceso restringido.

---
