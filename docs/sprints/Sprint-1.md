# Sprint 1 – Gestión de cuenta

## Descripción del proyecto

El proyecto consiste en desarrollar una aplicación web para una micro red social utilizando Python. De acuerdo con la documentación original, la aplicación utiliza una base de datos MySQL, gestionada y diseñada con MySQL Workbench, y una interfaz desarrollada con HTML y CSS.

Las operaciones generales identificadas para el sistema son:

- Gestión de publicaciones.
- Gestión de cuenta.
- Gestión de amigos.

## Historia de Usuario 1 – Gestión de cuenta

**Historia de usuario**

Como usuario del sistema, quiero poder registrarme e iniciar sesión con mis credenciales para acceder a mi cuenta e interactuar con otros usuarios. Además, deseo poder consultar mi información y editarla en cualquier momento.

### Tareas

#### Tarea #1.1 – Registro de usuario

1. Al seleccionar la opción **Registrarse**, el sistema solicita el correo electrónico, nombre de usuario, contraseña y una imagen para el avatar de la cuenta.
2. El sistema notifica cuando el usuario se haya registrado exitosamente.
3. El sistema notifica cuando la contraseña o la imagen del avatar no sean válidas.

#### Tarea #1.2 – Inicio de sesión (Login)

1. Al seleccionar **Iniciar sesión**, el sistema solicita el correo electrónico y la contraseña del usuario.
2. El sistema notifica cuando el correo electrónico o la contraseña sean incorrectos.

#### Tarea #1.3 – Consulta de información

1. Al seleccionar **Perfil**, el usuario puede visualizar la información que se encuentra almacenada previamente.

#### Tarea #1.4 – Edición de información

1. Al seleccionar **Guardar cambios**, el usuario puede almacenar los cambios realizados en los campos disponibles.

## Pruebas de validación documentadas

Los siguientes casos resumen las pruebas descritas en el documento original.

### 1. Registro de usuario

**Caso 1.1 – Registro exitoso**

1. Seleccionar la opción de registro.
2. Ingresar un nombre de usuario, un correo electrónico, una contraseña válida y seleccionar una imagen PNG para el avatar.
3. Resultado esperado: el sistema muestra el mensaje **«Usuario Registrado Exitosamente»**.

![](../images/01.png)
![](../images/02.png)

**Caso 1.2 – Contraseña con longitud insuficiente**

1. Seleccionar la opción de registro.
2. Ingresar los datos solicitados y una contraseña con menos de ocho caracteres.
3. Resultado esperado: el sistema muestra el mensaje **«La contraseña debe tener al menos 8 caracteres»**.

![](../images/03.png)
![](../images/04.png)

**Caso 1.3 – Formato de imagen no permitido**

1. Seleccionar la opción de registro.
2. Ingresar los datos solicitados y seleccionar una imagen SVG.
3. Resultado esperado: el sistema muestra el mensaje **«Formato de imagen no permitido»**.

![](../images/05.png)

### 2. Inicio de sesión

**Caso 2.1 – Inicio de sesión**

1. Seleccionar la opción **Iniciar sesión**.
2. Ingresar el correo electrónico y la contraseña de una cuenta registrada.
3. Resultado esperado: el sistema muestra la página principal del usuario.

![](../images/06.png)
![](../images/07.png)

### 3. Consulta de información

**Caso 3.1 – Visualización del perfil**

1. Seleccionar la opción **Mi perfil**.
2. Verificar que la información ingresada previamente durante el registro se visualice correctamente.

![](../images/08.png)

### 4. Edición de información

**Caso 4.1 – Modificación de un campo de texto**

1. Abrir **Mi perfil**.
2. Seleccionar **Modificar información**.
3. Modificar el campo **Estado**.
4. Seleccionar **Guardar cambios**.
5. Verificar que se muestre la información modificada.

![](../images/09.png)
![](../images/10.png)

**Caso 4.2 – Validación del campo edad**

1. Abrir **Mi perfil** y seleccionar **Modificar información**.
2. Introducir un valor numérico en el campo **Edad** y guardar los cambios.
3. Intentar introducir un valor que contenga caracteres no numéricos.
4. Resultado esperado documentado: el sistema muestra un error indicando que no se aceptan caracteres no numéricos.

![](../images/11.png)
![](../images/12.png)

**Caso 4.3 – Guardado sin modificaciones**

1. Abrir **Mi perfil**.
2. Seleccionar **Modificar información**.
3. Seleccionar **Guardar cambios** sin modificar ningún campo.
4. Resultado esperado documentado: la información permanece sin cambios y el sistema muestra una notificación.
![](../images/13.png)
