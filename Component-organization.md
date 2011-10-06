The planned content structure of 'dust' vendor. 'dust' itself will be a community, hopefully with several members who contribute codes into it, and with admins on each domain who control the versions and modifications. This vendor should be open for later extensions on Domain and Unit level, dust will grow through incorporating new and really global types and codes. This should mean taking the responsibility for the quality, not only of the actual code, but the solution structure and maintainability as well: any type under dust vendor should be designed carefully, with the longest terms and absolutely no unnecessary, repeated ideas and responsibilities in mind.

The following section contains the components provided by dust vendor in Domain / Unit (or alike) structure.

## Core

The content of the Core domain is absolutely necessary for any application based on dust - therefore it must contain only the minimal amount of codes and module references. This is actually the only interface through which you can later connect to and communicate with all the other dust components.

### API (native)

We have to write the code of our business logic behind the type declarations in a programming language. This code must be able to reach the frame services, and through it all the other components in the runtime. The native API contains the required interfaces (Java interface declarations, C headers).

Strictly connected to the API there is another component far from here: the Development domain that helps you designing the 
components, and more importantly: generates source codes (headers, constants, interfaces, etc.) in the current programming language. Your code should include and (depending on the language itself) extend them in order to be integrated into the required environment that you have declared.

### Kernel

The rest of the Core is the Kernel: those components that provide the runtime environment. The kernel should be very fast to minimize the inevitable overhead of using dust, so these components are build together and use each other directly, although the types they refer to are separated to different units. *This is not the final word. Right now I only have a POC Java implementation where I had to separate the type declarations and the generated codes. If the codes (interfaces) match the message components, the lowest level communication can be seen as function calls.*   
Within the planning phase I have to separate myself from the features of any implementation environment, and plan the components as independent segments. Later on, after seeing the requirements, I will have a more precise view on how they should be organized; now it is enough to be requirement oriented.

* **Type management**   
This unit contains the type management type declarations. Domain, Unit, Type, Field, Application. The types in the type declaration must be enough to fully describe the system components ant their organization.

* **Memory management**   
The memory manager is responsible for accessing the runtime memory of the system, with the most narrow function set. The [[kiss rule]] states that it should "show" the least amount of itself. Currently I plan to support only the following functions: alloc/release a memory block, fill a region with constant data, set and get the content (copy the content, no direct access to the value), block copy and compare operations. Or simpler: **no direct access to the memory at all**. Of course, in Java environment this is not a question - but Java is a good example of that the code might really not need to touch the memory directly.

* **Instance management**   
The instance manager is responsible for storing "objects", that is: aspects, entities, relations. It must make them available through identification, with the help of the type management and dynamic loading. It is the primary user of the memory manager as it dynamically allocates memory for the new instances, and may reorganize the blocks as they disappear. It can keep released instances in the memory to decrease the need of reallocations. This component would surely need heavy optimization, and perhaps closer connection to the hardware (like caching some of its portions). *This feature should go into the memory management as an extension: to require "heavy" and "light" used blocks.*

* **Context management**   
In short, a context is a "long term process" that is created for a specific reason. It "gets" some entities, talks to them, modify them sometimes, and keep them in this state for a while; then it finalizes or drops the changes. In CHI world this is editing something; in low level this is a transactional modification of one or more entities. The longest context is the running environment, the island, which loads the entities that connects it to the hardware components, sets up the event management, and provides a running environment to other contexts (started by the processors of incoming events) until the standby or shut down operation.

* **Module management**   
The module management is responsible for create a call table or alike, and so be able to dispatch the calls in the system, and loading a binary module and resolve the calls within that module. In fact, the call resolution should not be an issue as long as the components don't call each other directly, but through system calls only.

