# NodeJS
## Descripción:
Según la documentación oficial, Node.js:
* Está ideado como un entorno de ejecución de JavaScript orientado a eventos asíncronos, está construido con el motor de JavaScript V8 de Chrome.
* Utiliza un modelo de I/O sin bloqueo controlado por eventos que lo hace liviano y eficiente.
* El ecosistema de paquetes de Node.js, npm, es el ecosistema de bibliotecas de código abierto más grande del mundo.

**¿Qué significan cada una de las líneas anteriores?.** <br>
Para comenzar, Javasript se extendió a algo que solo se podía ejecutar en el navegador a algo que podía ejecutar en su máquina como una aplicación independiente. En consecuencia, Javascript hoy en día tiene la capacidad de hacer cosas que otros lenguajes de scripting pueden hacer. En otras palabras, con JavaScript se puede hacer más que sitios web interactivos. El JavaScript del navegador como Node.js se ejecutan en el V8 JavaScript runtime engine. Este motor toma el código JavaScript y lo convierte en un código de máquina más rápido.

Por otro lado, al hacer uso de un modelo I/O sin bloqueo se puede iniciar una solicitud de datos para un segundo usuario sin esperar la respuesta a la solicitud para el primer usuario. Puede iniciar ambas solicitudes en paralelo. Este modelo I/O sin bloqueo elimina la necesidad de subprocesos múltiples, ya que el servidor puede manejar múltiples solicitudes al mismo tiempo.<br>

**Referencias.**<br>
1.[What exactly is Node.js? ](https://www.freecodecamp.org/news/what-exactly-is-node-js-ae36e97449f5/)<br>
2.[Documentación oficial Node.js](https://nodejs.org/es/)<br>

# Google Lighthouse
## Descripción:
### ¿Qué es?
Google Lighthouse es una herramienta que pone a prueba la facilidad de uso y el rendimiento de las aplicaciones web progresivas. Al margen de las aplicaciones web, los usuarios también pueden usar la herramienta para examinar páginas web convencionales en cuanto a su rendimiento y potencial de optimización. A diferencia de muchas otras herramientas de análisis, la nueva creación de Google ofrece la posibilidad de adaptar y filtrar las condiciones de comprobación para obtener una evaluación de los auténticos parámetros de rendimiento de la web lo más cercana posible a la realidad.
### ¿Para que sirve?
Sirve para el análisis de aplicaciones web progresivas. El software analiza si la página web funciona según lo previsto. Más concretamente, Lighthouse comprueba si todos los elementos y contenidos dinámicos se representan correctamente, si la página registra un trabajador de servicio (service worker) y si está disponible la función offline. Un trabajador de servicio es un script que se ejecuta para que determinada información de la página web también esté disponible offline. Por norma general, para este propósito suele establecerse una interfaz proxy entre la página web y el usuario. <br>

**Referencias.**<br>
1.[¿Qué es Google Lighthouse?](https://www.ionos.es/digitalguide/online-marketing/marketing-para-motores-de-busqueda/google-lighthouse/)

# ADB
## Descripción:
### ¿Qué es? <br>
Según la documentación oficial, Android Debug Bridge (ADB) es una herramienta de línea de comandos versátil que te permite comunicarte con un dispositivo. 
### ¿Para que sirve? <br> 
El comando adb permite realizar una variedad de acciones en el dispositivo, como instalar y depurar apps, y proporciona acceso a un shell de Unix que puedes usar para ejecutar distintos comandos en un dispositivo. Es un programa cliente-servidor que incluye tres componentes:
* Un cliente, que envía comandos. El cliente se ejecuta en tu máquina de desarrollo. Puedes invocar un cliente desde un terminal de línea de comandos emitiendo un comando adb.
* Un daemon (adbd), que ejecuta comandos en un dispositivo. El daemon se ejecuta como un proceso en segundo plano en cada dispositivo.
* Un servidor, que administra la comunicación entre el cliente y el daemon. El servidor se ejecuta como un proceso en segundo plano en tu máquina de desarrollo. <br>
En general, adb se comunica con el dispositivo mediante USB, pero también puedes usar adb mediante una red Wi-Fi. Una vez que el servidor establece conexiones con los dispositivos conectados, ADB se usa para acceder a esos dispositivos. Dado que el servidor administra las conexiones con los dispositivos y maneja comandos de diferentes clientes de ADB, puedes controlar cualquier dispositivo desde cualquier cliente (o desde una secuencia de comandos). <br>

**Referencias.**<br>
1.[Documentación oficial developer android](https://developer.android.com/studio/command-line/adb?hl=es-419)
# SDK Tools
## Descripción:
El kit de desarrollo de software (SDK) de Android es un conjunto de herramientas que permite a los desarrolladores crear aplicaciones para el sistema operativo Android. Las herramientas de línea de comandos importantes para el desarrollo de aplicaciones de Android se agrupan en tres paquetes: las herramientas SDK, las herramientas de plataforma y el emulador de Android. A continuación se va a mencionar 3 herramientas
## Herramientas:
### 1. Android SDK Manager
Es una herramienta de línea de comandos que permite ver, instalar, actualizar y desinstalar paquetes para el SDK de Android. Proporciona recursos, plataformas y otros componentes útiles necesarios para crear aplicaciones y administrar paquetes SDK.
### 2. Android Virtual Device Manager
Es una configuración que define las características de un teléfono, tableta, Wear OS, Android TV o dispositivo con sistema operativo automotriz Android que desea simular en el emulador de Android. AVD Manager es una interfaz que puede iniciar desde Android Studio que le ayuda a crear y gestionar AVD
### 3. Android Profiler 
Android Profiler está disponible para Android Studio 3.0 y superior, reemplaza las herramientas de Android Monitor: Dalvik Debug Monitor Server (ddms). Las herramientas de Android Profiler brindan datos en tiempo real para ayudarlo a comprender cómo su aplicación usa los recursos de CPU, memoria, red y batería.

**Referencias.**<br>
1.[What is Android Studio and Android SDK tools?](http://androiddeveloper.galileo.edu/2017/03/29/android-studio-and-android-sdk-tools/)<br>
2.[Documentación oficial AVD developer android](https://developer.android.com/studio/run/managing-avds.html)<br>
3.[Documentación oficial Android SDK Manager developer android](https://developer.android.com/studio/command-line/sdkmanager)<br>
4.[Documentación oficial Android profiler developer android](https://developer.android.com/studio/profile/android-profiler)

# Docker
## Descripción:
# Docker Compose
## Descripción
### ¿Qué es?
Docker Compose es una herramienta que permite simplificar el uso de Docker a partir de archivos YAML. Lo anterior permite que sea mas sencillo crear contendores, conectarlos, habilitar puertos y volumenes.
### ¿Para que sirve?
Con Compose puedes crear diferentes contenedores y al mismo tiempo, en cada contenedor, diferentes servicios, unirlos a un volúmen común, iniciarlos y apagarlos. Es un componente fundamental para poder construir aplicaciones y microservicios. De esta manera, en lugar de utilizar Docker via comandos bash y scripts, Docker Compose te permite mediante archivos YAML instruir al Docker Engine a realizar tareas. En otras palabras, proporciona facilidad para dar una serie de instrucciones, y luego repetirlas en diferentes ambientes. <br>

**Referencias.**<br>
1.[Aprendiendo a utilizar Docker Compose](https://dockertips.com/utilizando-docker-compose)<br>