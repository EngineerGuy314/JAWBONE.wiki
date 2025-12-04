1. [Overview](#overview)
2. [What does "JAWBONE" mean](#what-does-jawbone-mean)
3. [Pros/Cons vs other trackers](#pros-and-cons)
4. [Power requirements and specs](#power-requirements)
5. [**QUICK START** instructions](#quick-start-instructions)   
6. [Compiling it yourself](#compiling-it-yourself)
7. [What is "basic" telemetry](#what-is-basic-telemetry)
8. [How to pick a "channel"](#how-to-pick-a-channel)
9. [Extended Telemetry overview](#extended-telemetry-overview)
10. [Extended Telemetry specifics](#extended-telemetry-specifics)
11. [Schematics](#schematics)
12. [Pictures](#pictures)
14. [Making Hydrogen](#making-hydrogen)
15. [Ordering PCBs](#ordering-pcbs)
16. [Useful Links](#useful-links)
17. [Special Features](#special-features)
18. [Acknowledgements](#acknowledgements)
19. [Disclaimers](#disclaimers)

---

## Overview
JAWBONE is software and a custom PCB design for a RP2040 based WSPR Beacon intended for tracking high altitude superpressure balloons (aka Pico Balloons).

![jawbone2_sm](https://github.com/user-attachments/assets/c1663f92-b4f8-40fe-bd49-b7e795158772)


This is an evolution of my  [pico-WSPRer](https://github.com/EngineerGuy314/pico-WSPRer) project. It is very similar except JAWBONE uses a MS5351 clock generator chip to generate RF instead of abusing the RP2040's internal PLL oscillator. Also, this project is only intended to be used with a custom PCB, there is no longer an option to assemble it from a RaspberryPi Pico and external components (it is probably still possible, but not tested or documented).

---

## What does "JAWBONE" mean
JAWBONE is an acronym for **Just Another WSPR Beacon of Noisy Electronics**. The fact that the PCB kinda sorta has a jawbone shape is actually coincidence. 

![suerimposed](https://github.com/user-attachments/assets/c7bb4831-6570-4d24-baeb-f6b5e9a697f1)

The acronym starts with "Just Another" because (unlike my previous tracker) this one uses a Si5351/MS5351 just like practically every other compact WSPR beacon out there.  And it's considered "Noisy Electronics" because technically the output of the xx5351 is a square wave, full of juicy harmonics. If this triggers you please read my explanation in the Disclaimer section below.

---

## Pros and Cons

**_Pros:_**
* The PCB (easily ordered from JLCPCB) arrives as a complete tracker (no external RaspberryPi Pico needed)
* Still Cheaper than commercial trackers
* Fully open source, free and libre. you have permission to fork, change etc 
* On board voltage booster allows running from ~2V
* Several pre-configured Extended Telemetry options, including high-resolution positioning, analog voltage values, etc
* Vastly superior performance compared to pico-WSPRer (higher signal output level and purity, and simpler GPS antenna requirement)
* After the initial program is loaded on the tracker, all user configuration is done via Putty or equivalent serial terminal and stored in nonvolatile flash memory, there is no need to recompile the program

**_Cons:_**
* Minimum order quantity from JLCPCB is 5
* JAWBONE is somewhat more expensive than purchasing a Traquito/Pi-Pico combination, and definitively more expensive than building a Pico-WSPRer
* limited to WSPR on the HF ham bands. No VHF or Lora APRS, no LoraWan
* ~~As of now there is no USB connector on board, you must connect a USB cable via soldering or spring pins~~
* Configuration is done via Putty or equivalent serial terminal, there is no browser based or standalone GUI for configuration
* Use at your own risk. I will gladly try to help with any issues and provide support, but at the end of the day this is just a thing some guy posted to the internet. A commercial tracker such as a U4B from qrp-labs or a WSPR-TX-pico from Zachtek  would come from a reputable vendor with a good-faith obligation to provide you a functional device
* No geofencing is currently implemented. Yes it will transmit your callsign even when traversing North Korean airspace. If the country where your callsign is registered has a reciprocity/extradition policy with the FCC equivalents of N. Korea, Yemen, Libya etc this project is not for you.
* There is no RF output filtering on board. You can add your own if needed, see disclaimer.

---

## Power requirements
The intended power source is solar cells. At a nominal input voltage of **3.3v** the current consumption is:
* 10mA (at idle) 
* 34mA (when GPS receiver is active)
* 56mA (when transmitting double ended into 70ohm)


If relying on the onboard MCP1640T to boost input voltage, the current consumption **increases!** For instance, with **an input voltage of 2.5v (typical 4 cell 52X19mm panel) input current while transmitting is about 80mA.** 

The pin marked "5V" feeds into a 3.3V ldo regulator, which then feeds VBUS. VBUS is boosted if needed by a MCP1640T.

So "5V" is a universal power input, tolerant of anything between approx 2v and 7v. (actual range probably much bigger, needs testing). 

If your power source will never exceed 3.3V you can wire it directly to the VBUS input, and bypass the LDO.

Misc specs:
* total weight is 2.2 grams (not including antennas)
* RP2040 main clock runs at 18Mhz 
* MS5351 used for RF generation (dual ended, two channels driven anti-phase)
* ATGM336H dual constellation GNSS receiver (GPS and BeiDou)
* recommended GPS receiver antenna: 46mm monopole, 28AWG or similar
* recommended transmit antenna: center fed dipole, trimmed to your band, attached to the two RF pins

---

## Quick Start instructions
* pre-compiled .uf2 binary file is [here](https://github.com/EngineerGuy314/JAWBONE/raw/main/build/JAWBONE.uf2) 
* the RP2040 micro-controller chip functions like a Raspberry Pi Pico and uses a USB connection for program download and configuration

 ~~because of reasons, there is no USB connector on the board. You can cut up an old USB cable and temporarily solder directly to the USB Data +/- pins on the board. However, the spacing of the through hole connections for the USB conductors match a standard pin header, so its recommended to make a simple "plug" like this from a header socket with long leads: You can put a very slight bend on some of the wires to ensure a snug fit. The board is clearly labelled with 5V, GND, USB Data + and USB Data -. Check the pinout on your USB cable to ensure the correct connections!~~
* When first connected to a computer via USB the RP2040 will automatically show up as a USB thumb drive. Simply drag and drop the pre-compiled JAWBONE.uf2 file from [here](https://github.com/EngineerGuy314/JAWBONE/raw/main/build/JAWBONE.uf2) into it
* (after then rebooting, the tracker will never enter that special thumb-drive mode again, unless you connect the BOOT pin to ground before plugging in the USB cable. not needed unless you compile a new version of the program)
* After rebooting, the device will show up as a generic serial device. Consult your Device Manager or equivalent to see what com port number it shows up as

![data](https://github.com/user-attachments/assets/9dd70e34-fe86-4278-a664-22eb91f9beac)

* Unplug the tracker and configure Putty, HyperTerminal or your serial terminal of choice to the correct com port and a baud of 115200. 

![aaa](https://github.com/user-attachments/assets/6cbe7b76-2035-4706-be5f-0c387f40aeef)


* As soon as you plug in the tracker click connect in Putty and start tapping the spacebar to interrupt the boot process. Hopefully you will see something like this:

![abb](https://github.com/user-attachments/assets/dca4b79a-ab80-49d3-ae5d-d491705ec02e)

Configuration is mostly self explanatory. For instance, to change the callsign press 'C', then type in your callsign and press enter.

**VERY IMPORTANT! The first time you configure a JAWBONE the user-config menu will probably read garbage values out of NVRAM. Go through EACH AND EVERY configuration option and enter a value, even if they already look correct!**

Some other tips:
* The Suffix/Zachtek option is going to be removed, but for now, disable it by configuring with a - (hyphen, aka dash, aka minus-sign)
* The default Band is H which is 20 Meter. Other options are F:40,G:30,H:20,I:17,J:15,K:12,L:10,M:6 (ie if you want it to transmit on 10 Meter you enter an L for the band selection)
* The extended Telemetry configuration requires 3 (three) characters. To completely disable it enter 3 hyphens: ---
* Each character in the extended Telemetry configuration corresponds to one of the 3 available ET slots (explained in the "Extended Telemetry specifics" section below). But for example, in this example Telemetry configuration is 58- which means the first ET slot will be "type 5", the second will be "type 8" and the 3rd ET slot is disabled. You need at least one of the ET slots to be disabled so the tracker can re-enable the GPS receiver to obtain a fresh position fix.
* Verbosity and Optional Debug should be set to 0 (zero) for flight. They are explained in the Special Features section below
* The LED on the tracker is very useful for troubleshooting. The meanings of the different blink patterns:
    * rapid blinking: no serial data being received from GPS module (normal during boot sequence for a few seconds)
    * 1 blink then pause: waiting to receive valid GPS position fix, not transmitting
    * 2 blinks then pause: valid GPS position fix received, waiting for start of timeslot to start transmitting
    * 3 blinks then pause: transmission in process, GPS receiver powered off
    * "breathing" (gradual intensity increase/decrease): corrupted data detected in NVRAM. will automatically reboot after a few seconds and try re-reading NVRAM

---

## Compiling it yourself

If you wish to compile the program yourself (after making changes or modifications to the sourcecode) these instructions walk you through it. 
* The main prerequisite is access to a basic linux system that could be running on a Raspberry Pi, or a virtual machine on Windows, etc. The OS I used for testing is a headless Debian install, but anything should work. You need to understand the rudiments of linux and C, but if you follow these instructions you don't need any experience with Makefiles or compilers or SDKs etc, just enter these commands:
```sudo apt-get update
 sudo apt-get upgrade
 sudo apt install cmake gcc-arm-none-eabi libnewlib-arm-none-eabi build-essential --fix-missing
 sudo apt install g++ libstdc++-arm-none-eabi-newlib
 sudo apt install git
 git clone https://github.com/raspberrypi/pico-sdk.git 
 git clone https://github.com/raspberrypi/pico-extras
 cd pico-sdk
 git submodule update --init
 echo "export PICO_SDK_PATH=~/pico-sdk" >> ~/.bashrc
 echo "export PICO_EXTRAS_PATH=~/pico-extras" >> ~/.bashrc
 source ~/.bashrc
 sudo reboot
```
* Those commands will install the C compiler, the SDK from the Raspberry Pi foundation, and configure your build environment. There is most likely a simpler/better way to do this. Please feel free to make suggestions.
* Clone this repository: ```git clone  https://github.com/EngineerGuy314/JAWBONE``` 
* switch to its directory with ```cd JAWBONE``` and execute the build with: ```./build.sh```
* May take a few minutes, if everything works it generates the program as ./build/JAWBONE.uf2

---

## What is "basic" telemetry

Regular WSPR transmissions last 2 minutes and convey only a callsign and a 4 character Maidenhead grid location. "Basic" telemetry was original created by Hans Summers (G0UPL) from qrp-labs.com, and involves sending a second 2 minute transmission that encodes an additional 2 characters of location grid, altitude, voltage and temperature. He also developed the "600 channel" system that allows multiple users to utilize Basic Telemetry. Kevin Normoyle (AD6Z) maintains a community driven document that strives to be the de-facto definition of the telemetry protocols and the channel system here: [https://github.com/knormoyle/U4BProtocol](https://github.com/knormoyle/U4BProtocol) 

---

## How to pick a "channel"

"Channel" in this context does not refer to a frequency, it refers to one of 600 available combinations of time/lane/ID used to identity telemetry. See the U4B Protocol document referenced in the previous section.

It is **very important to choose a channel not already in use, and also to reserve/register it** to keep others from using it. 

The best practice for these tasks is subject to change, but currently to check available channels you should consult [https://wsprtv.com/tools/channel_map.html](https://wsprtv.com/tools/channel_map.html) and [https://traquito.github.io/channelmap/](https://traquito.github.io/channelmap/). 

Channels can be registered/reserved at [https://traquito.github.io/channelmap/](https://traquito.github.io/channelmap/), [http://lu7aa.org.ar/wsprset.asp](http://lu7aa.org.ar/wsprset.asp) or [http://qrp-labs.com/tracking](http://qrp-labs.com/tracking)

---

## Extended Telemetry overview

"Extended" telemetry is a way for trackers to send additional, arbitrary data that gets received and recorded by the same worldwide WSPR monitoring system used for regular beacons. 

Hans Summers first implemented this on his U4B trackers, although initially limited to M and N (two large integers). Documentation from that period sometimes refers to this system as TELEN.

Near the end of 2024 Doug Malnati spearheaded development of a more flexible and defined form of Extended Telemetry which is now documented in the [U4B Protocol](https://github.com/knormoyle/U4BProtocol). The pico-WSPRer was one of the first trackers to implement this form of telemetry, and much of the documentation and code comments from that project referred to it as DEXT (Doug's EXtended Telemetry). The DEXT name was needed to differentiate the new form of telemetry from the existing TELEN type, as they were both in service simultaneously. As of November 2025 there are still flights in the air transmitting the TELEN form of telemetry (that were launched before the new protocol was finalized). However the DEXT name is no longer widely used, instead the generic term "Extended Telemetry" or simply ET is assumed to refer to this new, more flexible type of extended telemetry.

The U4B Protocol transmission runs on a 10 minute cycle. There is a 2 minute standard WSPR transmission, followed by the 2 minute Basic Telemetry transmission. That leaves 3 additional slots that theoretically can be used for Extended Telemetry. At this time, JAWBONE will only work with a max of 2 ET slots in use. This is because the GPS receiver is only powered when not transmitting, so **at least one ET slot must be left open to allow receiving an updated position and time fix.**

---

## Extended Telemetry specifics

Just like pico-WSPRer, the JAWBONE has several pre-defined types of Extended Telemetry that can be enabled in the user configuration menu. These include temperature readings from multiple Dallas "one-wire" sensors such as DS18B20 connected to the ADC1 terminal.

- ET types (for each of the 3 slots)
  -  -: none
  -  0: Minutes Since Boot, Minutes since GPS fix, GPS Valid, Sat Count (max: 1000,1000,1,60)
  -  1: ADC 0, 1, 2 (in tenths) (max: 350, 350, 350) 
  -  2: bus volts ADC3 (in tenths, scaled), Dallas 1 (and sign), sat count (max: 900,120,1,60)
  -  3: Dallas OneWire temp 1, 2 (and signs)  (max 120,1,120,1)
  -  4: Dallas OneWire temp 3, 4 (and signs)  (max 120,1,120,1)
  -  5: High precision 10 character Maidenhead Grid (MUST BE IN FIRST ET SLOT)
  -  6: idle and xmit volts, some low res times
  -  7: high res GPS lock/loss times
  -  8: some misc items for testing: minutes since boot, seconds for GPS lock, solar panel voltage

(analog values are sent as volt-hundreths, so the max value seen will be about 330. However, if reading ADC3 (which is connected to VBAT via a 3:1 voltage divider) the reading is automatically multiplied by 3. ie a 4.5 Volt battery voltage will be read as 450 if reading ADC3)

The options minutes-since-boot, and minutes-since-GPS-fix-aquired are very useful for debugging flaky voltage supplies or GPS reception.

** adheres to the Extended Telemetry standard except for the following (to simplify implementation):
  -  no non-zero minimum values
  -  max of ten values per message
  -  only step size of 1 is supported
  -  ET theoretically allows for up to 5 extended telemetry messages per 10 minutes (by skipping actual WSPR Type 1 beacon and basic telemetry). But to maintain tracking capability on multiple sites, a set of 2 U4B style WSPR messages must always be sent each 10 minutes, so you are limited to 3 DEXT messages per period (slots 2,3 and 4).

In order to view the results of Extended Telemetry you must carefully setup your tracking on wsprtv.com or https://traquito.github.io The [TWITS](https://github.com/EngineerGuy314/TWITS) project also can decode ET and post results to sondehub.

For ET type 5 (high resolution position) wsprtv.com and TWITS will also utilize the full 10 characters of Maidenhead grid information when plotting positions on the map!

As an example, the first JAWBONE flight flew from october 5 through october 19 with callsign KC3LBR on channel 382 on the 20 meter band. Its Extended Telemetry config was 58- (first slot type 5 extended position, 2nd slot misc, 3rd slot none). Here are the full tracking links, configured for the ET:
[Traquito site](https://traquito.github.io/search/spots/dashboard/?band=20m&channel=382&callsign=KC3LBR&dtGte=2025-10-5&dtLte=2025-10-19&slot3MsgDefUserDefined=%7B+%22name%22%3A+%22grid_char7%22%2C+++%22unit%22%3A+%22digit%22%2C+++%22lowValue%22%3A+++0%2C++++%22highValue%22%3A+9%2C++++%22stepSize%22%3A+1+++%7D%2C%0A%7B+%22name%22%3A+%22grid_char8%22%2C+++%22unit%22%3A+%22digit%22%2C++++%22lowValue%22%3A+++0%2C++++%22highValue%22%3A++++9%2C++++%22stepSize%22%3A++1+%7D%2C%0A%7B+%22name%22%3A+%22grid_char9%22%2C+++%22unit%22%3A+%22alpha%22%2C++++++%22lowValue%22%3A+++0%2C++++%22highValue%22%3A+++23%2C++++%22stepSize%22%3A++1+%7D%2C%0A%7B+%22name%22%3A+%22grid_char10%22%2C++%22unit%22%3A+%22alpha%22%2C++++++%22lowValue%22%3A+++0%2C++%22highValue%22%3A+++++23%2C++%22stepSize%22%3A++1+%7D%2C%0A%7B+%22name%22%3A+%22since_boot%22%2C+++%22unit%22%3A+%22minutes10%22%2C++++%22lowValue%22%3A+++0%2C++%22highValue%22%3A+++++100%2C++%22stepSize%22%3A++1+%7D%2C%0A%7B+%22name%22%3A+%22gps_aquisition%22%2C++%22unit%22%3A+%22seconds10%22%2C++%22lowValue%22%3A+++0%2C++%22highValue%22%3A+++++100%2C++%22stepSize%22%3A++1+%7D%2C&slot4MsgDefUserDefined=%7B+%22name%22%3A+%22since_boot%22%2C++++++%22unit%22%3A+%22mins%22%2C++%22lowValue%22%3A+++0%2C+%22highValue%22%3A+6000%2C++++%22stepSize%22%3A+1+%7D%2C%0A%7B+%22name%22%3A+%22GPS_aquisition%22%2C%22unit%22%3A+%22secs%22%2C%22lowValue%22%3A+++0%2C+%22highValue%22%3A+200%2C++++%22stepSize%22%3A+1+%7D%2C%0A%7B+%22name%22%3A+%22Vbus%22%2C+++%22unit%22%3A+%22V_hundreths%22%2C++%22lowValue%22%3A+++0%2C+%22highValue%22%3A+500%2C++++%22stepSize%22%3A+1+%7D%2C 
) and [WSPRTV.com site](https://wsprtv.com/?cs=KC3LBR&ch=382&band=20m&start_date=2025-10-05&end_date=2025-10-19&et_dec=et0:0,s:2_10:t100,10:t101,24:0:1,24:0:1,101:0:1,101:0:1~et0:0,s:3_61:0:1,1801:0:1,901:0:1&et_labels=Grid9,Grid10,Uptime,GPSFixAge,MaxSatsToday,FirstGPSFix,VBus&et_units=,,,s,,s,mV
)

Here are screenshots of how thats configured on WSPRTV (note, what I call Extended Telemetry slots 1, 2 and 3 are considered slots 2,3 and 4 on WSPRTV)


![1](https://github.com/user-attachments/assets/449dafcb-323b-4927-90f0-86d32853df7f)
![2](https://github.com/user-attachments/assets/ffe4dfa4-80d5-4c31-84c6-13dea351d953)

And here are screenshots of its configuration on Traquito: (note, on this site what I call Extended Telemetry slots 1, 2 and 3 are considered slots 3,4 and 5 on Traquito)

![11](https://github.com/user-attachments/assets/43aa3632-fe21-4a12-bab3-9c242887bc02)
![22](https://github.com/user-attachments/assets/1694625c-d01e-415f-92a8-bfe5f6266478)

the raw text from those last two slides, to easy copy/paste, is here:

```
{ "name": "grid_char7",   "unit": "digit",   "lowValue":   0,    "highValue": 9,    "stepSize": 1   },
{ "name": "grid_char8",   "unit": "digit",    "lowValue":   0,    "highValue":    9,    "stepSize":  1 },
{ "name": "grid_char9",   "unit": "alpha",      "lowValue":   0,    "highValue":   23,    "stepSize":  1 },
{ "name": "grid_char10",  "unit": "alpha",      "lowValue":   0,  "highValue":     23,  "stepSize":  1 },
{ "name": "since_boot",   "unit": "minutes10",    "lowValue":   0,  "highValue":     100,  "stepSize":  1 },
{ "name": "gps_aquisition",  "unit": "seconds10",  "lowValue":   0,  "highValue":     100,  "stepSize":  1 },

{ "name": "since_boot",      "unit": "mins",  "lowValue":   0, "highValue": 6000,    "stepSize": 1 },
{ "name": "GPS_aquisition","unit": "secs","lowValue":   0, "highValue": 200,    "stepSize": 1 },
{ "name": "Vbus",   "unit": "V_hundreths",  "lowValue":   0, "highValue": 500,    "stepSize": 1 },
```

If you are using [TWITS](https://github.com/EngineerGuy314/TWITS) to upload position and telemetry to Sondehub, the contents of the config file (twits_ET_CONFIG_ch_382.txt) would be

```
#slot 3 (ET type 5)
grid7,Count,0,9,1,3
grid8,Count,0,9,1,3
grid8,Count,0,23,1,3
grid10,Count,0,23,1,3
sinceBoot10,Count,0,100,1,3
GPS_aqui_10,Count,0,100,1,3

#slot 4 (ET type 8)
mins_since_boot,Count,0,6000,1,4
GPS_aqu_secs,Count,0,200,1,4
vbus,Count,0,500,1,4

#slot 5


############################################################################################################################################################
# DO NOT CHANGE ANYTHING BELOW HERE #
############################################################################################################################################################
<EOF><SL3><SL4><SL5><END>

```



---

## Schematics

![schema](https://github.com/user-attachments/assets/8742da61-1c95-4ad9-a791-504d23177f69)

As a PDF file:

[JAWBONE schematics as PDF.pdf](https://github.com/user-attachments/files/23727183/JAWBONE.schematics.as.PDF.pdf)


---

## Pictures


![preview_wUSB](https://github.com/user-attachments/assets/63fc6521-f56e-48cd-87cf-595d7665150d)


Newest version includes a break-away USB-C connector

![cropped](https://github.com/user-attachments/assets/1634a393-9cd7-44b2-ae49-e06fbff43f96)

This picture shows the attachment of a 46mm monopole for GPS receive antenna. The 3 solar panels are isolated from each other with LM66100 diodes on the smaller PCB. Project and Gerber/BOM for the diode board are also in the /PCB folder

![jawbone2](https://github.com/user-attachments/assets/ed678b95-3c00-4b11-80e7-84f773b43f7f)

![2nd](https://github.com/user-attachments/assets/2ccb4943-0c79-4cc4-aff8-d752e6eaba5b)

The 2nd JAWBONE before flight, glued underneath a single horizontal solar panel. Because of the onboard voltage booster it can easily run on 4 cells.

---

## Making Hydrogen

Hydrogen is more buoyant than helium, and supposedly does not diffuse through plastic as readily. It is not always easy to buy hydrogen, and you will end up paying a lot.

I did have one successful launch where I made the hydrogen from a lye, water and aluminum reaction. Very dangerous, not recommended. Also, even though I waited for the reaction chamber to cool off before releasing the hydrogen, it still contained a lot of water vapor. My reaction chamber was an old propane tank with some plumbing bits that contained the dry lye and aluminum pellets. I then removed all the air with a vacuum pump before injecting water. I don't know what temperature and pressure was reached before things cooled down, but I do not recommend or condone such an experiment.

![reactor](https://github.com/user-attachments/assets/22e53783-7b60-4d3f-a99d-952dbabce75f)


A much safer option is a PEMS cell that produces hydrogen from distilled water. My first setup was a "50ml" cell that could produce enough hydrogen for a launch in about 14 hours.

![Photo Aug 02 2025, 7 00 45 PM](https://github.com/user-attachments/assets/4062c89c-59b0-44fd-b842-e486b32bcfe4)

My current setup uses a much larger 300ml cell that prepares a balloon for launch in about 3.5 hours.

![300ml](https://github.com/user-attachments/assets/d094d270-a91f-4cfc-894b-621ac249b716)




---

## Ordering PCBs

The PCB folder has the EasyEDA project file for the board, although its not needed to place an order. You just need the Gerber, BOM and PickAndPlace files.

The Traquito website has an excellent [tutorial](https://traquito.github.io/faq/jlcpcb/) on ordering boards from JLC-PCB. As of October 2025, with tax, tariff and shipping to the US, the cost per board is about $28 USD, assuming you order the minimum quantity of 5 pieces.

The main things to keep in mind when ordering: choose a PCB thickness of 0.8mm, enable any coupons they give you, and for Product description use the dropdown for "Research\Education\DIY\Entertainment" and then select "DIY - HS Code 902300". Otherwise the process is pretty intuitive.


---

## Useful Links


tracking resources:

[TRAQUITO](https://traquito.github.io/search/spots/dashboard)

[WSPRTV](wsprtv.com)

[TWITS](https://github.com/EngineerGuy314/TWITS)

[Traquito Guide to ordering PCBS](https://traquito.github.io/faq/jlcpcb/)

For checking channel availability:

[https://wsprtv.com/tools/channel_map.html](https://wsprtv.com/tools/channel_map.html) 

[https://traquito.github.io/channelmap/](https://traquito.github.io/channelmap/)

For reserving channels:

[https://wsprtv.com/tools/channel_map.html](https://wsprtv.com/tools/channel_map.html) 

[https://traquito.github.io/channelmap/](https://traquito.github.io/channelmap/). 

U4B Telemetry Protocol and Channel system reference:

[U4BProtocol](https://github.com/knormoyle/U4BProtocol) 

Extremely helpful forum for all things pico balloon:

[groups.io/picoballoon](https://groups.io/g/picoballoon/) 


---

## Special Features

There is a verbosity setting in the user-config menu, if set to a number between 1 and 9 it will show diagnostic and status information if you are connected to via the USB serial port during operation. 

"Optional Debug" is a similar but more fine tuned method of seeing certain information. Enabling the 2nd bit causes a small subset of debug messages. Setting the 1st bit (ie setting Option-Debug equal to any odd number) will dump the raw data messages from the GPS module.

The "Frequency output" mode in the user setup menu can be used to enable the Mi5351 module and output a fixed frequency, like a carrier wave. Good for testing antennas and measuring power consumption.

The tracker can read/write to devices over I2C. A bare template/example for this exists in main.c, but can't be utilized unless the program is customized and recompiled. 

---



## Acknowledgements

I owe a great big thank you to Roman Piksaykin (https://github.com/RPiks/). The original version of my pico-WSPRer tracker was 90% the code from his project. Nearly everything has been changed since then, but some of the programming and structures are still directly descended from RPiks.

I also received tremendous assistance from Kazu AG6NS. He allowed me to use his https://github.com/kaduhi/pico-fractional-pll library in previous versions of my tracker, and although its no longer used in JAWBONE, there are still trackers afloat that have been broadcasting with his brilliant code for many months! Also, part of the core of my PCB design is taken from his work on https://github.com/kaduhi/sf-hab_rp2040_picoballoon_tracker_pcb_gen1

And thank you to Hans Summer, whose I2C and PLL routines I used from https://www.qrp-labs.com/images/uarduino/uard_demo.ino

---

## Disclaimers

This project transmits on amateur ham radio bands: you must have an appropriate amateur radio license to do so legally. Also, the MS53513 theoretically generates a square wave, which theoretically has an infinite number of high order harmonics. However, it is not particularly efficient at generating very high RF energy, and uses no amplifier. Furthermore, the dipole transmission antenna is trimmed to be resonant at your desired band and does not do a very good job at radiating anything else. During testing the amount of RF energy actually emitted outside of the passband was well within limits. You are encouraged to perform your own testing and utilize additional filtering on the RF output as needed to meet your local regulations.



