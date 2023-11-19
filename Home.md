
## Funcionalidades trabajadas:
* Login
* Pages
* Settings
* Tags
* Posts

## Escenarios de prueba
| Escenario | Autor | Área Funcional | Descripción |
|-----------|-------|----------------|----------------|
| <h5>user creates a new tag</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se crea un nuevo tag y se regresa a tags verificando que el título y descripción del nuevo tag estén creados. |
| <h5>user creates a new tag from "internal tags tab"</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se va a `internal tags`, se hace click en `create new tag`, se crea un nuevo tag y se guarda, se navega a dashboard y después a tags, finalmente se verifica que el título y descripción del nuevo tag estén creados. |
| <h5>user edits a tag</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se toma un tag ya creado y se navega a edición, se edita la descripción y se guardan los cambios, se navega a dashboard, se ingresa a tags y se   verifica que la descripción del tag estén esté modificada. |
| <h5>user lists the existing tags</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se verifica que existan al menos 2 tags cuyas características son conocidas. |
| <h5>user deletes some existing tags</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se navega a cada uno de los tags creados en el test y se procede a borrarlos, se comprueba que ya no existan |
| Activar opción de privacidad | [@deslavar95](https://github.com/?) | Settings | Al activar la opción de privacidad, se debe ingresar una clave. Al guardar se mostrara un mensaje indicando que el proceso fue exitoso. |
|<h5>Inicio de sesión exitoso</h5>| [@deslavar95](https://github.com/?) | Login | Se ingresa al dashboard con credenciales validas |
|<h5>Inicio de sesión fallido</h5>| [@deslavar95](https://github.com/?) | Login | Se realiza intento de ingreso al dashboard con credenciales invalidas. Se debe mostrar mensaje de error. |
|<h5>Validación cambio de nombre</h5>| [@deslavar95](https://github.com/?) | Settings | Se ingresa a la herramienta y se realiza el cambio de nombre de la pagina, al volver al dashboard se debe visualizar el nuevo titulo |
|<h5>Realizar invitación a participar</h5>| [@deslavar95](https://github.com/?) | Settings | Se ingresa a la herramienta y se realiza la invitación, con la condición de que el correo no este registrado. Se debe visualizar un mensaje indicando que la invitación fue exitosa |
| Crear Post | [Albéniz Martínez](https://github.com/amartinezre05) | Post | Creación de un post con título y contenido y publicación de forma inmediata. |
| Eliminar Post | [Albéniz Martínez](https://github.com/amartinezre05) | Post | Eliminación de un post cuando ya no se requiera. |
| Crear Post en draft | [Albéniz Martínez](https://github.com/amartinezre05) | Post | Creación de un post con título y contenido en estado draft. |
| Editar título Post | [Albéniz Martínez](https://github.com/amartinezre05) | Post | Edición de título de un post y publicación inmediata |
| Editar url Post | [Albéniz Martínez](https://github.com/amartinezre05) | Post | Edición de url de un post y publicación inmediata |
| Crear Page | [Giancarlo Corredor](https://github.com/corredorcatino) | Pages | Creación de una page con título y contenido habilitando su publicación. |
| Editar Page | [Giancarlo Corredor](https://github.com/corredorcatino) | Pages | Edición del contenido de una page. |
| Editar Page | [Giancarlo Corredor](https://github.com/corredorcatino) | Pages | Edición de la url de una page publicada. |
| Listar Pages  | [Giancarlo Corredor](https://github.com/corredorcatino) | Pages | Listado de páginas creadas en el sitio. |
| Eliminar Page | [Giancarlo Corredor](https://github.com/corredorcatino) | Pages | Eliminación de una Page cuando ya no se requiera. |

## Pros y Contras
| Cypress Pro | Cypress Contra | Kraken Pro | Kraken Contra |
|-----------|-------|----------------|----------------|
| Documentacion extensa |  | Pruebas con dispositivos mobiles | Falta de documentacion |
| Facil de aprender |  | Pruebas con ejecucion en paralelo | Alta curva de aprendizaje |
| Facil de debuguear |  | Uso de BDD | Herramienta de nicho |
