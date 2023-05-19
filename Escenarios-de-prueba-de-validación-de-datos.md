# Escenarios y estrategias de prueba 

## Estrategias

### Pool de datos genérico en linea aleatoria - 20 escenarios en Kraken

Se realizaron 20 escenarios positivos en kraken, kraken tiene un generador de datos aleatorias basado en faker.js, faker es un data pool genérico y online que tiene datos organizados por categorías como nombres, correos y textos entre otros.  

### Pool de datos genérico en linea seudo aleatoria - 20 escenarios en Kraken

Se ajustaron 20 escenarios para usar mockaroo, Mockaroo es un generador de datos seudo aleatorio

### Pool de datos 
## Escenarios

| escenario     | caso de pruaba       | estrategias |
| ------------- | -------------------- |-------------|
|1. Crear Post ||
| crear post y publicarlo |- Iniciar sesion, hacer click en el boton new post de la barra lateral, agregar titulo, agregar contenido lorem ipsum, hacer click en publicar, hacer click en publicar sin modificar opciones. Navegar a la lista publicados (http://localhost:3001/ghost/#/posts?type=published), y validar que el nuevo post se creo. |faker, caso positivo|
| crear post en draft |- Iniciar sesión, hacer click en el boton new post de la barra lateral, agregar titulo, agregar contenido lorem ipsum, sin hacer click en publicar navegar (http://localhost:3001/ghost/#/posts?type=draft), y validar que se creo el borrador. |faker, caso positivo|
| crear post en schedule |- Iniciar sesion, hacer click en el tab Posts de la barra lateral, hacer click en el boton new post del contenido, agregar titulo, agregar contenido lorem ipsum, hacer click en publicar, seleccionar una fecha en el futuro, hacer click en schedule. Navegar a la lista schedule (http://localhost:3001/ghost/#/posts?type=scheduled), y validar que el nuevo post se creo. |faker, caso positivo|
| crear post y agregar tag |- Iniciar sesion, hacer click en el tab Posts de la barra lateral, hacer click en el boton new post del contenido, agregar titulo, agregar contenido lorem ipsum, click en settings, agregar tag, hacer click en publicar,  Navegar a la lista publicados (http://localhost:3001/ghost/#/posts?type=published) y validar que el nuevo post se creo.|faker, caso positivo|
|crear post agregar url  |- Iniciar sesion, hacer click en el tab Posts de la barra lateral, hacer click en el boton new post del contenido, agregar titulo, agregar contenido lorem ipsum, click en settings, agregar url, hacer click en publicar,  Navegar a la lista publicados (http://localhost:3001/ghost/#/posts?type=published) y validar que el nuevo post se creo. navegar a la nueva url y validar que es la nueva url.|faker, caso positivo|
|2. Eliminar Post|||
|eliminar post publicado|- Crear un post y publicar post, navegar a publicados, seleccionar el post creado, click en settings, click en delete post, confirmar delete, navegar a post publicados, validar que no existe el post eliminado.|faker, caso positivo|
|eliminar post en draft |- Crear un post y guardar draft, navegar a draft, seleccionar el post en draft, click en en settings, click en delete post, confirmar delete, navegar a post draft, validar que no existe el post eliminado.|faker, caso positivo|
| eliminar post en schedule|- Crear un post y programar publicación, navegar a schedule, seleccionar el post en schedule, click en en settings, click en delete post, confirmar delete, navegar a post schedule, validar que no existe el post eliminado.|faker, caso positivo|
|eliminar post con url |- Crear un post, click en en settings, click en delete post, confirmar delete, navegar a post draft, validar que no existe el post eliminado.|faker, caso positivo|
|eliminar post con tag |- Crear un post y publicar post, click en settings, agregar tag, click en delete post, confirmar delete, navegar a post publicados, validar que no existe el post eliminado.|faker, caso positivo|
|3. Editar Post|||
|cambiar titulo y contenido de un post|- Iniciar sesión, crear post con nombre y una descripción, publicar post, verificar que el post se creará, entrar en el post creado, editar Post, cambiarle el título y la descripción, publicar post, navegar a post publicados, encontrar el post que se modificó, entrar  el post modificado, confirmar que los cambios se realizaron.|faker, caso positivo|
|editar post cambiar atributos|- Iniciar sesión, ir a la pestaña de post, crear post con nombre y una descripción, publicar post, verificar que el post se creará, entrar en el post creado, editar Post, cambiarle el título y la descripción, publicar post, navegar a post publicados, encontrar el post que se modificó, entrar  el post modificado, confirmar que los cambios se realizaron.|faker, caso positivo|
|editar post en draft |- Iniciar sesión, ir a la pestaña de post, crear post con nombre y una descripción, publicar post, verificar que el post se creará, entrar en el post creado, editar Post, eliminar la descripción actualizar post, navegar a drafts de los post, encontrar el post que se modificó, entrar el el post modificado, confirmar que los cambios se realizaron.|faker, caso positivo|
|editar post Schedule |- Iniciar sesión, ir a la pestaña de post, crear post con nombre y una descripción, guardar como schedule, verificar que el post se creará, navegar a shceduled posts , entrar en el post creado, editar post, guardar, calidar cambios en la lista de schedule|faker, caso positivo|
|4. Agregar Usuario|||
|agregar staff|- Iniciar sesión, ir a la pestaña staff, click invite staff agregar un correo y por último dar click en invitar, navegar a staff y verificar que se haya agregado correctamente. | faker, caso positivo |
|validar ventana envio correo |- Iniciar sesión, ir a la pestaña miembros, click nuevo miembro completar los campos y agregar un email, click en crear usuario, verificar aparición de ventana avisando del envío del correo de confirmación.||
| |- Iniciar sesión, ir a la pestaña staff, click nuevo miembro completar los campos y agregar una descripción que sea mayor a 200 palabras, dar en crear usuario, deberá avisar sobre la posible falla.||
| agregar staff sin correo|- Iniciar sesión, ir a la pestaña miembros, click invitar staff, completar los campos sin correo , click en invitar, deberá mostrar el error Email invalido|faker, caso positivo|
| *agregar staff sin nombre|- Iniciar sesión, ir a la pestaña miembros, click nuevo miembro completar los campos excepto el nombre , dar en crear usuario, deberá avisar sobre la posible falla.||
|5. Modificar usuario |||
|cambiar nombre |- iniciar sesión, navegar al detalle de un miembro, modificar nombre del usuario o miembro, clic en guardar y verificar que se los cambios se encuentren |faker, caso positivo|
| modificar correo|- iniciar sesión, ir a la pestaña miembros, clic el usuario o miembro creado, modificar correo del usuario o miembro, clic en guardar y verificar que se los cambios se encuentren |faker, caso positivo|
|* modificar nota|- iniciar sesión, ir a la pestaña miembros, clic el usuario o miembro creado, modificar nota del usuario o miembro, clic en guardar y verificar que se los cambios se encuentren| |
|* modificar bio|- iniciar sesión, ir a la pestaña miembros, clic el usuario o miembro creado, modificar bio del usuario o miembro, clic en guardar y verificar que se los cambios se encuentren| |