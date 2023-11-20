
## Funcionalidades trabajadas:
* Login
* Pages
* Settings
* Tags
* Posts

#### [Video semana 6](https://youtu.be/UNfpj1eLujg?si=nQkJkNFaRkBSPYS3)

## Escenarios de prueba VRT
Se decide realizar las pruebas de regresión visual con las versiones de Ghost 5.0.0 vs 5.68.0
En el README del proyecto se dejan indicaciones para levantar ambas versiones y correr las pruebas tanto con Kraken como con Cypress

### Los 10 escenarios que se tomaron para la regresión visual son:

| Escenario | Autor | Área Funcional | Descripción |
|-----------|-------|----------------|----------------|
| <h5>user creates a new tag</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se crea un nuevo tag y se regresa a tags verificando que el título y descripción del nuevo tag estén creados. |
| <h5>user creates a new tag from "internal tags tab"</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se va a `internal tags`, se hace click en `create new tag`, se crea un nuevo tag y se guarda, se navega a dashboard y después a tags, finalmente se verifica que el título y descripción del nuevo tag estén creados. |
| <h5>Activar opción de privacidad</h5> | [@deslavar95](https://github.com/?) | Settings | Al activar la opción de privacidad, se debe ingresar una clave. Al guardar se mostrará un mensaje indicando que el proceso fue exitoso. |
|<h5>Inicio de sesión exitoso</h5>| [@deslavar95](https://github.com/?) | Login | Se ingresa al dashboard con credenciales validas |
|<h5>Inicio de sesión fallido</h5>| [@deslavar95](https://github.com/?) | Login | Se realiza intento de ingreso al dashboard con credenciales invalidas. Se debe mostrar mensaje de error. |
|<h5>Validación cambio de nombre</h5>| [@deslavar95](https://github.com/?) | Settings | Se ingresa a la herramienta y se realiza el cambio de nombre de la pagina, al volver al dashboard se debe visualizar el nuevo titulo |
|<h5>Realizar invitación a participar</h5>| [@deslavar95](https://github.com/?) | Settings | Se ingresa a la herramienta y se realiza la invitación, con la condición de que el correo no este registrado. Se debe visualizar un mensaje indicando que la invitación fue exitosa |
| Crear Post en draft | [Albéniz Martínez](https://github.com/amartinezre05) | Post | Creación de un post con título y contenido en estado draft. |
| Editar título Post | [Albéniz Martínez](https://github.com/amartinezre05) | Post | Edición de título de un post y publicación inmediata |
| Editar Page | [Giancarlo Corredor](https://github.com/corredorcatino) | Pages | Edición del contenido de una page. |

## Pros y Contras
| Resemble JS Pros | Resemble JS Contra | Backstop JS Pro | Backstop JS Contra |
|-----------|-------|----------------|----------------|
|Fácil de implementar |El documento html es muy simple | Es una herramienta open source | No viene por defecto la opción de comparar 2 carpetas |
|Soporte multinavegador |No cuenta con mucha documentación | Tiene una interfaz gráfica amigable | Solo es compatible para probar en Chrome |
| compatible con varios lenguajes |Limitado a test visuales | | Limitado a test visuales |