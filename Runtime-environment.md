The last step of solving a programming task, after you have collected or designed the types and connected them together to form the structure of your service, you have to implement the algorithms that will process the messages arriving to your aspects instances. That is, you read the content of the message, interact with other entities through the channels predefined in the type declaration, process any errors and return the control to the caller.

## Algorithm implementation types

The algorithm can be implemented in different ways, dust supports the following methods. The most important feature, that the implementation methods must be replaceable, that is the running environment must support the same features for all of them. The actual method should be selected by comparing their attributes and the requirements of the actual usage of the component.

### Binary

The algorithm is written in a programming language, compiled to the actual platform and run directly on the hardware. This has the highest speed, and the most comfortable environment for the programmer, but the hardest to modify: after changing the code, you need the compiler to create the binary and then you have to update your current deployment with the new one. The binary is naturally environment (CPU) dependent, and requires separate compiled versions for each processor type.

Dust provides the following support for this implementation method:

* **Native API**    
A native API that is available for the compiled binary to access the whole functionality of the running environment (for details see later).

* **Generated codes**    
Dust development module generates source codes for the target implementation language that you can include and use in your sources. This is required for your code to be compiled, and also you can use the generated constants (functions, objects?) to refer to those fields, entities and channels that you have referred to in the type declaration.

### Workflow objects

When you design an algorithm, you create a graph with operation nodes and paths among them. Naturally, if you have a proper runtime environment and executor components behind the nodes, the algorithm graph can be executed. This is what the workflow objects do. These objects cover

* the very narrow dust native API: invoking "object" entities, sending them commands entities, accepting incoming messages, creating temporal named variables
* expression invocation for evaluating conditional elements
* control structures (series, repetition, switch, optional)

From these objects, the whole workflow structure can be built, and the process can be "played" in the context. You only have to provide the "action" method either by configuring a message sending, or create a special type that has a native code for that operation.

The advantage of this approach is that the whole algorithm can be implemented visually, it is just a serialized set of interconnected workflow entity instances. It can be played back in all environments without any special preparation, and it can be modified any time, and the modifications can take place immediately again. The drawback of this method is the slower execution speed and the alien environment for a programmer: a complex operation is hard to implement using such boxes and lines.

### Script

Using the [[grammar]] component, you can also write your algorithm in a script language. This requires that language to be declared as a grammar that can translate a well-formed script into a tree of workflow objects. The foundation of this approach is that any program code is just a special serialized form of a graph of such objects; a compiler actually builds this graph and generates the binary code for the nodes and the control transfer instructions among them.

This method brings back the simplicity of natural coding for the programmer, keeps the platform independence and allows changing the settings and even the algorithm at deployment or even run time - for the price of the slower execution speed compared to the native binary codes.

Dust supports using a bit limited C programming language for scripting by default. This means you have a module with which you can write C-like code scripts in the development environment, and run it using the script interpreter immediately. Later on, you can compile your code into its native binary form and replace your script with that. Following this path: if you provide your C code to your component, it will be runnable immediately in any environment using the C script support, even if you can't compile the code in the target environment at the moment.

The presumed limitations mean direct pointer arithmetic operations and the use of standard C libraries like file, memory, etc management, because you can't access the memory directly and you don't have the standard C runtime around you, those services are provided by other modules. On the other hand, you virtually have the same "generated codes" according to your type declarations (although they are only used for syntax checking and linking of your script).

## Data environment

As you know, 'program = algorithm + data' - now when you implement an algorithm, where do data come from?

### Traditional approach

In a traditional programming environment, the data is in your program code, you or the compiler / runtime environment allocates memory to store it, and if that is has persistent content, you "load" it from a storage. The data item lifecycle depends on your code. 

