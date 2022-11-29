## Semana 6

Para las diferencias visuales entre las versiones de Ghost: https://asolerf.atlassian.net/jira/software/projects/PAU/boards/1
- https://asolerf.atlassian.net/jira/software/projects/PAU/boards/1?selectedIssue=PAU-16
- https://asolerf.atlassian.net/jira/software/projects/PAU/boards/1?selectedIssue=PAU-17
- https://asolerf.atlassian.net/jira/software/projects/PAU/boards/1?selectedIssue=PAU-18

### Cypress

> Por problemas con la version 3.42 de ghost y cypress, se uso como version Vieja Ghost 4.44 y como version Nueva Ghost 5.18.

#### Escenarios ejecutados en Cypress para las pruebas VRT
| #  | Escenario |
|----|-----------|
|  1 | Despues de hacer Login, quiero Agregar un nuevo Miembro y despues Crear un nuevo Post y espero que todos los pasos se puedan ejecutar correctamente |
|  2 | Despues de hacer Login, quiero Eliminar un Miembro y despues Editar un Post y espero que se valide la lista de miebros vacia y no arroje excepciones y los pasos se terminen |
|  4 | Despues de hacer Login, quiero Eliminar un Miembro existente y Crear un nuevo Post y Editar un Post existente y espero que se valide la lista de miebros vacia y no arroje excepciones y los pasos se terminen |
| 15 | Despues de hacer Login, quiero Crear un nuevo Post y Crear un nuevo Post y Crear un nuevo Post y Editar un Post existente y espero que todos los pasos se puedan ejecutar correctamente |
| 16 | Despues de hacer Login, quiero Crear un nuevo Post y Eliminar un Post existente y Editar un Post existente y Eliminar un Post existente y espero que todos los pasos se puedan ejecutar correctamente |

Ruta con captura de pantalla de los 20 escenarios originales:
- https://github.com/shiomar-salazar/PA_Semana5/tree/main/Cypress/results/screenshots/ghost

Ruta con los reportes de VRT de los escenarios escogidos:
- https://github.com/shiomar-salazar/PA_Semana5/tree/main/Cypress/resemble_results/results

### Kraken

> Para Kraken utilizamos la version 3.42 de ghost como version Vieja y como version Nueva Ghost 5.22.9, dado que la funcionalidad Miembros No existe en la version 3.42 se omitieron escenarios de prueba que incluyeran dicha funcionalidad, remitiendonos unicamente a los escenarios que utilizan la funcionalidad Post

#### Escenarios ejecutados en Kraken para las pruebas VRT

| #  | Escenario |
|----|-----------|
|  5 | Despues de hacer Login, quiero Crear un nuevo Post y Eliminar un Post existente y Crear un nuevo Post y Editar un Post existente y espero que todos los pasos se puedan ejecutar correctamente |
|  6 | Despues de hacer Login, quiero Crear un nuevo Post y Crear un nuevo Post y Eliminar un Post existente y Editar un Post existente y espero que todos los pasos se puedan ejecutar correctamente |
|  8 | Despues de hacer Login, quiero Crear un nuevo Post y Editar un Post existente y Crear un nuevo Post y Eliminar un Post existente y espero que todos los pasos se puedan ejecutar correctamente |
| 15 | Despues de hacer Login, quiero Crear un nuevo Post y Crear un nuevo Post y Crear un nuevo Post y Editar un Post existente y espero que todos los pasos se puedan ejecutar correctamente |
| 16 | Despues de hacer Login, quiero Crear un nuevo Post y Eliminar un Post existente y Editar un Post existente y Eliminar un Post existente y espero que todos los pasos se puedan ejecutar correctamente |