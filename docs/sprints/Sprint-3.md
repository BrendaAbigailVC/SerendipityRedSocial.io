# Sprint 3 – Gestión de publicaciones, amigos y actividad

## Historias de usuario

Este sprint documenta las historias **HU04**, **HU05** y **HU06**.

---

## HU04 – Gestión de publicación

### Tarea #1.1 – Añadir publicación

1. En la parte superior de la página principal, el usuario debe encontrar un formulario donde pueda ingresar texto o cargar una imagen para publicar.
2. Al presionar el botón **Publicar**, el contenido se mostrará en la sección de publicaciones. El sistema debe confirmar cuando la publicación se haya añadido con éxito o notificar cualquier error.

**Validación documentada:** si se carga una imagen con un formato no válido, el sistema debe notificarlo.

![Publicacion01](../images/Publicacion01.png)
![Publicacion02](../images/Publicacion02.png)
![Publicacion03](../images/Publicacion03.png)
![Formato](../images/Formato.png)

### Tarea #1.2 – Editar publicación

1. Dentro de la sección **Mis publicaciones**, debajo de cada publicación, debe haber un botón **Editar**. Al presionarlo, el sistema debe redirigir a una ventana de edición donde el usuario pueda modificar el texto de la publicación o subir una nueva imagen.
2. Una vez realizados los cambios, el usuario debe poder guardarlos. El sistema debe confirmar que los cambios se han guardado o notificar cualquier error.

![Editar01](../images/Editar01.png)
![Editar02](../images/Editar02.png)
![Editar03](../images/Editar03.png)
![Editar04](../images/Editar04.png)

### Tarea #1.3 – Comentar publicación

1. Debajo de cada publicación, el usuario debe encontrar un cuadro de texto para ingresar comentarios en forma de texto o imágenes.
2. Al enviar un comentario, este debe mostrarse inmediatamente en la publicación correspondiente. El sistema debe notificar al usuario si el comentario se ha agregado exitosamente o si ocurre algún error.

![Comentar01](../images/Comentar01.png)
![Comentar02](../images/Comentar02.png)
![Comentar01](../images/Comentar03.png)
![Comentar04](../images/Comentar04.png)

### Tarea #1.4 – Reaccionar a una publicación

1. Los usuarios deben tener la opción de reaccionar a las publicaciones, por ejemplo: **Me gusta**, **Me encanta**, **Me sorprende**, **Me entristece** o **Me enoja**.
2. El sistema debe actualizar el conteo de reacciones en la publicación.

![Reaccion00](../images/Reaccion00.png)
![Reaccion01](../images/Reaccion01.png)
![Reaccion02](../images/Reaccion02.png)
![Reaccion03](../images/Reaccion03.png)

### Tarea #1.5 – Hacer zoom

1. Debajo de cada publicación debe haber un botón de zoom para ver los detalles con mayor claridad.
2. El sistema debe proporcionar botones intuitivos para hacer zoom y volver a la vista normal.

![Zoom](../images/Hacer_Zoom.png)

### Tarea #1.6 – Eliminar publicación

1. Dentro de la sección **Mis publicaciones**, debajo de cada publicación, debe haber un botón **Eliminar**. Al presionarlo, el sistema debe solicitar una confirmación antes de proceder con la eliminación.
2. Si se confirma, la publicación debe ser eliminada y el sistema debe notificar al usuario sobre la eliminación exitosa o cualquier error.

![Eliminar01](../images/Eliminar01.png)
![Eliminar02](../images/Eliminar02.png)

---

## HU05 – Gestión de amigos

### Tarea #1.1 – Agregar amigo

1. Al ingresar el correo electrónico de otro usuario, si el usuario existe, se agregará a la lista de amigos.
2. Si ocurre un error, el sistema mostrará un mensaje indicando que la solicitud no pudo ser enviada.

![Conversacion00](../images/Conversacion00.png)

### Tarea #1.2 – Enviar mensajes

1. Al seleccionar un amigo, el usuario podrá enviarle un mensaje.
2. Si ocurre un error al enviar el mensaje, el sistema mostrará un mensaje indicando que el envío falló.
3. El mensaje aparecerá en el historial de conversación del usuario.

**Interfaces mostradas en el documento:** se incluyen referencias a las interfaces de usuario identificadas como Sandra y Rick.

![Conversacion01](../images/Conversacion01.png)
![Conversacion02](../images/Conversacion02.png)
![Conversacion03](../images/Conversacion03.png)
![Conversacion04](../images/Conversacion04.png)
![Conversacion05](../images/Conversacion05.png)
![Conversacion06](../images/Conversacion06.png)

---

## HU06 – Gestión de actividad

### Tarea #1.1 – Monitorear la actividad de los usuarios

1. Al seleccionar la opción **Actividad**, el usuario podrá visualizar un historial de las interacciones recientes que los usuarios han tenido.

![GraficaActividad](../images/GraficaActividad.png)
