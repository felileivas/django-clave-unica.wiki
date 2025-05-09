# 1. Introducción

## 1.1 Propósito
Este documento especifica los requisitos para el paquete `django-clave-unica`, una aplicación Django que facilita la integración con el sistema de autenticación Clave Única del gobierno de Chile.

## 1.2 Alcance
El sistema proporciona una solución completa para la autenticación de usuarios mediante Clave Única, incluyendo el flujo OAuth2, gestión de sesiones y almacenamiento de datos de usuario.

## 1.3 Definiciones
- **Clave Única**: Sistema de autenticación único del Estado de Chile.  
- **OAuth2**: Protocolo de autorización utilizado para la autenticación.  
- **Django**: Framework web de Python utilizado como base para este paquete.

# 2. Descripción General

## 2.1 Perspectiva del Producto
`django-clave-unica` es un paquete Django independiente que se integra con aplicaciones Django existentes para proporcionar autenticación mediante el servicio Clave Única del gobierno chileno.

## 2.2 Funciones del Producto
- Autenticación de usuarios mediante Clave Única  
- Gestión del flujo OAuth2 completo  
- Almacenamiento de datos de usuario  
- Configuración personalizable

## 2.3 Características de los Usuarios
El sistema está diseñado para ser utilizado por:
- Desarrolladores que integran Clave Única en sus aplicaciones Django  
- Usuarios finales que se autentican mediante Clave Única

