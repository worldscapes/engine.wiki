# What is Worldscapes Engine?

Worldscapes Engine is data-driven framework for game development. It wraps Babylon.js to use it in presentation 
layer.

# Engine goals

* **Structured** - Provide architecture for game development as complete customizable solution, both for online or single player games
* **Minimalistic** - Engine core designed to be simple and easy to use
* **Immutable** - Engine maintains Component immutability to avoid state inconsistence bugs and make logic more predictable / testable
* **Flexible** - Engine allows customization by replacing different parts
* **Distributed** - Easy multiplayer configuration from the box

# Features

- Uni-directional data-flow
- Both client-side and server-side support
- Customizable presentation layer
- Separate presentational and game world logic
- Separate state and behaviour
- Game world persistence from a box
- Clear separation of different aspects of game
  - Game world simulations
  - Networking
  - Presentation
    - Graphics 
      - Animation
      - Modeling
      - Rendering
      - Texturing
      - Effects
    - GIU
    - Sound
    - Input
- Event-based user input processing
- Composable game entities
- Simple independent testing of game simulation logic
- Lazy loading of presentational game resources
