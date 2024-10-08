# Desarrollo de Pruebas:
Se diseñaron pruebas para verificar la funcionalidad de las historias de usuario. Los tests se enfocan en:


## **Prueba de Login**
Este test validará que el proceso de inicio de sesión funcione correctamente, asegurando que los usuarios puedan acceder a sus cuentas de forma segura y eficiente.

**Contexto de Ejecución**:
- El test se ejecutará en un entorno de desarrollo o pruebas del sistema donde el proceso de autenticación de usuarios esté implementado.
- La base de datos debe contener cuentas de usuario previamente registradas con credenciales válidas.
- Se debe probar tanto con credenciales correctas como incorrectas para validar el comportamiento del sistema en ambos escenarios.

**Inputs**
1. **Caso 1: Credenciales Correctas**
- Correo electrónico/Usuario: _usuario@example.com_
- Contraseña: _ContraseñaCorrecta123_

2. **Caso 2: Credenciales Incorrectas (contraseña incorrecta)**
- Correo electrónico/Usuario: _usuario@example.com_
- Contraseña: _ContraseñaCorrecta123_

3. **Caso 3: Usuario no registrado**
- Correo electrónico/Usuario: _usuarioinexistente@example.com_
- Contraseña: _Cualquiera123_

4. **Caso 4: Credenciales Vacías**
- Correo electrónico/Usuario: (vacío)
- Contraseña:  (vacío)



**Salida Esperada**
1. Caso 1: Credenciales Correctas:
- El sistema debe redirigir al usuario a su página de inicio o dashboard.

- Mostrar mensaje de éxito: "Inicio de sesión exitoso".

- Establecer una sesión o token de autenticación válido.


2. Caso 2: Credenciales Incorrectas (contraseña incorrecta):

- El sistema debe mostrar un mensaje de error: "Usuario o contraseña incorrecta".

- No se debe iniciar sesión ni generar una sesión/token de autenticación.

3. Caso 3: Usuario no registrado:
- El sistema debe mostrar un mensaje de error: "El usuario no está registrado".
- No debe permitir el inicio de sesión ni generar un token de autenticación.

4. Caso 4: Credenciales Vacías:
- El sistema debe mostrar un mensaje de error: "Ingrese su correo electrónico y contraseña".

- No se debe intentar procesar la autenticación.



## **Prueba de Registro**
Este test comprobará que el proceso de registro de nuevos usuarios se realice sin inconvenientes, garantizando que la información se almacene adecuadamente en la base de datos.

## **Prueba de crear, modificar, eliminar pacientes**

Este test verificará que el sistema permita a los usuarios crear nuevos pacientes, modificar los datos existentes y eliminar pacientes de forma correcta. Se validará que las acciones se reflejen en la base de datos sin errores y que los datos se manejen de manera segura y coherente.

## **Prueba de obtener pacientes**
Este test validará la funcionalidad que permite a los usuarios, como los médicos o radiólogos, acceder a la lista de pacientes registrados en el sistema, garantizando que los datos se carguen correctamente y se muestren de manera eficiente.
