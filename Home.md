# Introduction
This project monitors the moisture levels of the soil a (house) plant using a PI Pico W, a Capacitive Soil Moisture Sensor and MQTT. 

## Important - this is not a completed project - all being developed currently 

## Background
This project exposes the following area's of learnings:
* Hardware - **Raspberry Pi Pico W** which has WiFi to enable sending regular measurements. Use its build-in temperature measure sensor. And how to store data (measurements) as persistent data such that it is kept when the power is disconnected for a short while. The way to minimise power usage, an **Adafruit TPL5110 Low Power Timer Breakout** is used. Note: in case it is not battery operated, the timer breakout will not be required.
* **Capacitive soil Sensor** to sense the level of moist in the plant pot
* **Thonny IDE** (Interactive Development Environment) on my laptop to deploy the software onto the PI Pico
* **MicroPython** language and libraries 
* **MQTT** messaging (PubSub - Publish the measurements onto a public - free - hub such that I can subscribe to it with my laptop, a phone app or a homekit device using homebridge)
* **JSON**(Javascript Object Notation) - instead of defining own format, use existing JSON format for MQTT messaging.  
* and more

## Functionality
The key functionality is:
* Calibrate the sensor - a button is added to the sensor and also a multi colour LED. When the button is pressed, the calibration starts and the sensor then will take the maximum and minimum measures for the duration the button is pressed, and will use that as 0% and 100%. During this calibration, the sensor needs to be put into a grass of water and be outside of the soil fully dry. If the delta is large enough, the LED will be green, if the measurement doesn't show enough difference in value's the sensor isn't activated and the led will remain red.  
* Multiple moisture sensors (max 3) can be connected and once connected, they only get activated after a successful calibration. 
* Manual measure - a button is added to the Pi Pico enclosure to start the Pico and will do an additional ad-hoc measure. A multi color led is added to each sensor which flashes green when it starts and turns green when wifi is connected. If there is a problem with wifi or with the connection to the MQTT broker, it will turn red.
* Resent measures and their dates&times. So keep measurements for a month. https://electrocredible.com/rpi-pico-save-data-permanently-flash-micropython/
* Select alert levels per plant (this is the 'knowledge'. formula's and will require pot size, type of earth, type of plant, size of the plant, temperature, light levels etc)
* Analyse: (1) Given too much water (can be determined from historical usage and type of plant) (2) Plant is in need of watering (3) Date/time water was given (when the moisture level goes up, it means it was watered). 
* versions - each message will include a software version and a hardware version. This is for future use in case the product evolves, and can make the device backwards compatible. 
* Use homebridge - access plat information on homekit
* plantfood - a button and day counter when plantfood was provided

## Messages
The messages that will be sent are:
* All messages have (1) date (2) time (3) which source/sensor it comes from 
* Battery low
* Plant moisture level (0 - dry 1 - Low 2 - Medium 3 - High) or percentage?
* Message - date/time/temp/percentage moisture/Problem. Example: 20240118/13:20/+06/100/0
In this example, the measurement was taken on 18 Jan 2024 at 20 min past 1 in the afternoon. The temperature was +6 degrees Celsius and moisture level was 100 percent. The sensor concludes a 0, which means all ok. (4 is warning, 5 battery low, 8 is dry, 9 is too wet for too long).
 
# Hardware & Wiring

## Raspberry Pi Pico W
![Raspberry-Pi-Pico-W-Pinout_1](https://github.com/chrisprincenl/PI-Pico-W---Plant-moisture-monitor/assets/79904398/4c45df1b-81c2-4068-b440-2545871bd21d)

## Capacitive Soil Moisture Sensor
The soil moisture sensor (https://www.dfrobot.com/product-1385.html) measures soil mositure levels by capacitive sensing rather than resistive sensing like other sensors on the market. It is made of corrosion resistant material which gives it an excellent service life. 
Insert it in to the soil around the plant. 
This module includes an on-board voltage regulator which gives it an operating voltage range of 3.3 ~ 5.5V. It is
perfect for low-voltage MCUs, both 3.3V and 5V. For compatibility with a Raspberry Pi it will need the PI Pico ADC converter.

(https://www.dfrobot.com/product-1385.html)
Capacitive Soil Moisture Sensor (https://www.dfrobot.com/product-1385.html)
Specification
Operating Voltage: 3.3 ~ 5.5 VDC Output Voltage: 0 ~ 3.0VDC Operating Current: 5mA Interface: PH2.0-3P
Dimensions: 3.86 x 0.905 inches (L x W) Weight: 15g

![image](https://github.com/chrisprincenl/PI-Pico-W---Plant-moisture-monitor/assets/79904398/cd86ec45-ed19-4cc5-869a-d073a07af006)

## Wiring
![image](https://github.com/chrisprincenl/PI-Pico-W---Plant-moisture-monitor/assets/79904398/bb3b4a9e-e97a-4240-a2ce-8fdb538e0f9a)



# Tools
## Thonny IDE
https://thonny.org

# Setup and Install 
## 1) Preparations
Install Thonny on your laptop and use a usb cable to connect to the Raspberry Pi Pico W. Make sure the cable is a data cable as there are many cables around that are only used for powering / charging battery packs which do not have the data wires in its usb cable.
  
## 2) Wiring
* Connect the sensor to the Pico
* Connect the Pico to the laptop and start Thonny

## 3) Coding 
### - First test the sensor and calibrate 
`# import required modules`
`from machine import ADC, Pin, I2C`
`import utime`
 
`# use variables instead of numbers:`
`soil = ADC(Pin(26)) # Soil moisture PIN reference`
 
`#Calibraton values`
`min_value=11000 # 41770 was my measure in dry / outside the pot measurement`
`max_value=42000 # 10882 was measure in water`
 
`readDelay = 0.5 # delay between readings`
 

`while True:`
    `# read moisture value and convert to percentage into the calibration range`
    `measure = soil.read_u16()`
    `measure_adjusted=measure`
    `if measure > max_value:`
        `measure_adjusted=max_value    `
    `if measure < min_value:`
        `measure_adjusted=min_value`
    
    `moisture = 100-((measure_adjusted-min_value)*100/(max_value-min_value))`
    
    `# print values`
    `print("moisture: " + "%.0f" % moisture +"% (adc: "+str(measure_adjusted)+")")`
    
    `utime.sleep(readDelay) # set a delay between readings`
    
### 2) MQTT Publishing messages using HiveMQ

To send measurements, MQTT is chosen as it allows for PubSub (Publish and Subscribe) and basically makes it easier use for this kind of purpose. Before we can use MQTT, we first need to install the MQTT module for MicroPython. With this module, we can publish and subscribe to messages via a broker. Open Thonny and click on Tools >> Manage Packages. Then search for and install umqtt.simple (see [MQTT MicroPython](https://www.tomshardware.com/how-to/send-and-receive-data-raspberry-pi-pico-w-mqtt)). Any MQTT broker can be used, but for this example HiveMQ is chosen as it has a free test service. 

See the MQTT_example programme, which publishes values to an MQTT broker.   


### 3) Store data permanently on Pi Pico 

After calibration the max and min values need to be stored so that they can be used again when the Pi Pico is powered of and on again. Also the Pico will keep measurements so that analysis can be done on the day (ie how much water does the plant use and how much did it get over a period. Also the temperatures can be kept and determine whether the plant is always in a warm or cold area. In this code example (called StoreData) the calibration is taken and then stored on the Pico. The code will first look whether there was already a calibration done, and then use that, and if there wasn't a calibration done, it will calibrate and store the min and max values. 

See the StoreData_example programme, which writes two values (JSON format) to a file on the PI Pico.

### 4) Battery level measurement
In case the Pi Pico is powered from battery, the device needs to figure out whether the battery level is low such that it can still send out a message to warn that it needs battery replacement. In this code example it will first figure out whether the Pi Pico is powered by battery (VSYS or VBUS). Then if it is powered by battery (=VSYS), then determine whether the battery is low or not. Typically a low battery threshold is 2.8V). In the references section you'll find websites used as references to build this code example. In the PI Pico datasheet (see reference section) it mentions battery operation and recommended operating conditions (VSYS Min 1.8V, VSYS Max 5.5V and VBUS 5V ± 10%). As the VSYS can not be easily read in a PI Pico W (see explanation in trouble shooting and example code), the current code example only detects whether the device is powered by battery or not. Battery level is for a future improvement.   

See the **BatteryCheck_example** programme, which will flash the internal Pico led and detect whether it is powered by battery.    
    
# Plant information 
This section explains the watering requirements for each plant and the logic for the sensor to determine whether it needs water or not (yet). 

## Philodendron monstera
During the summer months the Philodendron monstera requires watering when the soil starts to dry out. During the winter the the soil needs to be a week dry before the plant requires watering. Roughly in summer once in the 3 weeks, and in winter once in the 6 weeks. 
Info: Logic, determine whether summer or winter, then determine last time it was watered. if the soil is more than a week dry, it needs watering. 

# Trouble shooting
* **umqtt.simple install fails** - 
Whilst installing in Thonny IDE the simple MQTT package it had an error. The reason was that the Thonny application on the laptop was an old version. Upgrading Thonny to the latest version fixed the problem. 
* M**easuring battery level VSYS not working** when network module is imported - 
As described in [VSYS](https://forum.core-electronics.com.au/t/pico-w-measuring-vsys/15158) there is a problem using ADC(3) / GPIO29 to read VSYS on the Pico W and still have WiFi working. The resolution is to check VSYS before importing the network library. The pin definitions must be reset when the library loads. This works ok. ps Also see [USBcharging Pico W](https://forums.pimoroni.com/t/pico-w-not-reading-gpio24/20510/4)


# References
1) Sensor - https://how2electronics.com/capacitive-soil-moisture-sensor-with-raspberry-pi-pico/#
2) Sensor - other example - https://how2electronics.com/iot-soil-moisture-monitor-with-raspberry-pi-pico-w-blynk/
3) MQTT - https://www.tomshardware.com/how-to/send-and-receive-data-raspberry-pi-pico-w-mqtt
4) UMQTT simple - https://randomnerdtutorials.com/micropython-mqtt-esp32-esp8266/
5) Examples MQTT Connect - https://github.com/emqx/MQTT-Client-Examples/tree/master/mqtt-client-Micropython
6) Homebridge - https://www.instructables.com/Magic-MQTT-Button-for-HomeKit-Homebridge/#step1
7) Homebridge - https://github.com/arachnetech/homebridge-mqttthing/blob/master/docs/Configuration.md
8) video homebridge example - https://youtu.be/xlB1Js3Wmus?si=ouxNLGfudgIYg8w-
9) Save data permanently on PI Pico - https://electrocredible.com/rpi-pico-save-data-permanently-flash-micropython/
10) Raspberry Pi Pico W Temperature Data Logger - https://electrocredible.com/raspberry-pi-pico-w-data-logger-temperature-micropython/#google_vignette
11) Plants and watering them - https://www.123planten.nl/verzorging/water-geven
12) Battery check - https://github.com/TuriSc/RP2040-Battery-Check/tree/main
13) RaspBerry PI Pico data sheet - https://datasheets.raspberrypi.com/pico/pico-datasheet.pdf






