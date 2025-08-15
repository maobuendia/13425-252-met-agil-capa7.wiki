# ⚙️ Requerimientos No Funcionales (RNF) — Sistema de Delivery

> **Prioridad:**  
> - A = Alta (crítico para el sistema)  
> - M = Media (importante pero no crítico inicial)  
> - B = Baja (deseable o futuro)

---

## 1. Rendimiento
- **RNF-01 (A):** El sistema debe responder a búsquedas de comercios/productos en menos de **2 segundos** en el 95% de las solicitudes.
- **RNF-02 (A):** El tracking de pedidos debe actualizarse con una latencia máxima de **3 segundos** entre el cambio de estado y la visualización en el cliente.
- **RNF-03 (M):** Soportar un mínimo de **5.000 usuarios concurrentes** en pruebas de carga simuladas.

---

## 2. Disponibilidad y Confiabilidad
- **RNF-04 (A):** Disponibilidad mínima del **99.5% mensual** durante el horario de operación.
- **RNF-05 (M):** Contar con un plan de recuperación ante desastres (DRP) que permita restaurar el servicio en un tiempo menor a **30 minutos** (RTO ≤ 30 min) y pérdida máxima de datos de **5 minutos** (RPO ≤ 5 min).

---

## 3. Seguridad
- **RNF-06 (A):** Todo el tráfico entre cliente y servidor debe estar cifrado mediante **HTTPS/TLS 1.2 o superior**.
- **RNF-07 (A):** Las contraseñas deben almacenarse de forma cifrada usando **bcrypt** o un algoritmo equivalente seguro.
- **RNF-08 (A):** Implementar autenticación de dos factores (2FA) como opción para usuarios y administradores.
- **RNF-09 (A):** Cumplir con el estándar **PCI DSS** en el manejo de datos de tarjetas de pago.
- **RNF-10 (A):** Implementar medidas contra ataques **SQL Injection**, **XSS** y **CSRF** siguiendo las guías de **OWASP**.
- **RNF-11 (M):** Gestión de llaves y credenciales en un almacenamiento seguro (por ejemplo, variables de entorno cifradas).

---

## 4. Usabilidad y Accesibilidad
- **RNF-12 (M):** La interfaz debe ser intuitiva y consistente, permitiendo que un usuario nuevo pueda realizar su primer pedido en menos de **5 minutos**.
- **RNF-13 (M):** Cumplir parcialmente con las pautas de accesibilidad **WCAG 2.1 nivel AA** en vistas principales.
- **RNF-14 (B):** Ofrecer modo oscuro y soporte multilenguaje.

---

## 5. Mantenibilidad
- **RNF-15 (A):** El código debe ser modular y documentado, siguiendo buenas prácticas de programación.
- **RNF-16 (M):** Implementar integración y despliegue continuo (CI/CD) con ejecución automática de pruebas.
- **RNF-17 (M):** Lograr una cobertura mínima de pruebas unitarias del **80%** del código.

---

## 6. Escalabilidad
- **RNF-18 (M):** La arquitectura debe permitir el escalado horizontal de servicios críticos (catálogo, pedidos).
- **RNF-19 (M):** Uso de mecanismos de cache (ej. Redis) para reducir tiempos de respuesta en datos de lectura frecuente.

---

## 7. Compatibilidad
- **RNF-20 (M):** Compatible con **Android 10+** y **iOS 14+**.
- **RNF-21 (M):** Versión web responsive compatible con **Chrome, Firefox, Safari y Edge** en sus 2 últimas versiones estables.

---

## 8. Privacidad y Cumplimiento Legal
- **RNF-22 (A):** Cumplir con la **Ley de Protección de Datos Personales** vigente en el país de operación.
- **RNF-23 (M):** Permitir a los usuarios solicitar la eliminación de sus datos personales (derechos ARCO).
- **RNF-24 (B):** Anonimizar datos históricos para análisis estadístico.

---