# Vista Logica

Esta vista muestra la estructura y funcionalidad del sistema desde la perspectiva de los usuarios finales.

![image](https://github.com/user-attachments/assets/6d4214d6-599d-4d90-99df-41891523fecc)

# Vista de Procesos

Esta vista muestra cómo el sistema maneja el flujo de autenticación con Clave Única.

![image](https://github.com/user-attachments/assets/821031d4-b742-4882-9806-dc7441545570)

# Vista de Desarrollo

Esta vista muestra la organización del código y sus dependencias.

![image](https://github.com/user-attachments/assets/b1e8c3da-fc33-4434-8ae1-ab6add0946b0)

# Vista Fisica

Esta vista muestra cómo el sistema se despliega en la infraestructura física.

![image](https://github.com/user-attachments/assets/6eedbe39-d9d7-4157-b1b3-fbc63f720dd4)

# Vista de Escenarios (Casos de Uso)

![image](https://github.com/user-attachments/assets/a60eb011-91f2-4dc1-b770-c0b476a8695a)

## Componentes Principales

- **OAuth2 Utilities**  
  Proporciona funciones para la autenticación OAuth2 con Clave Única.  
  [`clave_unica_auth/lib/utils/oauth2_claveunica.py`](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/lib/utils/oauth2_claveunica.py#L62-L64)

- **Configuración**  
  Sistema flexible para personalizar el comportamiento de la integración.  
  [`README.md`](https://github.com/felileivas/django-clave-unica/blob/master/README.md#L73-L88)

- **Vistas**  
  Maneja las solicitudes HTTP y el flujo de autenticación.  
  [`clave_unica_auth/views.py`](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/views.py#L13-L24)

- **Modelos de Datos**  
  Almacena información de usuarios y registros de autenticación.  
  [`clave_unica_auth/models.py`](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/models.py)

---

## Flujo de Autenticación

1. El usuario accede a un recurso protegido  
2. Se genera un estado único (UUID) para prevenir ataques CSRF  
   [`oauth2_claveunica.py`](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/lib/utils/oauth2_claveunica.py#L7-L9)  
3. Se redirige al usuario a Clave Única con los parámetros necesarios  
   [`oauth2_claveunica.py`](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/lib/utils/oauth2_claveunica.py#L62-L64)  
4. El usuario se autentica en Clave Única  
5. Clave Única redirige de vuelta a la aplicación con un código de autorización  
6. La aplicación intercambia el código por un token de acceso  
   [`oauth2_claveunica.py`](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/lib/utils/oauth2_claveunica.py#L67-L74)  
7. Se obtiene la información del usuario  
   [`oauth2_claveunica.py`](https://github.com/felileivas/django-clave-unica/blob/master/clave_unica_auth/lib/utils/oauth2_claveunica.py#L77-L84)  
8. Se crea o actualiza el usuario en la base de datos  
9. Se completa el inicio de sesión