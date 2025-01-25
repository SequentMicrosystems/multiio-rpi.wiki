## General Description

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/14733a34-060f-4d9e-8cb0-75a5a86d5e8e)

The Multi-IO Card is a complex HAT which brings to Raspberry Pi a rich set of analog and digital inputs
and outputs, two serial ports, two RTD inputs, an H-Bridge motor driver, two relays and two servo ports
for robotic applications. Six programmable LED’s can be associated with any input or output and
triggered on a programmable signal threshold. The card is compatible with all Raspberry Pi versions
from Zero to 5.

Pluggable connectors make the card easy to use. Loads of up to 8A and 24V can be switched by the
relays. Status LEDs show when relays are on or off. A LED also shows when power is applied to the
board. A pushbutton permits the user to issue any general command to Raspberry Pi or to shut it down.

Two 3-Wire RTD ports using 24-bit A/D converters can be used for precise temperature measurements.

The RS485 port can communicate with other industrial equipment using the MODBUS protocol. It can be
driven either by the local processor or directly from Raspberry Pi. An RS232 transceiver is also connected
to one of Raspberry Pi’s USARTS.

Mechanically, the Multi-IO Card adheres to the Sequent Microsystems Modular Industrial format. It can
be installed in the free 3D printable stackable enclosure. All the cards in this format have the same
mechanical specifications.


## Features

- Multi-IO 8-Layer Stackable HAT for Raspberry Pi
- Uses only I2C port, works with all Raspberry Pi versions from Zero to 5
- Wide range 10-30V power supply provides also 5V/3A to Raspberry Pi
- Two opto-isolated or four common ground digital inputs
- Two 3-wire RTD ports with 24 bit delta-sigma A/D converters
- Two 0-10V analog inputs 200 sps
- Two 4-20mA analog inputs 200 sps
- Two 0-10V analog outputs
- Two 4-20mA analog outputs
- Two 5A/24V relays with normal-open contacts and status LEDs
- Two communication ports: RS485/Modbus and RS
- H-Bridge PWM Motor Driver
- Two servo control ports
- Nine Status LEDs (six general purpose)
- On-board push-button
- Hardware watchdog
- Real Time Clock with battery backup
- Pluggable Connectors
- Stand-alone operation (No Raspberry Pi) using RS485/MODBUS
- On-board 5V/2.5A step-down power supply for Raspberry Pi
- Eight layer stackable for IO expansion
- Command Line Driver, Python Library, Node-Red nodes

All inputs and output use pluggable connectors which permit easy wiring access when multiple cards are
stacked. Up to eight Multi-IO Cards can be stacked on top of one Raspberry Pi. The cards share a serial
I2C bus using only two of the Raspberry Pi's GPIO pins to manage all eight cards. This feature leaves the
remaining 24 GPIOs available for the user.

The six general purpose LED's can be associated with the analog inputs or other controlled processes. An
on-board push button can be programmed to cut inputs, override outputs or shut down the Raspberry
Pi


## What's In Your Kit

1. Multi-IO HAT for Raspberry Pi

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/08b6b409-d4d1-4e30-b8d8-14bedeae3379)

2. Mounting hardware
    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/5048f2c4-92c4-451d-b240-7efc1d6d0dd2)


3. All the required female mating connectors.

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/89f4f014-bf50-42bb-99cd-3c8a53d5dd07)


## Quick Start-UP Guide

