# Laser_Security
Laser Security System using LDR and 555 Timer that detects intrusion by interruption of a laser beam and activates a buzzer and LED alarm.

## Overview
This project presents a Laser Security Alarm System designed using an LDR (Light Dependent Resistor), LM358 comparator, and 555 Timer IC. The system detects intrusions when a laser beam directed at the LDR is interrupted, triggering an alarm through a buzzer and LED.

## Objective
The objective of this project is to design a simple and low-cost electronic security system that can detect unauthorized entry and alert the user immediately.

## Components Used
- LDR (Light Dependent Resistor)
- 555 Timer IC (NE555)
- LM358 Comparator IC
- Resistors
- Capacitor
- Potentiometer (10K)
- 7805 Voltage Regulator
- LED
- Buzzer
- 9V Power Supply
- Breadboard and connecting wires

## Working Principle
The system works on the principle of light detection using an LDR. A laser beam is continuously focused on the LDR sensor. When the beam reaches the LDR, the circuit remains inactive.

When an object or person interrupts the laser beam:
- The resistance of the LDR changes
- The comparator detects the voltage difference
- The comparator output triggers the 555 timer

The 555 timer is configured in monostable mode. Once triggered, it activates the buzzer and LED for a certain time duration determined by the resistor and capacitor values.

The time delay of the alarm is calculated using the formula:

T = 1.1 × R × C

Where:
- T = Time period (seconds)
- R = Resistance (ohms)
- C = Capacitance (farads)

## Applications
- Home security systems
- Bank locker security
- Museum artifact protection
- Restricted area monitoring

## Advantages
- Low cost and simple design
- High sensitivity
- Easy to implement
- Compact and reliable

## Conclusion
The laser security system effectively detects intrusion by monitoring interruptions in the laser beam. The system demonstrates how basic electronic components like LDR sensors and 555 timer ICs can be used to build practical security applications.

## Future Scope
- Integration with GSM or IoT for remote alerts
- Using multiple laser sensors for wider coverage
- Solar power based operation
- Adding camera or biometric security features
