# 10 Pin Through Hole Connector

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

[[images/Serial input.jpg | width=600px]]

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

   [[images/Bootloader Wiring.jpg | width=600px]]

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

# 5 Pin JXT-HX Connectors

The 5 pin JXT connectors are used for connecting the flower controller to the flower peripheral and also connecting
multiple flower peripherals together. The two connectors on the chip are both connected to each other so function
exactly the same as each other. It doesn't matter which device you plug into them.

_note_: i2c communication only has
a [total distance of 2-3m](https://www.esacademy.com/en/library/technical-articles-and-documents/miscellaneous/i2c-bus/frequently-asked-questions/i2c-faq.html#:~:text=What%20is%20the%20maximum%20distance,Spec's%20in%20the%20I2C%20FAQ)
. (9-12ft) so this means that in the best case you can only have a 2-3m wire distance between the farthest components in
the circuit and the main flower controller. This can be fixed in newer designs by adding i2c repeaters to increase this
distance.

[[images/5 Pin JXT.jpg | width=600px]]

| 1   | 2   | 3   | 4   | 5   |
|-----|-----|-----|-----|-----|
| 12v | 5v  | Gnd | Scl | Sda |

[[images/5 Pin JXT Pinout.png]]

# Known issues

## 1. I2C PullUp resistors are missing.

  [[https://user-images.githubusercontent.com/12739352/161806037-3de83c17-240a-4a12-bcd0-5b639cadba12.png | width=400px]]
  [[https://user-images.githubusercontent.com/12739352/161806052-3d741b45-eecb-41a2-9a1f-576ac28b8f5f.png | width=400px]]

  [[https://user-images.githubusercontent.com/12739352/166461960-a9a2f51d-08e6-45d6-92a6-e3195b963542.jpg | width=800px]]


## 2. The motor wire order for the Stepper Motor 4 Pin JXT connector was not correct.

The 4 pin connector going to the stepper motor has 4 signals, 2 main signals and their inverted pair. That is, two signals A and B, and their opposite A2 and B2. This gives the four channels for the stepper motor A1, A2, B1, and B2.

![Morning Glory v1 0 - Motor Wiring](https://user-images.githubusercontent.com/12739352/165598392-3e892d5c-1583-4498-b622-3375aa35bb94.png)

Using the standard 4 wire connectors for stepper connectors, this gives us the motor configuration

[[https://user-images.githubusercontent.com/12739352/165619690-cec030f5-c3a3-4cf3-8ef4-b47ff6207c37.jpg | width=600px ]]

![From Board To Motor](https://user-images.githubusercontent.com/12739352/165614673-22ee3dd4-f39c-4ab7-8930-72fee8fd31d1.png)

The default wiring was not correct for several reasons. The first mistake in the board design is that the wire connector is put on backwards. Even accounting for that, the motor would not move with that wiring. Trying some other configurations did allow the motor to move. Since this is a 4 pin connector, there are 2<sup>4</sup> = 24 possible combinations of wiring, 8 of which are working. The table shows all the functioning wirings as well as their spin directions. Since the motors standard rotation direction is **clockwise** so that helps to eliminate half of those possibilities.

[This spec sheet for the neema 17](https://pages.pbclinear.com/rs/909-BFY-775/images/Data-Sheet-Stepper-Motor-Support.pdf) shows the colors of the configuration of the signals going into the motor.

![Screen Shot 2022-04-29 at 12 14 14 PM](https://user-images.githubusercontent.com/12739352/165983314-ebc0d06f-49ea-4190-b83f-8220c29dd2bc.png)

[I can get the color code values from this datasheet](http://www.autoflexible.com/file_upload/product/attach/NEMA%2017.pdf)

![Screen Shot 2022-04-29 at 12 15 40 PM](https://user-images.githubusercontent.com/12739352/165983588-ea350729-34a6-4b96-bbef-2268ec7b08bc.png)

This gives a desired configuration of the following

| Black | Red | Green | Blue |
|-------|-----|-------|------|
| A2    | A1  | B1    | B2   |

The following table is motor configurations that cause the motor to turn. The orientation of the motor for this table is with the shank pointing upwards and the cable facing you.

|         | Blue   | Green  | Red    | Black  | Direction |
|---------|--------|--------|--------|--------|:----------|
| Current | __B2__ | __A2__ | __A1__ | __B1__ | _None_    |
|  | A1 | B1 | A2 | B2 | <ul><li>- [x] Clockwise</li></ul> |
|  | A2 | B2 | A1 | B1 | <ul><li>- [x] Clockwise</li></ul> |
| Chosen | B1 | A2 | B2 | A1 | <ul><li>- [x] Clockwise</li></ul> ||
|  | B2 | A1 | B1 | A2 | <ul><li>- [x] Clockwise</li></ul> |
|  | B1 | A1 | B2 | A2 | <ul><li>- [ ] Counterclockwise</li></ul> |
|  | B2 | A2 | B1 | A1 | <ul><li>- [ ] Counterclockwise</li></ul> |
|  | A1 | B2 | A2 | B1 | <ul><li>- [ ] Counterclockwise</li></ul> |
|  | A2 | B1 | A1 | B2 | <ul><li>- [ ] Counterclockwise</li></ul> |

#### Motor Configuration

After investigating this problem for a while, and not coming up with any better solution. I chose the solution that seems most likely to be the correct answer. I picked a configuration that seems like it would match the A and B coils of the stepper motor consistently. This gives us the following desired configuration.

| B1 | A2 | B2 | A1 |
|----|----|----|----|

#### Board Wiring

We have this as our board configuration so we need a wire to be able to bridge these two values.

| B2 | A2 | A1 | B1 |
|----|----|----|----|

Be careful looking at this diagram, because the motor configuration is drawn how the board would be mounted to the stepper motor. In the next drawing the shaft of the motor would be pointing down.

![From Board To Motor Fixed](https://user-images.githubusercontent.com/12739352/167675493-cc7ca8f8-a917-4f31-a75f-b38c13df5d51.png)

