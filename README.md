# Introduction

PK Blackout Buster B6U is a late 90's era contact closure UPS.  Stock its onboard data port is a RJ9 plug that terminates into an RJ11 which in turn goes into an adapter to adapt it to a DB9 female adapter.  This setup works still so long as you have an actual onboard RS-232 / COM port and the original MonUPS software which surprisingly still runs on Windows 10 (Win 11 untested). However, if you want to use it with a RS-232 port-less machine with a USB serial adapter even with the original software it doesn't work.  Then if you want to use it with another software say NUT it also doesn't work with the adapter.  

This project is documenting the basics of the device and options to get it running in NUT.

# Two Completed Options

![Two working options: RS-232 and MCU based](documentation-images/compared.jpg)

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

# More Better - Arduino

Let's get the entire DB9 chain out of the picture including the serial to USB adapter.

I leveraged the ability of an micro controller to send serial commands over it's USB C port.  The idea is simple use the pins on the micro controller to detect the switches (aka contact closure) of the UPS and change it into a serial data format. Google told me the Megatec format was simple and straight forward.

## AI Overlords

While asking it about the format of Megatec Google AI spit out an entire sketch that supposedly would work.  I hadn't asked it for that but here it was so I used it as the core of the sketch. I did do some changes that were needed and had it correct one more item.  I'm not a huge fan of AI and at the same time I know doing serial commands on Arduino is also painful so I went with it since I didn't really care as much about this project to be honest.

## Micro Controller Selection

I choose to use a Seeedstudio XIAO RA4M1 that I had already as I didn't want or need wifi on this as it is just going to be a USB connected UPS and so just a cable.

My guess is any MCU with a USB port that can do serial back a computer would work but I don't know for sure. 

Your mileage may vary and take this as a starting point not a promise it will work on your chosen micro controller.

## Wiring

We only need to connect 3 wires from the RJ9 to the micro controller. The exact pins will vary but mine will match the sketch below it. 

| RJ9 Pin | MCU Pin Name |
| :---: | :---: |
| 2 | D1 |
| 3 | D2 |
| 4 | GND |

I also added some heat shrink and a zip tie to it to act as strain relief when the final larger heat shrink is put over it.

![MCU adapter with strain relief](documentation-images/strain-relief.jpg)

And the final Cable

![MCU adapter finished](documentation-images/final.jpg)

## Sketch

