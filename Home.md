En esta página se encontrará el desarrollo de las actividades descriptivas del taller 01

# Actividad 2

# Actividad 2 – Revisión Autocrítica

| Parámetro de calidad | Aspectos positivos (cumple) | Aspectos a mejorar | Posibles acciones / Inversión |
|----------------------|-----------------------------|--------------------|-------------------------------|
| **Usabilidad** | - Interfaz clara con módulos (cuentas, citas, recordatorios, foros, biblioteca). <br> - Página responsive, vista correcta en móviles. <br> - Experiencia centralizada en una sola plataforma. | - No se ofrece aún información institucional (ej. actividades de Bienestar Universitario). <br> - Falta opción de personalización de la interfaz (dark mode, estilos). | - Añadir sección de información institucional. <br> - Incorporar personalización del estilo (ej. dark mode). |
| **Compatibilidad** | - Funciona en navegadores modernos. <br> - Integración con Google Calendar. | - Recordatorios solo compatibles con Gmail. <br> - No se han probado otros navegadores ni sistemas operativos. | - Añadir APIs para Outlook, Yahoo, Apple Calendar. <br> - Realizar pruebas cross-browser. |
| **Rendimiento** | - Base de datos ligera (SQLite) en desarrollo. <br> - Arquitectura modular clara. | - SQLite no es escalable a producción. <br> - Consultas pueden volverse lentas con muchos usuarios. | - Migrar a PostgreSQL/MySQL en producción. <br> - Implementar cache en vistas frecuentes. <br> - Optimizar recursos estáticos (imágenes, scripts). |
| **Seguridad** | - Uso de Django Authentication para manejar sesiones y usuarios. | - Las contraseñas no están hasheadas en el modelo actual. <br> - No hay validaciones contra inyección SQL/XSS. <br> - Falta recuperación segura de contraseña y 2FA. | - Usar `make_password` y `check_password` de Django. <br> - Implementar validación/sanitización de inputs. <br> - Agregar autenticación en dos pasos y HTTPS en despliegue. |






# Actividad 3



# Actividad 4



# Actividad 5


