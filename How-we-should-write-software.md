The ideas collected in [[what is programming]], [[what is a computer program]] and [[what is wrong with programming]] clearly show that we have complex problems, but they also roughly paint the shape of an ideal solution. I am not sure if this solution can be created or that I am on the right path towards it, but I am totally convinced that searching this solution definitely worth the efforts. Here are the factors that I consider along the way.

### Independent design

The greater and most creative part of solving a programming task is finding the right structure. I personally started as an ordinal programmer: "write the code, make it work, be happy". Then I turned to "write the code, make it work, refactor, correct, refactor, correct..." Now I try to wait as much as I can before start coding, and have the proper design in my mind beforehand to avoid unnecessary (because there *are* necessary) coding and trashing cycles.

The design: the component structures, connections, messages are the backbone of any software. Yes, there are several different methods and tools to create this design, but the "many" means we don't have the real one: this task is the same as any other task, should be solved once. There must be a "language", more precisely: a set of types that can describe the components. The design support must be 

* *independent from any language or runtime*: because the task is exactly the same in any environments;
* *connected to the language*: when writing the code using the description, you must have most of the compile time checking features to write as clear code as possible. This can mean generated code on the target programming language, but this is a one-way connection from the design to the code, and only structural parts: constants, enumerations, or at most interfaces and function headers - no running code;
* *connected to the runtime*: the runtime must handle the component description and support the common tasks like data access, locking, validation, serialization, etc.;
* separated from any binary components because that would mean locks.

Designing a component also means selecting required subcomponents from the above described types, set their parameters and connect them to each other. This structure can be built without actual runtime and binary connections, although some of the parameters and actual component types may be configured on installation. For example a graphical email client requires a network connection, a GUI environment, a storage where it can keep its configuration and data - this is the generic rough structure, and is part of the component design.

On installation one must provide access to the binaries for the components that can run in the actual environment, like a Network, Registry, Filesystem, Database etc. connector components, and extend their configuration with the actual values (network, database settings, root entries and directories).

### Shared

A greatest problem is the constant repetition of the same tasks. In order to minimize this, an ideal programming framework must support and enforce sharing designs, and binaries at least. You may also decide to share your sources, but this is not a requirement. What is important: you as a programmer should be able to check the global type cloud if there is a solution to the task or some of its subtasks that you are facing. If there is, you should be able to grab it and start using them immediately, see the docs, contact the creators if you need help, build and configure your component with the help of experts.

If there is no such solution or you want to make your own, you are free to do it in your private environment. However, if you want to go public, you must push your content into the cloud. This is where you double check your things, create the proper docs, clean the design and the code, and where you must meet the ethical conditions of using dust (if you have problems with that, see the "hint" in [[evolving system]], usage conditions.) 

You also have to check if there is any parallel solution in the cloud and explain why you thought you should repeat anything instead of using or perhaps collaborate in changing the existing solution. You are free to have a personal section of the cloud that you maintain, but dust will be kept as slim as possible, having one supported, and some external "checked" alternative version of any component. I suppose the count of really required tech-level components is surprisingly low; the connectors to external systems (hardware peripherals, OS, database, etc.) and rules (national laws and alike) will be numerous.

### Focused

I suppose when you can see your task in such a transparent environment, you may be surprised how little an actual task is. For example: you have to check the state of your IT environment based on different events and continuous check of many log files, analyze it, create stats and send different alerts in predefined scenarios. Sounds a huge amount of coding, lots of errors, many further customization and modification requests. But if you look closer... 

Thousands of programmers have written file parsers, and you find that there is a component that reads a stream and emits events, you only have to define the event type and the log language or write the parser logic if that log is too messy. Perhaps you are not the first one who has to use that log, and you also find some of your logs in the cloud, the same applies for the other inputs. You are not likely to be the first who has to monitor a filesystem folder for new files, and constantly looking for updates, so you find that too. 

So, you have configured your monitoring system and the events are flooding in, you must route them. Wait, there is no language lock here, you access the data content and type hierarchy of the events through your runtime, so you actually need to configure the available simple filters or write the complex ones and you have your routing. You have to create stats, but hey, you are not the first doing it, you get and configure the proper collectors, data cubes etc. You also have to regularly check your stats and have some immediate filters to change the system state and send alerts, using properly configured workflows, and send nationalized message templates through different output channels (sms, email, automated voice call, etc.) You are not the first, you have them in the cloud.

