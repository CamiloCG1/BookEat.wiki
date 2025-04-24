| **Identificador**   | **HU-M02** |
|---------------------|------------|
| **Nombre**          | Inicio de sesión |
| **Descripción**     | Como cliente, quiero iniciar sesión en la aplicación móvil con mis credenciales (correo y contraseña) para acceder a mi perfil y gestionar mis reservas. |
| **Criterios de aceptación** | * El campo Correo debe ser válido.<br>* El campo Contraseña debe ser correcto.<br>* En caso de que los datos sean incorrectos, el sistema debe mostrar un mensaje de error claro.<br>* El usuario debe ser redirigido a su perfil tras un inicio de sesión exitoso.<br>* El sistema debe permitir cerrar sesión correctamente. |
| **Mockups**         | [Incluir enlace a mockups] |
| **Autor**           | stiven 👍  |
| **Revisión: Inicio de sesión** | **Criterio** | **Comentario** | **Realizado por** | **Solucionado** |
|---------------------|-------------|---------------|-------------------|----------------|
| **Completo**        | La historia cubre todos los aspectos necesarios para permitir a los usuarios iniciar sesión: validación de correo, validación de contraseña, y manejo de errores. | @Giselle | Sí/No |
| **Consistente**     | Los campos y las validaciones son coherentes con las necesidades del sistema de autenticación estándar. | @usuario | Sí/No |
| **Negociable**      | Detalles adicionales como la política de reintentos tras intentos fallidos pueden ser discutidos. | @usuario | Sí/No |
| **Valiosa**         | La historia es esencial para permitir que los usuarios accedan a sus perfiles y gestionen sus reservas. | @usuario | Sí/No |
| **Estimable**       | La historia está lo suficientemente clara para estimar el tiempo necesario para implementarla. | @usuario | Sí/No |
| **Pequeña**         | La historia está bien definida y es lo suficientemente pequeña para completarse en un sprint. | @usuario | Sí/No |
| **Comprobable**     | El inicio de sesión es comprobable mediante pruebas funcionales: verificar la validez del correo, la contraseña, y el flujo de redirección. | @usuario | Sí/No |