* If you allocate it within your function as a local variable, it will live as long as the control is in your code, on the stack. You may pass its address down to a called function, and let it change its content; but if that code stores the address, it will become invalid when you return from your code. 
* You can create "static" variables that live as long as your application runs, and can be used to "safely" store information. However, you can't put everything in static areas, because your code should not allocate ALL the memory for all the time that it needs temporarily when executing a task. Static variables are also nasty in a multi-threading environment, when you code runs and may access (read or write) the same data parallel at the same time.
* You can allocate dynamic memory, so it is on the heap instead of the stack and is not released automatically - so you can pass and store it anywhere, but you have to know about is and release later if you don't want to use up all the memory of the system. This is what a reference counting memory manager, or a runtime protected memory scheme (like Java) does for you.
* In the Object Oriented model, your algorithm is connected to a specific data instance, and so you can have working data connected to your data instance. This is like having a static content assigned to the context of a data structure - with the same problems: it does not solve the synchronization problems.
* There are other interesting contexts, like current threads and "thread local" variables, sessions and session variables, etc. There is support for those contexts as well, either by extending the actual programming language, as a utility of the current runtime (like J2EE), or within the application framework (like Spring). These extensions sometimes are in conflict, and you may have different utilities supporting the same (like session) context. This can be managed as long as you control the whole development, but you may have to use a utility that uses another context support, and this may cause strange situations.
* Finally, there is the "external context" of those data instances that do not belong to your environment, their lifecycle is beyond your program: the persistent data. They sometimes are managed outside your environment (like a consistency check involves information that you do not even know about), but you have to load and save them together in a transaction, which is very hard to support.

### Dust basics

Dust goes back to the most primitive question: why do you write an algorithm?

The answer is quite simple: something has happened in the outside world, that you requested to be notified about, and that notification has arrived. Now you have to react to that change. To do this, you have to 

* check your own data content and the message;
* optionally contact to other entities, read some of their data and/or send them messages that they should answer and you need that data or answer to decide what to do;
* make the decision and do the actions: change your own data; send commands to other entities or, in the case of a driver component do something directly in the environment (seek and block load on a hard drive, issue OpenGL commands, instruct the audio hardware to emit sound, etc.)

A fundamental difference between the traditional and dust approach is that in the traditional way the algorithm structure is fully coded: you write a function (with the local variables), call other functions and process their response in one run - while in dust you send the messages and your work is done in the current function code. You will get other messages with the responses, they start new functions, where you don't have the original 'local' variables of the caller function. Of course, your current response to the original call will probably be produced in those 'callback' functions. This creates an intermediate layer between the local ('stack') and the global ('member' or 'static') context: the call context, which belongs to the current call, evidently thread-local (but may be passed between actual running threads) and transfers the "call local" information among the components. This approach slightly resembles to the Java 'package' protection level.

The 'data' can either be

* native variables (integer, double, ...);
* references to other entities;
* temporal entities created as service components, local caches, and buffers, etc.;
* commands and messages that you build and will send to other entities.

### Local

The local variables are those that you declare within your code or algorithm components. They are on your local "stack", and released when you leave that context unless they are entities and sent to other components - in this case they live as long as there are references to them.

Local variables are temporal data items used to store external data, evaluate expressions, and set other components or messages. They are not declared beforehand, there are no sources generated to them, because they form the private section of the algorithm implementation.

### Call

The call context provides a strictly configuration-based connection among the codes that are involved in processing a request, because it is essential to have very clean rules separating them but allow any reasonable communication, in order to avoid any "side effects" or relying on implementation details. In order to accomplish this, dust considers "knowledge direction" seriously. The caller can know who it is calling, but the called should have no information about who is calling it. In this way there are the following versions of declaring call context information:

* **Shared**    
Shared reference means that a certain type declares a member reference to an entity. This reference should be resolved to a proper instance during deployment or the initialization phase, and this instance can be accessed by referring to this shared member. However, some of these references can be modified along the call, and the ongoing part of the call will use this other value instead of the original one. For example: the Actor component has a shared currentActor reference, who is the actual logged in user. This information is accessible all along the call for access control processes - but can't be changed. However, a scheduled process can run in the name of an Actor, so in that context the Scheduler can set this currentActor (independently from the system's default actor). On the other hand, the Locale component has a currentLocale that controls character encoding and resource languages. At a certain point, your code can change this locale to another (for example sending localized messages to people using the template in their preferred language). At this point, each message generation will update the currentLocale to the target person.

