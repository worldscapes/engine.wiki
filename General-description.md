# What is Worldscapes Engine?

Worldscapes Engine is data-driven framework for game development. It wraps Babylon.js to use it in presentation 
layer.

# Engine Goals

* Provide architecture for game development as complete solution, both for online or single player games
* Abstract Babylon.JS for presentation layer and provide more organized API over it
* Extend Babylon.JS presentation functionality with custom features that are needed for complete game lifecycle

# Expected Features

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

# Engine Concept

Engine consists of client-side and server-side, they are provided as simple classes that run pipeline. They can both run localy on player computer for single player games or remotely for multiplayer, but anyway it allows to separate presentation and world logic and make sure it does not mix.

Game world runs server-side. It consists of _**Entities**_, which are game objects that user can build by composing _**Components**_. Entities can be packed as prefabs and loaded later. _**Components **_are just structures that hold state and tell what Entity is. Engine uses Systems to apply different behaviour to Entities _**Systems**_ are simple functions that are grouped in pipeline and called by Engine every world tick. They take list of Components and update them according to some rules.

After that, Client-side receives world state from server-side and displays it to user. Because client-side might have it's own world view, it runs it's own systems to process world state before it's displayed.

For presentation Engine uses Babylon.js. It's abstracted by namespaces that group functionality related to different aspects of game. User can implement their own namespaces depending on project presentation needs.

Because Engine needs resources for presentation only, it can simulate world on server-side while resources still load on client. 

_**Events**_ are main sources of game world changes created by player. Also, game can have circular functionalities that run every frame, so world state changes with time. 

Engine has _**Game time**_, which is special abstraction used to allow different time manipulations (for example, slowdown or game pause). Game time can differ from real time and is automatically sinchronized between server and client. Game time should be used for all game logic and is provided to Systems by engine.