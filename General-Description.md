The Probe is a space probe designed to carry a payload for the Brazilian Satellite Olimpic (OBSAT). The High-altitude balloon is expected to attain about 30 km above sea level.

The Probe consists of a structure, five boards stacked (CDH, OBC, EPS, and RAS), and a payload.

All the boards and the structure were developed by the Zenith Aerospace team. The payload is essentially the CubeSats and CanSats developed in the competition.

## Structure

## Command and Data Handling (CDH)

## Electrical Power System (EPS)

The Electrical Power System is divided into two boards: **London**, which is responsible for the charging of the batteries, current and voltage monitoring, and providing energy to the other subsystems with the appropriated voltage, and **Ribatski**, which is responsible for holding the batteries and the active temperature control of the batteries.

The batteries are monitored by an SoC Monitor chip and their temperatures are measured by a thermistor interface, which controls a MOSFET through PWM.

The EPS contains current and voltage monitors in order to provide information about the power budget of the system. In this design, the EPS system doesn't contain a microcontroller and the information is managed through I²C by the RAS's microcontroller.

## On-Board Computer (OBC)

## Remote Acquisition System (RAS)