* **Parameter**    
*It was tempting to create other "context" parameters that is shared around other components, but a shared call level visibility would mean the called to look "up" to the caller; while the downward direction is just the same as a normal call parameter. So as far as I see now: there is **no such context parameter**, but the message content. I hope this really will be enough.*     
The "temptation" comes from the opposite direction. You create "local" variables, send some messages, quit. The responses come back a bit later, and within that response processor you would need the previous "local" data - so you don't want to send data to the called function, but you went to keep alive some data after that process returns. This can be solved by context dependent, unit protected references: they are visible within the unit only, and they are context level variables, so there are independent values in each call. You create them on the incoming call, and they still exist when you get the responses.    
**Important!** The local variables (both local context and private work data assigned to the type) are NOT declared in the type declaration, but added to the binary description of your implementation - so they are private even in declaration level; sources are generated from the types of the included units AND from such implementation related extensions of the current unit.      
There are "package protected messages" in which you can provide external temporal, calculated information to the called method, which contains private implementation knowledge of your component. In this way, you can do a longer preparation before sending the same message to multiple recipients, and they can use that information without calculating the same information on each call.

### Persistent

This is what your algorithm reaches from the global environment by following the references in their "self" entity, the message, the shared call context, or directly searching the dust world. Such entities have a totally independent lifecycle from your algorithm; they are invoked into your context and released when you leave, and that is managed above your algorithm on [[context]] level. Persistent references are "always there", and are linked to the current aspect to which the message has arrived.

* **Self**     
This is the closest data structure: the target aspect instance to which your algorithm belongs to, the "this" pointer in dust.

* **Neighbours**     
Your "self" aspect belongs to an entity, and there may be several other aspects in the same entity besides your aspect. Those are your neighbors. You can directly access those neighbors that you declared as "required" or "used" (the difference is that "used" neighbors are optional, but you want to communicate with them sometimes if they exist, while the entity instance is invalid if all the required aspects of all the aspects are not there). For these neighbor types dust generates the same set of source codes as to your own type.    
However, you can access all the other neighbors in a more complex way: you have to "use" the type management component, through which you can theoretically query all information of all the neighbors (security management can limit your access).

* **Referred entities**     
Any aspect can refer to other entities (children, service providers, etc.). You can follow these references starting from an already known aspect, to reach new ones.

* **Working data**     
There are working data related to the algorithm implementation. This can either be generic work buffers like coordinate arrays for a graphical display, or byte buffers for media stream manipulations, their aim is to speed up complex operations by skipping using the dust API.     
*The importance of this feature is quite limited. In C, if you want a variable length buffer (collections or strings), you should have to write complex codes - or use driver-level collection components. The same applies to graphics or media stream manipulation drivers... However, having an internal, reorganized and optimized collection for a specific task can be a real need.*     
One important thing: the working data is private to your message processing algorithm, it is related to the actual implementation. This is why it is *not* declared in any way, it is in your source code or algorithm declaration structure, and used there: it is equivalent to the private data members in an Object Oriented class definition.

### Response

The channel structure makes the whole backward communication more like exception handling and not "normal" function calls: the messages are sent without return values, but they might send different kinds of information packets backwards as they go. The response relay settings apply here: when you send a message, you must provide the list of types that you would like to handle in your environment. Those will be channeled to you, all the rest will go back to your caller's response channel. Of course, you may process some of the responses relayed to you, and send them or others calculated from them back to the your caller.

## Services of the environment

Or in other words: what is the absolute minimum of required services that enables you, a programmer, to do anything you want, transparently among the different algorithm implementation methods. Implementation note: the service layer in an object oriented environment must be available through a "wrapper" object, which is declared as an interface in the dust API; the framework creates its derived instance and set as a final member in the business logic class of the component. In this way the dust implementation may differ, because the client class is not derived from it; the code can use all the services but cannot change the access point. However, there might be util functions and you should not pass the environment all the way, so the current context must be available through static functions (based on local Thread-based information). 

