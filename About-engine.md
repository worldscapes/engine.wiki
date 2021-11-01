# What is Worldscapes Engine?

Worldscapes Engine is data-driven framework for game development. It wraps Babylon.js to use it in presentation 
layer.

# Engine goals

* **Structured** - Provide architecture for game development as complete customizable solution, both for online or single player games
* **Minimalistic** - Engine core designed to be simple and easy to use
* **Performant** - Higher performance achieved by using Entity-Comoponent-System pattern
* **Immutable** - Engine maintains Component immutability to avoid state inconsistence bugs and make logic more predictable / testable
* **Customizable** - Engine allows extension or replacement of it's parts 

# Features

- Uni-directional data-flow
- Both client-side and server-side support
- Customizable presentation layer
- Separate presentational and game world logic
- Separate state and behaviour
- Game world persistence from a box
- Clear separation of different aspects of game
  - World logic
    - AI 
    - Physics
  - Network
  - Graphics 
    - Animation
    - Modeling
    - Rendering
    - Texturing
    - Effects
  - GIU
  - Sound
  - Input
- Event-based user interactions
- Composable game entities
- Independent testing of game entities
- Lazy loading of game resources
