# CCL4 - Retro Horror Game (Working Title)

Team: Miloradovic Aleksandar, Schmidt Raphael, Schodder Karl

When The Bells Toll is a retro-styled horror game created in Unity during the 2-week Creative Code Lab. Inspired by PS1 aesthetics and classic survival horror games, it aims to immerse the player in an eerie atmosphere which they have to explore while evading zombies. 

## Our Vision For The Game
We want to honor the classic exploration + horror games from the past, capturing their unique style
**WIP**

## First Milestone - Basic Prototype (10.6.)
The following systems are (mostly) implemented and functional.

**Basic Player Systems**

**Basic Game Mechanics**

**Basic Environment**

We have accomplished our first milestone on 10.6.
In order to gather feedback and to see if the implemented systems and functionality are working and interacting with one another correctly, we created a basic prototype. The player can walk around the terrain and explore the blocked out parts of the scene. Finding keys and opening the corresponding doors is the main feature of the prototype. Basic enemy pathing logic is implemented, although it is still in development.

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
The logic flips zombies between 3 states, two of which are closely linked: idling and pushing. In the idling state the zombie just turns, shuffles around, etc. When a zombie enters another zombie's "personal space" the latter enters the "pushing" state where it leaves the former zombie's territory. During this pushing and idling, zombies show a slight preference for movements towards the player. This seems to have them moving towards the player in a natural "fluid-esque" manner, while still looking sufficiently random.

In their "chasing" state, which can be activated by the player entering their detection radius, or manually (will be implemented for certain parts of the game) the zombies will actively seek out the player, avoid obstacles by pathfinding, and only give up chasing the player 60 seconds after the player has entered and then left their vision radius. This is so that if we set some or all the zombies to chase the player, they will find them on the map, wherever the player is, and not give up chasing the player until they've at least spotted them once.

Currently we are working on some issues with the pathing, primarily fixing an issue where the zombies seem to politely "take turns" while chasing the player, when their paths intersect. 

The navigation was done using NavMeshAgent and Navigation AI.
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