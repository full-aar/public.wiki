Since 6DoF AAR is a very young medium and art form, its narrative language is yet to be developed. One of the main goals of our Full-AAR project is to use and test several narrative techniques in practice. 

One key subject seems to be the relationship of virtual sounds to their physical counterparts. In other words, there may be many narrative consequences depending on whether a sound is attached to a real-world object or not, whether it matches with the object or not, etc. Further, the acoustic space around the listener may or may not match with the real one, and that appears to be a powerful storytelling tool in this medium. In the project, we are also utilising the interactive capabilities the tracking technology offers us. Hence, those possibilities combined with the virtual spatial audio brings a whole new subset of narrative techniques to be explored.

Here, we present some findings from our experiments and ideas of how stories and individual narrative elements could be conveyed on 6DoF AAR.

# Spatial and contextual relationship between a sound and its source

Most of the narrative techniques listed below and tested in the project have been identified by Matias Harju in his [master's thesis](https://aaltodoc.aalto.fi/handle/123456789/108358) (2021). The techniques recycle many concepts from other media such as cinema, video games, audio plays, etc, but they have been selected as having some special characteristics of 6DoF AAR: use of spatialised virtual audio, interplay between real and virtual, and interactivity based on user's location and movements.

## Spatial positioning techniques

### Attachment
- virtual sound attached to a real-world object (visible/tangible/scentable)
  - e.g. character's voice emanating from a photo frame; sound heard behind a door
- in case of contextual mismatch (see below), try to sell the mismatch through story

### Detachment/Acousmêtre
- sound is "acousmatic" and has no perceivable counterpart in the real environment
  - e.g. a ghost
- potentially challenging to make believable; also difficult to spatialise so that sound's position is clearly perceivable
- ways to potentially improve plausibility:
  - foleys
  - believable acting
  - interaction with the player (asking questions, asking player to do something, etc.)
  - directional sound emitter ('mouth') animated with motion capture (character moving around and turning head) 
  - high-quality virtual acoustic rendering
  - introducing the character first 'out-of-sight' (behind door, talking from another room), then revealing her/him as being invisible

### Location affiliation
- soundscapes triggered by entering certain areas
- used in some museum audio tours; possible to realise with proximity sensors without 6DoF tracking

### Spatial offset
- e.g., sound of an airplane appears to be lagging behind
- risk of appearing as an error, but may enable interesting narrative possibilites

### Within-reach
- sound inside the 'play area'
- user can walk around the sound and go very close
- sets high demands for spatialisation

### Out-of-reach
- sound outside of the 'play area'
  - e.g. sounds leaking from adjacent rooms, behind windows...

### Spatial asynchronisation
- virtual world coordinates relative to something else than the real environment
- perhaps not the most useable technique... :-)

## Contextual techniques

### Match
- sound matches its real-world counterpart
  - e.g. a radio programme played from a radio receiver
  - e.g. environmental sounds match the real-life surroundings

### Mismatch
- sound not matching its real-world counterpart
  - e.g. dog sounds coming from a person
  - e.g. environmental sounds displaced from the real-life surroundings (you stand in a gallery space but hear forest around you)

Match and mismatch are, of course, highly contextual; e.g. a dog doesn't normally talk (dog + talk = mismatch), but in a story it can (dog + talk = match). Also, drawing the line may be difficult, e.g. crackling sound of fire placed in a fireplace with a pile of unlit wood would be a match and mismatch at the same time.


### Additive enhancement
- additional sound or effect attached to a real-world sound
  - e.g. a healthy car sound is augmented with a squeaky belt sound

### Masking
- real-world sound masked by a virtual sound
- requires an acoustically isolated auditory display system (e.g. closed-back headphones)

### Manipulation
- real-world sound manipulated by replacement
- benefits from an acoustically isolated auditory display system

# Story structures

There are probably no limits on how to structure a narrative AAR experience. It can be a strictly linear roller-coaster ride, a fully adaptive, game-like experience, something between, or something totally different.

In the first demo of the Full-AAR project, to be premiered in 2023, we are using the following narrative structure. We call the user a 'player' due to the almost game-like nature of the experience.

### 5 main scenes
- players will hear each scene inside pre-set time windows in a pre-defined order
- built for specific locations
- narratively important for understanding the story and characters' motivations

### 4 optional scenes
- enabled between the main scenes
- to be found by the player --> joy of finding
- conversations or voices heard from adjacent rooms, ventilation shafts, etc. 
- enriches the story, but not strictly necessary to understand the plot or the characters
- built for specific locations with some alternatives based on player's current location

### Environmental and random sounds
- loops and other sounds heard from the street, adjacent rooms, etc
- not tied to the storyline, but build the story world 
- can be random or funny, too, as long as not breaking the immersion



# Sound Design

W.I.P.
## Feedback sounds
- whenever a player is asked to do something, when they do, an auditory feedback should be played
- otherwise the interaction feels empty and meaningless


[//]: # (augmenting the real-world environment with narrative content, e.g.)
[//]: # (historical street sounds through window)
[//]: # (muffled conversation from ventilation shaft)
[//]: # (acoustically transforming the real space into something else through audio only)
