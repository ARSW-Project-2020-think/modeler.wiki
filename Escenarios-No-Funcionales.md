# Escenarios No Funcionales 

## Usabilidad
### Primer Escenario:
- **Source of Stimulus:** El usuario final.
- **Stimulus:** Número de clicks para añadir un colaborador.
- **Environment:** Bajo cualquier condición.
- **Artefact:** Proyectos del usuario.
- **Response:** Añadir satisfactoriamente a un colaborador.
- **Response Measure:** En un máximo de 4 clicks. 
- [Demostración Primer Escenario](https://modeler-front-end.herokuapp.com/compromiso.html#6)
### Segundo Escenario:
- **Source of Stimulus:** El usuario final.
- **Stimulus:** Borrar un proyecto.
- **Environment:** Bajo Saturacion de peticiones en el procesador.
- **Artefact:** Proyectos del usuario.
- **Response:** Eliminar satisfactoriamente un proyecto del usuario.
- **Response Measure:** Mensaje de confirmación al borrar el proyecto.
- [Demostración Segundo Escenario](https://modeler-front-end.herokuapp.com/compromiso.html#5)

## Escalabilidad
### Primer Escenario:
- **Source of Stimulus:** Peticiones de los usuarios.
- **Stimulus:** Muchas peticiones al servidor.
- **Environment:** Bajo condiciones de carga.
- **Artefact:** Máquina virtual donde esta alojado el aplicativo.
- **Response:** Responder satisfactoriamente todas las peticiones.
- **Response Measure:** Tiempo promedio de 30 minutos al añadir un nuevo nodo funcional al balanceador de carga.


### Segundo Escenario:
- **Source of Stimulus:** Solicitud de una nueva funcionalidad.
- **Stimulus:** Necesidad de tener una nueva funcionalidad.
- **Environment:** Bajo operaciones normales.
- **Artefact:** Modeler (Aplicación para deseñar diagramas de clases y de casos de uso).
- **Response:** Funcionalidad agregada corrrectamente y funcionando.
- **Response Measure:** Número de usuarios satisfechos con la nueva funcionalidad.


## Disponibilidad
### Primer Escenario: 
- **Source of Stimulus:** El usuario final.
- **Stimulus:** Querer utilizar el aplicativo.
- **Environment:** Bajo operaciones normales.
- **Artefact:** Modeler (Aplicación para deseñar diagramas de clases y de casos de uso).
- **Response:** Se puede utilizar el aplicativo con normalidad.
- **Response Measure:** Utilizar el aplicativo en un 99.95% del tiempo.
### Segundo Escenario:
- **Source of Stimulus:** Soporte.
- **Stimulus:** Recuperar el sistema en operación funcional.
- **Environment:** Bajo operaciones normales.
- **Artefact:** Maquina virtual.
- **Response:** Aplicación en linea y funcionando correctamente.
- **Response Measure:** Máximo 20 minutos en recuperar el sistema a su estado funcional y en linea.
- [Demostración Segundo Escenario](https://modeler-front-end.herokuapp.com/compromiso.html#3)

La ventaja que nos ofrece esta alternativa frente a tener un espacio replicado con otro proveedor es que no tenemos que pagar otra suscripción para un servicio que se va a usar solo en caso de fallo, además evitamos tener que estar replicando los cambios que se hagan sobre el proyecto a ambos entornos.Sin embargo como desventaja tenemos que si el fallo de disponibilidad es en todo Azure no tenemos forma devolver a funcionar hasta que la plataforma vuelva a funcionar, esta estrategia nos ayuda a recuperar disponbilidad en caso de que una region deje de funcionar, puesto que podemos re desplegar la aplicación en una región que si tenga disponibilidad


## Rendimiento (Performance)
### Primer Escenario:
- **Source of Stimulus:** Usuarios(1-5) en un diagrama.
- **Stimulus:** Modificar un diagrama de forma concurrente.
- **Environment:** Bajo operaciones normales.
- **Artefact:** Servicios en tiempo real del sistema.
- **Response:** Las modificaciones se efectuan en el sistema.
- **Response Measure:** Latencia promedio inferior a 1 segundos.
- [Demostración Primer Escenario](https://modeler-front-end.herokuapp.com/compromiso.html#4)
### Segundo Escenario:
- **Source of Stimulus:** Usuarios.
- **Stimulus:** Consultar los modelos de un proyecto.
- **Environment:** Bajo operaciones normales.
- **Artefact:** Api modeler.
- **Response:** Se maneja la peticion y se devuelve la informacion solicitada al usuario.
- **Response Measure:** Latencia promedio de 1 segundos.


## Seguridad
### Primer Escenario:
- **Source of Stimulus:** Usuario del sistema.
- **Stimulus:** Modificar información de un proyecto ajeno que no se le ha compartido.
- **Environment:** Bajo operaciones normales.
- **Artefact:** Datos del sistema (proyectos, modelos, clases).
- **Response:** Evitar la modificacion de los datos.
- **Response Measure:** Si la información fue modificada por el usuario o no.
- [Demostración Primer Escenario](https://modeler-front-end.herokuapp.com/compromiso.html#1)
### Segundo Escenario:
- **Source of Stimulus:** Un atacante o ciberdelincuente.
- **Stimulus:** Obtener las contraseñas de los usuarios.
- **Environment:** Bajo operaciones normales.
- **Artefact:** Datos sensibles de los usuarios.
- **Response:** Almacenar las contraseñas en un formato ilegible (formato hash).
- **Response Measure:** Numero de contraseñas expuestas por el atacante.
- [Demostración Segundo Escenario](https://modeler-front-end.herokuapp.com/compromiso.html#2)