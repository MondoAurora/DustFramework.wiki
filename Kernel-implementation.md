back to [[plans]]

## Basic components

### Thread

* **context** The kernel needs a thread-local Context block, where the actual context/related information is stored. The Context data is privately managed by the Context component, other components may request their data.

* *later* other thread management functions...

### Memory

* **allocate** Allocates the required amount of memory, and returns an identifier that can later be used to refer to this block.

* **get address** Resolves the identifier to actual memory address. (This function is tightly internal to the kernel, or may be accessible for the driver level, but no external access is allowed)

* **manage content** depending on the required operation, this function takes the given identifier, offset and size, and copies the content of that area into or from the provided address.

### Collection

*The kernel seems to use identifiers (long values) for accessing anything; it is quite tempting to have a long keyed ordered map for storing any kernel information. Yes, there will be other keys, cross indexes into the same collection, but that could be solved separately from the core collection management... Not sure about this though.*

### Deployment

The deployment is required to resolve all the identifiers coming from the sources. When you start writing a code, you create a "binary" for a unit, and along this process dust creates header files containing predefined constants for all the data you want to refer to. In the background, it also creates a source containing the declaration of each reference (like types, fields, entity creation or invocation information). This source is used when your binary is loaded, and the actual deployment component loads those declarations and match them with the existing content.

The deployment reference table is then copied into the context with empty references. This context table is used to look up the referred item first when using an identifier. If it is found, the result is returned; if it is missing, then the deployment is searched, the declaration is used to get the referred item, it is stored in the context table and returned.

### Context

The context is responsible for containing the local instances. All entities are provided to the running code as identifiers in the local context collection. To enter to this collection, the entity must be invoked, either by providing creation info for temporal or template entities, searching them by their primary id or other data. The result is that the entity instance, as a memory block, appears in the context, stored in the entity container and the key is returned to the caller.

The context is responsible for locking and proxy creation and communication as well (very important for CHI).

### Entity

The entity is responsible for content access and message relay. This means that it has the internal type management, which is different from "knowing the types": it has to use them. This means that its internal (and static, singleton) type manager contains private type information block for each known type in its own collection. Each binary has a type identifier table, the table indexed by the identifiers that code uses, and the cells are filled when the unit is loaded: the referred types are searched in that collection, and if some are missing, they are loaded. During the load, the type descriptor entity is loaded into the global context (just like any referred entity), but then processed by the type manager, its content table is filled. etc. This internal type, field, etc information block are used to provide the necessary memory size (including padding perhaps) for the aspect block, the offset and size of the fields.

Message relay: this means that you have an entity (data or command) and you want to send it to another entity. First, you request a channel to the target entity, referring to a channel ID that is declared within a type which aspect the target entity has. This means you identify a type that is loaded in the type management (if not loaded yet), and the channel structure will internally contain this type. When you put your message into the channel, the target entity is checked if the required aspect exists, then the binary for that type is loaded (if not loaded yet, the processing codes for the channels are bound in the deployment table) and the processor function address registered for the channel id will be called. At this point, a new Context is created for the target type and processor, because from this point it will be the "owner", the actual context of the process, until it returns, when the previous Context from the stack is popped (or until it sends another message which results the same process to be repeated again). One exception: if the called process sends data to the response channel, the caller context is activated until it returns.

## Public Operations

### ENTITY get_referred_entity(IDENTIFIER entity_ref);

The entity (aspect) instance which your code belongs to, is connected to its environment via entity references. They are part of the type definition and must contain the identifier and the type of the entity; it can optionally contain a default target (either by providing a real entity instance or a reference to a publicly available, like shared member, of a type). During the deployment of the binary, all these references must be bound to entities that can be invoked when the component requires them.

The Context has a table of entity references, which is originally empty. When a code refers to an entity with this function, the reference is used as a table index, and the cell value is looked up. If that is missing, the deployment information at the same index is used to invoke the required entity, and the result is stored in the reference table, then the value is returned to the caller.

### ENTITY dust_create_entity(IDENTIFIER type);

