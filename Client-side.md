# Merge layer

Merge layer simply takes update from server and updates client world state using it.

# Preprocessing

Preprocessing logic is working with client world state before it goes to display layer. It run ECR simulation as on server, but does different things with it (movement interpolation, managing client-exclusive entites)

Also, some entities exist only client-side (for example, camera). So, their logic stays in preprocessing layer.

# Presentation

Presentation logic is client-side logic that take resulting world state from preprocessing layer and presents it to user.

Presentation side should be described and built as separate part while Engine can be tested with some simplified version of it.

## Clent presentation feature domains

- Audio
- Cameras
- User interface
- Resource management
- User input