The latter applies to not object oriented environments: the whole API must be available through static functions that should "know" the current context somehow. Giving the context information out as call parameters would allow errors by passing wrong context parameters to other functions.

Remember: your algorithm always run when an aspect instance has received a message, another entity, and you declared that you have this algorithm to respond to that message. There is no mandatory useless codes like "main", or "the root frame", etc. They only exist because the core structure of the application is stored within the source code using programming language tools. In dust, there is no "application", and the structure of your service lives in an external configuration, even if sometimes you generate source code from it and compile to a specific platform. 

So again: your algorithm responds to an external event channeled to a specific aspect instance - here you enter the game, and see what is there around you. Or first, as perhaps more importantly: **what is NOT there around your algorithm?**

In a traditional programming environment today, you can see 

* **other components** in the level of the programming language, by including their headers and getting entry points either through static APIs, constructed new objects, or having a framework do this for you (like Java Spring).     
Here you don't have such compile-time connections to other components. Dust generates the same kind of sources for your own and others components, containing constants that you can use to refer to such elements when you call dust API functions.
* **the machine** as provided to you through standard language elements (like the memory, file system, etc), which is served by the language runtime connected to the operating system.     
Here you don't see the machine because I suppose you really don't care about that. Java had shown that you don't need to access and manage the memory, you can do fine with having variables only; you don't need a file system, just a stream to read or write, etc. Services that you have requested when you have declared your type or algorithm, and that were connected to other entity instances when someone deployed, connected your service to an island or to another service.
* **the runtime** like threads, type information, binary management.     
You may have them as anything else: if you requested them in the declaration, but not by default.

Instead of this, you can see the whole environment through those components that you have declared to be used, and work with them through the following dust service functions.

* **Declare local (stack) variables**     
You can't access memory directly in dust - so to do any calculation you need local variables: temporal memory areas into which you can load, manipulate and set different values of the entities around you. These variables can either be generic (integer, character, etc.) or references to entities. These references do not contain direct references to external or temporal entities, but simple table indexes in your context. The entities can have no real compile time type protection (because you use them through the generic dust API), so you have to be cautious with them.    
You can also use arrays as in a standard C code, where the size is fixed but can be calculated runtime. Pointers and pointer arithmetic is an interesting question here. At the first time there will be no way to "hack" the compiler enough and include range checking, but later on there should be a solution to this also.    
You can use local generic variables in your source codes as you are used to: pass down as address and alike. The trick is that you can't store the address of a variable in an entity, only the value - so to create an invalid reference problem requires real efforts (casting the values in and out)...    
For workflow objects, the variable is just another workflow node with an identifier, a content type and the memory buffer of the required size for both generic, reference or array variables. The workflow (just like C) supports block scope, inner variables allocated on the stack and released on block exit, and the override of identifiers.

* **Accessing entities**     
For any entity references you have declared, there are generated sources that you can include in your code; and the implementation related extension (working data declarations) as well. They contain constant declarations that you can use to access the referred entities through the generic dust API. The constants are in fact just table indexes that lead to real entity references in the current context, and if that is empty, the actual resolution information through which the target entity can be invoked to the context and put into its place.

* **Search for entities**     
Many times the target of an action is not known at configuration time but has to be selected based on the current information. For this, you have a simple dust API call through which you can virtually "see" the whole dust world and can invoke any entities using type and filter information. This function by default works using channels: you send the filter to the world and you get entity instances back in the response channel. *However sometimes you need only one instance synchronously and want to continue the function with that instance. This case should be supported by a wrapper service that waits for a single entity and passes back as the return value of the function, to avoid the code being too scattered. If you suspect that there can be multiple responses, the original, response channel based approach fits better.*

* **Build messages and temporal entities**     
To speed up your processes, you may add implementation-related entity instances either to your "self" aspect instance or the context of the current message as declared in the implementation level type extension. These entity instances may refer to any other entities and each other, but they can't go out of your current context: you can't connect your private data to the outer entities. You have a dust API function to create such entities by providing the primary and any additional aspect types; then you can store their reference in a local variable and use them just like any other entities.

