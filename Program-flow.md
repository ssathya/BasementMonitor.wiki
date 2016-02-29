![Before the monitoring device went into its housing](https://github.com/ssathya/WikiImages/blob/master/WaterSensor/WP_20160229_14_05_23_Pro.jpg?raw=true)

# Program flow
As shown in the above image the code has been burnt to a NodeMCU V0.9 ESP8266 board. 
For better code organization I’ve split the code into 4 source files.

1. **Constants.h**: Within constants file I’ve various sections.

* _Network related_: In this section I define host to which I’ll be sending the data, the SSID for the network to which we’ll connect and its password.
* _Section inputs_ defines the pins we’ll use for reading analog and digital inputs. Analog input is no brainer: ESP8266, at the time this document was prepared, has only one analog input A0. I’ve selected GPIO 4 as the digital input.
* _Post request_: When we send a post request to REST server we need a header that identifies the request and the type of content we’ll be sending. These constants will be used to build the header.
* _Loop Control_: In this section I’m defining the frequency at which we’ll read the values from the sensor and how often we’ll be sending the data to Thingspeak server.
* We _have two more constants_, disconnect check & led cycle timer. ESP8266 is connected to rest of the world using home WiFi. In the event WiFi connection breaks we have a heart beat monitor to check if we need to reconnect to home network. Let Cycle timer is to set the frequency of the led fade-in, fade-out. I’ve a LED that keeps fading-in/out to let me know that my program that monitors my basement is alive and doing its job.
* Before we are done with our constants we have to define _one more output_: the pin to which we are connecting our blinking LED.