This starts with creating an Entity and an Aspect with the required type connected to it, this is the task of the Entity component, called by the Context, because the identifier of the returned memory block containing the entity must be stored in the Context entity instance collector, and its index should be returned to the caller. At this time, the new entity is totally local, even the island context does not know about it (if this context is a subcontext).

Later on, this entity can be referred to using the returned index, just like any other entities. The creation does not mean registering or storing this instance, that will occur in the commit, if the type is persistent. In that case, the context will contact to the remote persistent store with the save request, and on success it returns the new [[poid]] that will be used by those aspects that are not stored with the primary type.

### void dust_manage_field(ENTITY entity, IDENTIFIER field, void* source, ACCESS_OP op);

The ```entity``` is looked up in the local Context instance collector, then the control is passed to Entity component. It is responsible for accessing the entity data. The ```field``` identifier points to a field information structure that refers to the type it belongs to. The type is used to access the required aspect of the entity, then the field info to access the memory offset and size for the memory copy operation - the direction depends on ```op```.

If the ```op``` is ```SET```, then the entity also has to be ```dust_ctx_lock()```-ed.

### void dust_manage_link(ENTITY host, IDENTIFIER link_id, LINK_OP op, ENTITY target, int index);

The host is locked, and then the collection containing the ```link_id``` links are generated (using a remote request sometimes), unless the operation is ```CLEAR``` or ```SET```, in which case the original content is irrelevant, the new content is empty or contains only the ```target```. Otherwise, the proper collection operation is called and the collection is modified.

The Entity component is responsible for all search operations, and also for temporarily caching the most frequent ones. The most trivial example of such frequent operations is the link management. Any user code should send a message to the Entity component to enumerate all linked entities by the link type of a host entity (and the user code should provide a processor code for the response). This should be a persistence query at the first time, but the result should be properly cached at the entity container, and the next calls should be cache verification, and reload / local enumerate depending on the result. If the link list is locally cached already, that collector is cloned (deep this time: the reference list is duplicated so any modification on the clone is independent from the original collector).

### CHANNEL dust_get_channel(ENTITY entity, IDENTIFIER channel_id, dustfn_process_message response_processor);

The Context component has a channel collector as well. Each time this function is called, a new Channel structure is created, because this represents the connection between the remote target and this code location. From this time, you can throw entities into this channel, they will arrive to the ```entity``` and processed by the message processor of that entity assigned to ```channel_id``` (the id refers to the target type this channel is declared in, so the proper binary can be identified).

### IDENTIFIER dust_send(CHANNEL channel, ENTITY entity, IDENTIFIER *p_group_id);

This is the only way to communicate with the rest of the world (quite narrow path): you can throw ```entity``` into the channel, which will arrive to the other endpoint of the ```channel```. The tricky part is the ```p_group_id```, because it controls how you can wait for the message to be processed.

First, there is a predefined constant ```WAIT```, if you use this, the process will be run in your thread and the control returns to you only when the message is processed; the return value is ```WAIT``` also. If you provide null, your message will not be grouped, and can be waited for only individually, by the return value of the function. However, if you provide an address of an identifier, and its value is zero, then it will be modified to a group id, otherwise the message will be added to that group id and the value is not modified. In all the cases, the process might go on independently from the response processing (however you should not rely on them being executed in a parallel fashion!)

### void dust_wait(IDENTIFIER *p_process_or_group_id);

This function blocks the operation until the identified process or process group ends. If the value is ```WAIT``` then it returns immediately, and the same happens in the case of any invalid or unknown parameter. Using ```dust_wait()``` you can internally synchronize your internal operation after a probably parallel section, like you have to process several input forms in the first run, and when they are all done, you can move to step two, like using the input data, share resources among the applicants.

### void dust_respond(ENTITY entity);

This is technically the same as ```dust_send()```: you put entity instances into a channel, but this is a special channel connected to your caller who will receive and have to process whatever you put in there. Furthermore, you don't have any control over the process now, you must not rely on how and when your caller processes your response (it would be a sort of "peek out" of your context, which would be just as naughty as peeking, and would result in problematic dependencies to your callers).

