As a sub-genre of augmented reality (AR), audio augmented reality (AAR) enhances the real world with virtual sounds instead of overlaid visual images. In an AAR experience with six-degrees-of-freedom (6DoF), the user can move freely in a real-world space while the virtual sounds, played back binaurally through headphones, appear as embedded in the environment. The user's head is tracked by sensors, and when the head turns or moves in the space, the computer counter-rotates and moves the virtual soundscape to keep it spatially fixed to the real environment. This 6DoF approach potentially creates an illusion of another acoustic reality coexisting with the real world.

The tracking system can also be used as an input method for interaction with the virtual world: audio events and dynamic narration can react to user’s
location, head-orientation, and movements, thus advancing the non-linear narrative.

We call this audio augmented reality with six-degrees-of-freedom by the name of 6DoF AAR. However, suggestions for a more convenient and sexy name are very much welcomed!

# Narrative possibilites
6DoF AAR carries many intriguing possibilities for storytelling and immersive experiences. For example, it can be used to convey an alternative narrative of a certain place through virtual sounds interplaying with the real world. The medium is also potentially powerful in creating plausible illusions of something happening out of sight of the user, for instance, behind or inside an object.

Unlike in traditional visual AR, in AAR the user's sight is not disrupted at all. In addition to the artistic possibilities it opens, this may be beneficial in places where situation awareness is important such as museums, shopping centres and other urban environments.

AAR might also be an interesting medium for visually impaired people. In the Full-AAR project, we are inviting visually impaired to test our demos and give feedback on the experience. We are curious to learn how they encounter the interplay between the real space and artificial acoustic elements as well as how they judge the fidelity and plausibility of the virtual audio.

The use of headphones enables customised audio material to be fed to each listener, making the experience collective and private at the same time. The content can be modified according to the user, both in terms of content and time: audio information can offer different language, age level, and difficulty level versions, a plain language option, individual narrative content, etc.

# Previous and existing 6DoF AAR projects
So far, we have encountered only a handful of headphone-based indoor AAR projects utilising six-degrees-of-freedom. In the list below there are a few works we are aware of and have been inspired by. After them, a few interesting location-based outdoor examples are listed − utlising GNSS (satellite navigation) capabilities of mobile phones − even though our focus is currently greatly on tackling the challenges of indoor tracking.

## Indoor experiences

[Sound of Things](https://foerterer.com/sound-of-things.html) by Holger Förterer: Two simultaneous users hearing virtual sounds produced by items on a table. Nice, poetic sound design with accurate 6DoF optical tracking using infrared LEDs mounted on wireless headphones.

[Sounds of Silence](https://ideeundklang.com/audio/de/work/exhibitions/Sounds-of-Silence) by Idee und Klang at Bern Museum of Communication (2018−19): Dozens of simultaneous users moving freely in a large exhibition space with head-tracking and 2D location tracking. Content mainly location-triggered headlocked linear audio scenes with some environment-embedded augmented interactive sounds. Using [Usomo](https://usomo.de/en/) system with UWB and IMU.

University of Florida research project on enhancing museum exhibitions with 3D audio. Using ultrasonic location and orientation tracking by Marvelmind.

## Outdoor experiences

Growl Patrol by Queen's University in Ontario, Canada (2011): A geolocative audio game in a park utilising head tracking and spatialised audio on a horizontal 2D plane.

[Sonic Traces](http://www.scopeaudio.com/portfolio/sonic-traces/) by Scopeaudio at Heldenplatz in Vienna: A large-scale location-based AAR experience about the history and future of Vienna. The experience supports headphones with head-tracking capability.

[The Planets](https://the-planets.app/) by Sofilab UG and Münchner Philharmoniker: A interactive audio walk through the orchestral suite 'The Planets' by Gustav Holts. The app-based experience is available in multiple parks in European and US cities. Dramaturgy and sound design by Mathis Nitschke.

# Technical requirements

W.I.P. Generally, what it takes to make a 6DoF AAR experience?

To create a convincing acoustic illusion, we must deceive the user's hearing into thinking the virtual sounds are real. This requires a system that can playback or synthesise audio events in a virtual space and render them to the user's ears to mimic real-world propagation. For that, we can use at least three means:
1) Direct augmentation: loudspeakers hidden in the real-world environment (Normand, Servières & Moreau, 2012)
2) Wave field synthesis (WFS): a large number of loudspeakers used to produce ’holophonic’ sounds inside the
listening space (Daniel et al., 2003)
3) Headphone-based 6DoF system like ours

Since our project concentrates on the third option, the requirements for it will be discussed below. The principles of a 6DoF AAR system have been described already in the 1990s by Jens Blauert (1997, p. 386) and Benjamin Bederson (1995, pp. 210–211) without much difference to more modern setups (e.g., Albrecht, 2016b, pp. 22–23).

## Spatialiser

Spatialiser is a software plugin that receives information about sound locations with their actual audio content from a scene generator programme, often running on a game engine. Spatialiser can also incorporate an acoustic model of the real or imagined space for simulating reverberations and other surface reflections. Using HRTF's, it creates a binaural render for the sounds and their reflections, making the sounds appear to emanate from the environment, outside of the user's head.

## Headphones

Headphones feed the binaurally rendered audio to the user’s ears and enable a subjective auditory experience in contrast to using loudspeakers embedded in the environment. One of the key attributes of the headphones is their acoustic transparency. In general, one can argue that acoustically transparent headphones potentially attribute to a more plausible acoustic illusion of virtual sounds co-existing with the real world, whereas acoustically isolating headphones allow more control over the virtual soundscape.

## Positional tracking

To keep the virtual sounds fixed in their three-dimensional positions regardless of the spatial location and orientation of the user, a tracking system is required. According to the head movements in the real world, the virtual environment is rotated and moved to keep it stationed with its physical counterpart.

When an object can move freely in three-dimensional space, it's called having "six degrees of freedom" (6DoF), consisting of three position coordinates (x, y, z) and three orientation angles (yaw, pitch, roll). With 6DoF tracking, a fully immersive AAR experience can be created, allowing users to move freely while sounds are rendered from their intended positions.

## Scene generator

A key element of AAR is a system that controls and feeds audio to the user based on interactional rules and sensory data. Ronald Azuma called this a 'scene generator' (1997, p. 363). Scene generator is often computer software, running on a game engine or it can be purpose-built for the experience. Game engines like Unity or Unreal Engine offer an easy and flexible way to create 6DoF AAR experiences.

MORE AND DETAILED STUFF COMING UP. So still very much W.I.P. :-)