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

Continuando con el desarrollo del reto, se procederá a explicar el código utilizado para realizar cada una de las funcionalidades del reproductor mp3. Dicho código de igual manera se encuentra desarrollado en lenguaje python. Se comienza primeramente con declarar cada una de las librerías que vamos a utilizar, en este caso se implementan las librerías de Pygame, Adafruit, mutagen, PyQt5, GPIO, PIL, eyed3. etc. Posteriormente inicializamos a la pantalla OLED para poder escribir en ella sin tener ningún tipo de error e inicializamos pygame.mixer para acceder a las funcionalidades del sonido.

```c
import pygame
import random
import mutagen 
import os
import sys
import serial
import time
import eyed3
import time
from PyQt5 import QtGui, QtCore
from PyQt5.QtMultimedia import QMediaContent, QMediaPlayer, QMediaMetaData
from interfaz4 import *
from pygame.locals import *
from pygame import mixer
import RPi.GPIO as GPIO
import serial
from PyQt5 import QtGui, QtCore
#libreriar para la oled
from PIL import Image
from PIL import ImageDraw
from PIL import ImageFont
from board import SCL, SDA
import busio
import adafruit_ssd1306

pygame.mixer.init()
if not pygame.font: print ('Warning, fonts disabled')
if not pygame.mixer: print ('Warning, sound disabled')

negro = 0,0,0
blanco = 255,255,255
width=800
height=600
#OLED
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)

width = disp.width
height = disp.height
image = Image.new('1', (width, height))
draw = ImageDraw.Draw(image)

global cancion_actual
    
global i

```

Luego de haber cargado cada una de las librerías correspondientes procedemos a introducir dentro de un arreglo vacío a cada una de las canciones que vamos a ocupar, esto con el motivo de poder manejar de una mejor manera cada una de las canciones, como podemos ver se enumeran del 1 al 100. Continuamos introduciendo a cada una de las canciones a un arreglo más para hacer un doble arreglo y poder así trabajar de una manera más organizada con los índices.  

