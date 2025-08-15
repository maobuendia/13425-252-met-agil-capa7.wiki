# Requerimientos No Funcionales

## 1. Rendimiento
- El sistema debe permitir la búsqueda de comercios y productos en menos de **10 segundos**.
- El seguimiento de pedidos debe actualizarse en tiempo real con una latencia máxima de **5 segundos**.
- Soporte para al menos **1.000 usuarios concurrentes** en la fase inicial.

---

## 2. Disponibilidad
- La aplicación debe tener una disponibilidad mínima del **99.5% mensual**.
- Debe contar con un plan de recuperación ante fallos (Disaster Recovery) que permita restaurar el servicio en menos de **30 minutos**.

---

## 3. Escalabilidad
- La arquitectura debe permitir la integración de nuevos módulos sin afectar las funciones existentes.
- Capacidad para escalar horizontal y verticalmente según demanda (autoscaling en la nube).

---

## 4. Seguridad
- Cumplir con el estándar **PCI DSS** para manejo de datos de pago.
- Uso de **HTTPS/TLS** para todas las comunicaciones.
- Encriptación de contraseñas con algoritmos como **bcrypt**.
- Implementar autenticación de dos factores (2FA) como opción.
- Protección contra ataques **SQL Injection**, **XSS** y **CSRF**.

---

## 5. Usabilidad
- Interfaz intuitiva y consistente para usuarios, comercios y repartidores.
- Accesible para personas con discapacidad visual y motora (cumplimiento parcial de **WCAG 2.1**).
- Tiempo de aprendizaje esperado: un usuario nuevo debe poder hacer su primer pedido en menos de **5 minutos**.

---

## 6. Mantenibilidad
- Código modular y documentado.
- Uso de control de versiones (Git) y flujo de integración continua (CI/CD).
- Pruebas unitarias y de integración con una cobertura mínima del **80%**.

---

## 7. Compatibilidad
- Compatibilidad con Android 10+ y iOS 14+.
- Versión web responsive compatible con los navegadores Chrome, Firefox, Edge y Safari.
- Integración con sistemas de pago locales e internacionales.

---

## 8. Privacidad y Cumplimiento Legal
- Cumplimiento de la **Ley de Protección de Datos Personales** vigente en el país de operación.
- Política de privacidad clara y accesible desde la aplicación.
- Eliminación de datos personales a solicitud del usuario.

---