## The simple answer

Programming is creating a gadget to do something we don't want to, or can't do with the required speed or reliability. So this is almost the same "engineering" as creating a hammer, a steam engine or a bulldozer, but on the field of informatics, which is *inherently and very different* from the real world.

## The evolution of programming

So, programming is building an "IT machine", it starts with analyzing a request from the real world, and ends with a working service fulfilling that request alone or with the predefined interactions. 

Naturally, the aim is to make this build process faster, more reliable, and also make the result as modifiable and reusable as possible. These are hard tasks, but IT had lots of such requests (first from the "high end": military, science, politics, business, but today from the "long tail": billions of end users) and huge amount of resources, so this process has gone through a very fast and complex evolution.

### Low level programming

In "low level programming" we fully tell the machine **how to solve the task** in its own language. This may mean physically implementing the hardware by making the logical circuits, designing them using a circuit planner application, up to using the native instructions of a CPU and the API ("control language") of the current peripherals (keyboard, drives, monitor, etc.) in assembly language. 

*This means that our "IT machine" is actually **built into its running environment**. Even in the last case, having a generic CPU, any change in its instruction set, or the peripheral communication language requires changes in our software. This is not portable or reusable, and among many other nasty features, it adds indefinite additional cost to any (natural and necessary) upgrade on the hardware level.*

### High level programming

Now we separate the "hardware dependent sections" (both for the CPU itself and the peripherals) from the "real part" containing the algorithms that we want to run. 

The native CPU instructions: arithmetic and logic operations, process flow control (conditional or fixed jumps, calls, interrupts) are expressed in a higher, abstract "generic" programming language that we use to tell the machine **what to to to solve the task**. There is an external, architecture dependent software (a compiler) that transforms our requests to "how to do it" lists of native instructions on the actual architecture. This is the level of C, Pascal, Basic, etc. languages.

The "rest" (the actual hardware outside the CPU: the system memory, drives, monitor, keyboard, printer, ...) are abstracted as well. We have a set of "standard communication protocols" for them, and have an "abstract machine" consisting of some memory, hard drives, a keyboard, perhaps a mouse, monitors, etc. Some of them are integrated on language level (like memory or generic input/output management), others come as external tools: services created by other programmers that we can use, either on language level (libraries like the Windows API) or as an external protocol (like the SQL language for database manipulation).

This results a much more stable build process, because it (alas, sometimes only theoretically)

* assigns subtasks to experts (the compiler writer knows the best how to optimize a request on the actual hardware; the file management or database operations are coded by specialists, etc.);
* allows changes without breaking a running system both on hardware and external service level, as long as they are "backward compatible".

*However, removing an obstacle reveals another. As we started to build software upon not a hardware but a bunch of other software components, it became evident that those components should be encapsulated in black boxes, they should hide their internal parts from other programmers. Without this, although **our code is not more built into a hardware, but it is now locked to a software environment**, and any change in the supporting components may cause undefined results.*

### Object Oriented Programming

Here we step forward on the programming field and realize that **"what to do" can be separated to** two very different parts: 

* **data structures** that represent "something". This is the IT realization of that "the whole is more than just a set of parts": they must be consistent and immune to direct modifications;
* **and operations** that this "something" can do.

The OOP languages provide tools to define the data structures and also let the programmer write the algorithms (on "what to do" level) of the operations. They also provide ways to connect the operations to the data structures (context) and deny illegal external access to the data content. This is the level of C++, Delphi and alike.

Now the programmer can see and communicate with Objects that is a collection of public and private members (generic fields and other objects) and provide a set of operations that give a safe and standard way to make them do a task or respond to an event. If a keyboard is encapsulated in an object, I can't access its control and state fields anymore, I can only see a generic "Keyboard" with a set of standard functions that presumably include an addListener(listener) function, and after adding another object as a listener, it will be called with (immutable) KeyboardEvent objects whenever a key is pressed. This results again much clearer and more stable software constructs. Well written and managed, complex components were created, like GUI managers, protocol wrappers for HTTP, email, FTP, etc.

*Alas, we again had problems: there were plenty of incompatible solutions to the same tasks. They were evident, so many people created their own "safe memory", String, Stream, GUI, thread, ... managers and caused headaches to others: "should I write this service or use one - and if the latter, which one?" Some evolved to good solutions, but some of the best just died after a while, leaving their users in big trouble: although there were plenty of other similar solutions, the replacement was very expensive: serious amount of code changes, adopting the slightly different structures and that inevitable set of "unwanted features". **The real productivity and "value" of the language was no more the stability and support of that language itself, but the amount of stable and evolving toolkits around it**.*

### Runtime environment

The programming language reaches out, both in the direction of the hardware and "commonly required programming tools". It encapsulates virtually everything, from garbage collected safe memory, variable length Strings and raw memory buffers, collections, ... and totally separates the programmer from the machine (I have language constructs only to make Objects, no direct access to raw memory, I have System, Thread, etc. objects). All that it can't cook, at least it creates the recipe: includes the standard communication to the databases, email servers, GUI, etc. The **language becomes the sole runtime environment** of the software.

Finally, to make things even more flexible, it opens itself, the runtime environment to the programmer (through runtime type information, classloading, reflection, etc.), so now we can fiddle with threads within the language, don't have to know the exact type of an object compile time, we can dynamically load it using its name, perhaps from a binary that is also received only at runtime, can access fields and functions knowing their name as a string variable, not burnt into the code. This is the world of Java, C# and others.

*WOW, cool! Are we in heaven now? Well, not really. In fact **we have created many parallel, huge and hungry language+runtime combined environments** to solve the same tasks that we have solved reasonably fine without them 15 years ago. We lock ourselves to the language versions and their standard extensions. In the "free" Java world, 1.4 code in a JRE 7 is considered to be ugly and unsafe - but Java still can't have all, so we have Spring, OSGI, SWT, plenty of web development frameworks, etc, etc. Or we can use the "corporate" C# .NET, Apple ObjectiveC or Google whatevers, or turn back to older stuff and write C/C++ codes for different OS-es, use the "smart and fancy" new languages like Php, Python, Ruby, etc. and we still have embedded environments where low level, hardware linked programming is required - **to do the same things again and again, in this constantly "evolving", or more precisely: fattening environment...** Sigh...*