Stream handling or "frontend" is a core interface of any application: the streams are the backbone, the actual implementation of the channel concept.

## Concepts

### What is a stream?

A stream is technically an array of bytes coming in or going out of a software. From the application viewpoint, the stream always contain data, it is a physical form of information that is pushed into the stream following a set of rules, and transparently read back out from it. 

So the first attribute of the stream that it has a direction: we have a writer and a reader end. Although we have several implementation where we can read and write the same stream object, it never is a technical issue to separate the two, and perhaps have a pipe covering the directions.

If I go further and check the [[channels]] section, the reader and writer are in fact totally different: writing is a synchronous operation with the control on my side, while reading is an asynchronous reaction to an external event. I can register myself to a stream to be notified when it has something for me, but waiting for it on my control side is totally useless. Consequentially, in dust you only need a channel to write into - reading means you will get object on an incoming channel to be processed.

### Data content

The data on the two ends of a stream is different. I put an object into it, it becomes an XML formatted text or a binary serialized form; I receive a byte array from the network and it becomes a data object again. 

The less I know about this conversion, the simpler the interface between my code and the stream is the better. The purest imaginable interface (and thus the aim) is to have a channel that I put data into, and I have to know nothing about its transformations; and when I want to read a stream, I just have to mention it and I will get the objects read from that stream. There are two types of data that I can work with: structures and buffers.

Structured streams carry typed, hierarchical data. This is like reading a configuration file, sending and receiving data and commands via a http/socket stream with a remote system, accepting events from a com port, talking to a user via a console shell or a Skype chat, or verbal communication using a text-speach conversation engine. The content of the channel is created from and read into entities - that is the fields and references of their aspects are processed directly.

Buffers are bigger blocks of generic values of the same type (long, integer, etc). The stream is responsible to accept the content of the buffer and properly (regarding the endianness) convert them to an array of bytes, and on the other end, read them back again into a properly sized memory block. This is required when the content is better not handled value by value as an entity because of the overhead, like media content (images, audio, video files), measurement data or a hard drive surface checking.

### Connector

However, in all cases we need a connector first. This is the component that hides all internal details of how we send or receive that array of bytes. In a higher level language, we have nice support for file, network socket, console or HTTP communication - but the more we see of them is the worse: when I write a file stream reference into my code, I will not be able to read the same content from a network connection, unless I make that connection "look like" a file somehow. The same applies to more "exotic" streams, say I want to do the same communication what I have on the console through an ssh terminal or a Skype channel. Why not, as the very same information goes through - but how? I can only think of such a solution if I start with creating the lowest and simplest transport layer: the one that can accepts (when writing) or provides (when reading) a buffer of bytes. This is the connector, should be implemented for file, network, HTTP, COM, console, etc.

### Converter

converter that processes, and sometimes can understand and manipulate the data, while the stream is always an array of bytes on the other hand. The converter itself is indeed a simple business logic that is called with a block of bytes, and should handle the rest in a configurable way
