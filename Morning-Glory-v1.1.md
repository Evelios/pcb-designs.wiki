# Features

[[images/Morning-Glory-v1.1/overview.jpg | width=600px]]

### 10 Pin Connector

The top 10 pins are used for flashing the __atmega328p__ microcontroller on the flower peripheral. The left side of the
pins are used for uploading new sketches or programs to the device. The right half is used to flash new bootloaders to
the device.

[[images/10 Pin Through Hole.jpg | width=600px]]

The pins in the above image are numbered from left to right, 1 to 10. Their function is listed in the following table.

| 1   | 2   | 3   | 4   | 5   | 6            | 7   | 8    | 9    | 10    |
|-----|-----|-----|-----|-----|--------------|-----|------|------|-------|
| Gnd | Gnd | 5v  | Rx  | Tx  | Serial Reset | Sck | Miso | Mosi | Reset |

You can also see them in the pinout diagram below.

[[images/10 Pin Through Hole Pinout.png]]

## Uploading A Sketch

This bus has two different uses, the first use case is connecting the 6 pin serial input for flashing the device from
the computer. When uploading a sketch, you only need to use the left six pins.

| 1     | 2     | 3   | 4      | 5      | 6            | 7   | 8   | 9   | 10  |
|-------|-------|-----|--------|--------|--------------|-----|-----|-----|-----|
| Gnd   | Gnd   | 5v  | Rx     | Tx     | Serial Reset |     |     |     |     |
| Black | Brown | Red | Orange | Yellow | Green        |     |     |     |     |

This is how you connect the serial flashing device used to upload code to the flower peripheral. Notice the orientation
of the input connector, the __black__ wire is on the __left__ (in this picture) which is the side closest to the trim
pot and dip switch.

[[images/Morning-Glory-v1.1/serial-flashing.jpg | width=600px]]

## Uploading bootloader

We will be following some steps
from [another helpful tutorial on circuit.io](https://www.circuito.io/blog/atmega328p-bootloader/) in order to upload
the bootloader to the program. The next section is copied from there and modified to apply to our circuit. If you are
looking for more details than what I brought over, please check out that site. Another good resource for learning about
bootloaders on the atmega328p
is [this article from sparkfun](https://learn.sparkfun.com/tutorials/installing-an-arduino-bootloader/all).

1. Installing Mini-core
   1. Install ‘Mini-core’ a hardware package which adds support for a range of ATmega devices in the Arduino IDE.
   2. Open up the Arduino IDE and navigate to the preferences (or press ctrl+,). Copy the following URL into the empty
      field labelled ‘Additional Boards Manager URLs’:
      * https://mcudude.github.io/MiniCore/package_MCUdude_MiniCore_index.json
   3. Go to the boards manager, which can be found under Tools>Board>Boards Manager.
   4. Type ‘minicore’ into the search bar and the relevant entry will appear. Select the latest version and click
      ‘install’. Once the installation is complete, close the boards manager window.

2. Installing ArduinoISP
   * Flash the Arduino with the In-system programmer. You’ll find the ArduinoISP under the ‘examples’ heading in the
     File menu.

3. Wire up the arduino to the Morning Glory board

   [[images/Morning-Glory-v1.1/bootloading.jpg | width=600px]]

4. Under the __Tools__ menu set up the configuration to install the bootloader
   1. Set the __Board__ to __ATmega328__
   2. Set the clock frequency to __16MHz__
   3. Select the port that is connected to your arduio
   4. Set the bootloader to __Arduino as ISP__
   5. Hit __Burn Bootloader__

   [[https://user-images.githubusercontent.com/12739352/167900244-cb92d678-1d2d-485e-9609-633bc4b13177.png | width=600px ]]



|         PCB Pin | 1   | 2     | 3   | 4   | 5   | 6   | 7     | 8      | 9      | 10    |
|----------------:|-----|-------|-----|-----|-----|-----|-------|--------|--------|-------|
|         __Pin__ |     | Gnd   | 5v  |     |     |     | Sck   | Miso   | Mosi   | Reset |
|  __Wire Color__ |     | Black | Red |     |     |     | Green | Yellow | Orange | Brown |
| __Arduino Pin__ |     | Gnd   | 5v  |     |     |     | 13    | 12     | 11     | 10    |

So that you can get a more detailed view, here is a view of the arduino.

[[images/Bootloader Arduino Wiring.jpg | width=600px]]

And the morning glory board

[[images/Bootloader Morning Glory Wiring.jpg | width=600px]]

### 5 Pin JST-PH Connector

The 5 pin connector is a JST PH connector which has a 2mm pin spacing (pitch) instead of the typical 2.54mm pin spacing used on the XH connector or on many through holes and breadboards.

This 5 pin connector is the input connector to the flower and provides the power and I2C communication channels.

[[images/Morning-Glory-v1.1/5-pin-connector.jpg | width=600px]]

| 1   | 2   | 3   | 4   | 5   |
|-----|-----|-----|-----|-----|
| 12v | 5v  | Gnd | Scl | Sda |

[[images/5 Pin JXT Pinout.png]]

_note_: i2c communication only has
a [total distance of 2-3m](https://www.esacademy.com/en/library/technical-articles-and-documents/miscellaneous/i2c-bus/frequently-asked-questions/i2c-faq.html#:~:text=What%20is%20the%20maximum%20distance,Spec's%20in%20the%20I2C%20FAQ)
. (9-12ft) so this means that in the best case you can only have a 2-3m wire distance between the farthest components in
the circuit and the main flower controller. This can be fixed in newer designs by adding i2c repeaters to increase this
distance.

### Motor Connector

The motor connector uses a 4 pin JST-PH (board side) to a 6 pin JST-PH connector that connects to the motor.

[[images/Morning-Glory-v1.1/4-pin-motor-connector.jpg | width=400px]]


### Dip Switch / 7 Pin Connector

# Change Log

## Issue Fixes

1. Motor wiring rearranged. The following images shows the new configuration

   [[images/Morning-Glory-v1.1/Motor Connector.png | width=400px]]

2. 10kΩ pull up resistors added to the __SCL__ and __SDA__ input lines

## Changes

1. __12v Power indicator__ removed
2. __5v Power Indicator__ light color changed to green
3. __Program indicator__ light color changed to yellow
4. __7 Pin Dupoint connector__ connect to DIP Switch pins
   * Unused DIP switch pins can be used as IO pins to the atmega328p
5. JST-XH Connectors change orientation to horizontal connectors
6. Test pads grouped together
7. Reset switch and indicator lights moved near 5 Pin JST-XH input connector