* **Call management**   
The call is the backend of putting something onto a channel. If this is a synchronous operation, the call manager requests the target business logic to be loaded, and relays the data to it. If it is an parallel call, is allocates a new Call entity to it. The Call is the closest environment of any running code, it has the call stack, runlevel, actual context, etc. The call contains the actual context, and if the actual operation reaches out to another context, this information is also saved in the call on a context reference stack. One difference: in this environment there is no "heap" assigned to the call: the local variables and call parameters are together on the stack, the "dynamically allocated memory" does not reside here.

* **Event management**   
The event manager is the lowest, hardware-dependent layer of event recognition and dispatching; it is responsible for processing the interrupts and transfer the calls to the registered driver. The registration may contain hardware related information, which is added to the driver entity as a neighbor aspect, and used by the actual implementation of the event manager. When the dust island starts up (this can be called the "power on event"), its first function is to set up the kernel, then register the configured drivers in the event manager and finally run the startup applications before quit. From this moment, the events from the event manager trigger any operation in the Island (including the timer-based polls).

* **Thread management**   
There can be more calls in the system than it can actually process in parallel - this is when the thread management comes into view. It is responsible for the hardware-level connection to the multiple cores, and the many parallel calls, the lock mechanisms and the wait list management. The function set is the same in any environment, yet they can differ very much, from a single core embedded processor to a supercomputer. 

## History

In many cases, the changes of entities should be registered either for technical or business logic reasons, from providing a simple, temporal undo feature in a user interface to a serious version and modification tracking environment. The implementation may differ because of the complexity and runtime overhead of the solution, but the functionality should be the same.

First of all, the environment must know how the history of a certain entity instance should be handled  this is calculated for the instance from its settings, the current environment and the type descriptions of the contained aspects; there can be multiple level of history storage: the local context may keep the changes in a circular buffer for limited depth undo support; but the entity itself might have a persistent storage history (in the case of source codes or task updates).

Keeping the history means that entity has a history aspect with version and transaction ID. The version ID is increased on each commit while the transaction ID comes from the committing context (attached to a Commit entity containing commit information like Actor, time, Island, description). The history component is responsible for saving the whole entity content together with this information, so in time there will be plenty of saved versions to the same entity with different History aspect, upon which the instance can be found later. Naturally, the technical details depend on the history storage implementation (perhaps use a version control component like git) as long as it can support the required operations.

The history of course makes a "shallow copy" of the entity, storing references to external entities, not the whole content, so an old version of an entity may refer to non existing or changed other entities. Resolving this situation is the task of the user, perhaps by reverting to whole transactions instead of single entities or manual editing.

The history settings can be set in the aspect type as: 

* **mandatory** - in this case any change of the owner entity will be stored persistently in the entity storage also set up here. 
* **optional** - if the entity history is persistent, this aspect should be added to the contained data, but this should not make the entity persistent. This is a Location for example: if the entity history is otherwise is persistent, its Location should also be stored to be able to recall its movements, but an entity having a Location is not necessarily history persistent.
* **denied** - this aspect should never enter history. This is good when an aspect changes frequently, but the information is not so important to be kept in history.

When an entity is known to be history-aware, the update is checked on each commit. The history is saved if any of the aspect of mandatory or optional types change (so a committed change in a denied history type does not enter the entity history). Of course, the history-awareness is recursive: if a mandatory type requires other types to be present, their change also triggers history save.

* **Undo**    
Undo is the lowest level of history storage, it is local to the current context, and independent from the entity history management: even if the entity is not versioned, its changes go into the undo buffer of the context, if it is set so. This buffer can be recalled as long as the context exists, but its content is cleared with the context disposal.

* **Transaction, Commit**   
All interactions with entities take place in the environment of contexts. The root is the Island context, but subcontexts can be started from them. Changes are committed into the parent context, and if that parent is the Island, the changes are also committed to the persistent entities. The contexts always have an open Commit entity that holds all the information (a unique commit id, the Island id, the Actor using the context, etc.) When the changes are committed, this Commit entity is sent to the persistent entity storage, and will be attached to their history; the commit itself is also stored and holds all contained entity references. In this way, the Commit entity alone is able to recall all the changes entities in their actual versions.

