Here, we will be explaining the necessity of 6DoF tracking for AAR, and the challenges we have faced with indoor tracking systems in our multi-room space with low ceiling. We'll go through the tracking systems we have tested as well as the current solution. We will also discuss the next step of using inside-out tracking.

Work in progress.

In the quest for an optimal positional tracking system, we have constructed a system combining the use multiple depth cameras by [Stereolabs](https://www.stereolabs.com/) with body-tracking algorithms, a [Quuppa](https://www.quuppa.com/) indoor positioning system (IPS) using BLE (Bluetooth Low Energy) tags and an array of AoA (Angle of Arrival) antennas, and an IMU (Inertial Measurement Unit) installed on the headphones for orientation tracking. Apart from orientation tracking, this solution follows an outside-in principle, and seems rather optimal for us during the current phase of the project. However, inside-out tracking options are also on the table, e.g. installing cameras on the user's headphones and estimating its location and orientation in the same manner as standalone VR and AR headsets do.

# Location tracking (indoors)

## Optical outside-in

### Body tracking with ZED depth cameras
The current solution.
Identification of different bodies with fiducial markers. 
Pros
Cons

### Optitrack
Potentially not suitable for a venue with a complex layout with multiple rooms
Pros 
Cons

### HTC Vive
Pros
Cons


## Optical inside-out
Not yet tested
Pros
Cons


# Orientation tracking


pros and cons of various tracking systems tested so far
current solution using multiple stereo cameras (Stereolabs ZED) in outside-in fashion with body-tracking algorithms
body-tracking enabling kinesthetic interaction by e.g. arm movements
modular camera system with WiFi enabling setup in delicate and complex indoor environments
ArUco markers on headphones used to identify users from each other and passers-by
current solution for head orientation tracking using IMU sensor on headphones with a WiFi data uplink
next step: experimenting with camera-based inside-out tracking

