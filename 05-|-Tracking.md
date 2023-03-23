Here, we will be explaining the necessity of 6DoF tracking for AAR, and the challenges we have faced with indoor tracking systems in our multi-room space with low ceiling. We'll go through the tracking systems we have tested as well as the current solution. We will also discuss the next step of using inside-out tracking.

Work in progress.


# Location tracking (indoors)

## Optical outside-in

### Body tracking with ZED depth cameras
Our current solution.
Pros  
- body-tracking enables kinesthetic interaction by e.g. arm movements
- modular camera system with WiFi enabling setup in delicate and complex indoor environments
Cons  
- identification of different persons difficult
  - fiducial markers (ArUco); our current solution 
  - face recognition; tested, but not good results with OpenCV; better results with Visage, but expensive
  - feature recognition (clothe colours, etc); tested with bad results
- cameras + computers become rather expensive

### Optitrack
Pros  
- accurate
- tracks head orientation + other objects
Cons  
- expensive
- trackable objects need to be equipped with optical markers
- not very discrete
- potentially not suitable for venues with complex multi-room layout
- potentially not possible to install in delicate buildings

### HTC Vive
Pros  
- accurate
- tracks head orientation + other objects
- not expensive
Cons  
- limited areal range with four beacons
- picky with LOS?; at least some bad experience

## Radio-frequency outside-in

### Pozyx (UWB)
Pros  
- scalable system
- orientation tracking (IMU) integrated in the tag
Cons  
- inaccurate, especially 3D tracking
- sensitive to environmental interference leading to unpredictable tracking
- expensive when expanding the system

### Quuppa (BLE AoA)
Pros  
- scalable system
Cons  
- doesn't work with low ceiling
- 2D tracking only

## Ultrasonic outside-in

### Marvelmind
Pros  
- relatively accurate
Cons  
- makes audible tick sounds
- very picky with LOS

## Optical inside-out

### VIVE Self-Tracking Tracker
Not yet released. Seems the winner.

### Quest 2
Not suitable as it is, but tested for concept.

### Hololens 2
Not suitable as it is, but will be tested for concept.

### Iphone
Attaching an iPhone on the headphones... Not tested yet, but has some crazy potential.

### Sefl-made custom rig 
Cameras connected to a Raspberry Pi with tracking software... Not tested yet, but has some potential.


# Orientation tracking

## IMU
Pros
Cons


pros and cons of various tracking systems tested so far
current solution using multiple stereo cameras (Stereolabs ZED) in outside-in fashion with body-tracking algorithms
body-tracking enabling kinesthetic interaction by e.g. arm movements
modular camera system with WiFi enabling setup in delicate and complex indoor environments
ArUco markers on headphones used to identify users from each other and passers-by
current solution for head orientation tracking using IMU sensor on headphones with a WiFi data uplink
next step: experimenting with camera-based inside-out tracking