```c
Canciones = []
Canciones.insert(0,"(1)   arctic-monkeys-do-i-wanna-know-official-video.mp3")
Canciones.insert(0,"(2)   bruno-mars-locked-out-of-heaven-official-music-video.mp3")
Canciones.insert(0,"(3)   coldplay-adventure-of-a-lifetime-official-video.mp3")
Canciones.insert(0,"(4)   blackway-black-caviar-whats-up-danger-spider-man-into-the-spider-verse-official-audio.mp3")
Canciones.insert(0,"(5)   yesterday-remastered-2009.mp3")
Canciones.insert(0,"(6)   the-weeknd-the-hills-official-video.mp3")
Canciones.insert(0,"(7)   the-weeknd-blinding-lights-official-audio.mp3")
Canciones.insert(0,"(8)   the-rare-occasions-notion.mp3")
Canciones.insert(0,"(9)   the-chain-2004-remaster.mp3")
Canciones.insert(0,"(10)  the-beatles-help.mp3")
Canciones.insert(0,"(11)  the-beatles-eleanor-rigby-from-yellow-submarine.mp3")
Canciones.insert(0,"(12)  the-all-american-rejects-gives-you-hell-official-music-video.mp3")
Canciones.insert(0,"(13)  tame-impala-the-less-i-know-the-better-official-audio.mp3")
Canciones.insert(0,"(14)  stressed-out-by-twenty-one-pilots-lyrics.mp3")
Canciones.insert(0,"(15)  starboy.mp3")
Canciones.insert(0,"(16)  simple-plan-jet-lag-ft-natasha-bedingfield-official-video.mp3")
Canciones.insert(0,"(17)  siames-the-wolf-official-animated-music-video.mp3")
Canciones.insert(0,"(18)  sheppard-geronimo-international-version-official-music-video.mp3")
Canciones.insert(0,"(19)  she-loves-you-remastered-2009.mp3")
Canciones.insert(0,"(20)  shawn-mendes-stitches-lyrics.mp3")
Canciones.insert(0,"(21)  sebastian-yatra-tacones-rojos-official-video.mp3")
Canciones.insert(0,"(22)  sebastian-yatra-myke-towers-pareja-del-ano.mp3")
Canciones.insert(0,"(23)  sam-smith-how-do-you-sleep-official-video.mp3")
Canciones.insert(0,"(24)  sam-smith-diamonds.mp3")
Canciones.insert(0,"(25)  rixton-me-and-my-broken-heart-official-video.mp3")
Canciones.insert(0,"(26)  queen-killer-queen-top-of-the-pops-1974.mp3")
Canciones.insert(0,"(27)  queen-dont-stop-me-now-official-video.mp3")
Canciones.insert(0,"(28)  queen-crazy-little-thing-called-love-official-video.mp3")
Canciones.insert(0,"(29)  queen-bohemian-rhapsody-official-video-remastered.mp3")
Canciones.insert(0,"(30)  queen-another-one-bites-the-dust-official-video.mp3")
Canciones.insert(0,"(31)  post-malone-swae-lee-sunflower-spider-man-into-the-spider-verse.mp3")
Canciones.insert(0,"(32)  portugal-the-man-feel-it-still-official-music-video.mp3")
Canciones.insert(0,"(33)  panic-at-the-disco-high-hopes-official-video.mp3")
Canciones.insert(0,"(34)  panda-los-malaventurados-no-lloran-letra.mp3")
Canciones.insert(0,"(35)  onerepublic-secrets-official-music-video.mp3")
Canciones.insert(0,"(36)  nice-guys-finish-last.mp3")
Canciones.insert(0,"(37)  mrkitty-after-dark.mp3")
Canciones.insert(0,"(38)  mr-blue-sky.mp3")
Canciones.insert(0,"(39)  moves-like-jagger-maroon-5-ft-cristina-aguilera-sub-espanol.mp3")
Canciones.insert(0,"(40)  miley-cyrus-prisoner-official-video-ft-dua-lipa.mp3")
Canciones.insert(0,"(41)  michael-jackson-chicago-audio.mp3")
Canciones.insert(0,"(42)  michael-jackson-billie-jean-official-video.mp3")
Canciones.insert(0,"(43)  michael-jackson-bad-shortened-version.mp3")
Canciones.insert(0,"(44)  maroon-5-this-summers-gonna-hurt-like-a-motherfr-clean-official-music-video.mp3")
Canciones.insert(0,"(45)  maroon-5-this-love-official-music-video.mp3")
Canciones.insert(0,"(46)  maroon-5-one-more-night-official-music-video.mp3")
Canciones.insert(0,"(47)  maroon-5-misery-official-music-video.mp3")
Canciones.insert(0,"(48)  maroon-5-love-somebody-official-music-video.mp3")
Canciones.insert(0,"(49)  maroon-5-give-a-little-more-official-music-video.mp3")
Canciones.insert(0,"(50)  maroon-5-feelings-traducida-al-espanol.mp3")
Canciones.insert(0,"(51)  maroon-5-dont-wanna-know-ft-kendrick-lamar-audio.mp3")
Canciones.insert(0,"(52)  maroon-5-doing-dirt-traduccion-al-espanol.mp3")
Canciones.insert(0,"(53)  maroon-5-animals-lyrics.mp3")
Canciones.insert(0,"(54)  magic-rude-official-video.mp3")
Canciones.insert(0,"(55)  luis-miguel-culpable-o-no-mienteme-como-siempre-video-con-letra.mp3")
Canciones.insert(0,"(56)  lp-lost-on-you-live.mp3")
Canciones.insert(0,"(57)  los-bunkers-bailando-solo-video-oficial.mp3")
Canciones.insert(0,"(58)  lil-nas-x-jack-harlow-industry-baby-official-video.mp3")
Canciones.insert(0,"(59)  knaan-wavin-flag-coca-cola-celebration-mix.mp3")
Canciones.insert(0,"(60)  knaan-bang-bang-ft-adam-levine.mp3")
Canciones.insert(0,"(61)  kanye-west-flashing-lights-ft-dwele.mp3")
Canciones.insert(0,"(62)  jvke-this-is-what-falling-in-love-feels-like-official-video.mp3")
Canciones.insert(0,"(63)  justin-timberlake-sexyback-official-video-ft-timbaland.mp3")
Canciones.insert(0,"(64)  john-newman-love-me-again.mp3")
Canciones.insert(0,"(65)  james-blunt-youre-beautiful-official-music-video-4k.mp3")
Canciones.insert(0,"(66)  in-your-pocket.mp3")
Canciones.insert(0,"(67)  imagine-dragons-x-jid-enemy-from-the-series-arcane-league-of-legends.mp3")
Canciones.insert(0,"(68)  imagine-dragons-bones-official-music-video.mp3")
Canciones.insert(0,"(69)  hotel-california-2013-remaster.mp3")
Canciones.insert(0,"(70)  harry-styles-watermelon-sugar-official-video.mp3")
Canciones.insert(0,"(71)  harry-styles-golden-official-video.mp3")
Canciones.insert(0,"(72)  harry-styles-adore-you-official-video.mp3")
Canciones.insert(0,"(73)  green-day-meet-me-on-the-roof-official-music-video-starring-gaten-matarazzo.mp3")
Canciones.insert(0,"(74)  green-day-graffitia-official-audio.mp3")
Canciones.insert(0,"(75)  green-day-fire-ready-aim-official-audio.mp3")
Canciones.insert(0,"(76)  green-day-father-of-all-official-music-video.mp3")
Canciones.insert(0,"(77)  green-day-american-idiot-official-music-video.mp3")
Canciones.insert(0,"(78)  gorillaz-feel-good-inc-official-video.mp3")
Canciones.insert(0,"(79)  gilbert-osullivan-alone-again-naturally.mp3")
Canciones.insert(0,"(80)  george-michael-careless-whisper-official-video.mp3")
Canciones.insert(0,"(81)  fall-out-boy-centuries-official-music-video.mp3")
Canciones.insert(0,"(82)  eminem-without-me-official-music-video.mp3")
Canciones.insert(0,"(83)  elton-john-rocket-man-official-music-video.mp3")
Canciones.insert(0,"(84)  elton-john-im-still-standing.mp3")
Canciones.insert(0,"(85)  ed-sheeran-justin-bieber-i-dont-care-official-music-video.mp3")
Canciones.insert(0,"(86)  ed-sheeran-bad-habits-official-video.mp3")
Canciones.insert(0,"(87)  dnce-cake-by-the-ocean.mp3")
Canciones.insert(0,"(88)  declan-mckenna-british-bombs-official-video.mp3")
Canciones.insert(0,"(89)  confetti-ghost-official-audio.mp3")
Canciones.insert(0,"(90)  coldplay-viva-la-vida-official-video.mp3")
Canciones.insert(0,"(91)  childish-gambino-me-and-your-mama-official-audio.mp3")
Canciones.insert(0,"(92)  charlie-puth-attention-official-video.mp3")
Canciones.insert(0,"(93)  capital-cities-safe-and-sound-official-music-video.mp3")
Canciones.insert(0,"(94)  cant-stop-the-feeling-from-dreamworks-animations-trolls-official-video.mp3")
Canciones.insert(0,"(95)  calvin-harris-the-weeknd-over-now-official-video.mp3")
Canciones.insert(0,"(96)  calvin-harris-feels-official-video-ft-pharrell-williams-katy-perry-big-sean.mp3")
Canciones.insert(0,"(97)  bruno-mars-runaway-baby-official-audio-video-hd.mp3")
Canciones.insert(0,"(98)  beat-it.mp3")
Canciones.insert(0,"(99)  adele-oh-my-god-official-video.mp3")
Canciones.insert(0,"(100) a-flock-of-seagulls-i-ran-so-far-away-video.mp3")
Canciones_2 = []
for a in range(99):
    Canciones_2.append(str(a))
```

