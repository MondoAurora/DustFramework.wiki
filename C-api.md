The first implementation environment (and probably the only one made by me) is written in plain old C language. The first thing to do is to make the dust API, through which all the other components will be accessible.

## Basic concepts

### No parameters

The dust surrounds the running code invisibly, it is like the 'this' pointer in a C++ code: you can see it but you can't change it, and you don't have to pass it in parameters because it is there in all the member functions (although you have to pass it to static or external functions). Dust knows the current context internally, through a thread local pointer to a context information block. You don't get this information through incoming parameters, and you don't have to pass them when calling other functions. Dust knows the current context, and whenever you call a dust API function, it is there.

## First tasks


* **Dust API**     
Create the dust header with the API calls.

* **Memory management**     
Allocate and release memory blocks.

* **Collections**     
Dynamic growing and shrinking arrays, structures, maps.

* **Machine info block**     
Sizes of the native data; endianness

* **Context information**     
A very limited first version of context management, in order to *store* the context information for the current call.

* **Threading**     
Thread local pointer to context information to *access* the context info. Later to be extended to real thread management.

* **Instance management**     
To manage entity instances (this is the first because type management depends on type descriptor entities).

* **Type management**     
Starter type manager

* **Binary manager**     
Jump tables for type message processors

* **Channel / call management**     
The first message to an entity

## Kernel brain dump

The kernel is the C code that supports dust functions. The only exceptional component that is *not* subject to the statement that all the code should respond to messages only. It is also a "kernel level" component, so its C code cannot be interpreted, although it *does not* use direct hardware connections.

I have to be very strict to the rules in the POC implementation, this means wrapping all services into their units, do not think about shortcuts and optimization.

So,  the fundamental components below the kernel (memory, collections) that are essential to hold the initial data of the type management, which is in turn required to answer the simple core questions like accessing field values in a message, also must be accessed only via the nice interface (create and access the content of a memory block). And, there must be a very dirty initialization code that uses low level interfaces of these components, to allocate the first blocks, collections and entities. I should call them the boot components, boot interface. Later on, if there will be performance issues in the kernel, I should turn to another kernel implementation that uses the boot interface. Or perhaps, more speedy drivers may use the boot interface? They will surely need it sometimes, like for DMA operations?

However, having a normal, unit level interface for all the components, including the core, boot services, is extremely important. in this way, you can later create any, even kernel level service on a very high level, test it in high level environments while refining the public interface - and descent the solution to kernel level when ready. This of course includes the POC implementation of the boot units. Furthermore, it is *very important* to have experience in what dust programming really means, even while implementing the kernel services, issues on both coding and performance.

Whenever you access an entity, you actually get a *reference* that is resolved by the context to a "real" entity instance. The first references are reserved, first by the programming environment ("this", "context" or so), then by generated constants according to the type and implementation definitions. Later on, you search for an entity, it is added to the array of referred entities, and the index is sent out. Question: if multiple searches result the same entity instance, the reference should be the same value, so the equality check works as it should. This is very important in some cases, like when you search for "neighbors" and "policemen", the same entity on the different type list should be the same value. *Problem:* the pre-generated IDs are exceptions. You create two different references, to which two independent constant references are generated - but during the deployment, the same entity instance is configured to them. The reference is different, the target is the same. Further on, when a search finds the same instance again, which ID value should it have? Equality check fails...

When you enter a dustAPI function, the first thing to do is to get the context information block. Damn, that immediately goes out of the "standard dust programming", because even if the Context is a referred entity, that also has to be resolved... The threading component is the only one, and only on non-dust API, to resolve the thread local context item (this is an entity instance that can be immediately passed to the memory manager to get its content and finally receive the resolution collection from which you can get the target entity instance).