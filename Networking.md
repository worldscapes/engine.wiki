Networking layer is abstraction that provides customizable layer to transfer data between server-side and client-side.

It's not aware of data it transfers or any other layers, Engine uses networking layer inside to connect server and client-side parts.
Networking layer is responsible both for translating output of Server to Client and output of Client to Server. It allows data to cycle though pipeline.

Networking layer transfers data using abstract protocol, so it can be done using Websockets or transferred locally for single-player games.

Networking layer should ensure packet-loss and connection-loss security.

Each implementation of networking layer should consist of two parts: 
* **NetworkingServerAdapter**
* **NetworkingClientAdapter**

# Translation

Networking adapters are only responsible for interchanging data between Client and Server, data itself should be translated (transformed) into messages by separate abstraction layer. This layer takes data and converts it into different types of messages or decodes messages back to data.

# Server

Networking server is special because it can send data to different clients. 
This is why data is passed with client info (id) to networking server. All needed client data is contained inside so it will automatically find needed connection and use it.

# Features 

List of features expected from networking layer:
* Custom messaging adapters
* Injection of additional pre/afterprocessing strategies for messages both in client and server adapters
* Automatic time syncronization between client and server
* Automatic ping test (which updates current ping values on server every second)

> NetworkingAdapter should allow customizable authentication strategies

# Api

## ServerAdapter
* `onMessage: (messageData: any) => void` - callback that will be called to handle received messages
* `sendToClient(clientIdArray, messageData): void`
* `sendToAll(messageData): void`
* `getClientsList(): ClientInfo[]`

## ClientAdapter
* `onMessage: (messageData: any) => void`
* `sendMessage(messageData): void`

# Example of Webscoket networking adapter

```typescript
    
// Server side
const serverAdapter = new WebsocketServerAdapter({
  port: 11112,
});

// Client side
const clientAdapter = new WebsocketClientAdapter({
  url: 'some-server-url',
  port: 11112,
});

```

# Example of Local networking adapter

```typescript

// Server side
const serverAdapter = new LocalServerAdapter({});

// Client side
const clientAdapter = new LocalClientAdapter({
  // Since client has direct link to server instance, they can bind to each other to pass data immidiately
  server: serverAdapter
});

```