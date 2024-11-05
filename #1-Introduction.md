For this workshop, we are asked to create a two-layer controller for temperature monitoring that integrates IoT, enabling remote supervision through a dashboard developed on ThingSpeak.

Creating a system that integrates IoT with sensors and controllers, allows the user to control different environments in real time, having a great amount of data available to make the best and most accurate decisions according to what is desired. It opens the opportunity to control the system from a dashboard that is useful for the user to understand the data that is being collected, providing valuable insights through data analysis.

<br>

For the creation of this system, the following components will be used:

* ESP32
* Arduino Uno
* Temperature Sensor
* LED Actuator 

For this system, the Arduino Uno will be in charge of collecting the data, which will then be sent to the ESP32. The ESP32 will then send the data to ThingSpeak, so all the information can be displayed in real-time as well as the alerts when the data collected reaches certain value.