# Problem

How to synchronize server world state and client world state.

# When Client world state is created

Next tick after new client connected server sends entire server-side state to client via network. This state should be taken as initial client state.

This allows clients to reconnect at any moment.

# How Client world state is updated

Every Server simulation tick Server world state is updated. This update should be passed to Client and applied to Client world state.