# You will need

First, you will need a [nucleo-f103rb](http://www.st.com/en/evaluation-tools/nucleo-f103rb.html) board from ST.
I used a specific library for this MCU for writing in the flash memory so, this is the only model of board that will work. It could be more generic with an external flash memory (maybe in a future version), but this code use internal memory. You can buy it for $10.99 on [Digikey](
http://www.digikey.com/product-detail/en/stmicroelectronics/NUCLEO-F103RB/497-14362-ND/4695527)

- PCA9685 Breakout board (Adafruit or ebay), to control servos
- A RC receiver if you want to control it from a Radio control
- A pwm to ppm encoder (Ebay), if your receiver don't have a ppm output (all channel in a single wire)
- A HC-06 bluetooth module if you want to use android to control your robot (No android application exists yet, but the firmware support it) 

## Installing the firmware

A mbed board is very easy to use. When you connect it to a usb port, it create a drive. Just drag and drop the .bin firmware in the drive and you are ready to go. The firmware is now flashed. No need of external software.

## Troubleshooting Note

If you encounter problems when installing the RC-RobotControl firmware, you may have to update the board's programmer firmware first. Yeah, that is the firmware that make the board available as a USB drive to the host computer. You know the firmware that controls how the microcontroller's firmware get updated? Do you get it? Anyway go to [ST Downloads](http://www.st.com/en/development-tools/st-link-v2.html) and get the download item titled **ST-LINK, ST-LINK/V#, ST-LINK/V#-# firmware upgrade** (currently it is *STSW-LINK007* but that may change in the future). Make sure the Nucleo board is connected then run the installer software. Reset the Nucleo board. You are ready to go.