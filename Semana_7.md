## Semana 7
- Version de Ghost: 5.18
- Herramienta escogida: Cypress

Para las incidencias encontradas de Ghost: https://asolerf.atlassian.net/jira/software/projects/PAU/boards/1
- https://asolerf.atlassian.net/browse/PAU-19
- https://asolerf.atlassian.net/browse/PAU-20
- https://asolerf.atlassian.net/browse/PAU-21
- https://asolerf.atlassian.net/browse/PAU-22
- https://asolerf.atlassian.net/browse/PAU-23

| #  | Escenario Escogido | Funcionalidad a probar |
|----|---------------------------------------------|---------------------------------------------------------------------------------------------------------|
|  0 | Quiero Hacer LogIn y espero que todos los pasos se puedan ejecutar correctamente | LogIn |
|  1 | Despues de hacer Login exitoso, quiero Agregar un nuevo Miembro y despues Crear un nuevo Post y espero que todos los pasos se puedan ejecutar correctamente  | Crear un Post | 
|  5 | Despues de hacer Login exitoso, quiero Crear un nuevo Post y Eliminar un Post existente y Crear un nuevo Post y Editar un Post existente y espero que todos los pasos se puedan ejecutar correctamente | Editar un Post existente |
| 13 | Despues de hacer Login, quiero Agregar un nuevo Miembro y Eliminar un Miembro existente y Eliminar un Miembro existente y espero que todos los pasos se puedan ejecutar correctamente | Agregar un nuevo Miembro |
| 21 |  Despues de hacer Login exitoso, quiero Crear un nuevo Tag y despues Crear un nuevo Post y espero que todos los pasos se puedan ejecutar correctamente | Crear un nuevo Tag |
| 22 |  Despues de hacer Login exitoso, quiero Crear una nueva Pagina y despues Crear un nuevo Post y espero que todos los pasos se puedan ejecutar correctamente | Crear una nueva Pagina |

Estrategias de Generacion de Datos:
| Estrategias            | Cantidad de Excenarios | Herramienta |
|------------------------|------------------------|-------------|
| Pool de datos a-priori | 42                     | Mockaroo    |
| Pool de datos (pseudo) aleatorio dinámico | 42  | FakerJS     |
| Escenario aleatorio    | 42                     | FakerJS     |

Tipos de Datos Generados:
| Tipos de Datos           | Cantidad de Excenarios por |
|--------------------------|----------------------------|
| Datos Validos            | 1                          |
| Datos Invalidos Formato  | 1                          |
| Datos Frontera Superior  | 1                          |
| Datos Frontera Inferior  | 1                          |
| Campos Vacios            | 1                          |
| Datos Equivocados        | 1                          |
| Datos Repetidos          | 1                          |

Desgloce de Escenarios de la entrega
- Caracteristicas a Probar x Estrategias x Tipos:
  - 6 x 3 x 7 = 126
- Enlace al archivo de excel: https://github.com/shiomar-salazar/PA_Semana5/blob/main/docs/Semana%207/Summary_Semana7.xlsx