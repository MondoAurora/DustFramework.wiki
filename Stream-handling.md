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

And here we are, on one end the simple connector with its buffer-based interface, and on the other the code that handles structures of entities or buffers of generic type data. Between the two we need a converter, a component that can translate one to the other, preferably in both directions. The conversion is inevitable, even buffer streams have to know their "syntax", the data types of even structures. On the other hand this separation of tasks show that there is no different text and raw streams. All text streams are raw streams with a basic syntax that implements character encoding and optionally line separation - and then it is further analyzed by a higher level syntax like XML. Furthermore, any text stream may switch temporarily to raw mode to get a long array of bytes here and there.

The conversion requires 

* a concept: a set of syntax rules that describe how a certain component should be transformed to an array of bytes properly (fast and reversibly);
* the implementation of those rules;
* and a plugin-like runtime that connects the converter and the stream, ensures instance creation, thread safety, etc. In some cases, the implementation of the conversion rules must understand the operation details of the runtime or inform it about various features like the thread safety of the code.

This is a quite complex and generic task, so it is implemented in dust [[language]] component, and in most cases it is enough to build your syntax using those objects, let dust load and create your streams through any supported channels in any running environment and programming languages transparently and spare your coding power to handling those objects.

### Special cases

#### Complex buffers

Now I plan to have the [[language]] module clever enough to handle structured raw content in the buffers and in the streams as well (as normally you have to indicate the locations or counts of a buffer before the data, know what is there) by defining the syntax of the buffer. If you really need a very complex (like union-based structures, variable length data, etc. in raw buffers), and it is worth having your language available only in your runtime and programming language, you still can provide a private language for the whole conversation issue.

#### Legacy files

Sometimes you must deal with an existing external file format to which it is impossible to define a correct language (like analyzing a log file of an external system). This is a valid case for writing a "parser" converter atop the basic text syntax that handles the encoding, line breaking and perhaps static constant matching before your code.

#### Complex formats

There is another typical example when you have to "export to" a specified external format, like writing to a PDF file. This is in fact not a stream issue, the theoretical aim is not to "write a pdf-formatted stream", but to create a persistent clone of your data entity, a letter for example. So, if there is a binary library that can produce a PDF file (for most external systems there should be), you don't have to check the file format manuals and write an exporter, but write a wrapper around this library, and a converter that calls your service to export the letter. Separation of responsibilities again.