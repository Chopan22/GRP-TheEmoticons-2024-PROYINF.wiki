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
1. **Caso 1: Credenciales Correctas**:
- El sistema debe redirigir al usuario a su página de inicio o dashboard.

- Mostrar mensaje de éxito: "Inicio de sesión exitoso".

- Establecer una sesión o token de autenticación válido.


2. **Caso 2: Credenciales Incorrectas (contraseña incorrecta)**:

- El sistema debe mostrar un mensaje de error: "Usuario o contraseña incorrecta".

- No se debe iniciar sesión ni generar una sesión/token de autenticación.

3. **Caso 3: Usuario no registrado**:
- El sistema debe mostrar un mensaje de error: "El usuario no está registrado".
- No debe permitir el inicio de sesión ni generar un token de autenticación.

4. **Caso 4: Credenciales Vacías**:
- El sistema debe mostrar un mensaje de error: "Ingrese su correo electrónico y contraseña".

- No se debe intentar procesar la autenticación.



## **Prueba de Registro**
Este test comprobará que el proceso de registro de nuevos usuarios se realice sin inconvenientes, garantizando que la información se almacene adecuadamente en la base de datos.


#### **Contexto de Ejecución**:
- El test se ejecutará en un entorno de desarrollo o pruebas con conexión a la base de datos donde se almacenan los usuarios registrados.
- Se probará el proceso de registro con diferentes combinaciones de inputs, validando que el sistema maneje correctamente tanto casos válidos como inválidos.
- La base de datos debe estar preparada para permitir el almacenamiento de nuevos usuarios y no debe haber usuarios previamente registrados con los mismos correos electrónicos o nombres de usuario usados en las pruebas.

#### **Inputs**:

1. **Caso 1: Datos válidos**
   - **Nombre de usuario**: `nuevoUsuario`
   - **Correo electrónico**: `nuevo@example.com`
   - **Contraseña**: `ContraseñaFuerte123`
   - **Confirmación de contraseña**: `ContraseñaFuerte123`

2. **Caso 2: Correo electrónico ya registrado**
   - **Nombre de usuario**: `usuarioRepetido`
   - **Correo electrónico**: `existente@example.com` (ya registrado)
   - **Contraseña**: `ContraseñaFuerte123`
   - **Confirmación de contraseña**: `ContraseñaFuerte123`

3. **Caso 3: Contraseña débil**
   - **Nombre de usuario**: `usuarioNuevo`
   - **Correo electrónico**: `nuevo2@example.com`
   - **Contraseña**: `123`
   - **Confirmación de contraseña**: `123`

4. **Caso 4: Campos vacíos**
   - **Nombre de usuario**: (vacío)
   - **Correo electrónico**: (vacío)
   - **Contraseña**: (vacío)
   - **Confirmación de contraseña**: (vacío)

5. **Caso 5: Contraseña y confirmación no coinciden**
   - **Nombre de usuario**: `usuarioDesajuste`
   - **Correo electrónico**: `mismatch@example.com`
   - **Contraseña**: `ContraseñaFuerte123`
   - **Confirmación de contraseña**: `ContraseñaDiferente123`

#### **Salida Esperada**:

1. **Caso 1: Datos válidos**:
   - El sistema debe registrar correctamente al usuario.
   - Mensaje de éxito: "Registro completado con éxito".
   - El usuario debe ser redirigido a la página de inicio de sesión o su dashboard.
   - El nuevo usuario debe estar almacenado en la base de datos con las credenciales proporcionadas.

2. **Caso 2: Correo electrónico ya registrado**:
   - El sistema debe rechazar el registro.
   - Mensaje de error: "El correo electrónico ya está registrado".
   - No se debe crear una nueva cuenta en la base de datos.

3. **Caso 3: Contraseña débil**:
   - El sistema debe rechazar el registro.
   - Mensaje de error: "La contraseña es demasiado débil".
   - No se debe almacenar ninguna información en la base de datos.

4. **Caso 4: Campos vacíos**:
   - El sistema debe rechazar el registro.
   - Mensaje de error: "Todos los campos son obligatorios".
   - No se debe procesar el registro ni almacenar nada en la base de datos.

5. **Caso 5: Contraseña y confirmación no coinciden**:
   - El sistema debe rechazar el registro.
   - Mensaje de error: "Las contraseñas no coinciden".
   - No se debe crear una cuenta ni almacenar nada en la base de datos.


## **Prueba de crear, modificar, eliminar pacientes**

Este test verificará que el sistema permita a los usuarios crear nuevos pacientes, modificar los datos existentes y eliminar pacientes de forma correcta. Se validará que las acciones se reflejen en la base de datos sin errores y que los datos se manejen de manera segura y coherente.


#### **Contexto de Ejecución**:
- El test se llevará a cabo en un entorno de desarrollo o pruebas donde el sistema esté conectado a la base de datos de pacientes.
- El sistema debe tener implementadas las funcionalidades para la creación, modificación y eliminación de pacientes.
- Se probarán tanto entradas válidas como entradas inválidas para asegurar que el sistema maneje todos los casos correctamente.

#### **Inputs**:

1. **Caso 1: Crear un paciente con datos válidos**
   - **Nombre**: `Juan`
   - **Apellido**: `Pérez`
   - **RUT**: `12.345.678-9`
   - **Fecha de nacimiento**: `1990-05-15`
   - **Género**: `Masculino`

