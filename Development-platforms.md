## Available options

The first implementation-related decision that I have to make is: what runtime should be the first target (with only a guess on their long term impact). Currently I see the following options.

### Java

This means using Eclipse IDE, Java 6 language with generics support, and Swing user interface (more than 10 years experience). This version is ready to go right now.

*Pros*

* I know this environment the best, so writing code, debugging is the fastest. 
* I have running POC implementation on different fields in Java, so several components will be available by a simple source copy and a bit of refactor.
* Java is very productive, contains all the required features, like collections, thread management, classloading, etc.
* There is no need for memory management, so a whole class of nasty errors disappear.
* It is easy to connect to external components (email, COM, LDAP, database, ...) simple to log information, etc.
* I know and like Swing...
* Fast production level environment because of the stable JRE and the existing codes, toolkits.

*Cons*

* The final environment will be surely the C language for its simplicity and because it requires no huge runtime, so anything that I do in Java is just a POC version to be thrown out.
* I might make mistakes in the design phase because of not seeing a whole class of tasks as they are supported by Java.
* It can cause bad decisions when creating the kernel native interface and the structure of the generated codes.
* Using Swing might turn me away from existing issues that are covered in Swing in a way that perhaps will not fit to the final C version.
* I might have too many preconceptions from the previous scenarios, and might totally forget about questions that I should ask.

### C in an OS environment

Eclipse CDT IDE, gnu compiler, gdb debugger; Windows native programming, MFC GUI. I would need some time to bring up the development environment, but I have done it before so I have experience with it.

*Pros*

* I can work in the final target language environment, plain C.
* With the GUI I can use lots of existing examples and available information.
* I have the OS as the environment for handling streams, threads, etc.
* There are ready connectors to external systems like network, database, LDAP, etc.
* The OS does the dynamic linking, library loading.

*Cons*

* The final target is to be able to work without an OS. This means I might fail in properly separating OS services.
* I will have hard time with debugging, I am not used to the environment.
* Several coding mistakes at the beginning, C development was a long time ago. Missing "safe coding" habits in C.
* Memory management will be an issue (but this is good also because I will see it unlike Java).
* Collections, Date, Strings and other helpers I will miss a lot. However, String handling will be there as a task, so a strict separation among (encoded) text and (plain ASCII) identifiers is a must at start, which is totally hidden in Java.

### OS-less C

Eclipse CDT IDE, gnu C / gdb for development. A virtual machine for testing, perhaps using the BeagleBoard as a target environment. 

*Pros*

* I will have to solve the lowest level problems directly, like kernel functions, task management, etc. I will have to get enough information before planning, so the kernel design will probably be the best in this way.
* The same applies to the GUI: I will have to create it from scratch, using the OpenGL ES environment directly. Surely hard way, but lots of information.
* Manual late code binding to the interfaces. Perhaps doing this directly gives more options and ideas to the kernel API and source generation too.
* Compilation will be done by the normal tool chain, will get experience with using such tools.
* Totally alien environment, will have to go through the most basic questions, perhaps find the most of the critical issues.

*Cons*

* Zero previous experience with the environment, requires a huge amount of searching. On the other hand, the information will probably be of good quality because this is not a bunch of ever-changing open source tools, but native hardware and strict documentations.
* Longest development process, it seems reinventing all the wheels. The result will be unusable for a very long time in production environments because of the instability, and programming errors. Huge amount of codes, although some linux and available in-house OS development sources can be used.
* The greatest chance to an epic fail.

## Current selection

Currently I am stuck with the planning. I feel that I might skip important factors because of using Java for so long time, so I would need some influence from another environment. However, if I turn to C, the same question arise soon because of the OS, particularly the binary loading and binding, and the threading level. These fields surely worth a look because I have absolutely no experience on them, yet they are touched in dust. On the other hand, this is something that I surely will not be able to raise to production level alone - not even to a level that can be used for demonstration purposes. Considering the amount of time I have left to chase these dreams, it would be nonsense to dream about it.

So: I have to give myself some time to jump into the questions of an OS-less implementation, read something about the kernels and OpenGL (ES) API, native memory management, keyboard, mouse, console, etc. These information should be used when designing the kernel components. Perhaps I can bring up a development and testing environment with a virtual machine or even the BB. However, I must not rely on having anything really working out of this project, just the right kernel structure - and most probably I should turn back to Java to create a fine POC implementation for demonstration purposes.

I must recheck this decision the next week, until then I give myself free time to get information following the BB line.

**Update**: the BB line is not good. 
Too much hardware dependent information, and although it would be fancy to have a nice, bare metal OpenGL GUI for the first round, I simply can't get enough information. Line dropped. 
The current task is to continue with [[plans]] at the lowest level, to have enough detail for searching for the required information. The target is an OS-less, but x86 based system that can be easily emulated in a virtual environment on the development machine. There are tons of information about this on the net, and plenty of solid, minimal sized implementations, what I really need now.