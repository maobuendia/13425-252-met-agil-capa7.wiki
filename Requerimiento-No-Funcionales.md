
## 1. Rendimiento
-  El sistema debe responder a búsquedas de comercios/productos en menos de **3 segundos** en el 95% de las solicitudes.
-  El tracking de pedidos debe actualizarse con una latencia máxima de **5 segundos** entre el cambio de estado y la visualización en el cliente.
-  Soportar un mínimo de **100 usuarios concurrentes** en pruebas de carga simuladas.

---

## 2. Disponibilidad y Confiabilidad
-  Disponibilidad mínima del **99.5% mensual** durante el horario de operación.
-  Contar con un plan de recuperación ante desastres (DRP)
---

## 3. Seguridad
-  Todo el tráfico entre cliente y servidor debe estar cifrado mediante **HTTPS/TLS 1.2 o superior**.
-  Las contraseñas deben almacenarse de forma cifrada usando **bcrypt** o un algoritmo equivalente o más seguro.
-  Implementar medidas contra ataques **SQL Injection**.

---

## 4. Usabilidad y Accesibilidad
-  La interfaz debe ser intuitiva y consistente, permitiendo que un usuario nuevo pueda realizar su primer pedido en menos de **5 minutos**.
-  Ofrecer soporte multilenguaje.

---

## 5. Mantenibilidad
-  El código debe ser modular y documentado, siguiendo buenas prácticas de programación.

---

## 6. Escalabilidad
-  La arquitectura debe permitir el escalado horizontal de servicios críticos (catálogo, pedidos).

---

## 7. Compatibilidad
-  Compatible con **Android 10+**.

---

## 8. Privacidad y Cumplimiento Legal
-  Cumplir con la **Ley de Protección de Datos Personales** vigente en el país de operación.
-  Permitir a los usuarios solicitar la eliminación de sus datos personales.

---