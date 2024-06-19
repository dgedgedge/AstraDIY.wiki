# Installing the software on the [Teensy 4.0](https://www.pjrc.com/store/teensy40.html):
The AstrOnStep is (for the RA/DEC) a fork of [miniPcb2](https://oshwlab.com/hdutton/minipcb2) project.

The reference [Teensy 4.0](https://www.pjrc.com/store/teensy40.html) software is the [OnStepX](https://github.com/hjd1964/OnStepX/tree/main) software with a Config.h file configurred for the [miniPcb](https://oshwlab.com/hdutton/minipcb2) board.

Below some notes to configure/build the software in the OnStep configuration.

If you plan to use a Teensy on the AstrOnStep board, you need : 
* [Onstep User manual](https://onstep.groups.io/g/main/wiki/32776).
* [Software under GIT.](https://github.com/hjd1964/OnStepX/tree/main)

## AstrOnStep Switch configuration:
To select this option you shall put a [Teensy 4.0](https://www.pjrc.com/store/teensy40.html) computer on the board, and the switches under the teensy (DRV1 to PI and DRV2 to PI) shall be set to OFF.

## [Teensy 4.0](https://www.pjrc.com/store/teensy40.html) configuration:
In the process you need to build a config file. As AstrOnStep is build on the basis of [MiniPCB2](https://onstep.groups.io/g/main/wiki/8768) you will need to configure the [Config File](https://github.com/hjd1964/OnStep/blob/release-4.24/Config.h) for [MiniPCB2](https://onstep.groups.io/g/main/wiki/8768).

* The PCB Layout :

```
// PINMAP ------------------------------------------------- see https://onstep.groups.io/g/main/wiki/Configuration_Controller#PINMAP
#define PINMAP                        MiniPCB2 //    OFF, Choose from: MiniPCB, MiniPCB2, MaxPCB2, MaxESP3, CNC3, STM32Blue,      <-Req'd
//         MaxSTM3, FYSETC_S6_2, etc.  Other boards and more info. in ~/src/Constants.h
```

* The SerialLink to communicate with the Raspberry : 

```
#define SERIAL_B_BAUD_DEFAULT        9600 //   9600, n. Baud rate as above. See (src/pinmaps/) for Serial port assignments.   Infreq
```

An example using the TMC2209 driver is provided with the file [ExampleTCM2209_Config.h](https://github.com/dgedgedge/AstraSuite/blob/1bef4c86fcc7ff477816e048390975997e956424/Software/teensy/ExampleTCM2209_Config.h).
In this example only consider the capacity to make the stepper motor to move with orders coming from the kstars., you still have to change the mecanical aspects of your setup like STEPS_PER_DEGREE.


## Configuring kstars Ekos:
### Mount Driver is LX200 Onstep
![image](https://github.com/dgedgedge/AstraSuite/assets/17098018/46aab7de-55e0-454f-9755-98f4130683c5)

### Link in Indi Driver (tty sur /dev/ttyAMA3):
![image](https://github.com/dgedgedge/AstraSuite/assets/17098018/266bac22-9853-4450-81d9-93a74390e3a0)


## Motor drivers :
https://onstep.groups.io/g/main/wiki/4464


## For using the TMC2209 (On RA+DEC) add to your Arduino Ide the 2209 Lib :
https://github.com/hjd1964/TMC2209


```
cd ~
git clone https://github.com/hjd1964
zip -r TMC2209.zip TMC2209/
```


Then add the TMC2209.zip as an Arduino Librairie.
 

