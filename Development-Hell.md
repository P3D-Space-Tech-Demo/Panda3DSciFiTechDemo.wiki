The development of the Panda3D Tech Demo (2021) has not been without challenges which our team has overcome through study, hypothesis, collaboration, and testing. Designing a video game is hard work which comes with a tall software and design stack.

1. **Initial Planning Stage: The Panda3D Forum**
- Why are we building a tech demo for a 20 year old game engine?
    - Panda3D is an advanced game engine which takes years to master. Our community lacked a whole engine Showcase which demonstrated modern Panda3D programming and exposed most or all of the features that a serious developer would be looking for to rapidly develop something complex from scratch.

- Initial inspiration from Epihaius
    - Sample Program arguments
    - "Why not a tech demo?"

- Initial collaboration in the Collaborative Sci-Fantasy Tech Demo thread
    - Recruitment did not go entirely as expected.
    - There were only three experienced Panda3D programmers available to work on the demo, in the world apparently.
    - We experienced design fragmentation at the earliest stages, debating whether or not to integrate the features of greatly differing internal Panda3D systems. 
    - Perhaps we shouldn't design an entire planet, that might be hard.
    - Implementing a procedural generation system for arbitrary spacecraft models is a bit tricky, and on occasion, a bit _twitchy_.
    - A GitHub organization was created to support long-term tech demo development with the initial three developers.
    - We took our collaboration to a private thread in order to make wild guesses and mistakes, and build the tricks that eventually become production quality code.

2. **Development Hell**
- How is a "proper" Panda3D instantiation conducted?
- Design of the asset hierarchy, common.py , and module minimalism
- Support for the instantiation of OOP and Structured design styles

- Building out the procedural generation demo
    - Should we use AI to move the bots and drones, Intervals, or vector interpolation?
    - Segmentation of bot emergence volumes via elevator shafts
    - Switching to an entirely Interval based format for the bots
    - Studying the movement of quadcopter drones in order to produce compelling Interval-based procedural drone motions
    - Platform-specific visual differences emerged with light attenuation that required positive vertex normalization to fix
    - Implementation of multiple discrete PBR shaders for node-level application and platform visual consistency
    - The PBR based 3D modeling slog continues ever forward!
    - Implementation of holo.py
    - Solving the Material texture asset problem by leveraging customized https://cc0textures.com/ free PBR Materials with Blender 2.9
    - Solving .gltf collision modeling the preloaded way, Part 1
    - Designing and implementing Section-based loading with menu integration
    - Implementing "pause game" functionality for an entire game stack for the first time, and ultimately succeeding
    - Design and animation of a fully rendered starship cockpit exterior and interior
    - The character is 15 feet tall, that's okay right?
    - Procedural normal-mapping of a spacesuit and armature design
    - Oh, so the Panda3D forum thread limit is 499 posts before being auto-locked? 
    - ...that's interesting, Collaborative Sci-Fantasy Tech Demo Part 2 engaged

- Building out the space simulator
    - Conventional or Newtonian movement?
    - Shader integration woes and reliefs
    - Design of the soft cam and movement effects
    - Design of the spherical portal system
    - Solving .gltf collision modeling the preloaded way, Part 2: Spherical Portal Tunnel Edition

- Building out the first person shooter "Many Worlds" showcase
    - Character controller design
    - Implementing model-relative particle effects for timed animations