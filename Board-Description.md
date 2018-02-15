# 2 Motor Control Shield board description
For a safe and sufficient motor control design, discrete components are needed. Some of them must be
dedicated to the motor application and some to the NovalithIC™.
Figure 4, Figure 5 and Figure 6 show the schematics plus the corresponding layout of the Motor Control Shield.
Due to the possibility of using the Shield with loads which can draw a current of up to 55 A the connectors Vbat,
GND, OUT1 and OUT2 are designed as solid 4mm through whole connectors. This provides the possibility to
connect plugs which are capable of such high currents. Nevertheless the thermal performance of the Shield
itself limits the possible current which should be applied to the Motor Control Shield to 30 A. To reach the best
performance in terms of parasitic inductance and EMC a GND plane, with maximal size was designed.

## 2.1 Schematics
In Figure 4 the schematics of the Motor Control Shield is shown. The schematics are based on the application
circuit in the [BTN8982TA Data Sheet](http://www.infineon.com/dgdl/Infineon-BTS8982TA-DS-v01_00-en.pdf?fileId=db3a30433fa9412f013fbe32289b7c17&sd=t)

## 2.2 Layout
Figure 5 and Figure 6 show the layout of the Motor Control Shield. The layout follows the design rules in the
BTN8960 /62 /80 /82 High Current PN Half Bridge NovalithICTM Application Note (also see Chapter 2.3).

## 2.3 Important design and layout rules
The basis for the following design and layout recommendations is the parasitic inductance of electrical wires
and design guidelines as described in Chapter three and four of the Application Note BTN8960 /62 /80 /82 High
Current PN Half Bridge NovalithICTM (Rev. 0.4, 2015-07-02).
- C4, so called DC-link capacitor: This electrolytic capacitor is required to keep the voltage ripple at the Vs-pin
of the NovalithIC™ low during switching operation (the applied measurement procedure for the supply
voltage is described in Chapter 3.1 of the Application Note). It is strongly recommended that the voltage
ripple at the NovalithIC™ Vs-pin to the GND-pin is kept below 1 V peak to peak. The value of C4 must be
aligned accordingly. See therefore Equation (4.9) in the Application Note. Most electrolytic capacitors are
less effective at cold temperatures. It must be assured that C4 is also effective under the worst case
conditions of the application. The layout is very important too. As shown in Figure 6, the capacitor C4 must
be positioned with very short wiring close to the NovalithIC™. This must be done to keep the parasitic
inductors of the PCB-wires as small as possible.
- C1/C3: This ceramic capacitors support C4 to keep the supply voltage ripple low and cover the fast
transients between the Vs-pin and the GND-pin. The value of these ceramic capacitors must be chosen so
that fast Vs-ripples at the NovalithIC™ do not exceed 1V peak to peak. The layout wiring for C1/C3 must be
shorter than for C4 to the NovalithIC™ to keep the parasitic PCB-wire inductance as small as possible. In addition the parasitic inductance could be kept low by placing at least two vias for the connection to the
GND-layer.
- C6/C8: These ceramic capacitors are important for EMI in order to avoid entering RF into the NovalithIC™ as
much as possible. Good results have been achieved with a value of 220 nF. In terms of layout, it is important
to place these capacitors between “OUT” and “Vs” without significant additional wiring from C6/C8 to the
Vs- and OUT-line.
- C5/C2: These ceramic capacitor help to improve the EMC immunity and the ESD performance of the
application. Good results have been achieved with a value of 220 nF. To keep the EMC and ESD out of the
board, the capacitor is most effective when positioned directly next to the board connector. In addition, the
parasitic inductance could be kept low by placing at least two vias for the connection to the GND-layer.

Other components:
- IC0, D1 and R8: Reverse polarity protection. See Chapter 4.4 of the Application Note.
- R9/R6: Slew rate resistors according to data sheet.
- C11/C12: Stabilization for slew rate resistors (R9/R6).
- R7/R4: Resistors to generate a current sensing voltage from the IS current.
- C10/C9: Ceramic capacitors for EMC immunity improvement. GND connection with at least two GND-vias. A
good value is 1nF. In case the current should be measured during the PWM-phase this capacitor must be
adapted to the ON-time inside the PWM-phase.
- R1, R2, R3 and R5: Device protection in case of microcontroller pins shorted to Vs