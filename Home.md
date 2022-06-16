**Reproductor MP3 Reto**

Daniel Ruán Aguilar - A01731921

Fredy Canseco Santos - 

**Introducción**

Este reporte describe la funcionalidad del reto, que consiste en un reproductor de MP3. Su interfaz fue creado en Qt designer y programado con lenguaje Python y se programó un teclado matricial con FreeRTOS a través de arduino usando lenguaje C para que el valor de las teclas se envían por UART a la Raspberry.

**Código arduino**
Para la implementación de la comunicación del teclado se empezó con la configuración de semáforos usando freeRTOS 

![image](https://user-images.githubusercontent.com/93226207/174091486-67d452e2-3d0c-4321-a849-5703e5c5757b.png)


