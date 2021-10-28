# Concept

Engine consists of client-side and server-side, they are provided as simple classes that run pipeline. They can together run localy on player computer for single player games or remotely for multiplayer. It allows to separate presentation and world logic and make sure it does not mix.

Game world runs server-side and uses [ECR Architecture](./ECR-Architecture). It consists of _**Entities**_, which are game objects that user can build by composing _**Components**_. Entities can be packed as prefabs and loaded later. _**Components**_ are just structures that hold state and tell what Entity is. Engine uses Systems to apply different behaviour to Entities _**Systems**_ are simple functions that are grouped in pipeline and called by Engine every world tick. They take list of Components and update them according to some rules.

After that, Client-side receives world state from server-side and displays it to user. Because client-side might have it's own world view, it runs it's own systems to process world state before it's displayed.

For presentation Engine uses Babylon.js. It's abstracted by namespaces that group functionality related to different aspects of game. User can implement their own namespaces depending on project presentation needs.

Because Engine needs resources for presentation only, it can simulate world on server-side while resources still load on client. 

[Events](./Events) are main sources of game world changes created by player. Also, game can have circular functionalities that run every frame, so world state changes with time. 

Engine has _**Game time**_, which is special abstraction used to allow different time manipulations (for example, slowdown or game pause). Game time can differ from real time and is automatically sinchronized between server and client. Game time should be used for all game logic and is provided to Systems by engine.

# Layers

Engine architecture is divided by layers, they are abstraction levels of engine.

Layers are needed to separate concerns and organize game data flow.

**Engine layers list** going from higher to lower level:

- Server-side
    - Event layer - takes and distributes event inside of engine
    - Time layer - handles internal game time
    - World (Server World) layer - keeps and updates world state
    - Framing layer - filters world state before passing it to player
      
- Networking
  
- Client-side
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
* Server passes framed world state by networking so clients can use is as initial for subsequent Client pipeline ticks

Client pipeline:
* Take events received since last tick
* Pass events and latest framed world data to Preprocessing layer to update client world state
* Pass world state to Presentation layer to update current presentation
* Check user input and pass according events to Event layer

Those pipelines can run as separate applications and only connect by networking world state and events. Because of this, pipelines can have different tick rate. This allows more flexible presentation that depends only on Client performance.

# Presentational context

For each player we need to maintain it's own angle on game world.

Presentational context is collective term that describes everything that's related to single client.

By presentational context we mean:
- Client information that is held on server and used to frame data for this client
- Framed world state that is passed to client-side
- Сlient-side state (e.g., camera entities)
- Objects that support presentation (Actual Babylon.js presentation objects)

In multiplayer, each player has their own presentational context. Also, it's possible to have many presentational
contexts at once in single player, to have different data sets for them, or to render them in several places.

# Shared functionality

Some functionaly is needed both on server and client, so it's designed such way it can be used in both places.

- [Networking](./Networking) - is implemened as abstraction that gives one part to server (NetworkingServer) and another one to client (NetworkingClient)
- Error handling - is implemented as wrapper that can wrap any functions used by Engine and provide customizable Error reporting

# ServerEngine and ClientEngine

ServerEngine and ClientEngine are classes that allow to customize and run pipeline.

They needed to organize data flow on server- and client-side and hold some additional engine state.

ServerEngine constructor takes:
- NetworkServer implementation
- ErrorHandleWrapper function
- Array of Systems for pipeline
