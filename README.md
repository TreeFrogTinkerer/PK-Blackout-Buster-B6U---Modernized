# Introduction

PK Blackout Buster B6U is a late 90's era contact closure UPS.  Stock its onboard data port is a RJ9 plug that terminates into an RJ11 which in turn goes into an adapter to adapt it to a DB9 female adapter.  This setup works still so long as you have an actual onboard RS-232 / COM port and the original MonUPS software which surprisingly still runs on Windows 10 (Win 11 untested). However, if you want to use it with a RS-232 port-less machine with a USB serial adapter even with the original software it doesn't work.  Then if you want to use it with another software say NUT it also doesn't work with the adapter.  

This project is documenting the basics of the device and options to get it running in NUT.

# Blackout Buster Basis of Operation

Starting at the UPS end there are 4 pins in the RJ9.  In the below images they are numbered 1 through 4.

## RJ 9 Pinouts

![Male RJ9 Pin Out](documentation-images/port-pin-numbering.jpg)
![Female RJ9 Pin Out](documentation-images/rj9-pin-numbering.jpg)

The pin out is as follows:

| Pin Number | Cable Color | Function |
| :---: | --- | --- |
| 1 | Yellow | Power |
| 2 | Green | On Battery [Online] |
| 3 | Red | Low Battery [Battery Sufficient] |
| 4 | Black | Ground |

## Function

Inside the B6U are transistors that connect the signal pins to GND when they are 'activated'.  So pins 2 & 3 should be HIGH for the computer to read the states of "Online" and "Battery isn't critically low" respectively. 

When the AC power fails pin 2 is grounded via the transistor and the computer reads a LOW on the pin switching the state to "On Battery".

When the battery gets critically low pin 3 is Grounded.  This LOW indicates to the computer that the UPS is going to shut off eminently.  

Pin 1 supplies the power that is fed back to the computer on pins 2 & 3 when they are set to HIGH.  

That is it.  


# DB9 Pinout & Mappings

So the RJ9 goes into an RJ11 into their DB9 adapter.

The pin outs are as follows:

| Pin Number | RS-232 Pin Function (Used) | B6U RJ9 Pin | B6U Function |
| :---: | --- | :---: | --- |
| 1 | DCD | 3 | Low Battery |
| 2 | none | - | - |
| 3 | none | - | - |
| 4 | DTR/DSR | 1 | Power |
| 5 | Ground | 4 | Ground |
| 6 | DTR/DSR | 1 | Power |
| 7 | none | - | - |
| 8 | CTS | 2 | Online/On Battery |
| 9 | none | - | - |

I believe the reason there are 2 pins connected to RJ9 pin 1/power is because those normally signal the other device it is ready. So in this case I believe the adapter is essentially sending the power back to the computer -- likely this is how the original software detected the device or something.

# Why USB Serial Adapters Don't Work

## Reason 1: Pin 1 Power
The most confounding reason a USB serial adapter doesn't work is essentially pin 1's fault: the voltage isn't high enough on 5v system for the transistor to pass the voltage back to pins 2 & 3 so the computer always sees a low on those pins.

## Reason 2: Hardware Signaling Lines Aren't Present

Some cheap adapters don't actually include the old RS-232 signaling lines which are the exact part of the serial/RS-232 cable the B6U uses. So make sure your adapter supports those lines and not just Power, Ground, TX, and RX.

# Solution

Resistors!

By adding a 10k resistor between the power line and the two signal lines each there is enough voltage for the computer to read the lines as HIGH and therefore normal.  

## RJ9

| Pin Number | 10k Resistor | Pin Number |
| :---: | :---: | :---: |
| 2 | - | 1 |
| 3 | - | 1 |

## DB9

| Pin Name / Number | 10k Resistor | Pin Name / Number |
| :---: | :---: | :---: |
| 8 / CTS | - | 4 / DTR |
| 1 / DCD | - | 4 / DTR |

Here is a photo of my hilariously long DB9 with resistors. Using the cute little board made it easy but also comically large overall "plug"

![DB9 Adapter with resistors](documentation-images/serial_adapter.jpg)
![DB9 Adapter close up of resistors](documentation-images/serial_adapter_zoom.jpg)

# Using the Pinout

Now to use the above new cables you've made essentially you need to tell the computer to put voltage on the DTR pin and then tell the computer that the CTS pin will go LOW then the AC power is removed. And then also tell the computer that pin 1 will go LOW when the battery is critically low.

## NUT Configuration

To setup NUT to read this information use the follow settings:

* driver: genericups
* config:
  * upstype = 17
  
These settings are equal the to the following:
  * CP = DTR
  * OL = CTS
  * LB = -DCD
  * SD = none



