# Kraken
## Detalles de la Herramienta
Kraken es una herramienta de código abierto para realizar pruebas automáticas del tipo E2E con aplicaciones móviles para Android y aplicaciones WEB. Esta soporta escenarios donde es requerida la intercomunicación entre usuarios o dispositivos. El proyecto fue desarrollado haciendo uso de Appium y WebdriverIO, para correr pruebas E2E en cada dispositivo,  Cucumber, para realizar pruebas por medio de una notación que asemeja el lenguaje natural, usando la sintaxis Gherkin las cuales permiten crear escenarios a través de la especificación de ejemplos.

Appium: es un marco de automatización de pruebas de código abierto para usar con aplicaciones web nativas, híbridas y móviles. Controla aplicaciones de iOS, Android y Windows utilizando el protocolo WebDriver.

WebdriverIO:  se puede ejecutar en el Protocolo WebDriver para pruebas cross-browser, así como en el Protocolo Chrome DevTools para automatización basada en Chromium utilizando Puppeteer


## Analisis de la Herramientas

### Ventajas
- Funciona como caja negra, lo que permite probar aplicaciones con únicamente la URL sin tener que preocuparse por el código de esta.
- Se muestran los pasos de ejecución y tiempos que demora cada paso, que pasos fueron exitosos y fallidos
- Permite hacer pruebas con escenarios más completos o complejos donde se requiera de intercomunicación entre sistemas usando su mejora Signaling, lo cual evalúa aplicaciones intercomunicandose y ejecutándose en paralelo, permitiendo abstraer mensajes y eventos que no podrían ser percibidos con la aproximación de caja negra.
- La configuración de las pruebas se hace en lenguaje natural BDD (Behavior-Driven Development), esto permite una mejor comprensión de las pruebas y la posibilidad de integrar el negocio con los equipos de desarrollo y QA, mejorando la calidad del software a desarrollar y entregar.
- el código es fácil de implementar a través del patrón de funciones Given, When, Then que son reutilizables durante el desarrollo de nuevas pruebas.


### Desventajas
- Kraken opera en una modalidad de caja negra, no conoce las particularidades de cada aplicación. Por ende, las funcionalidades se limitan a lo que podría hacer un usuario común sobre el browser y la aplicación por medio de la interfaz gráfica.
- Los reportes si bien generan snapshops de ciertos eventos que se han configurado, estos a veces no son tan claros vs lo que se pretendía evaluar
- al ser un sistema de pruebas GUI está supeditado a la captura adecuada de los selectores que definidos en la interfaz de la aplicación, lo cual si bien mejora la prueba vs otros sistemas que identifican posiciones en la pantalla, tiene el riesgo de fallo cuando los selectores cambian dependiendo del ambiente en el que se ejecuta la aplicación y la prueba
- la herramienta funciona distinto entre diferentes sistemas operativos,en linux ejecuta múltiples archivos de feature de forma secuencial, y en windows solo ejecuta uno.