1. Plug your Building Automation Card on top of your Raspberry Pi and power up the system.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/multiio-rpi.git
cd multiio-rpi
sudo make install
```

Run the program
```bash
multiio
```

> The program will respond with a list of available commands.

## Board Layout

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/820b9f19-3580-4561-a420-7eecd8696ff9)

## Hardware Watchdog

The Multi-IO Card contains a built-in hardware watchdog which will guarantee that your mission-critical
project will continue running even if Raspberry Pi software hangs up. After power up the watchdog is
disabled, and becomes active after it receives the first reset.

The default timeout is 120 seconds. Once activated, if it does not receive a reset from Raspberry Pi
within 2 minutes, the watchdog cuts the power and restores it after 10 seconds.


Raspberry Pi needs to issue a reset command on the I2C port before the timer on the watchdog expires.
The timer period after power up and the active timer period can be set from the command line. The
number of resets is stored in flash and can be accessed or cleared from the command line. All the
watchdog commands are described by the online help function

## Display Leds

Nine LEDs on the bottom edge of the board show you the status of the inputs and outputs. The leftmost
LED shows when the power is connected to the board.

The six middle LEDs are general purpose. They can be connected in software to show the status of any
input or output. They can also be programmed to light at a certain input or output level. For example,
you can learn how to turn on a LED when a temperature reaches a threshold. You can also blink a led
slower when a temperature is relatively low, and faster as it approaches a preset limit.

The two rightmost LEDs are routed to the corresponding relays and show when the relay coil is
activated. A LED is lit when the corresponding relay is energized. The General Purpose Pushbutton PB1 is
connected to pin 37 of the Raspberry Pi GPIO connector (GPIO26).

## Rs-485 Communication

The Multi-IO Card contains a standard RS485 transceiver which can be accessed both by the local
processor and by Raspberry Pi. The desired configuration is set on configuration connector J2.

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/edc73c2e-bf0d-4c81-9ecf-eb938a3cae16)

The right-most jumper labeled TERM will shunt the A and B RS485 lines with a 120 ohms resistor. Install
this jumper if the Multi-IO Card is the last one on your RS485 chain.

The next two jumpers labeled RX and TX are routing the RS485 port directly to Raspberry Pi. In this
configuration the Multi-IO Card is a passive bridge which implements only the hardware levels required


by the RS485 protocol. To use this configuration, you need to tell the local processor to release control
of the RS485 bus:

```bash
multiio 0 cfg485wr 0 0 0 0 0
```
In order to use the card as a passive RS485 transceiver you need to enable the Raspberry serial port:
```bash
sudo raspi-config
```
Select Interface options:

![screen 1](https://github.com/user-attachments/assets/69d8a621-e60f-4acd-8482-fd94228520d9)

Select Serial port:

![screen 2](https://github.com/user-attachments/assets/87da07ac-b2d7-4d2d-8f04-8abfed757b67)

Disable ssh over serial:

![screen 3](https://github.com/user-attachments/assets/0a8b19fb-7177-439e-867e-0bbf380bae6b)

Enable the port:

![screen 4](https://github.com/user-attachments/assets/d6dfe32c-eaf9-46c3-bd9a-f330315f84b4)

Save

![screen 5](https://github.com/user-attachments/assets/fd55b6e2-db58-4911-8cde-8824b713de55)

Now you can access it as ```dev/ttyAMA0``` under Python, Node-RED serial node, or any preferred language.

If jumpers are removed, the card operates as MODBUS slave and implements the MODBUS RTU
protocol. Any MODBUS master can access all the card's inputs and set all the outputs using standard
MODBUS commands. A detailed list of commands implemented can be found on GitHub:

https://github.com/SequentMicrosystems/megabas-rpi/blob/master/Modbus.md

In both configurations the local processor needs to be programmed to release (jumpers installed) or
control (jumpers removed) the RS485 signals. See the command line online help for further information.

## RS-232 Communication

The RS232 communication can be done only with the additional serial port of the Raspberry Pi. The transceiver is connected to the Raspberry GPIO12 and GPIO13 which can be configured as a serial port only for Raspberry 4 and 5 by adding the following lines to the ```/boot/config.txt``` file.
Open a terminal and edit the file:
```bash
sudo nano /boot/config.txt
```
Search for the lines where the serial port is enabled and add the following lines so the section will look like this:

```bash
[all]
enable_uart=1
dtoverlay=pi3-miniuart-bt
dtoverlay=uart5
dtoverlay=uart4
dtoverlay=uart3
dtoverlay=uart2
```
Save the file ```CTRL+O```, exit ```CTRL+X``` and restart the Pi ```sudo reboot```.

Place a jumper on the "RXEN" header:

![Enable 232](https://github.com/user-attachments/assets/90cf816a-ce76-4f6a-9240-f9454e8a2fc9)

Use RS232 port on the Raspberry as ```dev/ttyAMA4```


## Stack Level Settings

Up to eight Multi-IO Cards can be installed on top of one Raspberry Pi. The card is controlled by
Raspberry Pi using only the I2C interface. The card occupies the address space 0x06 - 0x0d. The local
address can be configured using the three left positions of the J2 jumper block. A maximum stack of
eight cards requires a total of 12 jumpers. Cards can be installed on Raspberry Pi in any order.

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/5a607db6-e02e-4b55-9d04-8ca331613ebc)

| Stack Level | JMP/SW ID 2/1/0 | I2C Address |
| --- | --- | --- |
| 0 | OFF/OFF/OFF | 0x06 |
| 1 | OFF/OFF/ON  | 0x07 |
| 2 | OFF/ON/OFF | 0x08 |
| 3 | OFF/ON/ON  | 0x09 |
| 4 | ON/OFF/OFF | 0x0a |
| 5 | ON/OFF/ON  | 0x0b |
| 6 | ON/ON/OFF | 0x0c |
| 7 | ON/ON/ON  | 0x0d |


To find out the stack level of all the cards installed in your system run the command line with the “-list”
option.


## Power Requirements

The Multi-IO Card requires an external 24VDC-regulated power supply. Power is supplied to the board
through a 2-pin pluggable connector located in the upper right corner of the board. When power is
applied to the board, the power led is flashing to indicate normal operation. The top pin is the positive.
An on-board 2.5A fuse protects your power supply and wires from accidental shorts. The fuse is not
resettable. The board is not protected if reverse polarity power is applied.

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/9d162c3a-4549-49f5-a611-c63ffb8a2271)

A local regulator supplies up to 3A/5V power to Raspberry Pi, and a 3.3V regulator powers the digital
circuits. Another local regulator supplied 4V power to the RTD inputs.

If multiple Multi-IO Cards are stacked on top of each other, we recommend using a single 24VDC power
supply to power all the cards. The user must split the cable and run the wires to each card.


## Digital Inputs Configuration

Optically isolated digital inputs can be configured as 4 inputs with common ground or 2 isolated inputs.
Four 3-pin jumpers in the upper left corner of the board are provided to change the digital inputs
configuration. All four jumpers have to be installed in the same position (all left or all right)

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/41cd6fc8-67a1-4ede-9561-f4163dfdeaa1)

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/a9006369-9add-4207-970e-ba8fa9615718)

> Jumpers installed to the left side, two isolated inputs

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/1217b743-e567-427d-9968-17004e05bd8f)

> Jumpers installed to the right side, four inputs with common ground


## Rtd Inputs

Two RTD Inputs using 24-bit delta sigma operational amplifiers can be used for precision temperature
reading with 3-wire PT100 probes. The inputs share a 2-level 3-pin pluggable connector. Wire the PT
probes as shown on the card’s silkscreen:

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/d8b97ef6-acb2-47c4-bea8-e07e4c89927c)


## Analog Inputs

Two 4-20mA inputs and two 0-10V inputs share a 7-pin 3.5mm pitch pluggable connector.

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/100e34fc-3621-483a-9fc7-60c31fddfc17)


## Analog Outputs

Two 0-10V and two 4-20mA analog outputs share two 3-pin pluggable connectors in the lower right
corner of the board:

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/570dcdc2-3080-4d05-9c01-1dae29a54935)


## Gpio Connector

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/e1096bee-a930-4fe5-b6f5-5e9855a31bdd)

The Multi-IO Card uses only the I2C port to communicate with Raspberry Pi. In addition to the two I2C
pins, the following GPIO pins can be used if needed:

TXD0/RXD0 (pins 8 and 10) are routed to the RS485 transceiver through jumpers. Set the jumpers ON to
drive the RS485 port from Raspberry Pi.

GPIO12/GPIO13 (pins 32 and 33) are routed to the RS232 transceiver. Pin 33 (RX) is routed through a
jumper. Set the jumper on to drive the RS485 port from Raspberry Pi.

GPIO26 is designed as an interrupt and is routed to the local processor. You can set the pin in software
to trigger an interrupt when a specified condition of the Multi-IO Card inputs occurs.


## Mechanical Specifications

Mechanically, the Multi-IO Card adheres to the Sequent Microsystems Modular Industrial format. It can
be installed in the free 3D printable stackable enclosure. All the cards in this format have the same
mechanical specifications.

![image](https://github.com/SequentMicrosystems/multiio-rpi/assets/63238534/babc6b2d-9611-46c3-9be8-1db0b34e2de7)


## Analog Inputs/Outputs Calibration

All the analog inputs and outputs are calibrated at the factory, but firmware commands permit the user
to re-calibrate the board, or to calibrate it to better precision. All inputs and outputs are calibrated in
two points. Select the two points as close to possible to the two ends of scale. To calibrate the inputs,
the user must provide analog signals. (Example: to calibrate 4-20mA inputs, the user must provide a
4mA and 20mA current source). To calibrate the outputs, the user must issue a command to set the
output to a desired value, measure the result and issue the calibration command to store the value.

The values are stored in flash and the input curve is assumed to be linear. If a mistake is made during
calibration by typing the wrong command, a RESET command can be used to reset all the channels in the
corresponding group to factory values. After RESET the calibration can be restarted.

The board can be calibrated without a source of analog signals, by calibrating first the outputs and then
routing the calibrated outputs to corresponding inputs. The following commands are available for
calibration:

#### Calibrate 0-10V Inputs:
```bash
multi-io <id> uincal <value>
```

#### Reset Calibration Of 0-10V Inputs:
```bash
multiio <id> uncalrst
```

#### Calibrate 4-20mA Inputs:
```bash
multiio <id> iincal <value>
```

#### Reset Calibration Of 4-20mA Inputs:
```bash
multiio <id> iincalrst
```

#### Calibrate 0-10V Outputs:
```bash
multiio <id> uoutcal <value>
```

#### Reset Calibration Of 0-10V Outputs:
```bash
multiio <id> uoutcalrst
```

#### Calibrate 4-20mA Outputs:
```bash
multiio <id> ioutcal <value>
```

#### Reset Calibration Of 4-20mA Inputs:
```bash
multiio <id> ioutcalrst
```


## Software Setup

1. Have your Raspberry Pi ready with the [latest OS](https://www.raspberrypi.com/software/).

2. Enable I2C communication:
```bash
sudo raspi-config
```

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4b93204a-8db0-468b-a18e-b60b4f5c4a14)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/affc465d-70b1-48da-9c72-4738f5d4d634)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/e6b73bcf-a14a-4588-b693-0d00064c00dd)

3. Install the multiio software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/multiio-rpi.git
cd multiio-rpi
sudo make install
```

4. Run the software:
```bash
multiio
```
> The program will respond with a list of available commands.

- Run `multiio -h` for online help.

- After installing the software, you can update it to the latest version with the commands:
```bash
cd ~/multiio-rpi
git pull
sudo make install
```