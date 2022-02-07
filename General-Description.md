The Probe is a space probe designed to carry a payload for the Brazilian Satellite Olimpic (OBSAT). The High-altitude balloon is expected to attain about 30 km above sea level.

The Probe consists of a structure, five boards stacked (CDH, OBC, EPS, and RAS), and a payload.

All the boards and the structure were developed by the Zenith Aerospace team. The payload is essentially the CubeSats and CanSats developed in the competition.

![System Diagram](https://github.com/zenitheesc/Probe/blob/main/Images/General-System.jpg)

## Structure

## Command and Data Handling (CDH)

The Command and Data Handling module is responsible for the coordination of the system through CAN communication, managing the data flow between subsystems and the ground station.

This subsystem collects all relevant information about the system and packs the data into data frames, transmits telemetry back to Earth through LoRa and FSK modulation and, stores it on a non-volatile memory (SD card and flash memory).

It has two radios: a 100 mW radio and a 2 W radio. The switch between radios and modulations is controlled by the STM32 microcontroller in the board.

The tasks assigned to this subsystem are managed by the microcontroller with FreeRTOS.

## Electrical Power System (EPS)

The Electrical Power System is divided into two boards: **London**, which is responsible for the charging of the batteries, current and voltage monitoring, and providing energy to the other subsystems with the appropriated voltage, and **Ribatski**, which is responsible for holding the batteries and the active temperature control of the batteries.

The batteries are monitored by an SoC Monitor chip and their temperatures are measured by a thermistor interface, which controls a MOSFET through PWM.

The EPS contains current and voltage monitors to provide information about the power budget of the system. In this design, the EPS system doesn't contain a microcontroller and the information is managed through I²C by the RAS's microcontroller.

## On-Board Computer (OBC)

The On-Board Computer is responsible for the image acquisition of the system and also as an HTTP endpoint for OBSAT participants.

This subsystem collects images periodically of the flight and receives OBSAT participants' packages through an HTTP endpoint. Those packages are stored in an SD card and also sent to the CDH subsystem through CAN communication.

The module is managed by a Raspberry Pi Zero through a service framework, the [frameworkd](https://github.com/zenitheesc/frameworkd).

## Remote Acquisition System (RAS)

The Remote Acquisition System is responsible for the independent instrumentation of the probe. This subsystem collects ambient information during the flight to ease the confection of a flight datalog. 

It collects temperature, humidity, pressure, TVOC, CO², acceleration, and magnetic field information. All this data is managed by an STM32 microcontroller and the information is stored in an independent non-volatile memory (SD card and flash memory) in the board. This data is also sent to the CDH subsystem through CAN communication.

The tasks assigned to this subsystem are managed by the microcontroller with FreeRTOS.
