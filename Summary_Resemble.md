# ResembleJS
## Detalles de la Herramienta
Resemble.js es una herramienta que permite realizar análisis visual sobre imágenes haciendo uso de JavaScript y HTML. Esta se distribuye como una librería de Node.js, permite extraer información sobre una imagen y también realizar comparaciones entre imágenes.

Se puede usar Resemble.js para cualquier requisito de análisis y comparación de imágenes que pueda tener en el navegador. Sin embargo, ha sido diseñado y creado para su uso con la biblioteca de regresión visual PhantomCSS con tecnología PhantomJS. PhantomCSS debe poder ignorar el antialiasing, ya que esto causaría diferencias entre las capturas de pantalla derivadas de diferentes máquinas.

![2022-11-19_11h29_00](https://user-images.githubusercontent.com/111320185/202863801-3461bf31-3426-4a4a-aa7c-17714608d2de.png)

## Analisis de la Herramientas

### Ventajas
- Versatil a la hora de configurar para realizar las pruebas de regresion con diferentes opciones de presentacion, dado que permite scripts JS
- La informacion del reporte presenta las caracteristicas principales de la comparacion en cuanto a dimensionamiento y diferencias porcentuales
- Se puede configurar los colores y otros aspectos de la imagen comparativa resultante en el informe
- Se puede tomar un area en particular para el analisis de la imagen ajustando a lo que se desea comparar para optimizar el recurso computacional/tiempo


### Desventajas
- Aunque el reporte contiene informacion basica, no se pueden tener parametros subjetivos para permitir la comparacion, ejemplo umbrales de diferencias o deltas de diferencia entre una imagen y la otra, es decir, deberia poder tolerar lo que el probador requiera
- Hace una comparacion barriendo pixel por pixel de las imagenes y al final lo unico que hace es pintar aquellos pixeles donde no encontro igualdad, ni siquiera una similitud.
