## What is Worldscapes Engine?

Worldscapes Engine is data-driven framework for game development. It wraps Babylon.js to use it in presentation 
layer.

## Engine Goals

* Provide architecture for game development as complete solution, both for online or single player games
* Abstract Babylon.JS for presentation layer and provide more organized API over it
* Extend Babylon.JS presentation functionality with custom features that are needed for complete game lifecycle

## Expected Features

- Uni-directional data-flow
- Both client-side and server-side support
- Separate presentational and game world logic
- Separate state and behaviour
- Game world persistence from a box
- Clear separation of different aspects of game
    - Network
    - Graphics 
      - Animation
      - Modeling
      - Rendering
      - Texturing
      - Effects
    - GIU
    - Sound
    - AI 
    - Physics
    - Input
- Event-based user interactions
- Composable game entities
- Independent testing of game entities
- Lazy loading of game resources

## Engine Concept

Engine consists of client-side and server-side, they are provided as simple classes that run pipeline. They can both run localy on player computer for single player games or remotely for multiplayer, but anyway it allows to separate presentation and world logic and make sure it does not mix.

Game world runs server-side. It consists of entities, which user can build by composing components. Entities can be packed as prefabs and loaded later. Components are just structures, to handle their states Engine uses Systems. Systems are simple functions that are grouped in pipeline and called by Engine every world tick.

Engine needs resources for presentation only, so it can simulate world on server-side while resources still load on client. 
For presentation Engine uses Babylon.js. It's abstracted by namespaces that group functionality related to different aspects of game. User can implement their own namespaces depending on project presentation needs.

Events are main sources of game world changes created by player. Also, game can have circular functionalities that run every frame, so world state changes with time. 

Engine has special abstraction which automatically keeps track of game world time, because it can differ from real time and allow different time manipulation (for example, slowdown or game pause). World time should be used for all game logic.