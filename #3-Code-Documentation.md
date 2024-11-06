For this workshop, we have two components which we have to program. The Arduino in this case acts as the peripheral and the ESP32 as the controller.

## Arduino Code

We will start by explaining the code developed for the Arduino:

```
#include "Wire.h"

int readPin = A0;
float temperature = 0.0;

void setup() {
  Wire.begin(8);
  Wire.onRequest(sendTemperature);
}

void loop() {
  int sensorValue = analogRead(readPin); 
  float voltage = (sensorValue / 1024.0) * 5.0; 
  temperature = (voltage - 0.5) * 100.0; 
  delay(1000); 
}

void sendTemperature() {
  Wire.write((byte *)&temperature, sizeof(temperature));
} 
```

We will now break down each segment of this code.

<br>

```
#include "Wire.h"
```
This includes the Wire library to allow I2C communication.

```
int readPin = A0;
float temperature = 0.0;
```
This sets the input pin A0 as the one which will read the temperature, as well as creating the variable to store the measured value.

```
void setup() {
  Wire.begin(8);
  Wire.onRequest(sendTemperature);
}
```
This segment initializes I2C communication with address 8 and calls the sendTemperature function whenever a request is received from the ESP32.

```
void loop() {
  int sensorValue = analogRead(readPin); 
  float voltage = (sensorValue / 1024.0) * 5.0; 
  temperature = (voltage - 0.5) * 100.0; 
  delay(1000); 
}
```
This is the main loop, which reads the analog input from the A0 pin. This reading will be a value between 0 and 1024, which is why some additional calculations must be done. The reading is converted into a voltage and afterwards to a temperature value. A delay of one second is set as requested in the workshop statement.

```
void sendTemperature() {
  Wire.write((byte *)&temperature, sizeof(temperature));
} 
```
Finally, sendTemperature uses the write function to send the temperature data as bytes when requested by the ESP32.

## ESP32 Code