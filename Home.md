# Bienvenido a la Wiki de django-clave-unica

¡Gracias por visitar la wiki oficial de `django-clave-unica`! Este espacio está dedicado a proporcionar documentación clara y detallada para desarrolladores y usuarios interesados en integrar la autenticación mediante Clave Única en aplicaciones Django.

## ¿Qué es django-clave-unica?

`django-clave-unica` es un paquete para Django que permite a las aplicaciones web autenticar a ciudadanos chilenos utilizando el sistema de identidad digital Clave Única del Gobierno de Chile. Implementa el protocolo OAuth2 para garantizar una autenticación segura y eficiente.

## Características principales

- **Autenticación OAuth2**: Integración completa con el flujo de autenticación de Clave Única.
- **Creación automática de usuarios**: Generación de cuentas de usuario basadas en la información proporcionada por Clave Única.
- **Gestión de sesiones segura**: Manejo robusto de sesiones con opciones de configuración personalizables.
- **Compatibilidad**: Soporte para Python 3.12.7 o superior y Django 5.1.1 o superior.

## Estructura de la Wiki

- 📄 [Especificación de Requerimientos de Software](https://github.com/felileivas/django-clave-unica/wiki/Especificaci%C3%B3n-de-Requerimientos-de-Software): Detalles técnicos y funcionales del sistema.
- 🧩 [Modelo 4+1](https://github.com/felileivas/django-clave-unica/wiki/Modelo-4-1): Descripción de la arquitectura del sistema desde múltiples perspectivas.

## ¿Cómo empezar?

1. **Instalación**: Sigue las instrucciones en el [README del repositorio](https://github.com/felileivas/django-clave-unica/blob/master/README.md).
2. **Configuración**: Ajusta los parámetros necesarios en tu archivo `settings.py`.
3. **Integración**: Incluye las URLs proporcionadas por el paquete en tu archivo `urls.py`.
4. **Migraciones**: Ejecuta las migraciones para crear los modelos necesarios en la base de datos.


## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Sigue estos pasos para colaborar:

1. Haz un fork del repositorio.
2. Crea una nueva rama para tu funcionalidad o corrección de errores (`git checkout -b mi-nueva-funcionalidad`).
3. Realiza tus cambios y escribe pruebas para los mismos.
4. Envía un pull request explicando tu contribución.