# Description

Client side consists of two parts - Preprocessing and Presentaion.

In multiplayer, each player has their own presentational context. Also, it's possible to have many presentational contexts at once in single player, to have different data sets for them, or to render them in several places.

Because of that, by **game instance** we mean input and world layers with all presentational contexts that exist inside of game.

_Presentational layer as World layer implements ECS to work with state. Because of that, ECS should be implemented abstractly no matter in which layer it works._

# Framing

Since in multiplayer users can see different parts of the world as well as have their own view on it, we need to frame (aka filter) world state before passing it to client. This is where framing logic comes into play.

Engine uses framing logic on server-side. It passes world state with client-related information to framing logic, so it can remove all private, restricted or excessive information before it goes to client-side.


# Preprocessing

Preprocessing logic locates on client-side and is working with state before it goes to display. It takes framed world state, might process it and also add exclusive client-size entities to it.

Also, some entities exist only client-side (for example, main menu). So, their logic stays in preprocessing layer.

## Domains

- Audio
- Cameras
- User Interface
- Resource management
- Customizable inputs


# Presentation

Presentation logic is client-side logic that take resulting world state from preprocessing layer and presents it to user.