* **Get and set field values**     
The sources generated to the used components also contain constants to access fields. These field selectors should be passed to the dust API functions along with the target entity reference and memory address (the target local variable) to transfer the value between the field and the variable.     
This access method works for the "known" portion of the target entity, but sometimes (mostly drivers and generic kernel services) don't know the types they have to work with. They can use the core Type management components to access all  aspects of an entity, list the fields and access them by the field index.

* **Manage references**     
*It is still an open question, but...* The entity relationship (or more precisely: a field of an aspect in entity A that is not generic but a reference to entity B) is NOT handled as a real "field" of the entity, but externally as an indexed collection of connectors between entity instances. This solution is better because it enables partially loading and later extending the connection list of an entity from another persistent storage; it is easier to browse when locking or serializing an entity or check whether an entity is referred to or not anymore.     
The relationship of entities can be managed by other dust API functions that let you set, reset, add or remove a reference from entity A to B of connection type identifier I (I is a generated source constant, the identifier comes from the type declaration). The reference can be `single` (only one item, add equals set; remove equals reset if the existing connection leads to the entity to be removed), `set` (multiple targets can be set, accessed in random order) or `ordered` (multiple target entities accessed in an indexed way, can insert to an index).

* **Send messages**     
To communicate with another entity, you have to build a temporal message entity, set up its fields and send it to a target entity with a simple dust API call. Your work is generally done here and you can go on with your code, the response might come back to your algorithm at a later time. Another version is broadcasting, when you don't have one selected entity, but you know what kind of entities you want to send that message. In this case you can use a special dust API function similar to the world search call, but now you provide the message with the filter conditions; dust will search for those entities and instead of returning them to you, it sends your message to them.     
Just like in the case of the search, there is a special situation when the message should work more like a function call with a single response; you can use the same toolkit wrapper in this case that will wait for the response to come from the target entity and when that call finishes, it returns the single response if any, or null if no response arrived. This still feels better than creating two different access methods for single return and multiple response communication.

* **Process responses**     
So, except for the function and function-like calls, your algorithm works actively with other entities, sends messages to and receives responses from them. These responses are different from the original message that your aspect has received and to which it responds to by running your algorithm: these incoming messages live within the context of your algorithm implementation. This is why the responses are channeled back to your algorithm and not to the aspect by default. So, your algorithm has a main entry point where the initial message arrives (and that call contains the original response channel), but may declare multiple response entry points in the implementation level type extension (because these details belong to the implementation: with whom you talk and what answers you wait from them); and when you send a message to another entity, you declare what return types you want to handle here; those responses will be channeled to the appropriate entry points in your algorithm. Naturally, you have to use internal work data to keep the context information. All responses that you do not handle will be transferred automatically to the original response channel, to your caller; but of course you can also send entities back from either the main or the internal response processing functions. You can also declare a default response collector function to handle all "other" responses, but you should trigger using it on each call.

* **Process errors**     
As you probably see, the normal responses are handled very much like exceptions - so raising and handling actual errors is quite similar to the ordinary operation. First of all, there is an `Error` type in the dust Core that you have to add to your response entity and set its fields (they will instruct the kernel about how to handle this event). Your caller may register handling error type and different cases within (this means 'catching' Error responses and dispatch them using other types inside it) so it will receive whatever it wanted to listen and handle that error accordingly; it may pass back the same or another Error or consider it 'handled' depending on the current situation.     
The declaration of the possible errors that a component may send is part of the declaration (and thus the generated sources that you can use when creating the Error entity just like any other response messages), but your code is not responsible for handling all the errors that may occur within - so a process may throw not only the errors it declares. Otherwise an intermediate component should 'catch' any errors coming from a lower layer and 're-wrap' them in its own error types, which is a serious overhead without real advantage, and may still be inadequate: replacing a service component below mine could introduce new errors that I have not handled when writing my component, so those errors would 'leak' out in a default case anyway, then why to enforce having a dump escape path?

