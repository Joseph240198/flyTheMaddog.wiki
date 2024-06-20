
***
# Primary Flight Controls Computer
## Hardware used
<div>
<img src="https://github.com/Joseph240198/flyTheMaddog/blob/master/imagesPFC/RSPB_ADHAT.jpg" alt="Raspberry Pi 2 and AD_HAT Image" width="300" style="float:left" align="right"/>
The task of reading the position of the primary flight controls and send them to the main computer is performed by a Raspberry Pi 2 model B. Since the position of the controls are ten different analogic signals it is necessary to add an extra board to the Raspberry Pi. This board is an ADC with ten inputs called "High-Precision AD-HAT" from Waveshare.
<br clear="right">
</div>

### [Raspberry Pi 2 Model B](https://www.raspberrypi.com/products/raspberry-pi-2-model-b/) 
<div>
<img src="https://github.com/Joseph240198/flyTheMaddog/blob/master/imagesPFC/raspberry.png?raw=true" alt="Raspberry Pi 2 Image" width="400" style="float:left" align="left"/>900MHz quad-core ARM Cortex-A7 CPU<br>
1GB RAM<br>
100 Base Ethernet<br>
4 USB ports<br>
40 GPIO pins<br>
Full HDMI® port<br>
Combined 3.5mm audio jack and composite video<br>
Camera interface (CSI)<br>
Display interface (DSI)<br>
Micro SD card slot<br>
VideoCore IV 3D graphics core<br>
<br clear="left">
</div>

### [High-Precision AD-HAT](https://www.waveshare.com/wiki/High-Precision_AD_HAT)
<p>
<img src="https://github.com/Joseph240198/flyTheMaddog/blob/master/imagesPFC/ADHAT.png?raw=true" alt="Raspberry Pi 2 Image" width="400" style="float:left" align="left"/>Resolution (Bits): 32<br>
Input channels: 10<br>
Sample rate (MAX): 38 kSPS<br>
PGA Magnification (MAX): 32<br>
BUS: SPI<br>
Structure: Delta-Sigma<br>
Input type: Differential, Single-end<br>
Reference voltage: Internal, External<br>
Input voltage range (MAX): 2.5V, 5V<br>
Input voltage range (MIN): -2.5V, 0V<br>
<br clear="left">
</p>

## Communication architecture

## Configuration
### Raspberry Pi



### High-precision AD HAT



## Code

### main.c

### Daemon
In order to execute automatically the executable of the main.c program a daemon must be created. There are many forms of creating a daemon, here is explained the form used and how it is made. First of all, an script is created where a terminal is opened and then the executable is runned. Secondly, a service file should be written to run the script when the computer is started.

#### [Initiallization main script](https://github.com/Joseph240198/flyTheMaddog/blob/master/rspbPFCcode/init_main.txt)

Open a terminal and follow this instructions:

1. Create or edit init_main script.

```sudo nano /home/pi/inicio_programa.sh```

2. Add to initiallization script.

``` #!/bin/bash -e
# Wait to make sure graphical environment is ready
sleep 5
#Allow root to access X server
xhost +SI:localuser:root
#Set environment variables
export DISPLAY=:0
export XAUTHORITY=/home/pi/.Xauthority
#execute program in lxterminal
sudo /usr/bin/lxterminal --geometry=120x60  -e /home/pi/Desktop/AD_HAT/c/main
exit 0
```

3. Make the script executable.

```sudo chmod +x /home/pi/inicio_programa.sh ```

#### Main service

After creating the initiallization main script follow this instruction to create de main service:

1. Open or create the service file.

```
sudo nano /etc/systemd/system/my_program.service
```

2. Write the service file so the script is executed instead of the executable directly.

```
[Unit]
Description=main
After=display-manager.service
Requires=display-manager.service
[Service]
Type=simple
ExecStart=/home/pi/init_main.sh
Restart=always
RestartSec=5
User=root
Group=root
Environment=DISPLAY=:0
Environment=XAUTHORITY=/home/pi/.Xauthority
[Install]
WantedBy=graphical.target
```
# Primary Flight Controls Data Adquisition

## Primary Flight Controls Cables


## Nose Landing Gear
