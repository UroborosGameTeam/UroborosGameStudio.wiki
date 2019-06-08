## Diagrama de Casos de Uso

![Use Cases](https://github.com/UroborosGameTeam/UroborosGameStudio/blob/develop/images/UseCases-3.jpeg)

* Crear un nuevo proyecto:
	- Se crea una carpeta de proyecto con el nombre "UGSProject" en el directorio principal del usuario.
* Agregar una escena al juego:
	- Se crea una escena con un nombre autogenerado.
* Agregar un actor a una escena:
	- Se agrega un actor con un nombre, una textura y una dimensión dado por el usuario.
* Ejecutar el juego:
	- Se ejecuta el estado actual del juego en el panel de ejecución.
* Editar Escena
	- El usuario puede cambiarle el nombre a una escena.
* Editar Actores
	- El usuario puede cambiarle el nombre del actor.
	- El usuario puede cambiar la posición del actor.
	- El usuario puede cambiarle la textura del actor.
	- El usuario puede cambiar la dimensión del actor.
* Cambiar la configuración del juego
	- El usuario puede cambiar el nombre del juego.
* Guardar el proyecto
	- El usuario puede guardar el estado del proyecto en el momento que lo desee.
* Abrir un proyecto
	- El usuario puede abrir un proyecto guardado buscando el archivo ".UGS" principal del proyecto.
* Eliminar un actor
	- El usuario puede eliminar un actor seleccionado de su escena.
* Eliminar un escenario
	- El usuario puede eliminar la escena seleccionada del proyecto.
* Agregar una acción
	- El usuario puede agregar un comportamiento o una habilidad a un actor ingresando un nombre y una descripción.
* Eliminar una acción
	- El usuario puede eliminar el comportamiento o habilidad seleccionada.
* Editar cuerpo
	- El usuario puede asignar un cuerpo material entre 2 figuras (circular o rectangular).
	- El usuario puede asignarle un comportamiento de física al cuerpo material (Static, Dynamic, Kinematic).

## Modelo de datos

Se ha incorporado nuevas clases significativas al modelo para integrar los nuevos casos de uso.

A continuación se muestra los principales objetos del modelo con las nuevas clases y con un ejemplo del uso de las clases abtractas.

### Objetos principales del modelo:

![UML](https://github.com/UroborosGameTeam/UroborosGameStudio/blob/develop/images/UML-3.jpeg)

Además se ha incorporado una librería personalizada que hace uso de "Nashorn" para la interpretación de código javascript a java. Así como también la incorporación de la librería "Fifesoft" para mejorar la experiencia del usuario a la hora de editar código javascript.

### Problemáticas:

**Colisionadores:**

Debido a la detección de un mal funcionamiento en los colisionadores en la dependencia de _Uroboros Engine_, se ha demorado mucho la posibilidad de incorporar la misma, por lo que no se pudo hacer andar correctamente.
