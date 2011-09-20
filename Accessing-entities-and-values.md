Dust follows the hybrid approach of Java: it handles Objects (as entities containing aspects) and generic values (as fields of the aspects). 

* a field can be accessed through its containing aspect and its name, can be used to get or set its value;
* an aspect instance can be accessed through its containing entity by their type (as any entity may contain one aspect instance for any type at most). You can request a channel to the aspect, send messages and get responses from it; 

but to get an entity is a more complex question. In general, an entity is "invoked" through its [[POID]] and type directly, or as a referred member of other entities.

## Entity lifecycle

Dust framework is a theoretical global connection to the external world. Dust-based applications come and go, access different "persistent" entities, and work with other ones having shorter lives. In general, the entities can be classified according to their lifecycle, which is naturally related to what the entity is - what is its primary aspect type.

Naturally, lifecycle affects references that can only go upwards: an entity can only refer to another if the target one's lifecycle is longer or equal to it; a long life entity can't refer to a shorter one, although they can coexist in the same context.

*The lifecycle information can be interesting on implementation, memory management questions.*

### World

These entities represent an object in the outside world and act as a connector to it. The existence and state changes of that object is reported to dust through management software (a house is built, a person is born, etc.), and stored in a persistent storage component, depending on its primary type and optionally other information. 

World entities are invoked, managed and released in any dust/based applications and virtually "survive" them. The service components that provide their physical storage must ensure their availability, locking, transactions and safety and protection by properly guarded, replicated hardware and backups.

### Island

The island is an active dust runtime. This is started on a user hardware, manage the interaction between the user(s) and dust entity instances. The island itself requires several entities for its own operation, like the type management instances, the types themselves, the peripheral (keyboard, mouse, monitor, network, etc.) connectors. Their configuration is loaded at the island startup, and normally used along its operation (except for island updates that have to be managed).

### Interaction

We run an application in order to interact with some entities (from checking the clock to managing a shared time schedule etc.). These interactions can be automatic (scheduled jobs or programmed event responses) or manual (like editing a text file or a property page of an entity).

Many interaction come and go along the operation of an island, but on the other hand they may survive an island if the whole interaction is saved and reloaded on the same, restarted island, or transferred and loaded on another one. Interactions in general are longer processes that may include user interaction, waiting, and manual closing at a later time.

### Call

Call lifecycle is the shortest of all, they mostly are message entity instances send among the aspects. They are created, put into a channel, processed by the target and thrown away. However, a system state can fully be stored by stopping it and save all the entities including the messages in the channels.

### Notes

*Perhaps the Island and the Interaction is not different? They both are contexts, keep their information as long as they exist (not "forever" like World and not temporally like "call"). The only difference is that the Island context last as long as the dust runtime runs.*

## Access

### Entity
The final question is always this: how can you access another entity and values from your code. The answer: you can only access the referred entities. Period. There is no "shared", "public static" etc. functionality. If you want to log from your code, you must require the "Logging" type; in this way you tell the runtime that whenever your aspect is added to an entity, a Logging aspect must also be present. This contains a reference named 'log', and so you can get a channel to a log handler and send your log events into that channel. When your entity is configured, that Logging.log must be set to a valid log handler, which can either be a [[POID]] of an existing entity having a LogHandler aspect, or a path to a reference in another referred entity.

You can configure this connection by a reference where you provide the primary type of the entity and the POID.

### Field
When you have the reference to the entity, you can postfix it with the name of the field (the separator depends on the actual syntax), and you have the value reference.

## Lifecycle

So, the POID can have a structure defined by the provider of that type, and the instance can be accessed by providing the type and the POID of that item. Of course, this affects the types with World lifecycle, and would be a bit too slow method to use it all the time, so it is used when accessing, "invoking" the target entity into the current context. It of course keep this information because it should use it on locking and committing, but it also gets an ContextID. 

The ContextID is unique in the active context, and allows the same kind of search (type + id) as the POID, and is important when non-world life entities communicate and send messages to each other. A trivial example is a human interface manager and the business logic behind that sometimes manage temporal, Interaction level objects. The messages are serialized through the line up and down, and they find their targets by these identifiers. 

The ContextID is used as a temporal unique ID on serialization also. In this way, any object structure can be serialized and sent to another environment, keeping the original hierarchy: all the referred members will be serialized, and references can be resolved.

In general, any object is local to its [[Context]], and interacted within. World life entities are "cached" in the local context, and if they are edited, they report their lock request to their owner components, then cloned to the context that required the update. In this way, other contexts within the same Island can see the original state of the component in "locked" state - or connect to the [[Context]] that is currently updating the entity and see the changes.