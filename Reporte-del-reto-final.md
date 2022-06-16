# **Reproductor MP3 Reto**

Daniel Ruán Aguilar - A01731921

Fredy Canseco Santos - A01735589

## **Introducción**

Este reporte describe la funcionalidad del reto, que consiste en un reproductor de MP3. Su interfaz fue creado en Qt designer y programado con lenguaje Python, se programó un teclado matricial con FreeRTOS a través de arduino usando lenguaje C para que el valor de las teclas se envían por UART a la Raspberry; dependiendo de que tecla se presionara en el teclado hace una función diferente en la interfaz, tales como pausa, siguiente, atrás, reiniciar, aleatorio y con los números selecciona que número de canción enlistada reproducir. La funcionalidad de estas teclas también sirven desde los botones creados en la interfaz.

 ## **Conexiones**

En arduino se conectaron las filas a  PB3, PB2, PB1, PB0 para hacer el barrido de ceros y las columnas se conectaron de una manera que las interrupciones funcionaran correctamente (posteriormente se explicará en el código de arduino).
En la raspberry se conecto la pantalla OLED de la siguiente manera: SCL -> SCL3(pin 5), SDA -> SDA3 (pin 3), VCC -> 3v3 power, GND -> Ground

![image](https://user-images.githubusercontent.com/93226207/174120421-150a3a1f-2787-4497-b063-89dbdc06ec8a.png)


## **Código arduino**

Para la implementación de la comunicación del teclado se empezó con la programación de interrupciones con semáforos usando freeRTOS (las secciones del código se explican con comentarios)

```c
#include <Arduino_FreeRTOS.h>
//uso de semáforos y la interrupción externa
#include "semphr.h"

//macros para la configuración y manejo de pines
#define MakeInputPin(REG, PIN)       (REG &= (~(1 << PIN)))
#define MakeOutputPin(REG, PIN)      (REG |= (1 << PIN))
#define EnablePullUp(REG, PIN)       (REG |= (1 << PIN))
#define ReadInputPin(REG, PIN)       (REG & (1 << PIN))
#define WriteOutputPinLow(REG, PIN)  (REG &= ~(1 << PIN))
#define WriteOutputPinHigh(REG, PIN) (REG |= (1 << PIN))
#define ToggleOutputPin(REG, PIN)    (REG ^= (1 << PIN))

//declaraciones de la tasa de comunicación serial
#define F_CPU 16000000UL
#define USART_BAUDRATE 19200
#define UBRR_VALUE (((F_CPU / (USART_BAUDRATE * 16UL))) - 1)

//semaphore handle
SemaphoreHandle_t interruptSemaphore1;

//semaphore handle
SemaphoreHandle_t interruptSemaphore2;

//semaphore handle
SemaphoreHandle_t interruptSemaphore3;

//semaphore handle
SemaphoreHandle_t interruptSemaphore4;

//int num_fila=0;
//int *ptrnum_fila= &num_fila;

uint8_t num_fila = 0;
char tecla; 

//retardo en ms
const unsigned int period = 24;

//buffer para el UART
unsigned char mybuffer[25];

```
Para manejo de interrupciones se crearon cuatro tareas con la misma prioridad, tres de ellas son handle_tasks para inicializar las tareas una vez que recibe el semáforo de los ISR. La cuarta tarea hace un barrido de ceros para indicar que tecla es la que se presiona para después mandarla por UART.

```c
void setup()
{
  //creación de tareas
  xTaskCreate(vTaskSendzeros,"Send zeros task",100,NULL,1,NULL);
  xTaskCreate(vHandler_line1,"Handler columna 1",100,NULL,1,NULL);
  xTaskCreate(vHandler_line2,"Handler columna 2",100,NULL,1,NULL);
  xTaskCreate(vHandler_line3,"Handler columna 3",100,NULL,1,NULL);
  xTaskCreate(vHandler_line4,"Handler columna 4",100,NULL,1,NULL);

  //configuración del puerto serial
  UBRR0H = (uint8_t)(UBRR_VALUE >> 8);
  UBRR0L = (uint8_t)UBRR_VALUE;
  UCSR0C = 0x06;       // Set frame format: 8data, 1stop bit 
  UCSR0B |= (1 << RXEN0) | (1 << TXEN0);   // TX y RX habilitados

  // Renglones en alta impedancia
  MakeInputPin(DDRB, PB3); WriteOutputPinHigh(PORTB, PB3); //RENGLON 1
  MakeInputPin(DDRB, PB2); WriteOutputPinHigh(PORTB, PB2); //RENGLON 2
  MakeInputPin(DDRB, PB1); WriteOutputPinHigh(PORTB, PB1); //RENGLON 3
  MakeInputPin(DDRB, PB0); WriteOutputPinHigh(PORTB, PB0); //RENGLON 4
  
  // Columnas en pullup
  MakeInputPin(DDRD, PD2); EnablePullUp(PORTD, PD2); //COLUMNA 1
  MakeInputPin(DDRD, PD3); EnablePullUp(PORTD, PD3); //COLUMNA 2
  MakeInputPin(DDRD, PD7); EnablePullUp(PORTD, PD7); //COLUMNA 3
  MakeInputPin(DDRB, PB4); EnablePullUp(PORTB, PB4); //COLUMNA 4

  //creación del semáforo binario
  interruptSemaphore1 = xSemaphoreCreateBinary();

  //creación del semáforo binario
  interruptSemaphore2 = xSemaphoreCreateBinary();

  //creación del semáforo binario
  interruptSemaphore3 = xSemaphoreCreateBinary();

  //creación del semáforo binario
  interruptSemaphore4 = xSemaphoreCreateBinary();
  
  //si el semáforo es creado, inicializa interrupción INT0 (PD2)
  if(interruptSemaphore1 != NULL)
  {
    //se hace PD2 (pin 2) entrada
    DDRD &= ~(1 << PD2);
    //se habilta resistencia pull-up en PD2 (opcional)
    PORTD |= (1 << PD2);
    //se configura interrupción INT0 para disparos positivos
    EICRA |= (1 << ISC00);
    EICRA |= (1 << ISC01);
    //se habilita interrupción INT0
    EIMSK |= (1 << INT0);
    //se habilitan las interrupciones
    sei();
  }

  //si el semáforo es creado, inicializa interrupción INT1 (PD3)
  if(interruptSemaphore2 != NULL)
  {
    //se hace PD3 (pin 3) entrada
    DDRD &= ~(1 << PD3);
    //se habilita resistencia pull-up en PD3 (opcional)
    PORTD |= (1 << PD3);
    //se configura interrupción INT1 para disparos positivos
    EICRA |= (1 << ISC10);
    EICRA |= (1 << ISC11);
    //se habilita interrupción INT1
    EIMSK |= (1 << INT1);
    //se habilitan las interrupciones
    sei();
  }

  //si el semáforo es creado, inicializa interrupción PCINT2 (PD7)
  if(interruptSemaphore3 != NULL)
  {
    //se hace PD7 (pin 7) entrada
    DDRD &= ~(1 << PD7);
    //se habilita interrupción por cambio de estado en PORTC
    PCICR |= (1 << PCIE2);
    //se habilita interrupción PCINT23
    PCMSK2 |= (1 << PCINT23);
    //se habilitan las interrupciones
    sei();
  }

  //si el semáforo es creado, inicializa interrupción PCINT0 (PB4)
  if(interruptSemaphore4 != NULL)
  {
    //se hace PB4 (pin 12) entrada
    DDRB &= ~(1 << PB4);  
    //se habilita interrupción por cambio de estado en PORTB
    PCICR |= (1 << PCIE0);
    //se habilita interrupción PCINT4
    PCMSK0 |= (1 << PCINT4);
    //se habilitan las interrupciones
    sei();
  }
}

void vTaskSendzeros(void * pvParameters)
{
  // Barrido de renglones

  num_fila=1;
  //renglón 1
  MakeOutputPin(DDRB, PB3); 
  WriteOutputPinLow(PORTB, PB3);
  // Regresa el renglón a alta impedancia
  WriteOutputPinHigh(PORTB, PB3); 
  MakeInputPin(DDRB, PB3);

  
  _delay_ms(period);
  num_fila=2;
  //renglón 2
  MakeOutputPin(DDRB, PB2); 
  WriteOutputPinLow(PORTB, PB2);
  // Regresa el renglón a alta impedancia
  WriteOutputPinHigh(PORTB, PB2); 
  MakeInputPin(DDRB, PB2); 

  _delay_ms(period);
  num_fila=3;
  //renglón 3
  MakeOutputPin(DDRB, PB1);  
  WriteOutputPinLow(PORTB, PB1);
  // Regresa el renglón a alta impedancia
  WriteOutputPinHigh(PORTB, PB1); 
  MakeInputPin(DDRB, PB1);

  _delay_ms(period);
  _delay_ms(period);
  num_fila=4;
  //renglón 4
  MakeOutputPin(DDRB, PB0); 
  WriteOutputPinLow(PORTB, PB0);
  // Regresa el renglón a alta impedancia
  WriteOutputPinHigh(PORTB, PB0); 
  MakeInputPin(DDRB, PB0);
  _delay_ms(period);
  
}

void vHandler_line1(void *pvParameters)
{ 
  while(1)
  {
    //espera por siempre al semáforo
    if (xSemaphoreTakeFromISR(interruptSemaphore1, NULL) == pdPASS) 
    {
    switch(num_fila){
      case 1:
        _delay_ms(period);
        tecla = '1';
        break;
      case 2:
        _delay_ms(period);
        tecla = '4';
        break;
      case 3:
        _delay_ms(period);
        tecla = '7';
        break;
      case 4:
        _delay_ms(period);
        tecla = '*';
        break;
    }
    sprintf(mybuffer, "%c\n", tecla);
    USART_Transmit_String((unsigned char *)mybuffer);
    }
  }
}


void vHandler_line2(void *pvParameters)
{
  while(1)
  {
    //espera por siempre al semáforo
    if (xSemaphoreTakeFromISR(interruptSemaphore2, NULL) == pdPASS) 
    {
      switch(num_fila)
      {
        case 1:
          _delay_ms(period);
          tecla = '2';
          break;
        case 2:
          _delay_ms(period);
          tecla = '5';
          break;
        case 3:
          _delay_ms(period);
          tecla = '8';
          break;
        case 4:
          _delay_ms(period);
          tecla = '0';
          break;
      }
      sprintf(mybuffer, "%c\n", tecla);
      USART_Transmit_String((unsigned char *)mybuffer);
    }
    
  }
}

void vHandler_line3(void *pvParameters)
{ 
  while(1)
  {
    //espera por siempre al semáforo
    if (xSemaphoreTakeFromISR(interruptSemaphore3, NULL) == pdPASS) 
    {
      switch(num_fila)
      {
        case 1:
          _delay_ms(period);
          tecla = '3';
          break;
        case 2:
          _delay_ms(period);
          tecla = '6';
          break;
        case 3:
          _delay_ms(period);
          tecla = '9';
          break;
        case 4:
          _delay_ms(period);
          tecla = '#';
          break;
      }
      sprintf(mybuffer, "%c\n", tecla);
      USART_Transmit_String((unsigned char *)mybuffer);
    }
    
  }
}

void vHandler_line4(void *pvParameters)
{ 
  while(1)
  {
    //espera por siempre al semáforo
    if (xSemaphoreTakeFromISR(interruptSemaphore4, NULL) == pdPASS) 
    {
      switch(num_fila)
      {
        case 1:
        _delay_ms(period);
        tecla = 'A';
          break;
        case 2:
        _delay_ms(period);
        tecla = 'B';
          break;
        case 3:
        _delay_ms(period);
        tecla = 'C';
          break;
        case 4:
        _delay_ms(period);
        tecla = 'D';
          break;
      }
      sprintf(mybuffer, "%c\n", tecla);
      USART_Transmit_String((unsigned char *)mybuffer);
    }
    
  }
}
```
Se crearon cuatro ISR, esto con el propósito de que cada columna tuviera su propia interrupción cuando se presionara una tecla de cada columna. Se usaron la interrupción INT0 (PD2), INT1 (PD3), PCINT2 (PD7) y PCINT0 (PB4). Los ISR únicamente mandan el semáforo con xSemaphoreGiveFromISR. Posteriormente, en el loop infinito manda a dormir al microcontrolador cuando termina sus tareas.

```c
ISR(INT0_vect){ //columna 1 pin 2 PORT D

  //da el semáforo desde ISR
  xSemaphoreGiveFromISR(interruptSemaphore1, NULL);

//sprintf(mybuffer,"INT0\n");
//USART_Transmit_String((unsigned char *)mybuffer);
}

ISR(INT1_vect){ //columna 2 pin 3 PORTD

  //da el semáforo desde ISR
  xSemaphoreGiveFromISR(interruptSemaphore2, NULL);

//sprintf(mybuffer,"INT1\n");
//USART_Transmit_String((unsigned char *)mybuffer);
}

ISR(PCINT2_vect){ //columna 3 pin 7 PORTD

  //da el semáforo desde ISR
  xSemaphoreGiveFromISR(interruptSemaphore3, NULL);

//sprintf(mybuffer,"PCINT2_(PD7)\n");
//USART_Transmit_String((unsigned char *)mybuffer);
}


ISR(PCINT0_vect){ //columna 4 pin 12 PORTB

  //da el semáforo desde ISR
  xSemaphoreGiveFromISR(interruptSemaphore4, NULL);

//sprintf(mybuffer,"PCINT0_(PD12)\n");
//USART_Transmit_String((unsigned char *)mybuffer);
}

void loop()
{
  
  //modo power down
  SMCR |= (1<<SM1); 
  //desactiva interrupciones
  cli(); 
  //habilita sleep           
  SMCR |= (1<<SE);
  //habilita interrupciones  
  sei();
  //aplica sleep
  asm("SLEEP");
  //deshabilita sleep
  SMCR &= ~(1<<SE);
}

//////////funciones de transmisión del UART///////////////

void USART_Transmit(unsigned char data)
{
  //wait for empty transmit buffer
  while(!(UCSR0A & (1 << UDRE0)));
  
  //put data into buffer, send data
  UDR0 = data;  
}

void USART_Transmit_String(unsigned char * pdata)
{
  unsigned char i;
  //calculate string length
  unsigned char len = strlen(pdata);

  //transmit byte for byte
  for(i=0; i < len; i++)
  {
    //wait for empty transmit buffer
    while(!(UCSR0A & (1 << UDRE0)));
    //put data into buffer, send data
    UDR0 = pdata[i];
  }
}
//////////////////////////////////////////////////////////////
```
## **Códigos en Python**
Para poder realizar la interfaz gráfica requerida para el MP3 se optó por usar el entorno de diseño QtDesigner, el cual permitió trabajar de una manera bastante cómoda para lograr colocar cada uno de los elementos. A continuación se muestra el código empleado para realizar la interfaz gráfica, dicho código en lenguaje Python muestra a cada uno de los elementos utilizados. 

```c
from PyQt5 import QtCore, QtGui, QtWidgets


class Ui_MainWindow(object):
    def setupUi(self, MainWindow):
        MainWindow.setObjectName("MainWindow")
        MainWindow.resize(652, 493)
        MainWindow.setStyleSheet("alternate-background-color: rgb(85, 170, 127);")
        self.centralwidget = QtWidgets.QWidget(MainWindow)
        self.centralwidget.setObjectName("centralwidget")
        self.frame = QtWidgets.QFrame(self.centralwidget)
        self.frame.setGeometry(QtCore.QRect(0, 0, 651, 501))
        self.frame.setStyleSheet("\n"
"background-color: rgb(255, 0, 0);")
        self.frame.setFrameShape(QtWidgets.QFrame.StyledPanel)
        self.frame.setFrameShadow(QtWidgets.QFrame.Raised)
        self.frame.setObjectName("frame")
        self.frame_2 = QtWidgets.QFrame(self.frame)
        self.frame_2.setGeometry(QtCore.QRect(310, 10, 331, 251))
        self.frame_2.setStyleSheet("background-color: rgb(100, 100, 100);")
        self.frame_2.setFrameShape(QtWidgets.QFrame.StyledPanel)
        self.frame_2.setFrameShadow(QtWidgets.QFrame.Raised)
        self.frame_2.setObjectName("frame_2")
        self.label_6 = QtWidgets.QLabel(self.frame_2)
        self.label_6.setGeometry(QtCore.QRect(60, 0, 221, 16))
        font = QtGui.QFont()
        font.setFamily("Gill Sans Ultra Bold")
        font.setPointSize(8)
        font.setBold(False)
        font.setItalic(False)
        font.setWeight(50)
        self.label_6.setFont(font)
        self.label_6.setStyleSheet("color: rgb(255, 0, 0);\n"
"font: 8pt \"Gill Sans Ultra Bold\";")
        self.label_6.setObjectName("label_6")
        self.widget = QtWidgets.QWidget(self.frame_2)
        self.widget.setGeometry(QtCore.QRect(20, 20, 271, 181))
        self.widget.setObjectName("widget")
        self.verticalLayout = QtWidgets.QVBoxLayout(self.widget)
        self.verticalLayout.setContentsMargins(0, 0, 0, 0)
        self.verticalLayout.setObjectName("verticalLayout")
        self.lineEdit = QtWidgets.QLineEdit(self.widget)
        self.lineEdit.setStyleSheet("background-color: rgb(255, 255, 255);")
        self.lineEdit.setObjectName("lineEdit")
        self.verticalLayout.addWidget(self.lineEdit)
        self.lineEdit_2 = QtWidgets.QLineEdit(self.widget)
        self.lineEdit_2.setStyleSheet("background-color: rgb(255, 255, 255);")
        self.lineEdit_2.setObjectName("lineEdit_2")
        self.verticalLayout.addWidget(self.lineEdit_2)
        self.lineEdit_3 = QtWidgets.QLineEdit(self.widget)
        self.lineEdit_3.setStyleSheet("background-color: rgb(255, 255, 255);")
        self.lineEdit_3.setObjectName("lineEdit_3")
        self.verticalLayout.addWidget(self.lineEdit_3)
        self.widget1 = QtWidgets.QWidget(self.frame_2)
        self.widget1.setGeometry(QtCore.QRect(10, 220, 311, 24))
        self.widget1.setObjectName("widget1")
        self.horizontalLayout_3 = QtWidgets.QHBoxLayout(self.widget1)
        self.horizontalLayout_3.setContentsMargins(0, 0, 0, 0)
        self.horizontalLayout_3.setObjectName("horizontalLayout_3")
        self.label_7 = QtWidgets.QLabel(self.widget1)
        self.label_7.setStyleSheet("color: rgb(255, 255, 255);")
        self.label_7.setObjectName("label_7")
        self.horizontalLayout_3.addWidget(self.label_7)
        self.horizontalSlider = QtWidgets.QSlider(self.widget1)
        self.horizontalSlider.setStyleSheet("QSlider::groove:horizontal {\n"
"    border: 1px solid  rgb(255, 0, 0);\n"
"    height: 4px;\n"
"    background: rgb(255, 0, 0);\n"
"\n"
"}\n"
"\n"
"QSlider::handle:horizontal {\n"
"    background-color: rgb(255, 0, 0);\n"
"\n"
"    width: 28px;\n"
"    height:28px;\n"
"\n"
"left: 11px;\n"
"right: 11px;\n"
"\n"
"\n"
"    margin: -12px;\n"
"    border-radius:14px;\n"
"}\n"
"\n"
"\n"
"QSlider::add-page:horizontal{\n"
"background-color:white;\n"
"border: 1px solid white;\n"
"}\n"
"")
        self.horizontalSlider.setOrientation(QtCore.Qt.Horizontal)
        self.horizontalSlider.setObjectName("horizontalSlider")
        self.horizontalLayout_3.addWidget(self.horizontalSlider)
        self.label_8 = QtWidgets.QLabel(self.widget1)
        self.label_8.setStyleSheet("color: rgb(255, 255, 255);")
        self.label_8.setObjectName("label_8")
        self.horizontalLayout_3.addWidget(self.label_8)
        self.frame_3 = QtWidgets.QFrame(self.frame)
        self.frame_3.setGeometry(QtCore.QRect(310, 270, 331, 181))
        self.frame_3.setStyleSheet("background-color: rgb(100, 100, 100);")
        self.frame_3.setFrameShape(QtWidgets.QFrame.StyledPanel)
        self.frame_3.setFrameShadow(QtWidgets.QFrame.Raised)
        self.frame_3.setObjectName("frame_3")
        self.widget2 = QtWidgets.QWidget(self.frame_3)
        self.widget2.setGeometry(QtCore.QRect(10, 40, 311, 61))
        self.widget2.setObjectName("widget2")
        self.horizontalLayout = QtWidgets.QHBoxLayout(self.widget2)
        self.horizontalLayout.setContentsMargins(0, 0, 0, 0)
        self.horizontalLayout.setObjectName("horizontalLayout")
        self.pushButton_2 = QtWidgets.QPushButton(self.widget2)
        self.pushButton_2.setStyleSheet("background-color: rgb(100, 100, 100);\n"
"color:rgb(255, 0, 0);")
        self.pushButton_2.setIconSize(QtCore.QSize(50, 50))
        self.pushButton_2.setObjectName("pushButton_2")
        self.horizontalLayout.addWidget(self.pushButton_2)
        self.pushButton_3 = QtWidgets.QPushButton(self.widget2)
        self.pushButton_3.setStyleSheet("background-color: rgb(100, 100, 100);\n"
"\n"
"color:rgb(255, 0, 0);")
        self.pushButton_3.setIconSize(QtCore.QSize(50, 50))
        self.pushButton_3.setObjectName("pushButton_3")
        self.horizontalLayout.addWidget(self.pushButton_3)
        self.pushButton = QtWidgets.QPushButton(self.widget2)
        self.pushButton.setStyleSheet("background-color: rgb(100, 100, 100);\n"
"\n"
"color:rgb(255, 0, 0);")
        self.pushButton.setIconSize(QtCore.QSize(50, 50))
        self.pushButton.setObjectName("pushButton")
        self.horizontalLayout.addWidget(self.pushButton)
        self.widget3 = QtWidgets.QWidget(self.frame_3)
        self.widget3.setGeometry(QtCore.QRect(30, 10, 291, 21))
        self.widget3.setObjectName("widget3")
        self.horizontalLayout_2 = QtWidgets.QHBoxLayout(self.widget3)
        self.horizontalLayout_2.setContentsMargins(0, 0, 0, 0)
        self.horizontalLayout_2.setObjectName("horizontalLayout_2")
        self.label = QtWidgets.QLabel(self.widget3)
        self.label.setStyleSheet("color: rgb(255, 0, 0);\n"
"font: 8pt \"Gill Sans Ultra Bold\";")
        self.label.setObjectName("label")
        self.horizontalLayout_2.addWidget(self.label)
        self.label_2 = QtWidgets.QLabel(self.widget3)
        self.label_2.setStyleSheet("color: rgb(255, 0, 0);\n"
"font: 8pt \"Gill Sans Ultra Bold\";")
        self.label_2.setObjectName("label_2")
        self.horizontalLayout_2.addWidget(self.label_2)
        self.label_3 = QtWidgets.QLabel(self.widget3)
        self.label_3.setStyleSheet("color: rgb(255, 0, 0);\n"
"font: 8pt \"Gill Sans Ultra Bold\";")
        self.label_3.setObjectName("label_3")
        self.horizontalLayout_2.addWidget(self.label_3)
        self.pushButton_5 = QtWidgets.QPushButton(self.frame_3)
        self.pushButton_5.setGeometry(QtCore.QRect(170, 130, 91, 51))
        self.pushButton_5.setStyleSheet("\n"
"color:rgb(255, 0, 0);")
        self.pushButton_5.setIconSize(QtCore.QSize(50, 50))
        self.pushButton_5.setObjectName("pushButton_5")
        self.pushButton_4 = QtWidgets.QPushButton(self.frame_3)
        self.pushButton_4.setGeometry(QtCore.QRect(60, 130, 81, 51))
        self.pushButton_4.setStyleSheet("background-color: rgb(100, 100, 100);\n"
"\n"
"color:rgb(255, 0, 0);")
        self.pushButton_4.setIconSize(QtCore.QSize(50, 50))
        self.pushButton_4.setObjectName("pushButton_4")
        self.label_4 = QtWidgets.QLabel(self.frame_3)
        self.label_4.setGeometry(QtCore.QRect(60, 110, 91, 16))
        self.label_4.setStyleSheet("color: rgb(255, 0, 0);\n"
"font: 8pt \"Gill Sans Ultra Bold\";")
        self.label_4.setObjectName("label_4")
        self.label_5 = QtWidgets.QLabel(self.frame_3)
        self.label_5.setGeometry(QtCore.QRect(180, 110, 91, 16))
        self.label_5.setStyleSheet("color: rgb(255, 0, 0);\n"
"font: 8pt \"Gill Sans Ultra Bold\";")
        self.label_5.setObjectName("label_5")
        self.listWidget = QtWidgets.QListWidget(self.frame)
        self.listWidget.setGeometry(QtCore.QRect(10, 10, 291, 441))
        self.listWidget.setStyleSheet("background-color: rgb(100, 100, 100);\n"
"color: rgb(255, 255, 255);\n"
"font: 9pt \"Myanmar Text\";")
        self.listWidget.setObjectName("listWidget")
        self.frame_3.raise_()
        self.frame_2.raise_()
        self.listWidget.raise_()
        self.frame.raise_()
        self.pushButton_2.raise_()
        self.pushButton_3.raise_()
        self.pushButton.raise_()
        self.label.raise_()
        self.label_3.raise_()
        self.lineEdit.raise_()
        self.lineEdit_2.raise_()
        self.lineEdit_3.raise_()
        self.horizontalSlider.raise_()
        self.label_7.raise_()
        self.label_8.raise_()
        MainWindow.setCentralWidget(self.centralwidget)
        self.statusbar = QtWidgets.QStatusBar(MainWindow)
        self.statusbar.setObjectName("statusbar")
        MainWindow.setStatusBar(self.statusbar)

        self.retranslateUi(MainWindow)
        QtCore.QMetaObject.connectSlotsByName(MainWindow)

    def retranslateUi(self, MainWindow):
        _translate = QtCore.QCoreApplication.translate
        MainWindow.setWindowTitle(_translate("MainWindow", "MainWindow"))
        self.label_6.setText(_translate("MainWindow", "Información de la Cancion"))
        self.label_7.setText(_translate("MainWindow", "00:00"))
        self.label_8.setText(_translate("MainWindow", "00:00"))
        self.pushButton_2.setText(_translate("MainWindow", "|<<"))
        self.pushButton_3.setText(_translate("MainWindow", "||"))
        self.pushButton.setText(_translate("MainWindow", ">>|"))
        self.label.setText(_translate("MainWindow", "Atrás"))
        self.label_2.setText(_translate("MainWindow", "Pausa"))
        self.label_3.setText(_translate("MainWindow", "Adelante"))
        self.pushButton_5.setText(_translate("MainWindow", "[_]"))
        self.pushButton_4.setText(_translate("MainWindow", "<-->"))
        self.label_4.setText(_translate("MainWindow", "Aleatorio"))
        self.label_5.setText(_translate("MainWindow", "Reiniciar"))


if __name__ == "__main__":
    import sys
    app = QtWidgets.QApplication(sys.argv)
    MainWindow = QtWidgets.QMainWindow()
    ui = Ui_MainWindow()
    ui.setupUi(MainWindow)
    MainWindow.show()
    sys.exit(app.exec_())
```
Todo lo realizado en el código anterior luce gráficamente de la siguiente manera:

![interfaz](https://user-images.githubusercontent.com/100893800/174156457-ca1b35ce-479e-4f30-a8db-d734d8037a86.png)

En la anterior imágen podemos observar que los elementos que componene a la interfaz son: Una lista en la cual podemos visualizar a cada una de las canciones que tenemos disponibles para seleccionar, contamos además con tres Line edit que mostrarán cada uno de los datos relevantes de la canción que se está tocando en ese momento, podemos observar también varios botones, entre los que se encuentran: El botón de Play/Pause, el botón para adelantar una canción, el botón para atrasar una canción, el botón para reiniciar una canción y el botón para colocar en aleatorio el reproductor, cada uno de los botones está debidamente etiquetado para no confundir al usuario. Además de esto contamos con una barra de progreso, la cual permite visualizar el avance de reproducción que una canción tiene.

## **Resultados** 

A continuación se anexa el video de evidencia donde se explica brevemente los códigos y el funcionamiento de los componentes implementados:


## **Conclusión**

Consideramos que este proyecto aplica todo lo que vimos en la unidad de formación. El módulo de freeRtos nos ayudó a implementar la comunicación de las teclas por UART con la creación de un programa que trabaja en tiempo real y plantear que tareas son más importantes por realizar en un tiempo determinado. El módulo de microcontroladores  y el de organización computacional nos ayudó a reconocer que interrupciones son las más adecuadas para utilizarlas en nuestro proyecto, junto con su inicialización y mandar a dormir el microcontrolador ATMEGA328P usando los registros correctos. Finalmente, el módulo de sistemas embebidos nos brindo las herramientas necesarias para hacer la interfaz del reproductor. Definitivamente, todos estos aprendizajes los podremos implementar en un futuro para nuestra carrera.

