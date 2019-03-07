# Bosch BMP180 Barometric Pressure Sensor


## Specification

The **Bosch BMP180 Barometric Pressure Sensor** is the Arduino module, which is a less expensive and less accurate _BMP085 sensor_ variant. This sensor also allows temperature measurement. Using these two measured values, we can obtain an altitude value. The pressure can be measured at a range of _300_ to _1100 hPa_ with an accuracy of _± 4 hPa_. Temperature measurement is possible from _0_ to _65 ° C_ and accuracy _± 2 ° C_. The altitude measured can then be between _-500_ and _9000 m_ above sea level. The sensor has 4 pins to connect to the Arduin board. These are **SCL** pins (synchronous clocks), **SDA** (synchronous data), **VCC** (power) and **GND** (grounding).

![](https://e.allegroimg.com/s128/065534/796015a94c239ebd6c4e3a98e97e)


In order to understand the logic behind this sensor, we need to write about the principle of its function:

### I2C

**I2C** (Inter-Intergated Circuit) is a multi-mastered computer serial bus that is used to connect low-speed peripherals to a motherboard, a built-in system, or a mobile phone. 

> Sometimes we can meet the name of **TWI** (Two Wire Interface) used by _Atmel_. 

Peripherals that can communicate via I2C must have **SCL** (Synchronous Clock) and **SDA** (Synchronous Data) pins. This way we can connect up to 128 devices with 4 wires (including VCC power supply and GND grounding). In our case, the _Arduino MEGA 2560 microcontroller_ will work as a **master**, which is connected only once and simultaneously controls communication and generates a clock signal on the SCL pine. the other connected peripherals are **slave** type - they are controlled by the master.



### Interrupt

Each microprocessor has two different types of interrupts. 
* External
* Pin change 

The _Atmega 168/328 microprocessor_ (~~eg, Arduino UNO~~) has only two external pins to interrupt INTO and INTI. These are pins 2 and 3. These interruptions can be set to trigger on RISING or FALLING signals. The triggers are disrupted by hardware, and the interruption is very fast. _Arduino MEGA 2560_ has several pins for interruptions (eg pins 20 and 21).



## Experiment description

### Outline of the experiment

1. Adding a library
2. Writing a Arduino IDE source code
3. Saving of values into a .txt file
4. Loading of a file into Matlab
5. Writing a Matlab code
6. Importing into Simulink



### Adding a library

You can include library using this code:

`#include <Wire.h>`

`#include <Adafruit_BMP085.h>`



### Example of Arduino IDE source code

```
#include <Wire.h> 
#include <Adafruit_BMP085.h> // Pridanie knižníc pre Wire (I2C) komunikáciu a pre náš senzoe BMP180
Adafruit_BMP085 bmp180; // Inicializácia senzoru BMP180 z kžniceni BMP085 
int korekce = 19; // Košstanta s korekciou merania v hPa 
bool stepEnable= false; 
unsigned long maxVal= 62500; // Nastavenie parametrov pre interrupt 

void setup() { 
TCCR5A = 0; // Nastavenie modelu CTC 
TCCR5B |= (1<<WGM52); // Nastavenie modelu CTC 
TCCR5B |= (1<<CS51); // Nstavenie prescaler-a na 64 
TCCR5B |= (1<<CS50); 
OCR5A = maxVal - 1; // Nastavenie max. hodnoty, po ktorej sa spustí interrupt 
TIMSK5 |= (1<< OCIE5A); // "Dovoľuje" interrupt-y 
sei(); // "Dovoľuje" všetky interrupt-y 
Serial.begin(9600) ; // Rýchlosť komunikácie nastavená na 9600 BAUD 
  bmp180.begin(); // Zapnutie komunikáci zo senzorom BMP 180 
} 

void loop() { 

if(stepEnable){ // podmienka pre interrupt 
Serial.print("Teplota v miestnosti je: "); // výpis teploty ve stupňoch Celsia 
Serial.print(bmp180.readTemperature()); 
Serial.println(" °C"); 
Serial.print("Atmosferický tlak je: "); // výpis barometrického tlaku v hekto Pascaloch 
Serial.print((bmp180.readPressure() + korekce*100)/100.00); 
Serial.println(" hPa"); 
Serial.println("Hodnoty platia pre Bratislavu- časť Rača"); 
Serial.println("-----------------------"); 
stepEnable= false; 
} 
} 

ISR(TIMER5_COMPA_vect){ // ISR (Interrupt Servis Routine) - vykonáva sa v prípade resetu temera 
stepEnable= true; 
} // Koniec programu
```


### Connection table

Example of Arduino wire connection:

| Pin Out  | Arduino pins |
| ------------- | ------------- |
| VCC | 3,3V  |
| GND  | GND  |
| SDA  | 20  |
| SCL  | 21  |


### More information

You can download the datasheet in PDF here:

[BOSCH_BMP180-Datasheet.pdf](https://cdn-shop.adafruit.com/datasheets/BST-BMP180-DS000-09.pdf)


You can also get more information on the website of the manufacturer:

[<BOSCH - website>](https://www.bosch-sensortec.com/bst/products/all_products/bmp180)
