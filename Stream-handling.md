Stream handling or "frontend" is a core interface of any application: the streams are the backbone, the actual implementation of the channel concept.

## Concepts

### What is a stream?

A stream is technically an array of bytes coming in or going out of a software. From the application viewpoint, the stream always contain data, it is a physical form of information that is pushed into the stream following a set of rules, and transparently read back out from it. 

So the first attribute of the stream that it has a direction: we have a writer and a reader end. Although we have several implementation where we can read and write the same stream object, it never is a technical issue to separate the two, and perhaps have a pipe covering the directions.

If I go further and check the [[channels]] section, the reader and writer are in fact totally different: writing is a synchronous operation with the control on my side, while reading is an asynchronous reaction to an external event. I can register myself to a stream to be notified when it has something for me, but waiting for it on my control side is totally useless. Consequentially, in dust you only need a channel to write into - reading means you will get object on an incoming channel to be processed.

### Converting

