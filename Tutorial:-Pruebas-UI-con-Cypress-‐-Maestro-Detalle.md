En este tutorial, aprenderemos a utilizar Cypress para realizar pruebas de interfaz de usuario en una aplicación Angular. Nos enfocaremos en realizar pruebas al componente de Maestro/Detalle de Libros del proyecto de referencia del curso: "Booksotre". 

<div align="center">
  <img src="https://github.com/user-attachments/assets/6792c166-1f45-43f9-8820-34235be3af54" alt="Bookstore app main section" width="700"/>
  <p><em>Imagen 1. Página de inicio de la aplicación Bookstore donde se puede ver el componente de listar libros</em></p>
</div>

<br>

Cubriremos tres requisitos específicos:

1. Verificar que el número de tarjetas renderizadas es el correcto.
2. Comprobar que todas las tarjetas tienen su imagen renderizada.
3. Asegurarse de que debajo de cada imagen de tarjeta, se muestra el nombre del libro `book.name` y su editorial `book.editorial.name`.
