# BackstopJS
## Detalles de la Herramienta
Backstop.js es una herramienta interesante para realizar comparaciones visuales y obtener información a partir de imágenes sobre una interfaz gráfica se llama Backstop.js. Ésta permite generar reportes de comparación sobre una aplicación web haciendo uso de JavaScript y HTML. Se distribuye como una herramienta de línea de comandos integrada con Node.js y permite extraer información de la interfaz y realizar comparaciones visuales.

BackstopJS automatiza las pruebas de regresión visual de su interfaz de usuario web receptiva comparando capturas de pantalla DOM a lo largo del tiempo.

### Caracteristicas de Backstop
Interfaz de usuario de informes en el navegador con:
- configuración de diseño para impresión y pantalla
- filtrado de visualización de escenarios
- referencia, prueba, inspector visual de diferencias
- aprobar una prueba
- Representación integrada de Docker: para eliminar las travesuras de representación multiplataforma
- Informes CLI
- Pruebas de renderizado con Chrome Headless
- Simule las interacciones del usuario con guiones de Playwright o Puppeteer
- Informes JUnit

![2022-11-19_11h30_42](https://user-images.githubusercontent.com/111320185/202863874-b1f3362a-0965-460a-bf2e-767e5db1fd38.png)

## Analisis de la Herramientas

### Ventajas
- Tiene un reporteador por defecto mas estructurado y estandar.
- Permite definir umbrales de prueba.
- Presenta en el reporte informacion de los que fallan/pasan de acuerdo con los umbrales de prueba.

### Desventajas
- Opera en navegadores Headless, operando solo en CLI.
- Requiere bastante trabajo cuando se manejan grandes cantidades de imagenes, se debe desarrollar codigo js para poder operarlo de una mejor manera.
- Se requiere tener conocimiento en la herramienta en lenguaje de desarrollo.

