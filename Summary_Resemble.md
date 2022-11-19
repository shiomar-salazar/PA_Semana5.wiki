# ResembleJS
## Detalles de la Herramienta

## Analisis de la Herramientas

### Ventajas
- Versatil a la hora de configurar para realizar las pruebas de regresion con diferentes opciones de presentacion, dado que permite scripts JS
- La informacion del reporte presenta las caracteristicas principales de la comparacion en cuanto a dimensionamiento y diferencias porcentuales
- Se puede configurar los colores y otros aspectos de la imagen comparativa resultante en el informe
- Se puede tomar un area en particular para el analisis de la imagen ajustando a lo que se desea comparar para optimizar el recurso computacional/tiempo


### Desventajas
- Aunque el reporte contiene informacion basica, no se pueden tener parametros subjetivos para permitir la comparacion, ejemplo umbrales de diferencias o deltas de diferencia entre una imagen y la otra, es decir, deberia poder tolerar lo que el probador requiera
- Hace una comparacion barriendo pixel por pixel de las imagenes y al final lo unico que hace es pintar aquellos pixeles donde no encontro igualdad, ni siquiera una similitud.
