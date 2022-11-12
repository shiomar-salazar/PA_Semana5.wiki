# Cypress
## Detalles de la Herramienta
Cypress es una herramienta Javascript de end-to-end testing. En otras palabras, permite comprobar que la performance de un producto de software recién desarrollado sea buena y corresponda con los requerimientos iniciales, utilizando la automatización.

Detrás de Cypress se ejecuta un proceso Node que constantemente se comunica, sincroniza y ejecuta tareas, teniendo acceso tanto a la parte front como a la parte back de la aplicación y respondiendo a los eventos en tiempo real.

![2022-11-12_10h44_04](https://user-images.githubusercontent.com/111320185/201482107-fc490db6-c314-4aa3-88e3-c307b4416c55.png)

## Analisis de la Herramientas

### Ventajas
- Open source y con una buena comunidad de apoyo.
- Permite el desarrollo de diferentes tipos de pruebas, relaizando variados pasos y validaciones.
- Se pueden ejecutar las pruebas en modo headless (sin UI) o viendo los pasos ser ejecutados en una interfaz de usuario.
- Es un framework “todo en uno” que incluye librerías de aserciones, de mocks y pruebas e2e automáticas sin utilizar Selenium.
- Es un framework que incluye Mocha, Chai y Sinon se pueden realizar perfectamente pruebas unitarias.
- Registra todas las acciones realizadas para poder hacer un mejor ‘debugging’ a los casos de prueba.
- Documentación completa y con ejemplos en el sitio oficial.
- Permite organizar con facilidad las pruebas, permitiendo desglosar las mismas por categorías y subcategorías.
- Provee de una máquina virtual que permite que pueda ser ejecutado en cualquier entorno gráfico.

### Desventajas
- Procesamiento asincrono que complica la deteccion de errores durante la automatizacion
- Alta dependencia de capacidad de procesamiento y velocidad de carga de las ABP.
- Alta dependencia a la estructura de la UI de la ABP (cambios pueden ocacionar falsos negativos).
- Bajo soporte al lenguaje natural, decir su lectura depende mucho de las capacidades tecnicas de su lector.
- El patrón “Page Object Model” no está recomendado por los desarrolladores de Cypress.Esto tiene que ver con la manera en que se usa la Sincronía/asincronía.
- Solo se puede escribir usando JavaScript, lo que puede significar un problema para varios desarrolladores.
- Cypress solo permite interactuar con un solo tab de la AUT. Dada su arquitectura y como Cypress corre en el navegador, sí existen formas de mitigar esta situación.
- Presenta algunas irregularidades en cuanto al funcionamiento al interactuar con la aplicación, debido a que veces pasos hechos de forma manual no se comportan iguales a las que ocurren con los pasos automatizados.
- Es complicado interactuar con variables que se procesan por debajo de la aplicación, que no están a la vista.
- No tiene como para guardar un estado previo o un recorrido ya realizado, ya que se debe esperar que se ejecuten las pruebas previas para llegar un punto donde se quiere evaluar con detenimiento.