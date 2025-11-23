# JAWBONE tracker

## Table of Contents
1. [Overview](#overview)
2. [What does "JAWBONE" mean](#what-does-jawbone-mean)
3. [Pros/Cons vs other trackers](#pros-and-cons)
4. [Power requirements](#power-requirements)
5. [Quick Start instructions](#quick-start-instructions)
6. [Compiling it yourself](#compiling-it-yourself)
7. [What is "basic" telemetry](#what-is-basic-telemetry)
8. [How to pick a "channel"](#how-to-pick-a-channel)
9. [Extended Telemetry overview](#extended-telemetry-overview)
10. [Extended Telemetry specifics](#extended-telemetry-specifics)
11. [Schematics](#schematics)
12. [Pictures](#pictures)
13. [Flight examples](#flight-examples)
14. [Making Hydrogen](#making-hydrogen)
15. [Acknowledegements](acknowledegements)
15. [Disclaimers](#disclaimers)

---

## Overview
JAWBONE is software and a custom PCB design for a RP2040 based WSPR Beacon intended for tracking high altitude superpressure balloons (aka Pico Balloons).

![jawbone2_sm](https://github.com/user-attachments/assets/c1663f92-b4f8-40fe-bd49-b7e795158772)


This is an evolution of my  [pico-WSPRer](https://github.com/EngineerGuy314/pico-WSPRer) project. It is very similar except JAWBONE uses a MS5351 clock generator chip to generate RF instead of abusing the RP2040's internal PLL oscillator. Also, this project is only intended to be used with a custom PCB, there is no longer an option to assemble it from a RaspberryPi Pico and external components (it is probably still possible, but not tested or documented).

---

## What does "JAWBONE" mean
JAWBONE is an acronym for **Just Another WSPR Beacon of Noisy Electronics**. The fact that the PCB kinda sorta has a jawbone shape is actually coincidence. The acronym starts with "Just Another" because (unlike my previous tracker) this one uses a Si5351/MS5351 just like practically every other compact WSPR beacon out there.  And it's considered "Noisy Electronics" because technically the output of the xx5351 is a square wave, full of juicy harmonics. If this triggers you please read my explanation in the Disclaimer section below.

---

## Pros and Cons

**_Pros:_**
* a
* b


s




---

## Power requirements
The intended power source is solar cells. At a nominal voltage of 3.3v the current consumption is: (3.3V):
10mA (at idle) 
34mA (when GPS receiver is active)
56mA (when transmitting double ended into 70ohm)

The pin marked "5V" feeds into 3.3V ldo regulator, which feeds VBUS. VBUS is boosted if needed by a MCP1640T.

So "5V" is a universal power input, tolerant of anything between 2v and 7v. But the VBUS input can only be fed by sources between 2v and 3.3v. 


---

## Quick Start instructions
Placeholder text goes here.

---

## Compiling it yourself
Placeholder text goes here.

---

## What is "basic" telemetry
Placeholder text goes here.

---

## How to pick a "channel"
Placeholder text goes here.

---

## Extended Telemetry overview
Placeholder text goes here.

---

## Extended Telemetry specifics
Placeholder text goes here.

---

## Schematics
Placeholder text goes here.

---

## Pictures
Placeholder text goes here.

---

## Flight examples
Placeholder text goes here.

---

## Making Hydrogen
Placeholder text goes here.

---

## Acknowledegements
Placeholder text goes here.


---

## Disclaimers
Placeholder text goes here.





