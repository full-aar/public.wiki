Work in progress...

Currently built on Unity. Main reason being ability to use dearVR spatialiser plugin only available for Unity. However, other solutions regarding game engine, virtual audio, and possible use of audio middleware, have been tested and/or researched.  

Since Unity supports only one audio listener, for a two-user experience we are running two simulatenous Unity instances with their audio outputs routed to the corresponding headphones.

The Unity project  
- receives orientation from the head-tracker (Arduino with IMU) via UDP
- receives location data of the tracked bodies from the ZED cameras/computers via MQTT
- receives ArUco location data from the ZED cameras/computers
- decides which bodies (avatars) correspond to which users
- uses Visual Scripting for interactive content
- uses timelines and animations for linear content
- handles object-based audio (OBA) with dearVR spatialiser plugin