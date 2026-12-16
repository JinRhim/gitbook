---
description: In progress...
---

# 48V LLC Converter



{% file src="../.gitbook/assets/6-AXIS Server Rack.pdf" %}

**Power: AC to 48V**

* 110V AC input with fuse, EMI filter and bridge rectifier
* UCC28180 PFC boost stage that makes a 390V DC bus
* UCC256403 LLC resonant converter that steps 390V down to 48V (about 300W), with UCC24624 synchronous rectification

**Power distribution**

* Buck converters for 5.1V at 20A, 12V at 6A
* LM5156H boost from 48V to 80V at 6A for the motor bus

**Communications**

* Isolated full-duplex RS-485, CAN FD and USB-C 2.0
* 100BASE-TX Ethernet and 10BASE-T1S single-pair Ethernet (LAN8650)

**Controller and backplane**

* STM32G474 master MCU that runs all the communication links
* Six axis edge connectors, STO12, reset, CAN and SPI
* 3 bit address