I used to have a vision about components actually 'chatting' through a channel. I send you some data, you ask back on me on extending the information that I know, you send me new entities, and now I am clever enough to answer the original question. Well, if I suppose that the Context that answers to my question appears on the other end of my outgoing channel, this is quite acceptable. I "live" on the accepting end of the channel as long as the channel lives or my code is running. This includes the moments when I use ```dust_respond()```, which the caller handles, and probably sends new entities back to me: all along the channel keeps me alive. Probably this is an acceptable solution.

*Although this is not yet clear, I should support throwing exceptions through this channel. If you put an entity with Exception aspect into this channel, you will not get the control back, but the framework will process the exception handling up in the call chain, calling back the context disposals. The question here is catching exceptions... perhaps you should add a list of exception types that you want to catch when sending a message. Such exceptions will be channeled to your message processor and you will have to flag if you handled it, otherwise the exception processing will continue. Sounds acceptable, but it is a bit unpleasant to pass a zero terminated array of type identifiers. I am afraid I can't do this without using dynamic memory - that is: using a collection!*

## Private Operations

### ENTITY dust_get_entity_identified(POID *p_poid); (Entity)

The Entity component is responsible to split the [[poid]] to type identifier and the actual id. Then, it checks the referred type if it is a persistent type, and sends the poid identifier part to the type entity. That entity should connect to the persistent store of that type, and read the data content, return an entity instance.

But before all this, the affected Context entity collections must be searched for the same poid, and if it is there, the existing instance must be returned!

The most generic application of this service is entity deserialization. In this process, the aspect data is somehow preceded with the [[poid]] of the type. The deserializer needs the type information to process the content (like parsing a stream), so it requests from the Entity component. This is when the Entity (type management) should go and find the type definition, load it, and then process the content. *I should revise this statement, the connection between the deserializer and the Entity component is not clear. It is also possible that this connection can be more clear, and finally perhaps the whole POID story may stay inside the Entity component, with the exception of comparing poids for the sake of Context instance container indexing.*

### void dust_ctx_lock(ENTITY entity);

The lock operation is a Context level task, because for persistent entities it requires a context level communication with the storage Island. If the lock succeeds at the primary location, it has to be administered locally, which requires calling ```dust_entity_lock_clone```, and store the result in the local Context instance collection.

Of course, the lock operation has to be done only once, and this information is stored inside the Entity structure (unknown to Context). Perhaps it would be better to write ```dust_entity_lock_clone()``` in a way that it should always be called, and returns null if the entity is an already locked clone. Yes, the remote lock might fail after this operation - but perhaps it is better to ensure this clone before turning to the world for locking the source. Yes, this is the correct way.

### Entity* dust_entity_lock_clone(Entity* p_entity);

The call first checks if the p_entity is already a clone of another, and if yes, it returns null.

This operation is called when ```p_entity``` has been successfully locked by the Context component. At this point, a new 'shallow copy' clone entity instance is created (only the data fields are copied, the references are cloned only on modification. The new memory block is passed back to the caller Context, and it will store and use it instead of the globally known, unchanged content.

## Questions

### Search

Although the search for linked entities is technically the same as searching for 'anything', it is must more frequent than free searches. Perhaps I should support this operation with a special API function that would allow searching like ```dust_send()```, providing the processor function and adding parallel operation features.

### Broadcast

Sometimes I access a set of entities only to send them a message. In this case it would be a burden to create a response processor function only to catch those items, open the same channel and send the same message to them. A convenience API function should do the same: after setting the search parameters, I should not provide a processor function, but a channel ID and an entity instance to be put into that channel.

This operation should be the same as ```dust_send()```: returns a process identifier and can be grouped alone or with other operations.

### Process identification in callbacks

It is quite nice that the Context can be used to store temporal calculation data that can be reused, but sometimes this may not be enough: when I send multiple messages through channels in a parallel way, I might get the same type of entities back from different called components. It might be comfortable to know more about my initial message: the outgoing channel on my side, process and group id, if any. These information can only arrive in the function parameters, I should consider keeping and passing them.