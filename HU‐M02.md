| **Identificador**   | **HU-M02** |
|---------------------|------------|
| **Nombre**          | Inicio de sesión |
| **Descripción**     | Como cliente, quiero iniciar sesión en la aplicación móvil con mis credenciales (correo y contraseña) para acceder a mi perfil y gestionar mis reservas. |
|**Pull Request Back-End**| https://github.com/CamiloCG1/book-eat-backend/pull/5 |
|**Pull Request Front-End**| https://github.com/CamiloCG1/book-eat-frontend/pull/6 |
| **Criterios de aceptación** | * El campo Correo debe ser válido.<br>* El campo Contraseña debe ser correcto.<br>* En caso de que los datos sean incorrectos, el sistema debe mostrar un mensaje de error claro.<br>* El usuario debe ser redirigido a su perfil tras un inicio de sesión exitoso.<br>* El sistema debe permitir cerrar sesión correctamente. |
| **Mockups**         | <img width="506" alt="image" src="https://github.com/user-attachments/assets/306920ba-e669-4e64-b2ec-ad1a79817bcb" /><img width="506" alt="image" src="https://github.com/user-attachments/assets/f90f9284-65df-4e6d-8af4-7285cabe1301" /> |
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