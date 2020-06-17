# Message Queues

## Queue Server

A **Queue Server** is a stand-alone server that runs independently and is responsible for routing events and messaging between clients.
- messages are stored in a queue data structure and sent to the clients, once a message is received it will be removed from the queue.
- unlike real-time messaging systems, in queue messaging systems, if you lost connection, the message will wait in the queue and be delivered to you when you've connected again => temporary message storage when the destination program is busy or not connected.
- clients can publish a message into the server and can subscribe to receive messages of type

## Message Queues

A **Message Queue** provides an asynchronous communications protocol, which is a system that puts a message onto a message queue and does not require an immediate response to continuing processing

## Messages

A **Message** is a package of information.
- messages are categorized by:
  - `queue`:  
    which general bucket does this message belong.  
    for example “Database Events”, “Filesystem Events” 
  - `event`:  
    what event has happened, like “delete, add, update, connection lost, error”, etc.  
  - `payload`:  
    data associated with the event, like  “record id, record information, error text”, etc.
  


