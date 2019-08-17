### Read
  * [Rooms and Namespaces](https://socket.io/docs/rooms-and-namespaces/)
    * Default namespace We call the default namespace / and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default.
    * Custom namespaces To set up a custom namespace, you can call the of function on the server-side:
This namespace is identified by io.sockets or simply io:
    * Rooms Within each namespace, you can also define arbitrary channels that sockets can join and leave.
    * Joining and leaving You can call join to subscribe the socket to a given channel:
  * [Remote Connections](https://socket.io/docs/rooms-and-namespaces/#Sending-messages-from-the-outside-world)
    * Sending messages from the outside-world
    * In some cases, you might want to emit events to sockets in Socket.IO namespaces / rooms from outside the context of your Socket.IO processes.
    * There’s several ways to tackle this problem, like implementing your own channel to send messages into the process.
    * To facilitate this use case, we created two modules:
      * socket.io-redis
      * socket.io-emitter


### Bookmark
  * [Socket.io Emit Cheatsheet](https://socket.io/docs/emit-cheatsheet/)
