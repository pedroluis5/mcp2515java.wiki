Welcome to the mcp2515java wiki!

# Hardware configuration
The [MCP2515 Board](https://www.amazon.co.uk/MCP2515-Module-TJA1050-Receiver-Controller/dp/B01LYV1L5D) need a hardware modification to word with raspberry. The transceiver TJA1050 work with 5v you need to cut the power line to connect on 5v from raspberry. Follow this [site](https://www.raspberrypi.org/forums/viewtopic.php?t=141052).
Connect the MCP2515 to the SPI of raspberry

* 5v to pin 2
* SCK to pin 23
* SI to pin 19
* SO to pin 21
* CS to pin 24
* GND to pin 6
* VCC to pin 1
 

# How to install

1. Install a fresh Raspbian Desktop image on raspberry
2. Unistall unnecessary application follow this tutorial (optional) [remove apps](https://github.com/techworked/raspberrypi-remove-apps)
3. After boot enable SSH, Serial Port and SPI on Raspberry Pi Configuration menu
4. Create a folder call jre on /home/pi
5. Connect the raspberry to you Network (WIFI)
6. On your computer open Netbeans (if windows open as administrator)
7. Download or clone this repository on your computer.
8. Open the raspCAN project
Note: This project run remotely on raspberry by adding a Java remote platform on Netbeans
9. Download [ejdk1.8.0](http://download.oracle.com/otn/java/ejdk/8-b132/ejdk-8-fcs-b132-linux-arm-vfp-hflt-03_mar_2014.tar.gz) on oracle.com
10. Extract the ejdk to a folder
11. On netbeans go to Tool/Java Platform
12. Add a new platform:
 * Remote Java Standard Edition
 * Fill out form with all the information necessary Host = ip, username, password etc
 * On Remore JRE path click in Create
 * On EJDK location point to the ejdk folder downloaded before
 * On Profile choose Full JRE and finally click Create button
Note: Theses steps should create a remote folder and instal all java necessary stuff on raspberry
13. After created platform a form will show all the configurations done, add `export' DISPLAY=:0.0;sudo -u 'pi` on Exec Prefix filed
14. Right click on project and go to Properties/Run, change the Runtime Platform to the platform created.
15. Run the project by click in Play button. This should open a Windows on raspberry desktop.

Enjoy
 