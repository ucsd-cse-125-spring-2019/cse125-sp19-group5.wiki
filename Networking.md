# Sending Data
## `NetMessage`
`NetMessage` is an enum in the Shared project. This is used to give a name to a message being sent over the network. Each message that gets sent needs one. The name is used so handlers can be set up for certain messages.

So when setting up a new type of message, we just need to add a new entry to the enum. For example:
```c++
// Shared/Networking/NetMessage.h
enum NetMessage {
    ...
    TEST_MESSAGE
}
```

## `NetBuffer`
To actually send data, the data needs to be stored in a `NetBuffer`. The `NetBuffer` class is responsible for packing the data into an array of bytes which can be sent over the network and adding creating a header so the data can be read later.

To write stuff into a buffer, we first need an instance of `NetBuffer`:
```c++
NetBuffer buffer(NetMessage::TEST_MESSAGE);
```
The `NetBuffer` constructor takes in a `NetMessage`. This will determine the type of message being sent.

Data can be written to `buffer` using the `NetBuffer::write<T>(value)` function, where `T` is the type of the data being written (`int`, `float`, `vec3`, etc...). Note that `T` must be some type where the data in memory is contiguous. So, `std::vector` cannot be used.

So, we can write some basic data to the buffer:
```c++
buffer.write<std::string>("Hello, world!");
buffer.write<int>(12345);
buffer.write<float>(3.14);
```

## Actually Sending Data
### To the Server
Data can be sent from the client to the server using the `Network::send(NetBuffer&)` function. So, using the previous examples, we can send `buffer` using
```c++
Network::send(buffer);
```

### To a Client
Sending data to a client/many clients is slightly different since the server has many connections, whereas the client only has one connection, to deal with. First, we need to get the correct `Connection` instance for that client. We can get all of the active connections in the `Network::connections` array. To send data to a specific connection, you can call the `Connection::send(NetBuffer&)` function.

Here is an example where a message gets sent to everyone:
```c++
for (auto &connection : Network::connections) {
    if (connection != nullptr) { // Make sure to check this!
        connection->send(buffer);
    }
}
```

The `Network::broadcast(NetBuffer&)` function does this, so it can be used as a shortcut.

# Receiving Data
Usually, when data is sent from the client or server, the receiving end will want to do something with the data. Handlers, which are functions that take in a `Connection` pointer as the first parameter and `NetBuffer` reference as the second argument and return void, are set up to be called when messages with a certain type of `NetMessage` are received. The `Connection` pointer is the connection that sent the message and the `NetBuffer` contains the data that was sent.

To get the data from a `NetBuffer`, the analagous `NetBuffer::read<T>()` function can be used where `T` is the type of thing being read. **Reads must be called in the same order as writes!**

## On the Server
The `Connection` class has a `on(NetMessage message, Connection::MessageHandler handler)` method which will make it so when a message is received by the connection with the same `NetMessage` type, `handler` will be called.

So, to receive messages from the previous example, one would use:
```c++
// Assuming connection is some Connection*
connection->on(NetMessage::TEST_MESSAGE, [](Connection *c, NetBuffer &buffer) {
    auto theString = buffer.read<std::string>();
    auto theInt = buffer.read<int>();
    auto theFloat = buffer.read<float>();
    std::cout << "theString = " << theString << std::endl;
    std::cout << "theInt = " << theInt << std::endl;
    std::cout << "theFloat = " << theFloat << std::endl;
});
```

## On the Client
The client has the function `Network::on(NetMessage, NetBuffer&)` which works similarly.

# `Serializable`
`Serializable` is an interface for objects that can be serialized into a `NetBuffer`. `Serializable` contains two public member functions:
1. `serialize(NetBuffer &buffer)`: Writes some representation of the calling object to the end of the given buffer.
2. `deserialize(NetBuffer &buffer)`: Reads the representation of the calling object from the beginning of the given buffer into the calling object.

This is useful for structs that may contain data that cannot be written directly to a buffer correctly (like vectors).

## Sending `Serializable` objects
To send a `Serializable` object from the client to the server, the `Network::send(NetMessage message, Serializable &obj)` overload can be used which sends a message of type `message` containing the serialized data for `obj`.

There is a similar overload for `Connection::send` and `Network::broadcast` on the server.

## Receiving `Serializable` objects
Suppose `MyObject` is a serializable object. If `MyObject` was serialized to a `NetBuffer`, it can be deserialized from the buffer by creating a new `MyObject` and calling `MyObject::deserialize(NetBuffer)`.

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