# Divadrome
the public repository for the ATLAS capstone project Divadrome.

Executable was too big to upload to github, will try another way.

## Concept
Divadrome is a genre mashing rhythm and platforming game where you jump, spin, and strike poses on beat. Play as the fashionable Diva and overcome a bleak brutalist enviroment with your sassy dance moves.

## Character Controller

The idea behind the movement in this game is to make it feel like dancing. To achieve this inputs are checked for beat accuracy and also are designed to feel whimsical and toy like.

### 1) Beat Synced Movement

Movement speed is calculated based on a distance-per-beat parameter that adjusts to the current BPM

Gravity and jump force are also calculated based on the bpm of the song so that the player reaches the peak of the jump in one beat and reaches the ground again on the second beat.

### 2) On-Beat Inputs

Poses and Jumps have to be on beat otherwise the character will trip.
This game has a latency calibration feature so it can be tuned to different machines and compensate for graphical and input latency.

### 3) Spinning
Spinning is detected from real analog stick circular motion using angle accumulation over time.

The spin times out if the player hasn't completed a full rotation in the durration of a beat. The conrtoller also rejects inputs that aren't spinning by using input deadzones.

Spinning is a way players can interact with the enviroment by using spinning platforms or using the tornado force to throw rigid objects.

## Animation System
In this game all animations occur to the beat.
The animation system is driven by the progress of the audiostream instead of normal frame time because otherwise the animations wouldn't sync up with the beat.

The transitions between animations are handled so that if specified, they can compensate a slightly late or early input by speeding up or slowing down to reach the end of the transition at exactly the time of the beat.

Transitions can either be immediate or added to a queue of rhythmic transitions that will happen as the beat comes.

The animation system also allows for pose arms to be overlayed over walking animations so that the player can pose while in motion.

If the player gets an input wrong, a fail animation will play that takes 1 beat. Durring this animation the player cannot do any other rhythmic actions.

## Character Model and Animation
The character model and animations were made in Blender. All animations were animated at 30s for a beat's length of time so they could all be scaled.

## Enviroment Modeling
The enviroments were greyboxed in Godot using CSG combiner meshes and then exported to Blender. The meshes were then uv unwrapped and layed out on found textures of buildings.

## Logo/Graphic Design
The logo was made with the fonts Shuttleblock and TT Autonomus in Adobe Illustrator. It was made to evoke Y2K styles as well as a slightly more rigid vibe with the font choice for "drome"

## Level Objects
### Pose Spotlight
Under this spotlight area it sends signals to other objects to react based on if the player's current pose matches the pose in the area.
### Pose Camera Area
If you pose on beat in this area a camera shutter will play and it sends out a signal. It tracks the player with a raycast.
### Spinning Platform
If you spin while on top of this platform, it goes up/down. Up counterclockwise, down clockwise.
### Alternating Platform
This platform phases in and out of existance, toggling at a specific interval of beats.
### Beat Block
Similar to the alternating platform but with more control. Appears or dissapears at a set time within an interval that loops.
### Rhythmic Path Platform
This platform travels along a path in a set amount of movement per defined beat interval.