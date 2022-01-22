Any application application goal is processing data. In case of games, we present some world to player and let him interact with it by doing input operations. As result of such operations we get Events which can be used further in Simulation.

The question is: how do we conviniently pass Events to Simulation so Engine user can access them without trouble?

From Engine perspective, we do not work with player input directly. It should be mapped to some Actions in Display layer, so then those actions can be passed to Simulation. 

From Simulation perspective, Actions are used inside of Rules. To be available to Rules, Action can be stored inside of Resource and easily accessed by appropriate Query.

Rule can depend on certain Action types, so there should be way for performance optimizations on rules. If all actions are contained in same resource, we will need to recalculate conditions for every rule that uses Actions. To avoid that we can have some Resource naming convention and mark Action rules as **action_${ActionName}**. To not force user to work with this directly some helper functions can be created to simplify request process.

# Path

Actions are generated on Client-side by Display layer. Engine Client takes them and puts into Network Client. There they are wrapped into UserInputMessage which is used to transoport it to Network Server. Here it's unpacked and passed to Server Simulation by Engine Server. Simulation generates Command every frame to update them.
