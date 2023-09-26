# Daisy Driver 2.0

Firmware for the Daisy Driver 2.0, a controller for a robotic actuator.

## App Layout

- daisyDriver.ino - start() and loop()
- application.*  - the main application.
- CANBus.* - CANBus hardware layer wrapper.
- CANParser.h - Tool for reading/writing valid CAN packets.
- config.h - main configuration file
- led.* - LED light wrapper.
- memory.* - EEPROM wrapper.
- motor.h - TMC2130 stepper driver wrapper.
- pins.h - hardware definition from Daisy Driver.
- sensor.h - IPS2200 wrapper.
- serial.h - USB wrapper.

## Main application

- send/receive USB messages in GCODE.
- control at least 6 actuators through a GCODE serial interface.

## LED wrapper

The LED wrapper remembers the last color set and uses analogWrite() to set the PWM of the RGB components of the LED.

## 2023-09-26
I think application should be a base class for server.* and client.*
I want an interrupt on the CANBus receive event to quickly remove messages from the inbox and move them to a larger queue.

## Other notes

### CANbus messages to everyone + the very small inbox
The CAN receive inbox is three messages long.  Therefor reading it has to be super fast.  One way would be an interrupt when messages arrive.

Currently the interrupt causes the board to hang.  (https://community.st.com/t5/stm32-mcus-products/stm32f405-can-rx-interrupt-halts/m-p/592491)
In the mean time I put in a delay every time a client receives a message "to all".  (10ms * client node id) seems to work pretty well.