# Developement process

Since design decisions require to think forward it's not always possible to find right solution beforehand. Because of that Engine can evolve over development process and change how they work.

Trying to think over everything before doing can lead to wrong design solutions and stagnation on some problems, but too few preparation leads to mess and product which does not achieve it's goals.

To avoid such problems, development should be based on iterations:
1) Describe all thoughts about feature / problem in appropriate documentation article
2) Do basic implementation / solution which is not optimized and can be easily replaced later
3) Repeat again

Imporant point is that all features should be documented before implementation.

# Roadmap

- General structure
  - Server side
    - ~~API Object~~
    - ~~Basic update ticks~~
  - Client side
    - ~~API Object~~
    - ~~Basic update ticks~~
  - ~~Typing tools~~
  - Error handling
- Server-side simulation:
  - ECR:
    - ~~Store~~
      - Standartized snapshot
    - ~~Entities~~
    - ~~Components~~
    - ~~Resources~~
    - ~~Rules~~
      - ~~Rule basis~~
      - ~~Custom rule injection~~
      - Queries
        - ~~Component lookup~~
        - Combination function
        - Filtering
      - ~~Conditions~~
      - ~~Body~~
      - ~~Typing~~
  - ~~Commands~~
    - ~~Custom command handler injection~~
    - ~~Rule world update handlers~~
- Framing 
  - Abstraction basis
- Merging
  - Abstraction basis
- Network
  - ~~Server basis~~
  - ~~Client basis~~
  - ~~Connection~~
  - ~~Messages~~
  - Time synchronization
  - Ping test
  - Translation
  - ~~Sending server world state~~ (Temporary)
  - ~~Sending commands from client~~
- Validation layer
- ~~Client-side simulation~~
- Display
  - ~~Method to receive world state~~
  - ~~Callback to provide input to Engine~~

# Potential improvements after Worldspaces Poker POC:
1. Engine configuration should be as simple as possible. User should not care about Engine parts syncronization and moment when parts are ready to use.
2. Write comments for all API objects
3. Change DisplayApi.onInput() since it has reverced dependency direction and is counterintuitive
4. Server and Client should be separate packages to avoid unused code
5. Ability to add more conditions to Rule as mixins