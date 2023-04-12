Here, we will be giving an overview of the 6DoF AAR system we have constructed within the Full-AAR project. We will also be discussing improvements and alternate solutions.

This page is still a work in progress.

### LAN (local area network)
Connects all the devices together, including
- main computer
- MQTT broker
- Jetson Xavier computers w/ ZED stereo cameras
- digital IEM transmitters w/ Dante interface
- headphone orientation tracker (Arduino Nano with IMU)
- WiFi router + connection to the Internet  
- Pozyx gateway  

<img src="https://github.com/full-aar/public/blob/main/Pictures/Full-AAR_Network_Architecture.jpg" alt="Full-AAR network architecture" width=100%>

### Main computer
A Mac laptop running
- game engine project (Unity)
- Dante virtual audio driver

#### Game engine 
A Unity project, which is the central piece of software in our setup, containing
- sound sources
- scripted interaction (using Visual Scripting)
- 3D model of the venue (for conveniently placing sound sources and visual debugging)
- virtual acoustic simulation (using general reverberation models by dearVR with rough real-time auralisation based on distance to walls)
- binaural decoder (dearVR)
- interfaces with the positional tracking systems (using UDP and MQTT protocols)

#### Dante virtual audio driver
Feeds audio to wireless IEM transmitters via local area network (LAN).


### Headphones

<img src="https://github.com/full-aar/public/blob/main/Pictures/headphones_prototype_2.jpg" alt="Listening to virtual sounds" width="400" align="right">

Open-back headphones (currently Sennheiser HD 650) equipped with
- head-tracker using "9dof" IMU chip (BNO055) connected to Arduino board (Nano 33 IoT) w/ WiFI connection to LAN
- digital IEM receiver (MIPRO MI-58R)
- battery system  

Still an early prototype. Changes for the upcoming prototype versions:  
- IEM receiver and battery system to be reduced in weight and size  
- alternative to Arduino with smaller power consumption  
- acoustically transparent headphones with lower impedance to better match with the IEM receiver  
- cover/casing
- neat earpad cable routing

#### Comparison of some open-back headphones with low/medium impedance 
| Model                     | Impedance | Weight | Price | Notes |
| ------------------------- | --------- | ------ | ----- | ----- |
| Beyerdynamic DT 900 PRO X | 48 Ω      | 345 g  | 229 € |       |
| Sennheiser HD 400 Pro     | 120 Ω     | 240 g  | 225 € |       |
| Philips Fidelio X3        | 30 Ω      | 380 g  | 299 € |       |
| HIFIMAN HE400se           | 35 Ω      | 370 g  | 190 € |       |


### Camera tracking computers
NVIDIA Jetson Xavier computers with Ubuntu interpreting camera signal from Stereolabs ZED stereo/depth cameras with
- body tracking algorithm
- ArUco marker algorithm for identifying users  

The computers send the body joint coordinates of all visible persons with IDs based on ArUco markers to the MQTT server.
Some computers connected to LAN via WiFI for easier installation.

### MQTT Broker
An Ubuntu machine running
- MQTT broker  
- (Quuppa server)  

### Pozyx Gateway  
Used with Pozyx Tags for orientation tracking of some individual narrative items.  

