# What is Worldscapes Engine?

Worldscapes Engine is data-driven framework for game development. It wraps Babylon.js to use it in presentation 
layer.

# Goals

* Provide architecture for game development as complete solution, both for online or single player games
* Abstract Babylon.JS for presentation layer and provide more organized API over it
* Extend Babylon.JS presentation functionality with custom features that are needed for complete game lifecycle

# Features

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

# Concept

Engine consists of client-side and server-side, they are provided as simple classes that run pipeline. They can both run localy on player computer for single player games or remotely for multiplayer, but anyway it allows to separate presentation and world logic and make sure it does not mix.

Game world runs server-side. It consists of _**Entities**_, which are game objects that user can build by composing _**Components**_. Entities can be packed as prefabs and loaded later. _**Components **_are just structures that hold state and tell what Entity is. Engine uses Systems to apply different behaviour to Entities _**Systems**_ are simple functions that are grouped in pipeline and called by Engine every world tick. They take list of Components and update them according to some rules.

After that, Client-side receives world state from server-side and displays it to user. Because client-side might have it's own world view, it runs it's own systems to process world state before it's displayed.

For presentation Engine uses Babylon.js. It's abstracted by namespaces that group functionality related to different aspects of game. User can implement their own namespaces depending on project presentation needs.

Because Engine needs resources for presentation only, it can simulate world on server-side while resources still load on client. 

_**Events**_ are main sources of game world changes created by player. Also, game can have circular functionalities that run every frame, so world state changes with time. 

Engine has _**Game time**_, which is special abstraction used to allow different time manipulations (for example, slowdown or game pause). Game time can differ from real time and is automatically sinchronized between server and client. Game time should be used for all game logic and is provided to Systems by engine.

# Layers

Engine architecture is divided by layers, they are abstraction levels of engine.

Layers are needed to separate concerns and organize game data flow.

**Engine layers list** going from higher to lower level:

- Server-side pipeline
    - Event layer - takes and distributes event inside of engine
    - Time layer - handles internal game time
    - World (Server World) layer - keeps and updates world state
    - Framing layer - filters world state before passing it to player
      
- Networking
  
- Client-side pipeline
    - Preprocessing (Client World) layer - keeps client entities, updates world state received from server
    - Presentation layer - displays world state to player and receives input


Every frame engine updates world by processing events accumulated last frame. Processing starts from the highest 
layer and goes to the lowest.

Layers are not aware of each other, they are organized and interconnected by engine itself. It's needed to 
improve engine extensibility and make it easier to work with layers. Basically, layers take input and produce
output by chain each frame.

# Data flow

Engine organizes data flow and makes it unidirectional. 

Engine has two separate pipelines that can update separately. 

Server pipeline:
* Take new events were received since last tick
* Pass events to World layer and update world state
* Pass world state to Framing layer and distribute framed world state to clients
* Clients receive framed world state and use is as initial for all Client pipeline ticks until next update

Client pipeline:
* Take events received since last tick
* Pass events and latest framed world data to Preprocessing layer to update client world state
* Pass world state to Presentation layer to update current presentation
* Check user input and pass according events to Event layer

Since those pipelines only syncronize by world state, they can run separately and have different tick rate.

# Presentational context

For each player we need to maintain it's own angle on game world.

Presentational context is collective term that describes everything that's related to single client.

By presentational context we mean:
- Client information that is held on server and used to frame data for it
- Framed world state that is passed to client-side
- Logic that manages client-side entities (e.g., cameras, sounds)
- Logic that displays resulting world state to player on client-side

In multiplayer, each player has their own presentational context. Also, it's possible to have many presentational
contexts at once in single player, to have different data sets for them, or to render them in several places.

# Shared functionality

Some functionaly is needed both on server and client, so it's designed such way it can be used in both places.

- Networking - is implemened as abstraction that gives one part to server (NetworkingServer) and another one to client (NetworkingClient)
- Error handling - is implemented as wrapper that can wrap any functions used by Engine and provide customizable Error reporting

# ServerEngine and ClientEngine

ServerEngine and ClientEngine are classes that allow to customize and run pipeline.

They needed to organize data flow on server- and client-side and hold some additional engine state.

ServerEngine constructor takes:
- NetworkServer implementation
- ErrorHandleWrapper function
- Array of Systems for pipeline
