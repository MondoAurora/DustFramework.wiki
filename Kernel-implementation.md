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

### ENTITY get_referred_entity(IDENTIFIER entity_ref); (API -> Context)

The entity (aspect) instance which your code belongs to, is connected to its environment via entity references. They are part of the type definition and must contain the identifier and the type of the entity; it can optionally contain a default target (either by providing a real entity instance or a reference to a publicly available, like shared member, of a type). During the deployment of the binary, all these references must be bound to entities that can be invoked when the component requires them.

The Context has a table of entity references, which is originally empty. When a code refers to an entity with this function, the reference is used as a table index, and the cell value is looked up. If that is missing, the deployment information at the same index is used to invoke the required entity, and the result is stored in the reference table, then the value is returned to the caller.

### ENTITY dust_create_entity(IDENTIFIER type); (API -> Context)

This starts with creating an Entity and an Aspect with the required type connected to it, this is the task of the Entity component, called by the Context, because the identifier of the returned memory block containing the entity must be stored in the Context entity instance collector, and its index should be returned to the caller. At this time, the new entity is totally local, even the island context does not know about it (if this context is a subcontext).

Later on, this entity can be referred to using the returned index, just like any other entities. The creation does not mean registering or storing this instance, that will occur in the commit, if the type is persistent. In that case, the context will contact to the remote persistent store with the save request, and on success it returns the new [[poid]] that will be used by those aspects that are not stored with the primary type.

## Private Operations

### ENTITY dust_get_entity_identified(POID *p_poid); (Entity)

The Entity component is responsible to split the [[poid]] to type identifier and the actual id. Then, it checks the referred type if it is a persistent type, and sends the poid identifier part to the type entity. That entity should connect to the persistent store of that type, and read the data content, return an entity instance.

But before all this, the affected Context entity collections must be searched for the same poid, and if it is there, the existing instance must be returned!

The most generic application of this service is entity deserialization. In this process, the aspect data is somehow preceded with the [[poid]] of the type. The deserializer needs the type information to process the content (like parsing a stream), so it requests from the Entity component. This is when the Entity (type management) should go and find the type definition, load it, and then process the content. *I should revise this statement, the connection between the deserializer and the Entity component is not clear. It is also possible that this connection can be more clear, and finally perhaps the whole POID story may stay inside the Entity component, with the exception of comparing poids for the sake of Context instance container indexing.*