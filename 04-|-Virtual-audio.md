Here, we will be discussing the different virtual audio solutions in game engine we have tested so far, as well as headphone and signal transmission considerations and sound design issues related to immersive audio for 6DoF AAR. project. We will also share the prinicples of our own custom virtual acoustics solution.

Work in progress.

In the current setup of the Full-AAR project, the virtual audio is handled in Unity by the dearVR plugin from [Dear Reality](https://www.dear-reality.com/). While providing rather good externalisation and natural sonic quality, other alternatives to dearVR are also being actively researched for enabling plausible room acoustics and sound propagation. We have started a partnership with the Aalto University Acoustics Lab to find a practical method for implementing the [common-slope model of late reverberation in coupled rooms](https://research.aalto.fi/en/publications/common-slope-modeling-of-late-reverberation-in-coupled-rooms) in the Full-AAR project, hopefully leading to a custom solution utilising the model.

Also, for some scenes in our demo, we are experimenting with Zylia's volumetric solution where multiple 3rd order ambisonic microphones are used to capture the sounds in a scene, and later, using Zylia's Wwise plugin, the recordings are used to render the 3D soundscape with a capability to move around with 6DoF.

# Sound recording
- source material recorded in as dry and neutral acoustics as possible, preferably in an anechoic chamber
- avoid proximity effect, use omnidirectional mic or enough distance
- pro-quality recording equipment, flat-eq mic

## Talking off the mic
- in theory, could work to simulate a situation where character is facing away from the listener
- however, the virtual-acoustic reflections won't work correctly (if possible to simulate in any case)

# Sound levels
- should match real ones

# Headphones
- acoustically transparent (e.g. open-back) headphones potentially better in both sound quality and blending the virtual audios with the real environment

# Room acoustics
- should match with the real one; player unconsciously builds an acoustic map of the space, if mismatch, a danger of breaking the illusion

# Sound propagation
- the sounds should propagate around corners, etc.
- can be emulated using scripting with filters, reverb parameters, etc
- even better, if direct sound can be convoluted using spatial room impulse responses (SRIRs) from the real venue

# Comparison of virtual audio plugins
Here, we will be comparing virtual audio plugins for game engines and audio middleware
Work-in-progress

|Plugin     |Unity|Unreal|Wwise |FMOD  |OS                              |Method|Pathing|HTRF     |GPU |Updated|Pros|Cons|Notes|
|-----------|-----|------|------|------|--------------------------------|------|-------|---------|------------|-------------|----|----|-----|
|dearVR     |Yes  |No    |No    |No    |PC, Mac                         |      |No    |1 general|No  |       |Good externalisation, easy to use|No acoustic propagation|Apple Silicon may cause gray hair|
|Steam Audio|Yes   |Yes  |No    |Yes   |PC, Mac, SteamOs, Linux, Android|      |      |1 generic + SOFA|Yes (Windows 64bit only)   |       |  |Early reflection reverbs sound weird, metallic    |     |