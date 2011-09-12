The ideas collected in [[what is programming]], [[what is a computer program]] and [[what is wrong with programming]] clearly show that we have complex problems, but they also roughly paint the shape of an ideal solution. I am not sure if this solution can be created or that I am on the right path towards it, but I am totally convinced that searching this solution definitely worth the efforts. Here are the factors that I consider along the way.

### Independent design

The greater and most creative part of solving a programming task is finding the right structure. I personally started as an ordinal programmer: "write the code, make it work, be happy". Then I turned to "write the code, make it work, refactor, correct, refactor, correct..." Now I try to wait as much as I can before start coding, and have the proper design in my mind beforehand to avoid unnecessary (because there *are* necessary) coding and trashing cycles.

The design: the component structures, connections, messages are the backbone of any software. Yes, there are several different methods and tools to create this design, but the "many" means we don't have the real one: this task is the same as any other task, should be solved once. There must be a "language", more precisely: a set of types that can describe the components. The design support must be 

* *independent from any language or runtime*: because the task is exactly the same in any environments;
* *connected to the language*: when writing the code using the description, you must have most of the compile time checking features to write as clear code as possible. This can mean generated code on the target programming language, but this is a one-way connection from the design to the code, and only structural parts: constants, enumerations, or at most interfaces and function headers - no running code;
* *connected to the runtime*: the runtime must handle the component description and support the common tasks like data access, locking, validation, serialization, etc.;
* separated from any binary components because that would mean locks.

Designing a component also means selecting components from the above described types, set their parameters and connect them to each other. This structure can be built without actual runtime and binary connections, although some of the parameters and actual component types may be configured on installation. For example a graphical email client requires a network connection, a GUI environment, a storage where it can keep its configuration and data - this is the generic rough structure, and is part of the component design.

On installation one must provide access to the binaries for the components that can run in the actual environment, like a Network, Registry, Filesystem, Database etc. connector components, and extend their configuration with the actual values (network, database settings, root entries and directories).

### Shared

A greatest problem is the constant repetition of the same tasks. In order to minimize this, an ideal programming framework must support and enforce sharing designs, and binaries at least. You may also decide to share your sources, but this is not a requirement. What is important: you as a programmer should be able to check the global type cloud if there is a solution to the task or some of its subtasks that you are facing. If there is, you should be able to grab it and start using them immediately, see the docs, contact the creators if you need help, build and configure your component with the help of experts.

If there is no such solution or you want to make your own, you are free to do it in your private environment. However, if you want to go public, you must push your content into the cloud. This is where you double check your things, create the proper docs, clean the design and the code, and where you must meet the ethical conditions of using dust (if you have problems with that, see the "hint" in 