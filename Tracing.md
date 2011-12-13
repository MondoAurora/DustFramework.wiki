From the very first moment, I have to be able to trace what happens inside my codes. This is not debugging, but pushing trace messages out to some channels.

The normal operation is to have a log channel into which I can push entities which will be stored somewhere, somehow. This is very important that these messages to be normal entities declared outside, not a custom formatted text, because in this way any external service can be used to store or further analyze these messages either runtime or retrospectively; the messages can be formatted to text lines or be kept in their original format and stored in a database or other persistent storage. The formatting may include making them human readable by adding message templates from the resources.

This is the "normal operation", but at boot time I have no such environment, even the entity creation and message sending functions are unavailable. But this is boot time - so the proper place of this low level trace message is the boot header and code (thus it is removed from the test package where it has no place).

So, if any kernel component has to go to boot level, its boot part may refer to the boot.h and use the dustBootTrace function.

A very important difference: the boot trace method should set the message type and severity, to categorize the event it traces. This is totally different from the normal runtime traces, where the message type definition contains these information externally to the code, which only has to fill the data content and send the message to the trace channel. This is because categorizing the trace information is NOT a coding but a design level task - but at boot time, there is no design information to use. 

On the other hand: this information will be available at a later time, and although the kernel does not know the meaning at the time, the code can use the message identifiers in the generated headers. So, the trace must allow setting a Reference param and a string constant. Looks better.