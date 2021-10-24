Engine organizes data flow making it unidirectional. Data flows from higher layers to lower ones each
frame.

Engine regulates data flow, so it flows in one direction:

- Events come and stay stacked in server-side Event layer until next frame
- Then, engine World layer processes events, changing world state
- Then, engine Framing layer filters updated world state and passes it to client-side
- Then, world Preprocessing layer on client-side does local world state changes, 
  and passes state to Display layer
- Then, display layer updates game presentation for player
- Then, player does input and this input goes back to Event layer