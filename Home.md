# Introduction
This project monitors the moisture levels of the soil a (house) plant using a PI Pico W, a Capacitive Soil Moisture Sensor and MQTT. 

## Important - this is not a completed project - all being developed currently 

## Background
This project exposes the following area's of learnings:
* Hardware - Raspberry Pi Pico W which has WiFi to enable sending regular measurements 
* Capacitive soil Sensor to sense the level of moist in the plant pot
* Thonny IDE (Interactive Development Environment) on my laptop to deploy the software onto the PI Pico
* MicroPython language and libraries 
* MQTT messaging (PubSub - Publish the measurements onto a public - free - hub such that I can subscribe to it with my laptop, a phone app or a homekit device using homebridge) 
* and more

## Messages
The messages that will be sent are:
* All messages have (1) date (2) time (3) which source/sensor it comes from 
* Battery low
* Plant moisture level (0 - dry 1 - Low 2 - Medium 3 - High) or percentage?
 
# Hardware & Wiring

![Raspberry-Pi-Pico-W-Pinout_1](https://github.com/chrisprincenl/PI-Pico-W---Plant-moisture-monitor/assets/79904398/4c45df1b-81c2-4068-b440-2545871bd21d)



# References
https://how2electronics.com/capacitive-soil-moisture-sensor-with-raspberry-pi-pico/#
