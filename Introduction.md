# 1 Introduction
## 1.1 Motor Control Shield Overview
The Motor Control Shield adds powerful motor control to the Arduino projects. The shield can be controlled
with the general logic IO-Ports of a microcontroller. Either an Arduino Uno R3 or the XMC1100 Boot Kit from
Infineon can be used as the master.
On board of the Motor Control Shield are two BTN8982TA NovalithIC(TM). Each is featuring one P-channel high
side MOSFET and one N-channel low side MOSFET with an integrated driver IC in one package. Due to the Pchannel
high side switch a charge pump is not needed.
The BTN8982TA half-bridge is easy to control by applying logic level signals to the IN and INH pin. When
applying a PWM to the IN pin the current provided to the motor can be controlled with the duty cycle of the
PWM. With an external resistor connected between the SR pin and GND the slew rate of the power switches can
be adjusted.
The Motor Control Shield can be easily connected to any Arduino board or the XMC1100 Boot Kit via headers.

## 1.2 Key Features
The Motor Control Shield has the following features:
- An Arduino Uno R3, XMC1100 Boot Kit, or similar board connected to the shield can control the two halfbridges
via the general IO pins.
    - Brushed DC Motor Control up to 250 W continuous load
    - 8 – 18 V nominal input voltage (max. 6 – 40 V)
- Average motor current 30 A restricted due to the limited power dissipation of the PCB (BTN8982TA current limitation @ 55 A min.)
- Drives either one brushed bi-directional DC motor or two uni-directional DC motors.
- Capable of high frequency PWM, e.g. 30 kHz
- Adjustable slew rates for optimized EMI by changing external resistor
- Driver circuit with logic level inputs
- Status flag diagnosis with current sense capability
- Protection e.g. against overtemperature and overcurrent
- Reverse polarity protection with IPD90P04P4L
- Further comments:
    - To keep the costs as low as possible the pin headers and connectors are not attached to the shield. The user can solder them by himself. The pin headers are not expensive, but the through whole soldering is a not insignificant cost factor.
    - The size of the DC-link capacity (C4 in the schematics and C10 in the application circuit.) with
1000µF is for most applications oversized. It is a worst case scenario if a 500W motor is
connected to the shield. The capacity can be replaced by smaller capacities when using less
powerful motors. As described in the chapter “4.2.1 Calculation of the DC-link capacitor and Pifilter”,
equation 4.9 in the BTN8960 /62 /80 /82 High Current PN Half Bridge NovalithICTM
Application Note (Rev. 0.4, 2015-07-02) should be used to calculate the value of the DC-link
capacity. 

## 1.3 Blockdiagram of a bi-directional Motor Control
As a starting point for the Motor Control Shield, the application block diagram shown in Figure 3 was used. For
simplicity reasons the conductivity L1 was removed in the Shield schematics. In the application block diagram
the INH pins of both half-bridges are connected to one IO-port of the microcontroller. To be more flexible in the
usage of the Motor Control Shield each INH of the two half-bridges is connected to a separate IO pin. 