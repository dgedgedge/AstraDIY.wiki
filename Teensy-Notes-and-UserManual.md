# Installing the software on the Teensy:
If you plan to use a Teensy on the AstrOnStep board, you need : 
* [Onstep User manual](https://onstep.groups.io/g/main/wiki/32776).
* [Software under GIT.](https://github.com/hjd1964/OnStepX/tree/main)

The AstrOnStep is (for the RA/DEC) a fork of [miniPcb2]
> (**Note:** Linked project for AstrOnStep : [Basis fot the RA/DEC motor](https://oshwlab.com/hdutton/minipcb2)) project, the software solution is linked to this project.

In the process you need to build a config file. As AstrOnStep is build on the basis of [MiniPCB2](https://onstep.groups.io/g/main/wiki/8768) you will need the [MiniPCB2](https://onstep.groups.io/g/main/wiki/8768) config file.


# Configuring kstars (tty sur /dev/ttyAMA3)
![image](https://github.com/dgedgedge/AstraSuite/assets/17098018/266bac22-9853-4450-81d9-93a74390e3a0)


# Motor drivers :
https://onstep.groups.io/g/main/wiki/4464


## For using the TMC2209 (On RA+DEC) add to your Arduino Ide the 2209 Lib :
https://github.com/hjd1964/TMC2209


```
cd ~
git clone https://github.com/hjd1964
zip -r TMC2209.zip TMC2209/
```


Then add the TMC2209.zip as an Arduino Librairie.
 