```
// Seeed Studio XIAO RA4M1 Megatec UPS Emulator
const int PIN_ON_BATTERY  = D1; // Dry contact 1 -> GND when on battery
const int PIN_LOW_BATTERY = D2; // Dry contact 2 -> GND when battery low

const unsigned long DEBOUNCE_MS = 50;

bool onBatteryState  = false;
bool lowBatteryState = false;
unsigned long lastDebounceOnBatt  = 0;
unsigned long lastDebounceLowBatt = 0;

String cmdBuffer = "";

void setup() {
  // Native USB CDC serial (baud rate is ignored by USB CDC, 2400 matches Megatec spec)
  Serial.begin(2400);

  pinMode(PIN_ON_BATTERY, INPUT_PULLUP);
  pinMode(PIN_LOW_BATTERY, INPUT_PULLUP);
  pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, HIGH); // HIGH = LED OFF on XIAO RA4M1
}

void loop() {
  readContacts();

  while (Serial.available() > 0) {
    char c = Serial.read();
    if (c == '\r') {
      handleCommand(cmdBuffer);
      cmdBuffer = "";
    } else if (c != '\n') {
      cmdBuffer += c;
      // Guard against runaway buffer noise
      if (cmdBuffer.length() > 16) cmdBuffer = "";
    }
  }
}

void readContacts() {
  bool rawOnBatt  = (digitalRead(PIN_ON_BATTERY) == LOW);
  bool rawLowBatt = (digitalRead(PIN_LOW_BATTERY) == LOW);

  if (rawOnBatt != onBatteryState) {
    if (millis() - lastDebounceOnBatt > DEBOUNCE_MS) {
      onBatteryState = rawOnBatt;
      // Turn onboard orange LED ON (LOW) when running on battery
      digitalWrite(LED_BUILTIN, onBatteryState ? LOW : HIGH);
    }
  } else {
    lastDebounceOnBatt = millis();
  }

  if (rawLowBatt != lowBatteryState) {
    if (millis() - lastDebounceLowBatt > DEBOUNCE_MS) {
      lowBatteryState = rawLowBatt;
    }
  } else {
    lastDebounceLowBatt = millis();
  }
}

void handleCommand(const String &cmd) {
  if (cmd == "Q1") {
    sendStatusResponse();
  } 
  else if (cmd == "F") {
    // Nominal ratings: 120.0V, 005A, 12.00V batt, 60.0Hz
    Serial.print("#120.0 004 12.00 60.0\r");
  } 
  else if (cmd == "I") {
    // 38 bytes total with \r: # (1) + Mfg (15) + space (1) + Model (10) + space (1) + Ver (9) + \r (1)
    Serial.print("#Blackout Buster PK-Megatec VER1.0ARD\r");
  }
  // Ignore QGS/QS/QPI probes so nutdrv_qx immediately selects standard Megatec
}

void sendStatusResponse() {
  float inVolt   = onBatteryState ? 0.0 : 120.0;
  float faultV   = inVolt;
  float outVolt  = 120.0;
  int   loadPct  = 15;
  float freqHz   = onBatteryState ? 0.0 : 60.0;
  float battVolt = lowBatteryState ? 10.5 : (onBatteryState ? 12.2 : 13.6);
  float tempC    = 25.0;

  char sIn[6], sFault[6], sOut[6], sFreq[5], sBatt[5], sTemp[5];
  dtostrf(inVolt,   5, 1, sIn);
  dtostrf(faultV,   5, 1, sFault);
  dtostrf(outVolt,  5, 1, sOut);
  dtostrf(freqHz,   4, 1, sFreq);
  dtostrf(battVolt, 4, 1, sBatt);
  dtostrf(tempC,    4, 1, sTemp);

  // Replace leading spaces from dtostrf with '0' to match strict 000.0 padding
  char* fields[] = {sIn, sFault, sOut, sFreq, sBatt, sTemp};
  for (int i = 0; i < 6; i++) {
    for (int j = 0; fields[i][j] == ' '; j++) {
      fields[i][j] = '0';
    }
  }

  char statusBits[9] = "00000000";
  if (onBatteryState)  statusBits[0] = '1'; // Bit 7: Utility Fail (OL -> OB)
  if (lowBatteryState) statusBits[1] = '1'; // Bit 6: Battery Low (LB)

  char response[64];
  snprintf(response, sizeof(response),
           "(%s %s %s %03d %s %s %s %s\r",
           sIn, sFault, sOut, loadPct, sFreq, sBatt, sTemp, statusBits);

  Serial.print(response);
  Serial.flush(); // Push USB CDC packet immediately
}

```

## NUT Configuration in Home Assistant YAML Format

```
devices:
  - name: blackout_buster
    driver: nutdrv_qx
    port: /dev/ttyUSB0
    config:
      - protocol = megatec
      - noscanlangid
      - novenor
      - override.ups.mfr = "PK Electronics"
      - override.ups.model = "Blackout Buster B6U"
      - override.ups.serial = "None"
      - override.ups.firmware = "1.0 - Arduino"
```

## Standard `ups.conf` NUT Format

```
[blackout_buster]
    driver = nutdrv_qx
    port = /dev/ttyUSB0
    protocol = megatec
    noscanlangid
    novendor
    override.ups.mfr = "PK Electronics"
    override.ups.model = "Blackout Buster B6U"
    override.ups.serial = "None"
    override.ups.firmware = "1.0 - Arduino"
```

## Notes

The Id line was getting parsed oddly in HA/NUT so I just went with overrides.  As it is just spoofing it anyway.

The sketch will dump out lots of data on the UPS but most of it is FAKE.  The only ones that are REAL are `Status` & `Status Data`. The rest may change when it goes to battery etc but it is still just the Arduino sketch making it up. At the end of the day this is still a 2 condition contact closure UPS.  

![Female RJ9 Pin Out](documentation-images/data.jpg)

## Troubleshooting

> [!TIP]
> If the Online / On Battery toggle works BUT the Low Battery line toggles at the same time (and you show no actual physical bridging of pins) run a 4.7k resistor from 3.3v pin to the D2/Pin for Low Battery.

I had to do this as my cable I'm guessing is fairly long due to it being one of those coiled phone handset cables. I ran a standard axial resistor under the XIAO board before I shrink wrapped it.