* **Advanced version management**   
The core version management contains the most basic functionality: counting version number for entities, commit references and core commit information stored for each transaction. The advanced version has a richer API including diff operations, creating milestones. This is the "server side", the history storage and versioned instance access service only.

* **Path management**   
This is a "tools-level" component for visualizing history and commit information, enables managing different versions, reviewing changes, commit information, merge versions, manage paths. Another extension on top of this should support planes (see plane-aware context), and make plane-related information visible on the history path and management user interface.

## Plane-aware context

All modern version control systems introduce the term "branch", that is a named "alternative version" of a part of the managed content. You can work freely on your branch, manage its content, and then you have to merge that branch into the common "head" version. This means on an abstract level, that you may have multiple named "planes of alternative realities", and this is in contrast with different entities providing the same service. 

If you have different A and B entities, say and old and new service component, they are public and known instances in the dust "world": your environment knows both A and B, and when a component C refers to them, it has to refer to A and B. 

However, if you have a local A1 version of the global A entity in your local "plane 1", component C still has to refer to A, but your environment should resolve it to A1, if you have selected "plane 1" to use instead of directly connecting to the dust world. As the version management becomes a global feature supporting any entity in the dust world, this extension must also be globally technically available in this way, for any entity - although there can be limitations in the type declaration, that a certain type must be global and not "branched" locally.

The solution is having an island implementation that extends the original and provides a context that is plane-aware. This means that you can manage planes: create and dispose them, and in this plane you can get the head or a previous revision of entity instances (naturally, one version for any particular instance). The references to that entity do not change, but the context will resolve the local instance of that entity if referred, not the global one. This API also allows the planes to be managed from external locations either read-only (this is a "pull" request in the git distributed version control system) or read-write: activating a plane from a remote location in an island context. A typical use is when the plane declarations and content is connected to the Actor: your personal settings are stored on a globally available Island, and only cached in your local equipment. When you connect to the system, your plane definitions are downloaded or synchronized to your current Island, and you can use those planes, although all changes are stored in the main plane definitions.

## Workflow / interpreter

This seems to be the most curious component of all. Having thought about far different fields, it seems that there is a common task in all of them: interpretation. 

* A task template in the task management environment has to be "played", and allow that task to reach out to its hierarchy, children and parents. 
* A grammar description has to process the transition between a stream and an entity hierarchy, let the structural elements of the grammar "play" or generate that stream.
* Script: when a grammar actually describes a programming language, the entity structure generated by the grammar also has to be played within a certain environment.
* Contexts form a hierarchy also, and they have to interact with each other, sometimes via streams to remote islands.
* A CHI interface is also a hierarchy of identifiable children and parent references; any message and event has to go through this hierarchy.
* Should not forget about "pure" workflows that are commonly used tools for describing processes, and may be considered as a subset (or perhaps the engine) of scripting.

Somehow it feels that these functions, in fact all the dynamic action management should belong to and be supported by the same component: the workflow (which, in turn, should be the part of the kernel)

## Grammar

There are two ways that a system can use to communicate with its environment. One of them is already described: it can react to an external event. The event can have a finite and well known information packet attached to it, like the movement distances of a mouse, a GPS coordinate, a keyboard scan code.    
The other is more complex: a data buffer arrives to the system which has to be processed and sometimes it has to react to it in the same way. This is the stream communication, like the console interaction, reading a configuration file, communicating via the network or communication ports.

The content of the stream is an entity structure (like in configurations) or has to be transferred to an entity (commands, messages). In any case, the stream has a known structure, either fixed like an image, or hierarchical variable, like an HTML file. Anyways, the content of the stream has to be processed and transformed to the target entity. In most software this is done in custom code, which may be runtime speed optimal, but a serious source of bugs and maintenance issues. This is why it is integrated into this separate domain in dust. For conceptual details, see [[grammar]].

