# MOTEL SECURITY SYSTEM
For this project, we decided to create a system consisting of two sensors: a MAX30102 that measures blood oxygen concentration and heart rate.

![image](https://user-images.githubusercontent.com/87989175/159528961-e754458c-4fb5-43e9-aa12-ef4ea9b42ecc.png)


And BME280 that measures atmospheric pressure.

![image](https://user-images.githubusercontent.com/87989175/159529040-3942e15a-f940-4bf8-a93e-084c7ba93d08.png)


![image](https://user-images.githubusercontent.com/87989175/159529189-e897f9a4-7890-44cd-951c-0fbe3bbb9cba.png)


Our project consists of an application for a security system focused on motels, in which it checks the temperature of the room and the user's health statistics. This way, the use of cameras inside the motel rooms is dispensed with, which poses a risk to the user's privacy and intimacy. The application is managed through a bracelet that measures the mentioned data, in order to monitor the status of users and only intervene when a dangerous anomaly is detected.

For the heart rate sensor, we use a communication method called I2C, and for the ambient sensor, another method called SPI is used. These two sensors communicate with an Arduino, which is responsible for sending the data from the sensors through a binary protocol to the interactive application in Unity.

![image](https://user-images.githubusercontent.com/87989175/159529273-edba9558-48a0-4f7f-a498-7879e2c43a94.png)


The Unity application requests sensor data from the controller every second, and since this controller is constantly reading the sensor values, it only has to wait for the application to send the byte 01, which indicates thatthe measurements are being requested. Once the request is made, the controller returns, through the serial port, a string of 3 bytes organized as follows: user pulse, room temperature, room humidity. These three data are read in the application and displayed on the interface.

The application interface starts with a menu from where you can choose the port to which each controller is connected, and once this configuration is executed, the application starts running. When the initial data is received, you can see on the interface that the heart begins to beat at the same pulse as the user, and the lights in the room change their tone from a cyan color to a warmer one if it detects that the humidity increases to a value greater than 60 (as an alert, since this represents an anomaly). Similarly, the data of the pulse, humidity and temperature are displayed numerically in the application while it is running.

![image](https://user-images.githubusercontent.com/87989175/159529363-3133da1b-1817-4a44-b9ef-01668139946d.png)


# APP
![159391798-80d2422c-1423-42e8-8d3c-3dc98f103aa1](https://user-images.githubusercontent.com/87989175/159529586-a609d473-6788-4c08-bd60-a483c995ce1f.gif)

