## Tests and Results:

Thecomponents where able to communicate between each other in a Master Slave configuration where the Arduino sends the data to ESP32, which later sends is to ThingSpeak.

For the test we did them by showing the temperature data in console and at the same time sending such data to ThingSpeak to be shown in a graph in real time.
![image](https://github.com/marialami/Workshop5-Anaya-Lacouture/blob/7572b81303de3e35130fa84434d13aadc16f6577/resultados.jpg)


Furthermore we created a React in Thingspeak to automate alerts, when a specific requirement is met a message will be send, this being temperature readings being more than 30, which will be also shown in the Console.
![image](https://github.com/marialami/Workshop5-Anaya-Lacouture/blob/7572b81303de3e35130fa84434d13aadc16f6577/resultados2.jpg)

