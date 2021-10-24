# General description

Engine Architecture is split by layers. Layers are abstraction levels of engine.

They are needed to separate concerns and organize game data flow.

**Engine layers list** going from higher to lower level:

- Server-side pipeline
    - Event layer
    - Time layer
    - World (Server World) layer
    - Framing layer
      
- Networking
  
- Client-side pipeline
    - Preprocessing (Client World) layer
    - Presentation layer


Every frame engine updates world by processing events accumulated last frame. Processing starts from the highest 
layer and goes to the lowest.

Layers are not aware of each other, they are organized and interconnected by engine itself. It's needed to 
improve engine extensibility and make it easier to work with layers. Basically, layers take input and produce
output by chain each frame.