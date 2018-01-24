# How to Install

**First** make sure that your sonoff is flashable! Meaning make sure that you have your headers soldered in and that you have an FTDI adapter ( or have flashed it before and have the OTA on your current sketch)

**Second** in the ino file please make sure to set your WiFi information and MQTT information and comment out the line that imports credentials.h. If you want use a file that has your credentials in it please create a file called credentials.h and then copy the lines that define the WiFi SID and password to that file. I use credentials.h so I don't have my credentials in the sketch when I upload it to github. You do not need to use a credential file and that's fine however you will want to comment out the line that includes the file, and then un-comment the lines that declare the WiFi info and the MQTT info. If you have any questions on this please chat with me on Gitter.

**Third** set your settings to the following in the arduino IDE

### IDE Settings
Board: Generic ESP8266 (you have to have already added the ESP boards to the board manager. The url is http://arduino.esp8266.com/stable/package_esp8266com_index.json)

Flash: DOUT (I had to use this setting or it did not work for me)

Flash Size: 1M (64K SPIFFS)

Debug Port: Disabled

Debug Level: None

IwIP variant: v2 prebuilt

Reset Method: ck

Crystal Frequency: 26

Flash Frequency: 40

CPU Frequency: 80

Upload Speed: 115200

Port: What ever port you are using

### Pinout
If you need to flash with FTDI the pinout is as follows with the yellow strip and LED facing you (led will be on your right yellow thing on the left). To put the sonoff into program mode you need to hold the button down when there is not power supplied to vcc and then put power on vcc and then you can let up on the button. At this point the sonoff is ready to flash.

**FARTHEST FROM YOU**

GPIO 14

GND

TX

RX

VCC (3.3) 

**CLOSEST TO YOU**