2. **Caso 2: Modificar un paciente existente (datos válidos)**
   - **Paciente existente**: Juan Pérez, RUT `12.345.678-9`
   - **Nuevos datos**:
     - **Nombre**: `Juan Carlos`
     - **Apellido**: `Pérez Ramírez`
     - **Fecha de nacimiento**: `1990-06-20`

3. **Caso 3: Eliminar un paciente existente**
   - **Paciente existente**: Juan Carlos Pérez Ramírez, RUT `12.345.678-9`

4. **Caso 4: Crear un paciente con datos inválidos (RUT incorrecto)**
   - **Nombre**: `Ana`
   - **Apellido**: `González`
   - **RUT**: `12345678-0` (RUT inválido)
   - **Fecha de nacimiento**: `1985-11-25`
   - **Género**: `Femenino`

5. **Caso 5: Modificar un paciente inexistente**
   - **Paciente inexistente**: Pedro Rodríguez, RUT `99.999.999-9`
   - **Intento de modificación de datos**:
     - **Nombre**: `Pedro`
     - **Apellido**: `Rodríguez García`

6. **Caso 6: Eliminar un paciente inexistente**
   - **Paciente inexistente**: Pedro Rodríguez, RUT `99.999.999-9`

#### **Salida Esperada**:

1. **Caso 1: Crear un paciente con datos válidos**:
   - El sistema debe crear el paciente con éxito.
   - Mensaje de éxito: "Paciente creado exitosamente".
   - Los datos del paciente deben ser almacenados correctamente en la base de datos.

2. **Caso 2: Modificar un paciente existente (datos válidos)**:
   - El sistema debe actualizar los datos del paciente correctamente.
   - Mensaje de éxito: "Datos del paciente actualizados correctamente".
   - Los nuevos datos deben reflejarse en la base de datos.

3. **Caso 3: Eliminar un paciente existente**:
   - El sistema debe eliminar al paciente de la base de datos.
   - Mensaje de éxito: "Paciente eliminado exitosamente".
   - Los datos del paciente deben desaparecer de la base de datos.

4. **Caso 4: Crear un paciente con datos inválidos (RUT incorrecto)**:
   - El sistema debe rechazar la creación del paciente.
   - Mensaje de error: "RUT inválido, por favor ingrese un RUT correcto".
   - No se debe almacenar ningún dato en la base de datos.

5. **Caso 5: Modificar un paciente inexistente**:
   - El sistema debe mostrar un error indicando que el paciente no existe.
   - Mensaje de error: "El paciente no existe".
   - No debe realizarse ninguna modificación en la base de datos.

6. **Caso 6: Eliminar un paciente inexistente**:
   - El sistema debe mostrar un error indicando que el paciente no existe.
   - Mensaje de error: "El paciente no existe".
   - No debe realizarse ninguna acción en la base de datos.

## **Prueba de obtener pacientes**
Este test validará la funcionalidad que permite a los usuarios, como los médicos o radiólogos, acceder a la lista de pacientes registrados en el sistema, garantizando que los datos se carguen correctamente y se muestren de manera eficiente.

#### **Contexto de Ejecución**:
- El test se ejecutará en un entorno de desarrollo o pruebas con acceso a la base de datos que contiene la información de los pacientes.
- Los usuarios que tienen acceso a esta funcionalidad, como médicos o radiólogos, deben estar autenticados en el sistema.
- Se verificará la correcta obtención de la lista de pacientes registrados y su visualización en la interfaz del usuario.

#### **Inputs**:

1. **Caso 1: Usuario autenticado (Médico o Radiólogo) con pacientes registrados**
   - **Rol**: Médico o Radiólogo
   - **Acción**: Solicitar lista de pacientes desde el sistema.

2. **Caso 2: Usuario autenticado (Médico o Radiólogo) sin pacientes registrados**
   - **Rol**: Médico o Radiólogo
   - **Acción**: Solicitar lista de pacientes desde el sistema en una base de datos vacía.

3. **Caso 3: Usuario no autorizado**
   - **Rol**: Usuario sin privilegios (Ejemplo: Paciente)
   - **Acción**: Intentar acceder a la lista de pacientes.

#### **Salida Esperada**:

1. **Caso 1: Usuario autenticado (Médico o Radiólogo) con pacientes registrados**:
   - El sistema debe mostrar la lista de pacientes registrados con todos los campos relevantes (nombre, apellido, RUT, fecha de nacimiento, género).
   - Mensaje: "Lista de pacientes cargada correctamente".
   - La lista debe aparecer de manera ordenada y legible en la interfaz del usuario.

2. **Caso 2: Usuario autenticado (Médico o Radiólogo) sin pacientes registrados**:
   - El sistema debe mostrar un mensaje: "No hay pacientes registrados actualmente".
   - La interfaz no debe mostrar ninguna lista de pacientes, ya que no hay datos en la base de datos.

3. **Caso 3: Usuario no autorizado**:
   - El sistema debe denegar el acceso.
   - Mensaje de error: "No tiene permiso para acceder a esta funcionalidad".
   - El usuario no debe ver ninguna información relacionada con los pacientes.