## System layers

The above list is quite strict, and applies to almost all algorithm implementations, but of course there are exceptions for those cases where the service implementation requires them. The access level depends on what system layer your service belongs to.

### Driver

The driver is a component that connects a particular hardware component into the system by implementing a kernel type definition (like memory, interrupt, thread management, peripheral control). This layer is "hard", there is no place for slow speed and coding limitation, direct memory and I/O access is a must, sometimes direct assembly coding on the target processor is required or more beneficial. 

Drivers accumulate the nastiest but absolutely necessary part of any system: they have environment dependent, binary-only algorithm implementations that can't even be interpreted by the dust C interpreter. The driver layer is **below** the kernel in this sense.

The other kind of drivers is when the algorithm is not hardware, but external software dependent, like a database driver. From the system viewpoint, this is another persistence service with database and operating system specific settings. The code depends both on the containing operating system (it has to load the linked database library), and on the library implementation itself, with all of its burdens: it has to be re-coded for multiple OS and DB environments. Naturally, the amount of extra work can be limited by careful internal code design, but this is the level where dust can't help and you are on your own.

A very important note: *the type scheme of a driver level component is private*, no other components can include and use them. (Alternative idea: perhaps a domain can use it, and in this way you can create a "Windows controller" that collects all Windows related drivers (mouse, keyboard, monitor, ...) in the driver layer and provide a collected control panel for dust Windows drivers. But, perhaps this is not required, because the driver itself can contain CHI declarations and let the user manage any hyper-specific settings on a generic control panel that just collects and displays these CHI instances...)
The only way for a driver layer component to communicate with its environment is implementing types declared in the kernel or user layer.

If you have a special hardware that requires very low (like interrupt-level) communication, and the service do not fit to the kernel, then you should declare a Unit covering the service in trusted or untrusted user level, and create your own driver to push under the kernel of your Island (so you can use hardware level coding) that implements that unit. Then you can write the components that use your hardware.

### Kernel

The kernel is a separate "connector" layer. It contains all the required declarations of hardware components to let any dust component use the services of the current hardware environment (but in a most generic way, so you don't know that you actually read a keyboard, but only that characters fall out of a channel one by one; you don't know a mouse, but a changing Location with sudden Actions of different kind). Kernel also contains types and algorithms that are required for this communication. 

Kernel codes (as far as I see now) should be "dust C" codes, can be interpreted as well, although the compilation is a must, because the kernel needs itself (type management,  process control, etc. and some of the drivers) to start up - so they exist in a compiled binary form in all dust applications.

Being on kernel level means extra access to different components: those driver and management entities that are absolutely required for solid running of the system. These are like the thread, interrupt, memory, ... - only kernel level codes can manipulate these elements. Some of the processor architectures support hardware level protection against such operations, and this can be harvested by a specific protection scheme implementation.

### Trusted

Trusted algorithms go through a check on source level, are compiled to binary and published in this way, and perhaps also checked on island level that they are not manipulated. They also seriously consider data protection (like never sending sensitive data through external channels, only the local terminal can see them; checking all data thoroughly before acceptance, not relying on external validation, etc).

Trusted algorithms therefore have a higher level access to data and commands from them are accepted with lighter checking. They are also "dust C" codes, can be interpreted.

### Untrusted

Untrusted algorithms are not checked "dust C" codes in either binary or interpreted form, and algorithms given as workflow components. These codes may contain accidental or malicious errors, so they should be handled with care, in the same way as direct user commands would be treated.

## Real life application

It is most likely that you will use a hybrid approach when designing the final form of the algorithm implementation. If you want to make the algorithm backbone visible, you can have the workflow graph of the core operations; as long as they don't need serious speed optimization, running the core control structure in workflow is fine. Also, if you want to make some of your components configurable, like making the repetition count or wait time configurable, you can also use expression objects there that you can edit later in the workflow screen. Then, of course you should write the heart, the tricky and speedy part of your algorithm in C, compile and use the native binary.