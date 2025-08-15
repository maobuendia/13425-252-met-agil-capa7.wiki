
> **Prioridad:**  
> - A = Alta (crítico para el sistema)  
> - M = Media (importante pero no crítico inicial)  
> - B = Baja (deseable o futuro)

---

## 1. Rendimiento
- **RNF-01 (A):** El sistema debe responder a búsquedas de comercios/productos en menos de **3 segundos** en el 95% de las solicitudes.
- **RNF-02 (A):** El tracking de pedidos debe actualizarse con una latencia máxima de **5 segundos** entre el cambio de estado y la visualización en el cliente.
- **RNF-03 (M):** Soportar un mínimo de **100 usuarios concurrentes** en pruebas de carga simuladas.

---

## 2. Disponibilidad y Confiabilidad
- **RNF-04 (A):** Disponibilidad mínima del **99.5% mensual** durante el horario de operación.
- **RNF-05 (M):** Contar con un plan de recuperación ante desastres (DRP)
---

## 3. Seguridad
- **RNF-06 (A):** Todo el tráfico entre cliente y servidor debe estar cifrado mediante **HTTPS/TLS 1.2 o superior**.
- **RNF-07 (A):** Las contraseñas deben almacenarse de forma cifrada usando **bcrypt** o un algoritmo equivalente o más seguro.
- **RNF-08 (A):** Implementar medidas contra ataques **SQL Injection**.

---

## 4. Usabilidad y Accesibilidad
- **RNF-09 (M):** La interfaz debe ser intuitiva y consistente, permitiendo que un usuario nuevo pueda realizar su primer pedido en menos de **5 minutos**.
- **RNF-10 (B):** Ofrecer soporte multilenguaje.

---

## 5. Mantenibilidad
- **RNF-11 (A):** El código debe ser modular y documentado, siguiendo buenas prácticas de programación.

---

## 6. Escalabilidad
- **RNF-12 (M):** La arquitectura debe permitir el escalado horizontal de servicios críticos (catálogo, pedidos).

---

## 7. Compatibilidad
- **RNF-13 (M):** Compatible con **Android 10+**.

---

## 8. Privacidad y Cumplimiento Legal
- **RNF-14 (A):** Cumplir con la **Ley de Protección de Datos Personales** vigente en el país de operación.
- **RNF-15 (M):** Permitir a los usuarios solicitar la eliminación de sus datos personales.

---