You stay focused only on what you have to do: write the missing parsers, those complex filters, perhaps a tricky stats component; you communicate with the original authors, add your experiences and new logics to their set, put your results into the cloud to make it available for others and let them not to write a whole lot of complex and non-reusable code. Just like you have done right now, with the help of others.

### Entities of the virtual world

As stated above, the types are managed, and the type cloud is stored "somewhere" in the dust environment. When you get an object, you check its type and if you don't have it, you get it from its source (perhaps along the binaries that can use those objects within your runtime environment). *This is not a fiction, I had running POC implementation of most of that in Java*

The story does not stop here, the "Type" type is just a type. When someone declares and registers the common "Person" type in dust, it can also be responsible for maintaining the (perhaps distributed) persistent storage for Person instances, so if you grab the Person type into your environment, the next moment you can access a real Person by search (either by a known [[POID]] or knowing some attributes) - of course after a proper identification and access verification. The next moment you can send a message to that person, and you don't have to know any further unnecessary information (telephone number or skype access) - the proper channel will be selected according to your request.

This is where "the one" approach is founded. The Person type does not belong to a programmer or a company; defining a local Person class in a project is a fundamental error. Writing the code ```Person p = new Person(); ``` is another. John Doe is a singleton entity in the outer world, who should be represented in the virtual IT world as a single instance. There is no John Doe Patient and John Doe Employee and John Doe Telephone Owner all around, this is a misrepresentation. A Person is not born when I call ```new```, so I should not do that, but call a ```get``` or ```search``` operation, and the environment should support me with the proper instance (that can be cached of course).

### Interaction

Along the software operation, the components are in interaction - today this means language or runtime dependent communication: direct function calls or message queue operations. In both cases the components are linked together on language level like the function parameter lists etc.; function calls are hard to be saved or configured; parallel calls are different from synchronous operations on code level; it is hard to have multiple responses to a single request like a query (you have to use temporal throw-away collectors); you have to wait for the operation to finish; there is no way to stop an ongoing collecting process. Bad.

In dust, the logic attached to an instance practically listens to a "channel", through which it gets data objects. They are just the same as the component itself; even the component configuration data comes through the same channel. On the other end, any caller component has to access the target component, request for a channel and send its message(s) through it.

The logic has no way to "answer" to the message, but gets a response channel into which it can send messages reflecting to the initial call. That channel ends at the caller so it gets the answer from the target as from any other source (but the channel holds the original request so that can be identified. In this way in the case of local calls this will run as direct, synchronous function calls, but it can also be executed as a parallel process. The caller can interrupt the process by requesting the channel to close, and the messages, being normal data objects, can be easily serialized and transported to other machines or saved (this is actually the base of the job management and scheduler).

Object instance locking, contexts, parallel interaction is a complex question (and not yet solved), but this is also a generic problem that requires one single solution.

### User interaction

The user interaction is a subset of interaction, because it means the user generates events that are translated by a renderer/event manager component to operation calls or data manipulation on the target instances, and because the operations are not calls but data instances that are sent as messages, operation configuration and direct data manipulation can be done with the same tools.

The GUI itself is always an object tree, many times built using source code - but there is no way to do so in dust, where this object structure and the instance configuration is a data object hierarchy, which is internally connected to the runtime environment context just like any other business logic component, and on the other side is rendered as GUI objects. They manage their own user events, translate them to generic event objects and send to the target component. In this way, a fully functional GUI can be described, and any previous GUI declaration can be "played" in any environment if the generic renderer is available.

### Resources

There is a strict boundary in a dust software between the private and the public world considering text information. Textual data can be of type ```String``` or ```Text```. Strings are constant data like codes, entered string information, etc., they are not nationalized. However, they can't appear in the user world directly, only through a Text data. A Text is a template and can be accessed from the current resource; any formatted log message, warning, alert, any text on a GUI panel must be Text. The Text is a hierarchical structure, can refer to other Texts, and currently I suppose this will also be used for creating formatted texts up to the level of a limited but useful word processor.

The list of available Text templates and their content as a normal Type is created with the owner type in the design process. In this way, any dust application is localizable by default.

## The aim is set

This is where I want to get with dust, this is my Holy Grail. See how far can I get by my [[meditations]].