Continuando con el código declaramos una función llamada update state que nos servirá para establecer el tiempo de reproducción que llevamos para la canción en cueestión, luego de esto abajo de nuestra clase: Main Window y procedemos a declarar timers que nos servirán para la ejecución de la barra de progeso, seguido de esto encontramos la declaración de funciones para cada uno de los componentes que integran a nuestra interfaz gráfica.

```c
 
def update_state():
    global state , current_time , m , s ,pos_time
    pos_time = pygame.mixer.music.get_pos()

    s = pos_time // 1000
    m, s = divmod(s, 60)
    m, s = int(m), int(s)
    

class Ui_MainWindow(QtWidgets.QMainWindow,Ui_MainWindow):
    
            
    def __init__(self, *args, **kwargs):
        QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
        self.setupUi(self)
        self.timer=QtCore.QTimer()
        self.timer.timeout.connect(self.serAct)
        self.timer.start(500)
        
        global cancion_actual
        
        for a in Canciones:
            numero = 0
            self.listWidget.insertItem(numero,a)
            numero +=1    
        
        self.listWidget.setCurrentRow(0)
        self.lineEdit.setReadOnly(True)    
        self.pushButton.clicked.connect(self.Siguiente)
        self.pushButton_2.clicked.connect(self.Atras)
        self.pushButton_3.clicked.connect(self.play_Stop)
        self.pushButton_4.clicked.connect(self.Aleatorio)
        self.i=0
        self.pushButton_5.clicked.connect(self.Reiniciar)
        self.listWidget.itemClicked.connect(self.It)
        self.sl = self.horizontalSlider
```
Como paso siguiente tenemos la implementación de cada una de las funciones que tendrán distintos objetivos, comenzando con la función de Siguiente() podemos decir que esta función tiene la finalidad de adelantar a una canción, y este la adelantará al acceder al índice de la lsta correspondiente en donde tenemos guardado cada una de las canciones, que mediante el método de setCurrentRow asignará el próximo número en la lisa. Continuando tenemos a la función de Atrás, la cual tiene la funcionalidad de ir hacia atrás en la lista una posición, esto se logra al acceder al índice de la lsta correspondiente en donde tenemos guardado cada una de las canciones, que mediante el método de setCurrentRow asignará el anterior número en la lista. También encontramos la función play_Stop, la cual pausa y reproduce una canción dependiendo del estado en el que se encuetre accediendo a los recursos proporcionados por la librería de Pygame. Otra función presente es la de Aleatorio, la cual establece una canción con un orden aleatorio, esto se logra gracias a un número generado aleatoriamente cada vez que la función se ejecuta, esto nos permitirá establecer un elemento aleatorio con la instrucción setCurrentRow. Encontramos a la función Reiniciar cuya funcionalidad es la de reiniciar a una canción que se encuentra en reproducción, dicho efecto se logra al simplemente detener la canción y reproducirla de nuevo. La función It permitirá que podamos seleccionar un elemento de la lista que nosotros queramos y reproducirlo. Finalmente tenemos la función serAct que simplemente recibirá mediante la comunicación UART los datos que nosotros mandemos desde el teclado matricial y ejecutará una determinada funcionalidad dependiendo del caracter que esté leyendo en ese momento. Todas las funnciones descritas utilizan la función update_state que servirá para establecer la medición de tiempo requerida para la barra de tiempo. Otra situación destacabale es que encontramos la implementación de la pantalla OLED en cada una de las funciones, dicha implementación se realizó para poder enviar los datos relevantes de cada una de las canciones que se están reproduciendo en el momento, estos datos relevantes también son enviados a cada una de las líneas de la interfaz correspondiente en donde nostros queramos observar el nombre del artista, la canción en reproducción y el álbum en el cual se encuentra la canción.

