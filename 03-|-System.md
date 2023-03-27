Here, we will be giving an overview of the 6DoF AAR system we have constructed within the Full-AAR project. We will also be discussing improvements and alternate solutions.

This page is still work in progress.

### LAN (local area network)
Connects all the devices together, including
- show computer
- MQTT broker (w/ Quuppa server)
- Jetson Xavier computers w/ ZED stereo cameras
- digital IEM transmitters w/ Dante interface
- headphone orientation tracker (Arduino Nano with IMU)
- WiFi router + connection to the Internet  
- (Quuppa locators)  
- Pozyx gateway)  

### Show computer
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
Open-back headphones (currently Sennheiser HD 650) equipped with
- "9dof" IMU chip (BNO055) connected to Arduino board (Nano 33 IoT) w/ WiFI connection to LAN
- digital IEM receiver (MIPRO MI-58R)
- battery system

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
