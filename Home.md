# Set-up
## Software
### 1.  Arduino UNO
The first step is to upload the [firmware](https://github.com/parastuffs/Embedded-Security/blob/main/Project/secure_sketch_v20251001.0.elf) into the Arduino UNO, which can be done with avrdude.
> Note that the name of the firmware and the port COM number have to be adjusted. The firmware file also has to be in the same folder as avrdude.
```
avrdude.exe -v -patmega328p -carduino -P COM6 -b115200 -Uflash:w:firmware.elf
```
### 2.  Chipwhisperer Nano
The chipwhisperer works generally with an internal target (microcontroller STM32). For this project, we work with an external target (the Arduino). The chipwhisperer documentation [connecting to external targets](https://chipwhisperer.readthedocs.io/en/latest/Capture/ChipWhisperer-Nano.html#connecting-to-external-targets) tells us to add connectors and recommands creating a loop that keeps all I/O in tristate mode on the STM32.

Link to the files : [tristate mode files](https://github.com/Soraya-j/Embedded_Security_Project/tree/main/firmware/gpio-tristate)

Moreover, we can open the solder jumper that links the STM32F0 to the input stage to reduce some noise. The two surrounded by the red circles.

![alt](https://raw.githubusercontent.com/parastuffs/Embedded-Security/main/Images/cw-nano-jumpers.jpg)

## Hardware
| **Arduino** | | **Chipwhisperer** | |
|:----------------:|:----------------:|:----------------:|:----------------:|
| Pin number| Description | Pin number | Description |
| | GND| 2 | GND| 
| | 5V| 8| VREF | 
| 17 (microcontroler)| RX | 10 | TX|  
| 16 (microcontroler)| TX | 12| TX|  

In addition to these connections, I added a shunt resistance to the VCC line of the Arduino. This resistance will allow me to take a referential measure of the current image with the Measure center pin on the chipwhisperer.
