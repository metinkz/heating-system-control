# Heating System Control with HMI State Visualization

A heating system control project developed in **Siemens TIA Portal V17** as part of a PLC course.
The system maintains oven temperature within **250–300 °C** and provides clear text-based and graphical status feedback via an HMI.

## System Overview
- Controls a heating process using a gas valve and heater output
- Temperature is measured via simulated PT100 analog input
- Heater operation depends on gas flow and temperature conditions

## Control Logic
- Gas valve is controlled via HMI open/close commands using latch logic
- Timed gas flow sequence before heater activation
- Heater is enabled only under valid operating conditions
- Heater is disabled when temperature exceeds limits or gas flow stops

## HMI Visualization
- Valve control buttons
- Numeric temperature display
- Text-based system state indication
- Graphical indicators for valve, heater, and oven states

## Tools & Technologies
- Siemens TIA Portal V17
- Siemens WinCC Advanced

## What I Learned
- Processing and scaling analog temperature signals
- Designing safe heater control logic
- Implementing system state indicators in HMI
- Mapping PLC states to graphical visualization

## Possible Improvements
- PID-based temperature control
- Alarm handling and temperature trends
