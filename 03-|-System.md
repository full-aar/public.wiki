Here, we will be giving an overview of the 6DoF AAR system we have constructed within the Full-AAR project. We will also be discussing improvements and alternate solutions.

This page is still work in progress.

### Game engine 
running on the "show computer" with
- sound sources
- scripted interaction
- 3D model of the venue
- virtual acoustic simulation
- binaural decoder
- interfaces with the positional tracking systems

### LAN
- show computer
- MQTT server
- Jetson Xavier computers w/ ZED stereo cameras
- digital IEM transmitter w/ Dante interface
- WiFi router + connection to the Internet
(- Quuppa server + Quuppa locators)
(- Pozyx gateway)

### Headphones
equipped with
- "9dof" IEM chip and Arduino board w/ WiFI connection to LAN
- digital IEM receiver
- battery

