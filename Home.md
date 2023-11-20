
## Funcionalidades trabajadas:
* Login
* Pages
* Settings
* Tags
* Posts

## Escenarios de prueba
### Los 5 primeros escenarios de cada `Área Funcional` están implementados en Kraken y Cypress, otros escenarios son complementarios.

| Escenario | Autor | Área Funcional | Descripción |
|-----------|-------|----------------|----------------|
| <h5>user creates a new tag</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se crea un nuevo tag y se regresa a tags verificando que el título y descripción del nuevo tag estén creados. |
| <h5>user creates a new tag from "internal tags tab"</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se va a `internal tags`, se hace click en `create new tag`, se crea un nuevo tag y se guarda, se navega a dashboard y después a tags, finalmente se verifica que el título y descripción del nuevo tag estén creados. |
| <h5>user edits a tag</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se toma un tag ya creado y se navega a edición, se edita la descripción y se guardan los cambios, se navega a dashboard, se ingresa a tags y se   verifica que la descripción del tag estén esté modificada. |
| <h5>user lists the existing tags</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se verifica que existan al menos 2 tags cuyas características son conocidas. |
| <h5>user deletes some existing tags</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags | Se ingresa por el login a dashboard, se ingresa a tags, se navega a cada uno de los tags creados en el test y se procede a borrarlos, se comprueba que ya no existan |
| <h5>user creates two new tags one after another</h5>                                                                              | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se crea un tag y se guarda, se crea otro y se guarda, se comprueba que estos existan.                                                                                                                             |
| <h5>user edits two tags one after another</h5>                                                                                    | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, edita dos tags indicados en un datatable con información nueva en la descripción de estos, se comprueban los cambios.                                                                                            |
| <h5>user creates a three new tags, third tag is created after going to dashboard</h5>                                             | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se crean dos tags comprobando que el primero exista y después que los dos creados existan, el tercer tag se crea después de navegar a dashboard y se comprueba que los tres tags existan.                         |
| <h5>user creates a four new tags, first tag is edited after second is created, third tag is created after going to dashboard</h5> | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se crean tres nuevos tags, el primero se edita después de que el segundo este creado, el tercero se crea después de navegar a dashboard después de editar el primer tag. Se comprueba que los tres tags existan.  |
| <h5>user deletes tags created in three different scenarios</h5>                                                                   | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se borran los tags que se han creado en los escenarios anteriores (con el propósito de verificar la correcta existencia de tags después de la ejecución de los escenarios).                                       |
| <h5>user tries to create tag with incorrect length</h5>                                                                           | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se trata de crear un nuevo tag, pero la longitud de la descripción es bastante grande y el tag no puede ser guardado.                                                                                             |
| <h5>user fills the data to create a tag but doesn't save it and goes to dashboard page</h5>                                        | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se trata de crear un nuevo tag, pero se navega a dashboard y el tag no es creado, se comprueba que no sea aya guardado.                                                                                           |
| <h5>user fills the data to create a tag and saves it after trying to navigate to dashboard</h5>                                   | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se trata de crear un nuevo tag, se quiere navegar a dashboard pero se cancela la operación y se guarda el tag, el tag debe ser listado en la pagina de tags.                                                      |
| <h5>user fills the data to create a tag and tries goes to view tag</h5>                                                           | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se trata de crear un nuevo tag, se da click en "view tag" pero como el tag no tiene nada asociado ni esta creado, se muestra 404 en la pantalla.                                                                  |
| <h5>user fills the data to create a tag but tag name is blank</h5>                                                                | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se trata de crear un nuevo tag pero este no tiene texto en el nombre, se espera que halla un texto con retry y el tag no sea guardado.                                                                            |
| <h5>user deletes a tag created with a leave page attempt</h5>                                                                     | [@MaAvilaT](https://github.com/MaAvilaT) | Tags           | Se ingresa por el login a dashboard, se ingresa a tags, se borra el tag creado con el intento de ir a dashboard. El tag no se debe mostrar en la interfaz cuando se listen los tags.                                                                                      |
| <h5>Activar opción de privacidad</h5> | [@deslavar95](https://github.com/?) | Settings | Al activar la opción de privacidad, se debe ingresar una clave. Al guardar se mostrará un mensaje indicando que el proceso fue exitoso. |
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
| Documentación extensa | Compatibilidad con navegadores; cypress no es compatible con todos los navegadores, aunque los más utilizados, como Chrome y Firefox, sí son compatibles. | Pruebas con dispositivos móviles | Falta de documentación |
| Fácil de aprender | Cypress solo admite JavaScript, lo que puede ser una desventaja para aquellos que prefieren trabajar con otros lenguajes de programación. | Pruebas con ejecución en paralelo | Alta curva de aprendizaje |
| Fácil de debuguear |  | Uso de BDD | Herramienta de nicho |
