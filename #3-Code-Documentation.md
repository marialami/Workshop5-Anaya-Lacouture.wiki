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

The following is the code implemented in the ESP32.

```
#include <Wire.h>
#include <WiFi.h>
#include <ThingSpeak.h>

const char* ssid = "Georgie";
const char* password = "jorge1234";
unsigned long channelID = 2718616;
const char* WriteAPIKey ="WUFAO4LLJO6SYA81";
WiFiClient cliente;


const int ledPin = 15; 
float temperature = 0.0;

void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  Serial.println("\nConnected to WiFi");

  Wire.begin(21, 22); 
  pinMode(ledPin, OUTPUT);
  ThingSpeak.begin(cliente);
}

void loop() {
  requestTemperature(); 
  checkTemperatureAndAlert();
  sendToThingSpeak(temperature); 
  delay(5000); 
}

void requestTemperature() {
  Wire.requestFrom(8, sizeof(float)); 
  if (Wire.available() == 4) {
    Wire.readBytes((byte *)&temperature, sizeof(temperature));
    Serial.print("Temperature: ");
    Serial.println(temperature);
  } else {
    Serial.println("Error reading temperature data.");
    temperature = -100.0; 
  }
}

void checkTemperatureAndAlert() {
  if (temperature > 30.0) {
    Serial.println("Temperatura pasa los 30 grados"); 
  } else {
    digitalWrite(ledPin, LOW);  
  }
}

void sendToThingSpeak(float temp) {
  ThingSpeak.writeFields(channelID,WriteAPIKey);
  ThingSpeak.setField(1,temp);
}

```

We will now break down each segment of the code.

```
#include <Wire.h>
#include <WiFi.h>
#include <ThingSpeak.h>
```
These libraries allow I2C communication, WiFi connection and connection to the ThingSpeak API.

```
const char* ssid = "Georgie";
const char* password = "jorge1234";
unsigned long channelID = 2718616;
const char* WriteAPIKey ="WUFAO4LLJO6SYA81";
```
This segment defines the data used for WiFi connection and ThingSpeak interaction. The "ssid" and "password" values save the WiFi credentials while the "channelID" and "WriteAPIKey" are used to send data to ThingSpeak through a specific channel.

```
const int ledPin = 15; 

float temperature = 0.0;
```
The first of these lines define the pin used to turn the alert LED on and off. The second one creates the variable where the temperature received from the Arduino will be stored.

```
void setup() {
  Serial.begin(115200);
  WiFi.begin(ssid, password);
  Serial.println("\nConnected to WiFi");

  Wire.begin(21, 22); 
  pinMode(ledPin, OUTPUT);
}
```
The setup function initializes the serial communication, connects to the wifi network and confirms the connection by printing a confirmation message. Afterwards, the I2C interface in the ESP32 is configured by setting the pins 21 and 22 for this communication. Finally, the LED pin defined earlier is set as an output.

```
void loop() {
  requestTemperature(); 
  checkTemperatureAndAlert();
  sendToThingSpeak(temperature); 
  delay(1000); 
}
```
The main loop contains three functions which will be explained later, as well as a one second delay after each loop.

```
void requestTemperature() {
  Wire.requestFrom(8, sizeof(float)); 
  if (Wire.available() == 4) {
    Wire.readBytes((byte *)&temperature, sizeof(temperature));
    Serial.print("Temperature: ");
    Serial.println(temperature);
  }
}
```
The requestTemperature function requests the bytes of information from the Arduino with address 8. The bytes are read and printed into the serial console.

```
void checkTemperatureAndAlert() {
  if (temperature > 30.0) {
    digitalWrite(ledPin, HIGH); 
  } else {
    digitalWrite(ledPin, LOW);  
  }
}
```
This function verifies if the temperature reading is over 30°C, which is the threshold defined for the alert. If the temperature is over 30°C then the LED will be turned on. If not, the LED will stay off.

```
void sendToThingSpeak(float temp) {
  ThingSpeak.writeFields(channelID,WriteAPIKey);
  ThingSpeak.setField(1,temp);
}
```
Finally, this function sends the temperature reading to ThingSpeak through the specific channel with the ID and APIKey defined earlier. The temperature is assigned to field 1 in the channel.