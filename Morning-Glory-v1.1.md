# Features

[[images/Morning-Glory-v1.1/Motor%20Connector.png | width=400px ]]

### 10 Pin Connector

### 5 Pin JST-XH Connector

### Motor Connector

### Dip Switch / 7 Pin Connector

# Change Log

## Schematic Changes

### Issue Fixes

1. Motor wiring rearranged. The following images shows the new configuration
 
    [[images/Morning-Glory-v1.1/Motor%20Connector.png | width=400px ]]

2. 10kΩ pull up resistors added to the __SCL__ and __SDA__ input lines

### Changes

1. __12v Power indicator__ removed
2. __5v Power Indicator__ light color changed to green
3. __Program indicator__ light color changed to yellow
4. __7 Pin Dupoint connector__ connect to DIP Switch pins
   * Unused DIP switch pins can be used as IO pins to the atmega328p
5. JST-XH Connectors change orientation to horizontal connectors
6. Test pads grouped together
7. Reset switch and indicator lights moved near 5 Pin JST-XH input connector

## PCB Layout Changes