## 2.4 Restricciones
- Requiere Python 3.12.7 o superior ([setup.py:37](https://github.com/felileivas/django-clave-unica/blob/master/setup.py#L37))  
- Requiere Django 5.1.1 o superior ([setup.py:39](https://github.com/felileivas/django-clave-unica/blob/master/setup.py#L39))  
- Necesita credenciales válidas de Clave Única (`CLIENT_ID`, `CLIENT_SECRET`)

## 2.5 Suposiciones y Dependencias
- Acceso a internet para comunicarse con los servidores de Clave Única  
- Dependencias de Python: Django, requests, urllib3 ([setup.py:38-41](https://github.com/felileivas/django-clave-unica/blob/master/setup.py#L38-L41))

# 3. Requisitos Específicos

## 3.1 Interfaces Externas

### 3.1.1 Interfaces de Usuario
- Página de error personalizable mediante plantilla HTML ([settings.py:112-117](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L112-L117))

### 3.1.2 Interfaces de Software
- Integración con el sistema de autenticación de Django  
- Comunicación con la API de Clave Única mediante OAuth2  
- URL de login: `https://accounts.claveunica.gob.cl/openid/authorize` ([settings.py:20-25](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L20-L25))  
- URL de logout: `https://api.claveunica.gob.cl/api/v1/accounts/app/logout` ([settings.py:28-33](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L28-L33))  
- URL de token: `https://accounts.claveunica.gob.cl/openid/token` ([settings.py:51-56](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L51-L56))  
- URL de información de usuario: `https://accounts.claveunica.gob.cl/openid/userinfo` ([settings.py:59-64](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L59-L64))

## 3.2 Requisitos Funcionales

### 3.2.1 Autenticación de Usuario
- **RF01**: El sistema debe permitir iniciar sesión mediante Clave Única  
- **RF02**: El sistema debe implementar el flujo completo de OAuth2 con Clave Única  
- **RF03**: El sistema debe gestionar tokens de acceso y códigos de autorización ([models.py:7-14](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/models.py#L7-L14))

### 3.2.2 Gestión de Usuarios
- **RF04**: El sistema debe crear automáticamente usuarios si no existen (configurable) ([settings.py:75-80](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L75-L80))  
- **RF05**: El sistema debe almacenar información básica del usuario obtenida de Clave Única ([models.py:22-27](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/models.py#L22-L27))  
- **RF06**: El sistema debe permitir cerrar sesión ([views.py:26-32](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/views.py#L26-L32))

### 3.2.3 Configuración
- **RF07**: El sistema debe permitir configurar parámetros de integración con Clave Única ([settings.py:3-117](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L3-L117))  
- **RF08**: El sistema debe permitir personalizar rutas internas ([settings.py:83-96](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L83-L96))  
- **RF09**: El sistema debe permitir configurar el comportamiento de recordar sesión ([settings.py:36-41](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L36-L41))

## 3.3 Requisitos No Funcionales

### 3.3.1 Seguridad
- **RNF01**: El sistema debe implementar el protocolo OAuth2 de forma segura  
- **RNF02**: El sistema debe validar el parámetro `state` para prevenir ataques CSRF  
- **RNF03**: El sistema debe establecer un tiempo de expiración para el parámetro `state` ([settings.py:67-72](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L67-L72))

### 3.3.2 Usabilidad
- **RNF04**: El sistema debe proporcionar mensajes de error claros  
- **RNF05**: El sistema debe redirigir a una página de éxito después de la autenticación ([settings.py:99-109](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L99-L109))

### 3.3.3 Mantenibilidad
- **RNF06**: El sistema debe seguir las convenciones de código de Django  
- **RNF07**: El sistema debe proporcionar documentación clara y ejemplos de uso ([README.md:96-97](https://github.com/felileivas/django-clave-unica/blob/master/README.md#L96-L97))

### 3.3.4 Compatibilidad
- **RNF08**: Compatible con Python 3.12.7 o superior ([setup.py:37](https://github.com/felileivas/django-clave-unica/blob/master/setup.py#L37))  
- **RNF09**: Compatible con Django 5.1.1 o superior ([setup.py:39](https://github.com/felileivas/django-clave-unica/blob/master/setup.py#L39))

# 4. Modelos de Datos

## 4.1 Modelo Login
Almacena información sobre los inicios de sesión:
- Usuario (referencia a `User` de Django)  
- Estado (UUID para validación)  
- Fecha de inicio de sesión  
- Código de autorización  
- Token de acceso  
- Dirección IP remota  
- Estado de completado ([models.py:7-14](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/models.py#L7-L14))

## 4.2 Modelo Person
Almacena información del usuario obtenida de Clave Única:
- Usuario (referencia a `User` de Django)  
- Tipo de RUN  
- Número de RUN  
- Dígito verificador del RUN ([models.py:22-27](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/models.py#L22-L27))

# 5. Configuración del Sistema

## 5.1 Configuraciones Requeridas
- `CLIENT_ID`: ID del cliente proporcionado por Clave Única ([settings.py:6-10](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L6-L10))  
- `CLIENT_SECRET`: Clave secreta del cliente ([settings.py:13-17](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L13-L17))  
- `REDIRECT_URI`: URL de redirección registrada en Clave Única ([settings.py:44-48](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L44-L48))

## 5.2 Configuraciones Opcionales
- `URL_LOGIN`: URL para login en Clave Única ([settings.py:20-25](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L20-L25))  
- `URL_LOGOUT`: URL para logout en Clave Única ([settings.py:28-33](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L28-L33))  
- `REMEMBER_LOGIN`: Permite recordar la sesión del usuario ([settings.py:36-41](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L36-L41))  
- `TOKEN_URI`: URL para obtener `access_token` ([settings.py:51-56](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L51-L56))  
- `USERINFO_URI`: URL para obtener información del usuario ([settings.py:59-64](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L59-L64))  
- `STATE_TIMEOUT`: Tiempo de expiración del parámetro `state` ([settings.py:67-72](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L67-L72))  
- `AUTO_CREATE_USER`: Crea automáticamente al usuario si no existe ([settings.py:75-80](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L75-L80))  
- `PATH_LOGIN`: Path interno hacia la vista de login ([settings.py:83-88](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L83-L88))  
- `PATH_REDIRECT`: Path interno para redirección desde Clave Única ([settings.py:91-96](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L91-L96))  
- `PATH_SUCCESS_LOGIN`: Path interno tras inicio de sesión exitoso ([settings.py:99-109](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L99-L109))  
- `HTML_ERROR`: Path al archivo HTML para errores ([settings.py:112-117](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/settings.py#L112-L117))

# 6. Instalación y Configuración

## 6.1 Proceso de Instalación
1. Instalar el paquete mediante `pip`  
2. Añadir `'clave_unica_auth'` a `INSTALLED_APPS` ([README.md:31-34](https://github.com/felileivas/django-clave-unica/blob/master/README.md#L31-L34))  
3. Configurar los parámetros requeridos ([README.md:36-40](https://github.com/felileivas/django-clave-unica/blob/master/README.md#L36-L40))  
4. Incluir las URLs en el proyecto ([README.md:46-51](https://github.com/felileivas/django-clave-unica/blob/master/README.md#L46-L51))  
5. Aplicar migraciones ([README.md:54-57](https://github.com/felileivas/django-clave-unica/blob/master/README.md#L54-L57))  
6. Iniciar el servidor y probar ([README.md:59-64](https://github.com/felileivas/django-clave-unica/blob/master/README.md#L59-L64))

# 7. Licencia
El proyecto está licenciado bajo la **GNU General Public License v3 (GPLv3)** ([setup.py:17](https://github.com/felileivas/django-clave-unica/blob/master/setup.py#L17))