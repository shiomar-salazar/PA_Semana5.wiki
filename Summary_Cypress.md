# Cypress
## Detalles de la Herramienta
Cypress es una herramienta Javascript de end-to-end testing. En otras palabras, permite comprobar que la performance de un producto de software recién desarrollado sea buena y corresponda con los requerimientos iniciales, utilizando la automatización.

Detrás de Cypress se ejecuta un proceso Node que constantemente se comunica, sincroniza y ejecuta tareas, teniendo acceso tanto a la parte front como a la parte back de la aplicación y respondiendo a los eventos en tiempo real.

## Analisis de la Herramientas

### Ventajas
- Open source y con una buena comunidad de apoyo.
- Permite el desarrollo de diferentes tipos de pruebas, relaizando variados pasos y validaciones.
- Se pueden ejecutar las pruebas en modo headless (sin UI) o viendo los pasos ser ejecutados en una interfaz de usuario.
- Es un framework “todo en uno” que incluye librerías de aserciones, de mocks y pruebas e2e automáticas sin utilizar Selenium.
- Es un framework que incluye Mocha, Chai y Sinon se pueden realizar perfectamente pruebas unitarias.

### Desventajas
- Procesamiento asincrono que complica la deteccion de errores durante la automatizacion
- Alta dependencia de capacidad de procesamiento y velocidad de carga de las ABP.
- Alta dependencia a la estructura de la UI de la ABP (cambios pueden ocacionar falsos negativos).
- Bajo soporte al lenguaje natural, decir su lectura depende mucho de las capacidades tecnicas de su lector.