# RESPIRA PASO A PASO


**Contenidos:**

[Material](#__RefHeading___Toc161_732659788)

[Montaje](#__RefHeading___Toc163_732659788)

[Plataforma Sensoriza](#__RefHeading___Toc1611_732659788)

[Programación](#__RefHeading___Toc169_732659788)

[Configuración del Dispositivo](#__RefHeading___Toc737_732659788)




## Material


Una estación RESPIRA consta de los elementos listados a continuación:

- Modulo microcontrolador NodeMCU ESP32 ([https://tienda.bricogeek.com/arduino-compatibles/1917-nodemcu-esp32-wroom-wifi-bluetooth-usb-c.html?srsltid=AY6E9634nOptzTN6o8Pu2Ps\_pJlJnVpmWSNdYBh07v5mtN-4e8ZCBOuk](https://tienda.bricogeek.com/arduino-compatibles/1917-nodemcu-esp32-wroom-wifi-bluetooth-usb-c.html?srsltid=AY6E9634nOptzTN6o8Pu2Ps_pJlJnVpmWSNdYBh07v5mtN-4e8ZCBOuk))

- Sensor de temperatura y humedad DHT22 ([https://tienda.bricogeek.com/sensores-temperatura/1839-modulo-sensor-temperatura-y-humedad-dht22-am2302.html?srsltid=AY6E962w7tbvPDVqLEyIGUwvZAXj6fvu8uep5w3PAWAwU9TgIILnOTMT](https://tienda.bricogeek.com/sensores-temperatura/1839-modulo-sensor-temperatura-y-humedad-dht22-am2302.html?srsltid=AY6E962w7tbvPDVqLEyIGUwvZAXj6fvu8uep5w3PAWAwU9TgIILnOTMT))

- Sensor de particulas SPS30 ([https://sensirion.com/products/catalog/SPS30](https://sensirion.com/products/catalog/SPS30))

- Sensor de gases Grove – Multichannel Gas Sensor v2 ([https://wiki.seeedstudio.com/Grove-Multichannel-Gas-Sensor-V2/](https://wiki.seeedstudio.com/Grove-Multichannel-Gas-Sensor-V2/))

- Placa de conexiones ESP32 NodeMCU de 38 pines ([https://tienda.bricogeek.com/arduino-compatibles/1997-adaptador-terminales-para-nodemcu-esp32-38-pines.html?gad\_source=5&gad\_campaignid=17337431439&gclid=EAIaIQobChMIvfiaodDImAMVVpRQBh0AbzHaEAQYASABEgIhyvD\_BwE](https://tienda.bricogeek.com/arduino-compatibles/1997-adaptador-terminales-para-nodemcu-esp32-38-pines.html?gad_source=5&gad_campaignid=17337431439&gclid=EAIaIQobChMIvfiaodDImAMVVpRQBh0AbzHaEAQYASABEgIhyvD_BwE))

- Cableado (correspondientes a los sensores y cables DuPont macho-hembra standard)

- Carcasa impresa en 3d (\[archivo para impresión 3d\]), con sección interior, exterior, frontal y trasera

- Tornillos M2 y M3

- Cable USB-B (o compatible con el modelo de microcontrolador elegido)

## Montaje


El montaje de los componentes de la plataforma respira es sencillo, y no requiere de soldadura ni más equipo que un destornillador. Paso por paso:

1. Conectar cables con sus respectivos módulos

2. Introducir el módulo ESP32 en la placa de conexiones, asegurándose de que la orientación es correcta

3. Conectar el cableado con las tomas correspondientes de la placa de conexiones, de acuerdo al esquema de montaje: ![conexionado]
  
5. Este es el listado de conexiones:

   - SPS30 pin1 – 5V

   - SPS30 pin2 – GPIO25

   - SPS30 pin3 – GPIO26

   - SPS30 pin4 – GND

   - SPS30 pin 5 – GND

   - Multichannel GND – GND

   - Multichannel VCC – 3.3V

   - Multichannel SCL – GPIO22

   - Multichannel SDA – GPIO21

   - DHT22 VCC – 3.3V

   - DHT22 DATA – GPIO4

   - DHT22 GND – GND

6. Colocar los componentes en la pieza interior de la carcasa, y fijar mediante los tornillos M2. La placa ESP32 va en un lado, los sensores en el contrario: se puede identificar cual es cual, porque el sensor SPS30 tiene un encaje único. Antes de eso, se pueden cortar los cables para ajustar su longitud y dar un aspecto más estético. El resultado final debería ser el siguiente: ![int_anverso] ![int_reverso]

7. Colocar la pieza interior de la carcasa, con todos los componentes ya fijados, dentro de la pieza exterior, asegurando que no sobresale ningún cable, y que el puerto usb de la placa queda alineado con el hueco correspondiente en la carcasa. Atornillar con los tornillos M3.

8. Ajustar y atornillar las tapas frontal y trasera


## Plataforma Sensoriza


Antes de programar el dispositivo, es necesario darlo de alta en la plataforma SENSORIZA. Para ello hay que:

1. Acceder al portal SENSORIZA, aquí: [https://sensoriza.badajoz.es/](https://sensoriza.badajoz.es/) . Acceder a la plataforma, creando un usuario si no existiese ya.

2. Acceder a la sección “Dispositivos” en el panel de la izquierda. Una vez dentro, pulsar en el botón “Añadir dispositivo”, en la parte superior derecha.

3. Introducir los datos del dispositivo, seleccionando la familia RESPIRA y el perfil RESPIRA. La categoría, en principio, se deja en blanco. El parametro “Estado” debe ser Operativa, y las opciones de Publicación e Integración deben aparecer ambas habilitadas.

   1. A la hora de introducir la ubicación, se debe intentar que las coordenadas sean lo más cercanas posible a la ubicación final del dispositivo. En cualquier caso, este parámetro podrá modificarse posteriormente. No debe dejarse el campo vacío: de otra forma, no aparecerá en el mapa público.

4. Cuando se hayan completado los datos, pulsar el botón “Guardar Dispositivo”. Una vez hecho esto, acceder de nuevo a la sección “Dispositivos”, y hacer click en el dispositivo recién creado. 

5. Comprobar que los datos son correctos, y hacer click en “Editar”. Una vez en la ventana de edición, acceder a la pestaña “Conexión entrada de datos” y pulsar el botón “Generar APIKey”. Aparecerá una URL de recepción de datos, que debemos copiar y pegar en alguna parte, como un bloc de notas. Guardar cambios y salir.


Con esto, el dispositivo ya estará publicado en la plataforma, y solo es necesario configurar el dispositivo para que envíe los datos a la URL generada, que tendrá el siguiente aspecto:

***https://sensoriza.badajoz.es/iot/d?k=\[\[Api\_Key\]\]&i=\[\[Device\_Name\]\]** 

## Programación


Para programar el dispositivo RESPIRA, es conveniente utilizar el IDE Arduino. Esta guía paso a paso utilizara esta herramienta.

Todos los elementos utilizados, tanto programa Arduino como bibliotecas correspondientes, está disponible aquí: \[url github respira\]

Paso a paso:

1. Instalar el controlador de la placa NodeMCU. Para ello, 

   1. Acceder a la sección Archivo → Preferencias, e introducir, en la sección “URLs de gestores de placas adicionales”, introducir la siguiente URL: [https://espressif.github.io/arduino-esp32/package\_esp32\_index.json](https://espressif.github.io/arduino-esp32/package_esp32_index.json). Cerrar y volver a abrir el IDE.

   2. Acceder a Herramientas → Placa → Gestor de Placas. En el gestor, instalar la placa “esp32”, de Espressif Systems

   3. Una vez instalado, en Herramientas → Placa → esp32, elegir la opción “ESP32 Dev Module”

2. Descargar la carpeta desde el repositorio, y abrir el archivo .ino desde la carpeta del proyecto.

3. Instalar las bibliotecas directamente desde los archivos .zip (en el IDE de Arduino, Sketch → Incluir Biblioteca → Incluir biblioteca .ZIP…)

4. Acceder al archivo config.h (en principio debería abrirse automáticamente en el IDE al abrir el archivo principal del proyecto; en caso contrario, se puede abrir manualmente).

5. En el archivo, realizar los siguientes cambios:

   1. En la linea 24, cambiar el elemento (APIKEY) por el elemento ***\[\[Api\_Key\]\]** de la URL generada anteriormente (la cadena de texto entre ***k=** y ***&i**)

   2. En la linea 27, cambiar el elemento (DISPOSITIVO) por el elemento ***\[\[Device\_Name\]\]** de la URL (la cadena de texto a continuación de ***&i=**)

6. Conectar el dispositivo por el puerto USB, y seleccionar dicho puerto en el menú Herramientas → Puerto. 

7. Cargar el archivo, utilizando el botón correspondiente, o el menú Sketch → Cargar


Una vez cargado el programa, se puede desconectar la placa. En ese caso, será necesario proporcionar corriente al dispositivo de otra forma. 

## Configuración del Dispositivo


El último paso necesario será conectar el dispositivo a una red WiFi cercana. Cuando se incializa por primera vez, la estación RESPIRA genera un punto de conexión WiFi, al que se puede acceder directamente desde un móvil u ordenador. Una vez conectado, un prompt dirigirá automáticamente a un portal (dirección [http://192.168.4.1](http://192.168.4.1/)). Ahí aparecerán todas las redes WiFi disponibles. Seleccionar una, e introducir las credenciales. Una vez guardados los cambios, la estación se conectará automáticamente con dicha red. En caso de no encontrarla, volverá a generar un punto de conexión WiFi, a la espera de volver a ser configurada.

Cada vez que la estación se enciende, requiere un minuto para precalentar el sensor de gases. Una vez terminado este proceso, realizará una primera lectura; el tiempo entre lecturas y envíos subsecuentes viene marcado por los parámetros SAMPLING\_INTERVAL y TX\_INTERVAL del archivo config.h, respectivamente.


[conexionado]: https://github.com/FiwareSpace/Sensoriza/blob/main/001%20RESPIRA/resources/images/04_EsquemaConexionado.png "Esquema de conexiones"
[int_anverso]: https://github.com/FiwareSpace/Sensoriza/blob/main/001%20RESPIRA/resources/images/10_Interior_conectado_anverso.jpg "Interior Anverso"
[int_reverso]: https://github.com/FiwareSpace/Sensoriza/blob/main/001%20RESPIRA/resources/images/10b_Interior_conectado_reverso.jpg "Interior Reverso"
