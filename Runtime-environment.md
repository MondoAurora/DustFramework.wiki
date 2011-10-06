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

## Services of the environment

## Real life application

It is most likely that you will use a hybrid approach when designing the final form of the algorithm implementation. If you want to make the algorithm backbone visible, you can have the workflow graph of the core operations; as long as they don't need serious speed optimization, running the core control structure in workflow is fine. Also, if you want to make some of your components configurable, like making the repetition count or wait time configurable, you can also use expression objects there that you can edit later in the workflow screen. Then, of course you should write the heart, the tricky and speedy part of your algorithm in C, compile and use the native binary.