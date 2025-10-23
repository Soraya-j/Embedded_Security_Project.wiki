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