* **Stream**   
Any stream (file system, network, console, etc.) is integrated into dust via a stream component. This supports the most basic functions, like filling a memory buffer with the incoming data and make it available for a reader; firing an event on buffer arrived; writing the content of a buffer into a stream. At this point, all data is just a block of memory - this component is solely responsible for the content to appear in or be transferred from the given memory block.

* **Formatting**   
The formatter is responsible for transforming the bytes to data (numbers, dates, strings). This includes handling the stream charset, endianness, sometimes padding, etc. - this is the first layer that deals with the content of the buffer as data.

* **Expression**   
The objects in the expression unit can calculate new values depending on other data. This is required by the structure level (when optional or repeated sub segments have to be read in or written out), but also used elsewhere: channel filtering, data dispatching, filtering, validation.

* **Structure**   
The components of the structure unit resemble to a language declaration, the core components are similar to that of [BNF notation](http://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form). These entities build up a language declaration, and can be used for serialization and deserialization of an entity structure. In fact, all stream communication ends here: a structure of the content, optionally including some expressions and stream encoding information. The declaration builds up this entity structure, and the stream is processed by it; the result is the creation of the received entities, calling the given commands. The declaration is a "static" part of the whole process, a machine that will process the incoming content.

* **Interpreter**   
The interpreter is the environment that "plays" the structure in a given environment. The first interpreter is of course the stream reader/writer, when the grammar describes a way of storing and reading entities in a stream, and will be used for configuration serialization, network communication, command line interpretation. The interpreter also has a context: reading an entity structure from a stream is actually a context issue with transaction management. The whole content has to be parsed and read in, some items refer to existing persistent components (like a person record, a day in a calendar, etc) that has to be invoked and modified.    
Later on other interpreters come. The 'helper' provides a higher level interaction with the user when editing a stream, so based on the grammar declaration it can help giving a correct command line, an interactive shell with command extension, syntax colored editor, etc.    
The most interesting one is the algorithm interpreter. In fact, any program code is just another 'structure' that describes an algorithm in a programming language; the grammar declaration can be used to build the structure of the algorithm that can be evaluated. From the opposite viewpoint: any program code is just an algorithm construct serialized in the grammar of a programming language; thus if we can deserialize it from the stream, the objects can be executed in a proper interpreter environment.

* **Exotic streams**
The Grammar component is responsible for managing non-binary input sources as well. They are like video and audio streams, with very special grammars and formatting. Simple grammar can be an event provider: a camera or microphone based motion sensor; more complex processing includes gesture and text recognition, person identification from video streams (from retina and fingerprint scans to face and emotion identification), and text-speech transformations for audio streams.

## Location

There are many different services that deal with location information, like geographical information systems (maps and route planners, agricultural systems, location/aware technologies), GUI environments (control placement and drawing, layout management), virtual environments (3D interfaces, motion sensors), graph representations. These fields seem to be far from each other, although they all relate to the same domain: location information, movement, intersections. This is handled by the Location domain, that can remove that code from the target applications, and also provide a way to a more abstract approach: mapping data from different applications in the same environment, and use the features of the current hardware (advanced matrix operations of the current CPU or even the GPU).

* **Vector**   
All location information come in the form of vectors that designate a point in its environment. We only have to know what are the meaning of the members of the vector (coordinates, degrees of rotation in a spherical coordinate system; where is the origo), and we can map different data in the same environment. All we need is the location Vector.

* **N-dimensional objects, virtual world**   
From the vectors, we can build different n-dimensional objects in commonly known ways: triangle or Bezier surface maps, graphical primitives, etc. giving a whole, N-dimensional world.

* **Time**   
An important feature: Time is just another dimension, it is simply part of the location vector of one or two values: event time and duration. Apart from the special meaning, the same algorithms are valid for time: a time can be shifted, multiplied, added, removed, just like any another scalar coordinate. Timed information can be combined with others easily, like a timed log message from a person whose location is known around that time can also be placed in a map, etc.

* **Projection**   
Projection means converting Locations from one coordinate system to another by providing the transformation rules. In a simple case, this is a normal space-to-space conversion, like putting a GPS location onto a map. However this can also mean conversion between different coordinate systems like a spherical one, projecting a 3D environment to a 2D plane (or two planes to give a virtual 3D image), projecting time information to an axis to get a time diagram, or even projecting any data to shapes giving a graph. All of these operations are normal vector and matrix calculations from the available vectors to another environment.

* **Rendering**
The renderer is responsible for displaying a virtual world using a specified projection, to a specified target. This can be generating an image file (which, in turn, sending the projected Locations and shapes to a Grammar that will, by its declaration, convert the content to the described image format), or render it using a current renderer environment (an OpenGL/DirectX/... interface for 3D, a Graphics object in Java or through MFC in Windows, etc.)

* **Complex algorithms**
*Like finding intersections, directions of a moving Location set, advanced graphical representations like lighting, etc. They should be grouped into separate domains to keep this domain lightweight.*

## CHI

For details, see [[computer human interface]], this is just an shortened placeholder here.

* **Abstract**   
This layer contains all the types, messages, commands that can be used to build up the operations of an abstract user interface: labels, controls, groups, generic layout, identification and access path, shortcut; states, styles, tooltips; control value sets, actions, changes; errors, background process handling, message dispatching. At the same time, this layer has no connection to any interface implementation or data binding.

* **Backend**   
Derived from the abstract layer, does all the data binding between the abstract CHI elements and the entities appearing on them: entity, aspect, field resolution, field and reference updates. It also contains additional components that can generate CHI components: default property editor pages or commands based on the type information of the bound aspect.

* **Frontend base**   
The frontend base is responsible for connecting the CHI elements to an abstract event source environment: focus management by id paths or shortcuts; action and character events (keyboard input). This is a very abstract layer containing the core tools for any, even non-graphical environments, like a custom interface of some buttons and an LCD segment display, a console or a speech control environment.

* **Frontend Location base**   
This layer connects the frontend base to a Location-aware environment. Focus can be managed by a Location source (mouse), character events, shortcuts from motion/gesture sensor and processor, and the CHI elements representation and layout based on a Location environment. This is still an abstract layer, I would like to have the same base for 2D and 3D environments that uses the abstract Location domain, and its vectors when laying out the components.

* **Frontend implementation**   
This is the real implementation of the CHI frontend in an actual environment. This can be a cover layer upon an existing GUI framework (like Swing/SWT/GWT in Java, or MFC under Windows, etc.) - that also handle the Location events by default, and transfer them to the controls. If there is no such solution present, another Frontend implementation can use the Location renderer component to display the graphical content, but in this way it also has to map the Location event source to the same virtual world: provide a plane for the mouse movement or the motion/gesture sensor. An extreme example: you can talk to different CHI environments by turning to the virtual agents representing them, because the direction of your face or eye controls the focus, and your voice commands are primarily transferred to the focused CHI element.

* **Formatted texts**   
Reverting the example of the HTML, which was originally designed as a document representation platform and later became a GUI environment, the CHI environment is a perfect solution for creating formatted texts, because it has all the requested components: layout management, labels, optional data binding, linking features, etc. Editing a formatted text is just the same task as designing a GUI, mostly without data connection, but in the case of letter templates data binding comes very handy, and editing the data fields within the rendered letter is in fact using the "text" as a user interface. Even the spreadsheet operations come in a straightforward way, using elements of the Expression unit within a data field or table cell. So the connection is perfectly natural and thus formatted texts are stored and used in this way. Yes, dust will support much less of those fancy features of a word processor, but this hopefully will not limit reasonable usage.

## Actors
Finally, any action is triggered within the dust environment, it must be connected to an actor who is in fact a human being (as long as we can't extend this to animals and ufos...) This person is the originator of the action (even if it is a scheduled task or an application startup configuration), and (s)he is responsible for it. On the other hand, the identity of that actor controls the actions and modifications the actual process can make and the data it can access; but none of this latter information is connected to the actor directly, they are assigned through roles.
An important feature is that an actor (A) can act on behalf on another actor (B) with a given temporal permission from B; in this case the permission is recorded ("forever"), the actor is A, but the access is is set by B (and only B, the permissions are replaced, not added to A's permissions).

* **Identified entity**   
This is the lowest level: it has a one-to-one relation to an "active entity" in the real world. This layer also contains one or more identification information package (password, temporal token channel, fingerprint, retina scan, voice patterns, etc.) and must be able to identify the entity. An extreme example: Access can be granted to the family cat having an RFID chip, and so that cat can be tracked, can open a door or get food in a home automation system.   
Access is given to a person as well for self administration, but in order to get a real person aspect, the provided identification and personal information must be verified by an administrator. Until then,  only special (access) roles can be assigned to that person.

* **Actor**   
The core aspect of an active entity, who has responsibilities, can communicate with other actors, take part in planning and executing different tasks. Basically, "actor" collects all the features of a human being as a part of the community, and separates them from the actual biological information.

* **Circle**   
The circle is a group of Persons, have tasks, calendars, etc. For details, see [[organizing communities]]. 

* **Role**   
Roles are the links among the identified entity / person and a system resource: commands, entity/fields visibility and modification, etc. Most of the entities are "owned" by either a person or a circle, who is which is responsible for managing that entity - like the Person datasheet or calendar belongs to the person, the calendar of a circle belongs to the circle, and some aspects of the person also belongs to the circle: you can't edit your health information pages, say your labor results or X-Ray images. The access is managed in this way: the owner of the entity (a personal health information page) creates roles (like health administrator) and allows managing some of the data only by those who have that role. This role can be assigned to a person, or all members of a circle, and so they will have access to it.

## Organization
The primary aim of a dust-based system is [[organizing communities]], which means managing the process of executing a task from its creation, priority assignment, implementation planning and decomposing it into subtasks, assigning circles of people and resources to them with a proper calendar mapping; following the execution and updating the plans and calendars as the process goes on, finally evaluating the results and formalize a knowledge base from the experiences. The Organization domain is responsible to support this process.

* **Task**   
This is the aim of the process. All activities start with forming a task, which is started by a person within a circle. They live together, no circle can live without tasks and no tasks are valid without an owner circle which is responsible for the execution. The task can be single run (to accomplish a certain operation), permanent (monitoring something), recurring (like agricultural processes) - or template (a base process that can be copied and personalized, like a teaching course). The task can optionally be connected to a Location. The task has a priority, current status, a detailed description (edited by the admins of the circle in a version controlled manner). The task can be distributed to subtasks, and a very important feature: only "leaf" tasks can be executed, and only if that task has an 'executor' circle which means just a few (say 10) members and short (say 8 hours) of planned execution time. This is extremely important, because in the case of 'long' tasks and 'many' people you simply don't know what those people do for that long. The plan must be refined enough to be executed, using the subtaks tree and dependency graph.

* **Conversation**   
Each Person can communicate with others. The message may have one or more target person, optionally a circle and/or a task to which the the message is assigned. The messages have priority and type, of which some are predefined, like 'idea', 'message', 'warning', 'objection' and 'agreement'. When starting a task, all members of the affected circle must drop all 'objections' into the talks, and all of them must be resolved to reach 'agreement' from the asker. During the task conversation, objections should have a special care, and it is very important that these types should make the whole conversation process easy to overview and check the current state. The primary aim of all conversations is to bring coherent mindset to all the parties, that later can be changed of course, but good enough to be a starting point.

* **Resource**   
Resources are external, non-acting elements required to accomplish a task, like a vehicle and gasoline for transportation, a building, equipment and raw materials for production, etc. The resources always owned by a person or a circle, but this ownership means responsibility for keeping that resource in good conditions. For example, the school building is owned by the maintainers (technicians, cleaners, etc.), not by a "rich person". The higher circle (like a town for the schools and health care units, or a circle of farmers for machinery) can require these resources (build a school, get a new tractor, etc.) from even higher circles, and create the 'owner circle' of persons who will maintain them.

* **Calendar**   
... and all the tasks are organized around calendars. They belong to the resources (which are timely assigned to different tasks), the persons (who will work together on different tasks organized by their shared calendars) and the tasks as well. The calendar contains task references, but others as well, like holidays, meetings, etc; but any timed events (like conversation messages, weather forecasts, ... can be mapped together, using the Location services to a common calendar display. Of course, although the calendar shows any allocations based on the "time location and duration", the content may be protected, and can only be seen or modified according to the access settings of that particular entity.

## Development
The whole story above may seem a bit too ambitious, and too much for a simple framework following the [[kiss rule]]. No, it is not, because the heart of dust framework is to support programming as a community activity. It is not enough to help a you as a programmer do a job as fast and slim as possible, but also to let you offer your solution to other programmers automatically - and let you browse others results before start designing and coding. Thus, dust must be self contained, have you, the programmer as a registered Person, member of different Circles that solve tasks - and all this is done in an environment that helps you adding your content and build your application from the building blocks. This module is in fact an application with defined user interfaces and business logic to provide a lab environment for dust development.

* **Design support**   
This component extends the original type management aspects with business logic that helps you actually edit them (provide help, browsing, etc.) - first on automatically generated property sheets as I will modify the core types intensively, but later maybe with predefined, more sophisticated CHI panels. The design support should also allow storing and browsing the unit repository before actually start working on something.

* **Source generation**   
The source generator module uses the grammar module and contains multiple predefined grammars for the following things 1: it generates the kernel API source in your language through which you can use the kernel functions. This is an almost static code with references to the kernel declarations, independent from your module, may depend on some configuration settings. 2: it generates linking codes (headers, constants, interfaces) in your language for the modules that you have just created or registered as used, in the target programming language. This is totally based on your type declarations, change and should be re-generated anytime you edit the types - so you should only link but never change these sources. 3: it generates boot code for the kernel according to your settings. This is required if you create a standalone application (and not just a binary module that will be loaded by an external runtime), independent from your types but depends on your application configuration.

* **Compilation and linking**   
This process is integrated in the lab environment with the proper configurations. Dust should contain container components for the used compiler tools like gcc and make, call them when needed and let you configure them with the required options (like target architecture, debug information and alike). In fact, these processes are just stream transformations: the incoming source stream becomes a binary executable stream; and perhaps later the compiler can also be integrated as a dust module without an operating system - but now the aim is a running lab in an OS (Windows) environment and have the installed tools do the job outside.

* **Configuring your application**   
Here you can edit the configuration of your application (or to say: deploy it to your test environment within the Lab) by providing the surrounding service components: user interface, event sources, configuration streams, persistent storage and its settings, etc. These configurations will either be stored in an persistent storage external to your application (and it will have a proper loader compiled into its boot binary), or generated directly as source code and compiled into the binary. When this is done, you can run your application.

* **Debugging, execution**   
This is a tricky part, it is very far to have a proper IDE for the whole dust development process, so there must be a module that integrates the dust lab with an IDE by generating a project usable by the host IDE. The primary target is Eclipse (Java or preferably CDT), using a proper Grammar definition for the .project and .classpath files. The rest will be done in Eclipse, including the source code editing. It should be a it unpleasant to have to refresh the project and generated source files as the declaration changes, but this still seems to be the best option.

*What I want to reach here is a Proof of Concept implementation of maybe not all of this, but probably a convincing subset of these features. Hell, I want to work on the dust kernel in this lab anyway as soon as possible.*