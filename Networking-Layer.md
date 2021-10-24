# Networking layer

Networking layer is separate layer to transfer data between server-side and client-side.
It's not aware of data it transfers, but it can be listened to by user and customized. Also, it doesn't know
about other layers, Engine handles their communication.
Networking layer transfers data using abstract protocol, so it can be done using Websockets or transferred 
locally in single-player games.

## Domains:

- Providing customizable layer to transfer data between server-side and client-side