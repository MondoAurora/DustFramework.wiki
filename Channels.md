All communication among the entities are done through channels - so this replaces the "function call" with a more sophisticated method (although in a local synchronous case it "translates" to plain function calls).

## Channels vs. function calls

### Response count

In many cases, a function should return multiple items, sometimes a list or hierarchy of different items. In a normal function call, the service should collect the response items into a provided or temporarily created collection and return that. In the case of channels, the service simply puts the items to return into the response channel.

### Stop execution

In the case of a function, the caller has to wait for the service to collect all the data, can't interrupt the process as it does not get the control along the operation. In the case of channels, it gets the response one by one and can request closing the channel anytime. The service should check the channel state after each response sent, and interrupt gracefully if the channel is closed. The channel should not accept any further response after have been closed by the reader; the excess objects can be dumped or runtime error can be reported.

### Interaction

With channels, a real conversation can be arranged between the parties: the service might ask something from the caller by sending a proper message back through the response channel, to which the caller can answer through the original channel. For example a remote client asks the server for an entity; the server sends it, but it refers to other entities that were not sent. If the client has them, the entity can be displayed, otherwise the client asks back the server for the missing referred ones before putting the entity on screen.

### Remote calls

In the case of functions, calling a local or a remote function is naturally different, although the business logic has nothing to do with the actual placement of the objects. This difference is either visible in the code (you have to call the transfer service with the data to be sent, which should be quite similar to the channel interface described here) or you have a complex support on language level to hide this difference (generated proxy objects for the same interface on client, and real implementation on the server side, and a serialization component between the two).

For channels, you see no difference, although you have a direct function call in local, and a whole serialization, stream service in remote case. Furthermore, there is no special code needed or generated, because serializing any entity is a core framework service.

### Asynchronous execution

Your code in dust is generally ready for asynchronous execution, because you put a message into a channel here, and get the response somewhere else. In order to keep things in sync, the channel should have a call stack (it should provide at least the last message to which I have got the current response, but as the channel should support multi-level interaction, it should have the whole stack).

This approach is strange compared to the normal coding habits, but until now I have found it quite manageable price for having a communication source code that can easily be made parallel (this depends on the configuration and the abilities of the current runtime environment).

### Scheduling, delaying

Doing the whole communication by putting messages on channels, it is very easy to delay the execution of a call: the message can be saved and sent to the target later, with no additional coding and without the caller noticing anything at all. The saved messages allows a configured scheduling or creating automatic event responses (in fact, the scheduler is an automated response to the timer event).

## Channels in operation

### Getting a channel

Whatever code you write in dust,

* you do it as a vendor, 
* inside a Module (that is a bunch of sources in the same programming language that will be compiled and linked into a binary), 
* your code is linked to a Type that you or someone else has declared, this will be your environment, and
* you respond to a message sent to "your" aspect instance.

The dust language support module generates an interface in Java or a header file in C that contains all the required imports and also constants that covers all the fields and references of your type and those that your type requires. Then you can request a channel to any referred entities by an API call. As the reference always tell what type that entity is (how it can be used), the channel has a certain type, and that tells what messages can be sent through it: those that can be handled by the target type or those types that the target requires (recursively) because those aspects must be present in the referred entity.

### Channel operations

The channel is always a one-direction component: you can open, flush, close it; and before closing, you can put entities into it. The other end of the channel is an aspect, and the binary attached to it: that is the function that will be called with the message sent.

When the caller requests the channel, it gets attached to the channel as well. When the remote side requires the response channel, it is created for that code and will end in the caller entity, and messages can be sent through it to this and the required aspects. The two channels will then be locked to each other and form a two-way pipe as long as any of the parties close them. In that case all ends should stop the operation and return, and the channel(s) are disposed at the end.

### Messaging api

You have only one function into which the channel messages arrive. In its parameters the code gets the message itself, the channel state (first, continuing, closing, etc.) that it has to handle.

When sending a message (more precisely, when you respond to a message with multiple answers), you should check the return of the function (or the channel status, the API is not clear yet) if you should continue the operation or the other side has closed the channel to interrupt your process.

### Call stack

A called component can open other channels while working, so a tree of channels may be created during a call. Question: if a service calls back the caller through another channel, should the caller know what request started the call chain? Right now I suppose it should not, it feels like a security leak and could lead to unwanted connections among the components. If the service wants to keep the caller informed, it should ask back in the response channel of the call.

Anyways, this interaction scheme is something that is not supported by a normal environment at all: the called code can call back to its caller, and that code does know nothing about from where it was called back.

## Examples

### Reading a file

The file system on a computer is handled by an entity, its "members" are the subdirectories recursively and the files within them. By providing a path, you can select an entity covering a file and send a message that you want to read its content. The reading process is described in [[stream handling]] in details. Here, after sending the read message, you will get multiple response calls with the content of the file. When it finishes, you will also get a close message.

For comparison: when you want to get the content of a select operation in a database, you have to send the same message to your referred data provider set up in the configuration - and you get the same callbacks with the entities in the database. Shortly: there is no difference at all...

### Reading a directory file queue

You have a directory with perhaps multiple files, which appear and disappear randomly, and the files can be appended anytime (a typical log processing scenario).

You send a message to the entity representing the log directory that you want to keep an eye on such files in this way. As a result, the entity sends a message to the scheduler component with the message it should send back regularly, containing the local id of the directory and the target channel (the response of the incoming command).

The scheduler regularly sends a message to the directory entity, which checks the current files, and if any change found, it sends those files a read message (with the last processed position information), and forwards the original response channel to it. The files will be read as above.

You can stop monitoring by sending another message with your channel, then the component clears the scheduler.

### HTML connection with a remote server

This process in inherently asynchronous: the client can't always wait for the server response. It has to initiate the request, register a request id to a local request dispatcher. The request goes to the server, and the client waits for the response stream. The server puts some data into the response and sends it. If the server closes the channel, it has finished the process, the caller component gets the response data and the call is finished. 

On the other hand, if the server does not close the channel, then it has other things to say but it is not ready - the request remains open. The client dispatcher is registered with the scheduler to regularly ping the server. The ping response will contain other responses to the caller, which are processed normally to it, until the server indicates that it was the last message, then the request is unregistered. 

This operation of course is not limited to HTML communication, any remote connection can be extended with this service.