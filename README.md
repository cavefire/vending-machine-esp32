# Vending Machine Electronics & Firmware

This repository contains a PCB design and firmware for the modular vending machine from Martin over on MakerWorld: https://makerworld.com/models/2380835-full-size-modular-vending-machine

![3D Render of Rev A](assets/RevA_3D.png)

## Early development!

This project is currently in early development. The hardware design is now in the first Revision (Rev A) and has not yet been fabricated. The firmware not quite ready for publishing either, but the basic structure is in place.

## Hardware Features

- WS2812B LEDs for shelf and machine lighting
- Separate I2C buses for shelf displays (so even displays with fixed addresses can be used)
- Coin acceptor support (counting the pulses for the coin mechanism)
- 4x4 matrix keypad for user input (shelf selection, maintenance menu)
- Relay for Solenoid control for the door lock
- 2x Tamper switch connections for security (e.g. for the door / bottom of the device)
- NFC reader support (PN532 over I2C) for custom cards or key fobs
- 12V to 5V DC-DC converter on board, so only a single 12V power supply is needed.
- Generic stepper motor driver connections

## Concept

Due to the modular nature of the machine, the design is split into a Master controller and one or multiple Slave modules, which are connected.

Each Slave module can control up to 4 motors and display price information on OLED screens (one per motor) instead of physical price tags.
The master module handles the user interface (coin acceptor, keypad, main display, solenoid for door lock) and coordinates the slaves.

Since most PCB manufacturers have a minimum order quantity of 3-5 boards, I decided to design the master and slave as one combined board. This means, the master board can also be used as a slave for up to 4 motors, so 3 PCBs are enough to build the complete example machine (4x3 = 12 shelves).

Since the modules communicate over I2C, you could in theory add over 100 slaves (equals 400 shelves), which should be more than enough.
