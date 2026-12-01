# Overview
This page provide's an overview of Ruben Moreno's contribution to the AESD Final Project. In this project Clint Furrer and myself (Ruben Moreno) developed a smart watch proof of concept. I was responsible for the setup and software development to interface with the following hardware Modules:
* GPS Module: GPS6MV2
* GPIO Expander and Key button switches: MCP23017
* Temperature and Humidity Sensor: SHT31C

# Video Outline
[ECEN5713-AESD_SMART_WATCH_RRM_DEMO](https://drive.google.com/file/d/1ijUiuj-ydRModmuVk717zDWd09OA0MjY/view?usp=drive_link)

The video demonstrates:
* Setup of the 3 aforementioned hardware modules in a spread configuration
* Connection of the modules to the Beagle Bone Black loaded with the Build-root build customized by both myself and Clint Furrer. 
* The execution of the Sensor_testV2 Application code which demonstrates the functionality of the following:  
`MCP23017` hardware-interrupt button events for buttons KEY_UP, KEY_DOWN, KEY_LEFT, and KEY_ENTER.  
`SHT31` temperature and relative humidity readings printed out to the serial debug UART, and verified live on the display.  
`GPS6MV2` Continuous 1 Hz NMEA sentence parsing ($GPGGA / $GPRMC) with live 9-satellite fix updates over /dev/ttyS1.  

# Challenges
* `Challenge 1`Determining the code project structure for a collaborative coding project. The current structure of the project used two (2) separate repos, one for each team members code and then a 3rd repo for the Buildroot initial build that was then cloned and included as a sub-module to each repo. This caused issues where manual copying of files was required, in the future doing one build root build that downloads the application code from the remote repo and then builds and packages it into the image would have been better and more efficient. 
* `Challenge 2`Understanding the build root file structure and how the various caches can be implemented to speed up the image builds. Additionally understanding how corrupt, previously compiled libraries and stale caches need to be cleared to allow the images to be updated and rebuilt successfully. 
* `Challenge 3`Aligning the expectations on interfaces to allow for easier code integration. An example of this was a rewrite of the MCP23017 driver software that had to be done to switch over from using libgpiod to registering the buttons as dev/inputs/events that provide a file descriptor that can be polled. This was necessary to ensure the code could integrate cleanly into my partner's userspace application code. 
* `Challenge 4`Debugging hardware, one of the UARTs on my BeagleBone Black was damaged during setup of the USB to TTL adapters for usage with the serial debug port. Later when connected with the GPS no data was received. Internal loopback testing confirmed that the UART was functioning correctly at an internal level, but not at the pin output structure. Using a logic analyzer to look at the data lines confirmed that the RX pin was stuck at the positive supply rail. Upon powering off the board and performing continuity testing a short to the supply rail was confirmed. Updates to the dts to change over to a different uart on the board resolved the issues.  

# Lessons Learned
The most important topics I learned from this project were:
* `Lesson 1` The various interfaces for inputs devices/gpio namely dev/input/events, sysfs, and gpiolibd and their use cases.
* `Lesson 2` How Buildroot performs its builds and the file directory structure that stores all the source files, tool chain, skeleton file structures, and other configuration files needed to do a build. This was learned doing the out of tree builds for the beagle bone black and the qemu build. Setting up the custom shell scripts to do build, clean, and save were extremely valuable for learning this material.
* `Lesson 3` The usage of device tree source files and the source include files to overwrite and add additional functionality to the kernel. 
