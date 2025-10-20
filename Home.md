# Set-up
## Software
### 1.  Arduino UNO
The first step is to upload the [firmware](https://github.com/parastuffs/Embedded-Security/blob/main/Project/secure_sketch_v20251001.0.elf) into the Arduino UNO, which can be done with avrdude.
> [!NOTE]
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

`add schematic of the connections later`

>[!WARNING]
> On the chipwhisperer nano, the pin 1 (+5V to target) isn't connected. Instead, we will use VREF to specify the reference voltage.

In addition to these connections, I added a shunt resistance to the VCC line of the Arduino. This resistance will allow me to take a referential measure of the current image with the Measure center pin on the chipwhisperer.

***

# Observations

After having uploaded the firmware into the Arduino, if we open a serial monitor (baud rate = 115200) with the usual pin for serial communication (0 and 1), it shows this prompt :
`Welcome to the vault. This is not the main entrance.`

Obviously, the main entrance uses other pins for the serial communication because the Arduino can make 'Software Serial'. To determine the correct pin, I used a brute force method which consists of testing every pin until seeing something in the serial monitor. Since we only have a dozen of pins, it was the quickest method. I used a converter UART to Serial communication to find the right pins.

The main entrance uses the pins 10 and 11 on the Arduino board, but as we took out the microcontroller, they are located on it as the pins 17 and 16. This time, the serial monitor (baud rate = 9600) shows a password prompt where we can make attempts. To find the baud rate, I tested the standards values until the message was readable.

***

# Attack

I choose to make an attack by power analysis because I didn't see any delay by trying random passwords in the terminal, so I expect to see things in power consumption. Also, between the fault injection and the power analysis attack, it's the one that I understand the most. I prefer implementing an attack where I understand what I am doing before testing something more difficult.

To make a power analysis attack, we need a trigger signal to capture the trace at the right moment. In this case, I use the pin 13 on the Arduino (19 on the microcontroller) because we know ([hint](https://github.com/parastuffs/Embedded-Security/wiki/Hints)) that this pin is pulled high for the time of the password verification. The chipwhisperer Nano has the pin 16 specially for the input trigger signal. When we connect it to the pin 13 of the Arduino, it will automatically trigger the signal.
As well as this pin, I added a connection between pin 5  of the cwnano and pin 1 of the Arduino microcontroller. This will allow me to make a reset software on the Arduino if needed.

## Implementation of the attack

First, we set the baud rate to 9600 (to match the Arduino password prompt fund previously) and the adc sample to 50000 (Explication to come). Then I had define a function wich capture a trace when we send a password tentative to the arduino.

To automate the attack we send every possible characters (ascii from range 33 to 126) and plot the trace. We compare them with a wrong input (any characters outside of the range will automatically be wrong). Every trace will follow the wrong reference  except one. It correspond to the right character. We continue until having all characters from the password. 

Except we have a lot of noise and the measure isn't accurate. The first character is f however it isn't the one that we measure. The response seems to be random. To precise the measure, we have reduce the windows from 100 to 500 first samples. With this we can see a trace that doesn't follow the others. But when we calculate the character that differs the most isn't always the f. 
`en cours de calibrage pour réaliser une mesure plus précise`

# Errors resolution 

During the implementing of the attack. I have encountered some problems. The firmware contained some line that delayed the analysis of the password. The commune part of the password verification was to long and the cwnano can't sample over 50000. Then there was a delay between to letter verification. The windows slide highly and it was difficult to find it after the first one. 
To resolve everything, we uploaded a new version of the firmware `ajouter le lien ` without delay. 

It resolve the windows problem but it still difficult to have f as a response for the first character.

## Social hacking
During the debug phase I had the information that the firmware was to slow due to a lot of serial.print. During the password verification the firmware print into the other serial monitor wich letter is verified and what it was supposed to be. With this knowledge, I open both serial monitor in parallel and I tried a random password. I learned the first letter was f then I tried another random password but with f as first letter. The monitor print f was the correct letter and give what the second should be. I pursued until having the access and obtained the password this way. 

Moreover, I am still trying to obtain the password with the power analysis. So I uploaded the new firmware without the print.

# Next steps

The next steps is to tune the recognition of the character to avoid the noise and find f every time we run the code. Then I will be cable to find the complete password.

I already tried to adjust the windows parameters and the delay of the password but that doesn't affect significantly the result.

