## Web Sockets

WebSocket servers are available under the following ports:
- :3001 - **Host server** - server for users who organize a poker (product owners)
- :3002 - **Client server** - server for the others, who take part in a poker (e.g. dev team)

The communication goes through normal, unencrypted connection (ws://). Server uses JSON to parse incoming and outcoming messages.

### Initialization
To correctly connect and use Web Socket communication, every user has to send initial message to server. It should contains a following body: 
````
{
    roomId: string,
    type: "init-ws"
}
````
`roomId` is an identifier of a room a database. After successful initialization, a server returns a message of type `sockets-ready`. After that, the normal communication can start.

### Usage
By default, one server forwards all the messages to all users connected to other server being in room having given roomId. Every message sent to server should have following parameters:
````
{
    roomId: string,
    type: string,
}
````

### Special message types
- `init-ws` - used to assign connected user to given roomId