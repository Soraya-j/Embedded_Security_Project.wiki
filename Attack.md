# Observations


After having uploaded the firmware into the Arduino, if we open a serial monitor (baud rate = 115200) with the usual pin for serial communication (0 and 1), it shows this prompt :
`Welcome to the vault. This is not the main entrance.`

Obviously, the main entrance uses other pins for the serial communication because the Arduino can make 'Software Serial'. To determine the correct pin, I used a brute force method which consists of testing every pin until seeing something in the serial monitor. Since we only have a dozen of pins, it was the quickest method. I used a converter UART to Serial communication to find the right pins.

The main entrance uses the pins 10 and 11 on the Arduino board, but as we took out the microcontroller, they are located on it as the pins 17 and 16. This time, the serial monitor (baud rate = 9600) shows a password prompt where we can make attempts. To find the baud rate, I tested the standards values until the message was readable.

***

# Attack

I choose to make an attack by power analysis because I didn't see any delay by trying random passwords in the terminal, so I expect to see things in power consumption. Also, between the fault injection and the power analysis attack, it's the one that I understand the most. I prefer implementing an attack where I understand what I am doing before testing something more difficult.

# Next steps

The next step is to implement the attack. Firstly, I will try to capture a "clean" power trace of the password response. 
Then, I will make a comparison between an incorrect character and every possible character. They're supposed to all react the same way except one, the correct one. Finally, I will repeat the process until finding the correct password.
