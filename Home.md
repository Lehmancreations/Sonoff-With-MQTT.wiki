# Welcome to the Sonoff-With-MQTT wiki!  
This software is the software that I use in my smart home for my Sonoff devices.

When running this on your own device make sure to set the WIFI username and password and the MQTT IP address and user name and password.

There is a MQTT topic that turns on and off the relay. 
There is a MQTT topic that turns on and off the LED.
When the button is pressed it publishes a MQTT topic.
![MQTT settings](https://raw.githubusercontent.com/wiki/Lehmancreations/Sonoff-With-MQTT/MQTTsettings.PNG)

The button is rate limited to 5 seconds between pushes.
The button by default does not turn on and off the relay. If you want to do that you need to be watching for the button topic in your OpenHAB or Node-Red server.


