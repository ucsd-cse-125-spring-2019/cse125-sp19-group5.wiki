# Network Namespace
The `Network` namespace just holds functions and variables needed for networking.

## Shared
Both the server and client have access to the `Network::poll()` function which should be called every frame/tick so the networking events can happen.

## Server
The following variables are available for use serverside:
#### `Network::connections`
This is an array of pointers to `Connection` instances of size `MAX_PLAYERS` (a constant for the maximum number of players that are allowed to be connected to the server at one time). This can be used to get all of the connected players.
Note that this *can* contain `nullptr`.

Example:
```c++
int numConnected = 0;
for (auto connection : connections) {
    if (connection != nullptr) {
        numConnectedPlayers++;
    }
}
std::cout << "There are currently " << numConnected << " active connections." << std::endl;
```

The following functions are available for use serverside:
#### `Network::init(int port)`
This function sets up the server so it can start to accept connections, send data, and receive data on the given port. This should just be called once when the server starts. For example, `Network::init(1234)` would make it so clients can connect to the server on port 1234 and start to send/receive data.

#### `Network::broadcast(const NetBuffer &buffer)`
Sends a message (using `buffer` for data) to all connected users.

#### `Network::broadcast(NetMessage message, const Serializable &obj)`
Sends a message with `message` as the message type and `obj` as the only data in the message to all connected users.

#### `Network::onClientConnected(ConnectionHandler handler)`
Makes it so `handler`, which should be a function that takes in a `Connection*` and returns `void`, is called when a client connects to the server. `handler` will be called with the new connection as the first parameter.

Example:
```c++
// Sends a string to clients when they first connect and have clients
// print the message they receive.

// Assuming GREETING has been added as an enum to NetMessage in Shared
// CLIENT:
Network::on(NetMessage::GREETING, [](Connection *c, NetBuffer &buffer) {
    std::cout << buffer.read<std::string>() << std::endl;
});

// SERVER:
Network::onClientConnected([](Connection *c) {
    NetBuffer buffer(NetMessage::GREETING);
    buffer.write<std::string>("Hello!");
    buffer.finish();
    c->send(buffer);
});
```