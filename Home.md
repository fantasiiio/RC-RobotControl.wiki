Welcome to the RC-RobotControl wiki!
====================================

## Getting Started


Robot control is a firmware developed on mbed platform to control robot remotely (Radio control or Serial/Bluetooth), with inverse kinematics for arm and Tank-mix.

### You will need

First, you will need a [nucleo-f103rb](http://www.st.com/en/evaluation-tools/nucleo-f103rb.html) board from ST.
I used a specific library for this MCU for writing in the flash memory so, this is the only model of board that will work. It could be more generic with an external flash memory (maybe in a future version), but this code use internal memory. You can buy it for $10.99 on [Digikey](
http://www.digikey.com/product-detail/en/stmicroelectronics/NUCLEO-F103RB/497-14362-ND/4695527)

- PCA9685 Breakout board (Adafruit or ebay), to control servos
- A RC receiver if you want to control it from a Radio control
- A pwm to ppm encoder (Ebay), if your receiver don't have a ppm output (all channel in a single wire)
- A HC-06 bluetooth module if you want to use android to control your robot (No android application exists yet, but the firmware support it) 

### Installing the firmware

A mbed board is very easy to use. When you connect it to a usb port, it create a drive. Just drag and drop the .bin firmware in the drive and you are ready to go. The firmware is now flashed. No need of external software.

### Troubleshooting Note

If you encounter problems when installing the RC-RobotControl firmware, you may have to update the board's programmer firmware first. Yeah, that is the firmware that make the board available as a USB drive to the host computer. You know the firmware that controls how the microcontroller's firmware get updated? Do you get it? Anyway go to [ST Downloads](http://www.st.com/en/development-tools/st-link-v2.html) and get the download item titled **ST-LINK, ST-LINK/V#, ST-LINK/V#-# firmware upgrade** (currently it is *STSW-LINK007* but that may change in the future). Make sure the Nucleo board is connected then run the installer software. Reset the Nucleo board. You are ready to go.

## Running the Configuration Software

Explain how to run the automated tests for this system

### Break down into end to end tests

Explain what these tests test and why

```
Give an example
```

### And coding style tests

Explain what these tests test and why

```
Give an example
```

## Deployment

Add additional notes about how to deploy this on a live system

## Built With

* [Dropwizard](http://www.dropwizard.io/1.0.2/docs/) - The web framework used
* [Maven](https://maven.apache.org/) - Dependency Management
* [ROME](https://rometools.github.io/rome/) - Used to generate RSS Feeds

## Contributing

Please read [CONTRIBUTING.md](https://gist.github.com/PurpleBooth/b24679402957c63ec426) for details on our code of conduct, and the process for submitting pull requests to us.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/your/project/tags). 

## Authors

* **Francois Girard** - *Initial work* - [fantasiiio](https://github.com/fantasiiio)
* **Jean-Philippe Gravel** - *Documentation* [formix](https://github.com/formix)

See also the list of [contributors](https://github.com/your/project/contributors) who participated in this project.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

* Hat tip to anyone who's code was used
* Inspiration
* etc



