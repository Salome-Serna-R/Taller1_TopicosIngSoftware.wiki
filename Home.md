En esta página se encontrará el desarrollo de las actividades descriptivas del taller 01

# Actividad 2

# Actividad 2 – Revisión Autocrítica

| Parámetro de calidad | Aspectos positivos (cumple) | Aspectos a mejorar | Posibles acciones / Inversión |
|----------------------|-----------------------------|--------------------|-------------------------------|
| **Usabilidad** | - Interfaz clara con módulos (cuentas, citas, recordatorios, foros, biblioteca). <br> - Página responsive, vista correcta en móviles. <br> - Experiencia centralizada en una sola plataforma. |  - No hay suficientes mensajes de error descriptivos en formularios. <br> No hay mensajes de error descriptivos en formularios.- No se ofrece aún información institucional (ej. actividades de Bienestar Universitario). <br> - Falta opción de personalización de la interfaz (dark mode, estilos). | - Implementar más validaciones y retroalimentación en formularios. <br> - Añadir sección de información institucional. <br> - Incorporar personalización del estilo (ej. dark mode). |
| **Compatibilidad** | - El sistema se conecta correctamente con Google Calendar usando OAuth2. <br> - Funciona en navegadores modernos. <br> - Integración con Google Calendar. | - El flujo de autenticación abre una ventana de navegador que puede confundir al usuario. <br> - Recordatorios solo compatibles con Gmail. <br> - No se han probado otros navegadores ni sistemas operativos. | - Mejorar la integración para que la autenticación se realice en segundo plano o mostrar mensajes personalizados que expliquen que es un proceso normal de seguridad. <br> - Añadir APIs para Outlook, Yahoo, Apple Calendar. <br> - Realizar pruebas cross-browser. |
| **Rendimiento** | - Base de datos ligera (SQLite) en desarrollo. <br> - Arquitectura modular clara. | - SQLite no es escalable a producción. <br> - Consultas pueden volverse lentas con muchos usuarios. | - Migrar a PostgreSQL/MySQL en producción. <br> - Implementar cache en vistas frecuentes. <br> - Optimizar recursos estáticos (imágenes, scripts). |
| **Seguridad** | - Se implementa el flujo de autenticación OAuth2 con Google, garantizando seguridad en el acceso a calendarios. <br> - Uso de Django Authentication para manejar sesiones y usuarios. | - El archivo `token.json` queda en local, lo cual puede ser un riesgo si no se protege. <br> - Las contraseñas no están hasheadas en el modelo actual. <br> - No hay validaciones contra inyección SQL/XSS. <br> - Falta recuperación segura de contraseña y 2FA. | - Guardar credenciales en un almacenamiento seguro (variables de entorno, Django secrets). <br> - Usar `make_password` y `check_password` de Django. <br> - Implementar validación/sanitización de inputs. <br> - Agregar autenticación en dos pasos y HTTPS en despliegue. |






# Actividad 3

En el módulo "appointment" aplicamos el principio de Inversión de Dependencias (Dependency Inversion Principle – DIP) al caso de envío de recordatorios por correo electrónico.

## Problema
Antes, el sistema de recordatorios estaba acoplado a un único servicio de correo (Gmail), lo cual dificultaba:
- Sustituir el proveedor de correos (ej. Outlook, Yahoo).
- Realizar pruebas sin depender de un servidor real.
- Escalar la aplicación a más integraciones.

## Solución
Se creó una abstracción EmailService que define el contrato de cualquier servicio de correo.  
Luego se implementó GmailService como caso concreto y se desarrolló un ReminderService que depende de la abstracción, no de una implementación específica.

## Beneficios
- Desacoplamiento: la lógica de negocio no depende de un proveedor concreto.
- Flexibilidad: es fácil cambiar entre Gmail, Outlook o un servicio simulado.
- Testabilidad: se pueden crear FakeEmailService para pruebas unitarias.
- Mantenibilidad: el código es más limpio y extensible.

# Actividad 4



# Actividad 5