```c   
    def Siguiente(self):
        global cancion_actual
        self.listWidget.setCurrentRow(self.listWidget.currentRow()+1)
        cancion_actual = self.listWidget.currentItem().text()[6:]
        cancion_reproducir = (cancion_actual)
        pygame.mixer.music.load(cancion_reproducir)
        pygame.mixer.music.play()
        update_state()
        self.label_7.setText(f"{m:02}:{s:02}")
        cancion_reproducir_2 = cancion_actual
        audio = mutagen.File(cancion_reproducir_2)
        total_length = audio.info.length
        tm, ts = divmod(total_length+10, 60)
        tm, ts = int(tm), int(ts)
        self.label_8.setText(f"{tm:02}:{ts:02}")
        self.sl.setMinimum(0)
        self.sl.setMaximum(total_length)
        self.sl.setValue(pos_time/1000)
        print(total_length)
        print(pos_time/1000)
        parametros = eyed3.load(cancion_actual)
        self.lineEdit.setText(parametros.tag.artist)
        self.lineEdit_2.setText(parametros.tag.title)
        self.lineEdit_3.setText(parametros.tag.album)
        width = disp.width
        height = disp.height
        image = Image.new('1', (width, height))
        draw = ImageDraw.Draw(image)
        padding = 15
        shape_width = 10
        top = 0
        bottom = height-padding
        x = padding
        font = ImageFont.load_default()
        draw.text((x, top),parametros.tag.artist,  font=font, fill=255)
        draw.text((x, top+10),parametros.tag.title, font=font, fill=255)
        draw.text((x, top+20),parametros.tag.album, font=font, fill=255)
        disp.image(image)
        disp.show()
        
    def Atras(self):
        global cancion_actual
        self.listWidget.setCurrentRow(self.listWidget.currentRow()-1)
        cancion_actual = self.listWidget.currentItem().text()[6:]
        cancion_reproducir = (cancion_actual)
        pygame.mixer.music.load(cancion_reproducir)
        pygame.mixer.music.play()
        update_state()
        self.label_7.setText(f"{m:02}:{s:02}")
        cancion_reproducir_2 = cancion_actual
        audio = mutagen.File(cancion_reproducir_2)
        total_length = audio.info.length
        tm, ts = divmod(total_length+10, 60)
        tm, ts = int(tm), int(ts)
        self.label_8.setText(f"{tm:02}:{ts:02}")
        self.sl.setMinimum(0)
        self.sl.setMaximum(total_length)
        self.sl.setValue(pos_time/1000)
        print(total_length)
        print(pos_time/1000)
        parametros = eyed3.load(cancion_actual)
        self.lineEdit.setText(parametros.tag.artist)
        self.lineEdit_2.setText(parametros.tag.title)
        self.lineEdit_3.setText(parametros.tag.album)
        width = disp.width
        height = disp.height
        image = Image.new('1', (width, height))
        draw = ImageDraw.Draw(image)
        padding = 15
        shape_width = 10
        top = 0
        bottom = height-padding
        x = padding
        font = ImageFont.load_default()
        draw.text((x, top),parametros.tag.artist,  font=font, fill=255)
        draw.text((x, top+10),parametros.tag.title, font=font, fill=255)
        draw.text((x, top+20),parametros.tag.album, font=font, fill=255)
        disp.image(image)
        disp.show()
    
    def play_Stop(self):
        self.status = pygame.mixer.music.get_busy() 
        if self.status:
            pygame.mixer.music.pause()
        if not self.status:
            pygame.mixer.music.unpause()
        self.status = not self.status   
        
    def Aleatorio(self):
        global cancion_actual
        var = random.randrange(0,12)
        self.listWidget.setCurrentRow(var)
        cancion_actual = self.listWidget.currentItem().text()[6:]
        cancion_reproducir = (cancion_actual)
        pygame.mixer.music.load(cancion_reproducir)
        pygame.mixer.music.play()
        update_state()
        self.label_7.setText(f"{m:02}:{s:02}")
        cancion_reproducir_2 = cancion_actual
        audio = mutagen.File(cancion_reproducir_2)
        total_length = audio.info.length
        tm, ts = divmod(total_length+10, 60)
        tm, ts = int(tm), int(ts)
        self.label_8.setText(f"{tm:02}:{ts:02}")
        self.sl.setMinimum(0)
        self.sl.setMaximum(total_length)
        self.sl.setValue(pos_time/1000)
        print(total_length)
        print(pos_time/1000)
        parametros = eyed3.load(cancion_actual)
        self.lineEdit.setText(parametros.tag.artist)
        self.lineEdit_2.setText(parametros.tag.title)
        self.lineEdit_3.setText(parametros.tag.album)                          
        width = disp.width
        height = disp.height
        image = Image.new('1', (width, height))
        draw = ImageDraw.Draw(image)
        padding = 15
        shape_width = 10
        top = 0
        bottom = height-padding
        x = padding
        font = ImageFont.load_default()
        draw.text((x, top),parametros.tag.artist,  font=font, fill=255)
        draw.text((x, top+10),parametros.tag.title, font=font, fill=255)
        draw.text((x, top+20),parametros.tag.album, font=font, fill=255)
        disp.image(image)
        disp.show()
        
    def Reiniciar(self):
        pygame.mixer.music.stop()
        pygame.mixer.music.play()
        
    def It(self):
        cancion_actual = self.listWidget.currentItem().text()[6:]
        cancion_reproducir = (cancion_actual)
        pygame.mixer.music.load(cancion_reproducir)
        pygame.mixer.music.play()
        update_state()
        self.label_7.setText(f"{m:02}:{s:02}")
        cancion_reproducir_2 = cancion_actual
        audio = mutagen.File(cancion_reproducir_2)
        total_length = audio.info.length
        tm, ts = divmod(total_length+10, 60)
        tm, ts = int(tm), int(ts)
        self.label_8.setText(f"{tm:02}:{ts:02}")
        self.sl.setMinimum(0)
        self.sl.setMaximum(total_length)
        self.sl.setValue(pos_time/1000)
        print(total_length)
        print(pos_time/1000)
        parametros = eyed3.load(cancion_actual)
        if parametros.tag.artist == None:
            self.lineEdit.setText("NONE")
        if parametros.tag.title == None:
            self.lineEdit.setText("NONE")
        if parametros.tag.album == None:
            self.lineEdit.setText("NONE")
        else:
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
        width = disp.width
        height = disp.height
        image = Image.new('1', (width, height))
        draw = ImageDraw.Draw(image)
        padding = 14
        shape_width = 10
        top = 0
        bottom = height-padding
        x = padding
        font = ImageFont.load_default()
        draw.text((x, top),parametros.tag.artist,  font=font, fill=255)
        draw.text((x, top+10),parametros.tag.title, font=font, fill=255)
        draw.text((x, top+20),parametros.tag.album, font=font, fill=255)
        disp.image(image)
        disp.show()
    
    def serAct(self):
        a=0
        var=''
        num1=''
        num2=''
        ser = serial.Serial(
        port='/dev/ttyACM0',
        baudrate= 19200,
        parity=serial.PARITY_NONE,
        stopbits=serial.STOPBITS_ONE,
        bytesize=serial.EIGHTBITS,timeout=1)
        counter=0
        a=0
        contador=0
        print('Entre')
        while a!=1:
            String=ser.readline().decode('utf-8').rstrip()
            if String!='':
                ac=String
                print(String)
                a=1
        if ac== 'A':
            self.Atras()
        if ac== 'B':
            self.play_Stop()
        if ac== 'C':
            self.Siguiente()
        if ac== 'D':
            self.Reiniciar()
        if ac== '#':
            self.Aleatorio()
        if ac=='*':
            while y!=1:
                String2=ser.readline().decode('utf-8').rstrip()
                if String2!='':
                    num1=String2
                    a=1
                    while contador!=1:
                        String3=ser.readline().decode('utf-8').rstrip()
                        if String3!='':
                            num2=String3
                            print(String3)
                            contador=1
                            concatenado=num1+num2
                            entero = int(concatenado)
                            entero = entero-1
                            self.listWidget.setCurrentRow(int(entero))
                            cancion_actual = self.listWidget.currentItem().text()[6:]
                            cancion_reproducir = (cancion_actual)
                            pygame.mixer.music.load(cancion_reproducir)
                            pygame.mixer.music.play()
                            update_state()
                            self.label_7.setText(f"{m:02}:{s:02}")
                            cancion_reproducir_2 = cancion_actual
                            audio = mutagen.File(cancion_reproducir_2)
                            total_length = audio.info.length
                            tm, ts = divmod(total_length+10, 60)
                            tm, ts = int(tm), int(ts)
                            self.label_8.setText(f"{tm:02}:{ts:02}")
                            self.sl.setMinimum(0)
                            self.sl.setMaximum(total_length)
                            self.sl.setValue(pos_time/1000)
                            print(total_length)
                            print(pos_time/1000)
                            parametros = eyed3.load(cancion_actual)
                            self.lineEdit.setText(parametros.tag.artist)
                            self.lineEdit_2.setText(parametros.tag.title)
                            self.lineEdit_3.setText(parametros.tag.album)                          
                            width = disp.width
                            height = disp.height
                            image = Image.new('1', (width, height))
                            draw = ImageDraw.Draw(image)
                            padding = 15
                            shape_width = 10
                            top = 0
                            bottom = height-padding
                            x = padding
                            font = ImageFont.load_default()
                            draw.text((x, top),parametros.tag.artist,  font=font, fill=255)
                            draw.text((x, top+10),parametros.tag.title, font=font, fill=255)
                            draw.text((x, top+20),parametros.tag.album, font=font, fill=255)
                            disp.image(image)
                            disp.show()     
            
        if ac== '9':
            i= 9
            self.listWidget.setCurrentRow(int(i))
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)       
        if ac== '8':
            i= 8
            self.listWidget.setCurrentRow(int(i))
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
        if ac== '7':
            i= 7
            self.listWidget.setCurrentRow(int(i))
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
        if ac== '6':
            self.i= 6
            self.listWidget.setCurrentRow(int(i)-1)
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
        if ac== '5':
            i= 5
            self.listWidget.setCurrentRow(int(i))
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
        if ac== '4':
            i= 4
            self.listWidget.setCurrentRow(int(i))
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
        if ac== '3':
            i= 3
            self.listWidget.setCurrentRow(int(i))
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
        if ac== '2':
            i= 2
            self.listWidget.setCurrentRow(int(i)-1)
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
        if ac== '1':
            i= 1
            self.listWidget.setCurrentRow(int(i))
            cancion_actual = self.listWidget.currentItem().text()[6:]
            cancion_reproducir = (cancion_actual)
            pygame.mixer.music.load(cancion_reproducir)
            pygame.mixer.music.play()
            parametros = eyed3.load(cancion_actual)
            self.lineEdit.setText(parametros.tag.artist)
            self.lineEdit_2.setText(parametros.tag.title)
            self.lineEdit_3.setText(parametros.tag.album)
            
if __name__ == "__main__":
    app = QtWidgets.QApplication([])
    window = Ui_MainWindow()
    window.show()
    app.exec_()
```


## **Resultados** 

A continuación se anexa el video de evidencia, en donde se da un panorama general de lo que el reto implicó, así como también la demostración del correcto funcionamiento de los componentes implementados y del programa:

Enlace a video: https://youtu.be/N8u-5HUeZZ8

## **Conclusión**

Consideramos que este proyecto aplica todo lo que vimos en la unidad de formación. El módulo de freeRtos nos ayudó a implementar la comunicación de las teclas por UART con la creación de un programa que trabaja en tiempo real y plantear que tareas son más importantes por realizar en un tiempo determinado. El módulo de microcontroladores  y el de organización computacional nos ayudó a reconocer que interrupciones son las más adecuadas para utilizarlas en nuestro proyecto, junto con su inicialización y mandar a dormir el microcontrolador ATMEGA328P usando los registros correctos. Finalmente, el módulo de sistemas embebidos nos brindo las herramientas necesarias para hacer la interfaz del reproductor. Definitivamente, todos estos aprendizajes los podremos implementar en un futuro para nuestra carrera.

