# Description

Networking layer is transfers data between server and clients.

It's not aware of data it transfers or other layers, Engine handles their communication.

Networking layer transfers data using abstract protocol, so it can be done using Websockets or transferred locally for single-player games.

Each implementation of networking layer should consist of two parts: 
* NetworkingServer which implements INetworkingServer
* NetworkingClient which implements INetworkingClient

# Domains

* Providing customizable layer to transfer data between server-side and client-side