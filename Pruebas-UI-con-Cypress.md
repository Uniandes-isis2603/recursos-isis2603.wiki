# Tutorial de Pruebas de UI con Cypress en una Aplicación Angular

En este tutorial, aprenderemos a utilizar Cypress para realizar pruebas de interfaz de usuario en una aplicación Angular. Nos enfocaremos en realizar pruebas al componente de Listar Libros del proyecto de referencia del curso "Booksotre". 

Cubriremos tres requisitos específicos:

1. Verificar que el número de tarjetas renderizadas es el correcto.
2. Comprobar que todas las tarjetas tienen su imagen renderizada.
3. Asegurarse de que debajo de cada imagen de tarjeta, se muestra el nombre del libro `book.name` y su editorial `book.editorial.name`.

## Prerrequisitos

- Tener instalados **Node.js** y **npm**.
- Haber clonado localmente los repositorios de **backend** y **frontend** de la aplicación Bookstore.
- Haber ejecutado `npm install cypress` en una terminal de comandos dentro del proyecto frontend.

## Configuración Inicial de Cypress

1. **Inicializar Cypress en el proyecto Angular**:

   Navega al directorio raíz de tu proyecto Angular y ejecuta:

   ```bash
   npx cypress open
   ```

   Este comando inicializará Cypress y creará una carpeta `cypress` con archivos de ejemplo.

2. **Estructura de Directorios**:

   La carpeta `cypress` contiene:

   - `fixtures`: Datos estáticos para utilizar en las pruebas.
   - `integration` o `e2e`: Lugar donde escribiremos las pruebas.
   - `plugins`: Plugins para extender funcionalidades.
   - `support`: Comandos y configuraciones globales.

## Codificación de las Pruebas

Crearemos un archivo de prueba llamado `book_list_spec.js` en la carpeta `cypress/integration` o `cypress/e2e` (dependiendo de la versión de Cypress que se tenga instalada).

Con el siguiente comando, se puede crear ese archivo desde una terminal de comandos.

```bash
touch cypress/integration/book_list_spec.js
```

También se puede crear el archivo de forma manual desde el navegador de carpetas de tu sistema operativo o desde VSCode.


### 1. Verificar el Número Correcto de Tarjetas Renderizadas

```javascript
describe('Lista de Libros', () => {
  beforeEach(() => {
    cy.visit('/books/list'); // Asegúrate de que esta ruta es correcta
  });

  it('Debe mostrar el número correcto de tarjetas de libros', () => {
    cy.get('.book-card').should('have.length', NUMERO_ESPERADO_DE_LIBROS);
  });
});
```

**Nota**: Reemplaza `NUMERO_ESPERADO_DE_LIBROS` con el número que esperas ver. Si el número puede variar, considera obtenerlo dinámicamente de una API o fixture.

### 2. Comprobar que Todas las Tarjetas Tienen su Imagen Renderizada

```javascript
it('Todas las tarjetas deben tener una imagen', () => {
  cy.get('.book-card img').each(($img) => {
    cy.wrap($img).should('be.visible');
    cy.wrap($img).should('have.attr', 'src').should('not.be.empty');
  });
});
```

### 3. Verificar que se Muestran el Nombre del Libro y el Nombre de la Editorial

```javascript
it('Cada tarjeta debe mostrar el nombre del libro y la editorial', () => {
  cy.get('.book-card').each(($card) => {
    cy.wrap($card).within(() => {
      cy.get('.card-title').should('be.visible').and('not.be.empty');
      cy.get('.card-text').should('be.visible').and('not.be.empty');
    });
  });
});
```

## Explicación de los Selectores Utilizados

Basándonos en tu `book-list.component.html`, los selectores CSS que hemos utilizado son:

- `.book-card`: Clase asignada a cada tarjeta de libro.
- `.book-card img`: La imagen dentro de cada tarjeta.
- `.card-title`: El elemento que contiene `{{ book.name }}`.
- `.card-text`: El elemento que contiene `{{ book.editorial.name }}`.

Asegúrate de que estos selectores coincidan con tu HTML real. Si las clases o estructuras son diferentes, ajusta los selectores en consecuencia.

## Ejecutando las Pruebas

Para ejecutar las pruebas en modo interactivo:

```bash
npx cypress open
```

Para ejecutar las pruebas en modo headless (sin interfaz gráfica):

```bash
npx cypress run
```

## Consejos Adicionales

- **Uso de Fixtures**: Si deseas simular datos o respuestas de API, puedes utilizar fixtures para proporcionar datos estáticos a tus pruebas.
- **Comandos Personalizados**: Puedes crear comandos personalizados en `cypress/support/commands.js` para reutilizar código común.
- **Esperas y Sincronización**: Cypress maneja automáticamente las esperas, pero si necesitas esperar por solicitudes o elementos específicos, utiliza `cy.wait()` y `cy.intercept()`.

## Recursos

- [Documentación Oficial de Cypress](https://docs.cypress.io/)
- [Cypress para Aplicaciones Angular](https://docs.cypress.io/guides/end-to-end-testing/framework-configuration#Angular-CLI)

## Conclusión

Has aprendido cómo implementar pruebas básicas de interfaz de usuario con Cypress en una aplicación Angular. Estas pruebas aseguran que la lista de libros se renderiza correctamente, que las imágenes se muestran y que la información esencial de cada libro está presente.

¡Feliz codificación!

---