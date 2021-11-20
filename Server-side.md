# World layer

World layer contains game world state as single data structure. Its responsibility is to process and update it
according to events that come from Event layer. 

After World layer processed all events, world state snapshot goes to Presentational layer.

Except event processing, World layer can have recurring tasks to update world state with time. Those tasks can 
run and stop depending on world state.

This layer can be local for single-player games and remote for multiplayer.

World layer passes only updates to presentation layer, so it compares new state value after applying all changes
with old state.

## Domains

- Scene entities organization
  World layer organized game entities by Entity-Component-System pattern  

- World persistence
  We can save game state server-side

- Server-side aspects
    - AI
    - Physics
    - User Input reactions


## Architecture

World layer keeps world state in a single structure.
Structure is Record with Entities, each Entity is a set of Components handled by Systems.

Systems perform changes of world state. They are pure functions, that take world state and any needed extra data, and returns updated copy of it. Those functions can be closured by container functions to provide additional cache. 

Since systems are pure functions, they can be easily covered with tests.

### Server Engine Example

```typescript
const engine = new ServerEngine({

  // Network server implementation that will be used by Engine
  networkServer: new NetworkServer(),

  // List of systems for pipeline, in order of execution
  systemsPipeline: [
    buildDamageSystem({ enableLogging: true }),
  ],

  // Function that will handle errrors if they happen inside of entity
  errorHandlerWrap: callback => {
    try {
        return callback;
    } 
    catch (error) {
        // handling

        throw new HandlerWrapWorkedError(); // this is needed to notify Engine that error was handled, so it keeps old component states
    }
  }
});
```

# Framing layer

Framing layer serves several purposes: 
- Server data security
- Network load decrease
- Giving different players different world view

Since in multiplayer users can see different parts of the world as well as have their own view of it, we need to frame (filter, transform) data we pass between client and server. 

Framing layer processes world state before passing it to client. Engine passes world state with client-related information to framing layer, so it can remove all data that is private for server, user restricted or excessive (not needed on client) before world state goes to client-side.

Also, framing layer takes events that come from client and filters them before they go to world simulation layer.

> Potentialy, this layer can be also implemented using ECS pipeline. The only difference is that world state is passed here with additional player entity 
> that contains information about current client.  
> This pipeline will be run for every client, so it should be pretty fast to not overload server. Also, it just filters data, so it should return new 
> version of state that will be returned to user