# I2C Wiring Configuration

* [How to make a reliable I2C bus](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/How-to-make-a-reliable-I2C-bus)

In general, the wiring must be chosen so that crosstalk and interference to/from the bus
lines is minimized. The bus lines are most susceptible to crosstalk and interference at the
HIGH level because of the relatively high impedance of the pull-up devices.
If the length of the bus lines on a PCB or ribbon cable exceeds 10 cm and includes the
VDD (Ground) and VSS (Voltage Source) lines, the wiring pattern should be:
```
SDA ________________________
VDD ________________________
VSS ________________________
SCL ________________________
```
If only the VSS line is included, the wiring pattern should be:
```
SDA ________________________
VSS ________________________
SCL ________________________
```
These wiring patterns also result in identical capacitive loads for the SDA and SCL lines.
If a PCB with a VSS and/or VDD layer is used, the VSS and VDD lines can be omitted.
If the bus lines are twisted-pairs, each bus line must be twisted with a VSS return.
Alternatively, the SCL line can be twisted with a VSS return, and the SDA line twisted with
a VDD return. In the latter case, capacitors must be used to decouple the VDD line to the
VSS line at both ends of the twisted pairs.
If the bus lines are shielded (shield connected to VSS), interference is minimized.
However, the shielded cable must have low capacitive coupling between the SDA and
SCL lines to minimize crosstalk.

# Connector Choices

Many of the connectors used in this board are JST connectors. For a full table of specs for connectors you can check out this [wiki page on JST connector types](https://en.wikipedia.org/wiki/JST_connector).

# TMC2130 Considerations
Taken from [page 94 of the TMC2130 Data Sheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2130_datasheet.pdf)

# Exposed Die Pad
* The TMC2130 uses the underside die attach pad as a way to dissipate heat. Use thermally conductive vias to connect to the ground plate
* The PCB should use aa solid ground plane to properly dissipate heat from this connection and provide a stable GND reference

# Wiring GND
* All signals of the TMC2130 are referenced to their respective GND. Directly connect all GND pins under the device to a common ground area (GND, GNDP, GNDA and die attach pad). The GND plane right below the die attach pad should be treated as a virtual star point.
* For thermal reasons, the PCB top layer shall be connected to a large PCB GND plane spreading heat within the PCB.
* __Attention:__ The sense resistors are susceptible to GND difference and GND ripple voltages. This is because the microstep current steps can go down to 0.5mV. These paths should be isolated by placing them as close to the TMC2130 as possible. They should also not share common traces to ground to avoid added resistance from PCB traces.

# Supply Filtering
* Output voltages should have ceramic filtering capacitors (4.7 µF recommended) as close as possible (1-2mm distance) between VCC and GND
* Filtering capacitors should be placed as close as possible to the 5VOUT pin and should go directly to the GNDA pin.
* The ground connection should not be shared with other loads or other vias to the GND plane.
* For best microstepping performance and lowest chopper noise an
additional filtering capacitor should be used for the VCC pin to GND. This should help to avoid charge pump and digital
part ripple influencing motor current regulation.
* VCC can be coupled to 5VOUT using a 2.2Ω or 3.3Ω resistor in order to supply the
digital logic from 5VOUT while keeping ripple away from this pin.
* A 100 nF filtering capacitor should be placed as close as possible to the VSA pin to ground plane. The
motor supply pins VS should be decoupled with an electrolytic capacitor (47 μF or larger is
recommended) and a ceramic capacitor, placed close to the device.
* Take into account that the switching motor coil outputs have a high dV/dt. Thus capacitive stray into
high resistive signals can occur, if the motor traces are near other traces over longer distances.