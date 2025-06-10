# CCL4 - Retro Horror Game (Working Title)

Team: Miloradova Aleks, Schmidt Raphael, Schodder Karl

[INSERT TITLE HERE] is a retro-styled horror game created in Unity during the 2-week Creative Code Lab. Inspired by PS1 aesthetics and classic survival horror games, it aims to immerse the player in an eerie atmosphere which they have to explore while evading zombies. 

## First Milestone - Basic Prototype (10.6.)
The following systems are (mostly) implemented and functional.
**Basic Player Systems**
**Basic Game Mechanics**
**Basic Environment**

We have accomplished our first milestone on 10.6.
In order to gather feedback and to see if the implemented systems and functionality are working and interacting with one another correctly, we created a basic prototype. The player can walk around the terrain and explore the blocked out parts of the scene. Finding keys and opening the corresponding doors is the main feature of the prototype. Basic enemy pathing logic is implemented as well and, although it is still in development.

## Current Progress (6.6. - 9.6.)
### Player Systems
#### First Person Controller
We currently have a basic player controller that allows for simple movement and jumping.
#### Interact & Inventory Systems
In order to interact with items, such as collectible keys or unlockable doors, and be able to store them, basic interact and inventory systems have been implemented. The core functionality of these systems is functional at the moment but still needs to be refined and then further built upon.
## Game Mechanics
### Key-Door Pairing System & Random Key Spawns
The logic so that only a specific key opens the corresponding door has been implemented. Since progressing through the game will be very linear, we decided to at a bit of randomness. Each key the player has to collect can spawn in multiple different locations. Additionally, the key that opens the first door will not always be the same. We implemented a system that assigns a random symbol to each key-door pair.
e.g. On the first playthrough the first door might have a skull symbol, so the player has to find the skull key which spawned at location X. On the second playthrough the first door can have a different symbol, e.g. a diamond, and the player has to look for the diamond key instead of the skull key.
### Zombie Pathing System
WIP
## Environment
### Scene Blocking
After testing the implemented systems and logic, we started to block out parts of the environments. WIP
### Scene Terrain
The game takes place on an island. We manually created a fitting terrain using Unity's terrain building tool. Around the island terrain, we placed a large plane with a water shader material.
### Dither Shader
In Order to capture the retro-game aesthetics, we created a dither shader and passed it to the Unity renderer.

### Next Milestone (13.6./15.6)
UI System
Refactor/Update already existing systems
Start replacing placeholder assets
Build actual levels/scenes
Start work on animations
Start work on sound & music design/integration