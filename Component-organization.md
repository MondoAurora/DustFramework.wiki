The planned content structure of 'dust' vendor. 'dust' itself will be a community, hopefully with several members who contribute codes into it, and with admins on each domain who control the versions and modifications. This vendor should be open for later extensions on Domain and Unit level, dust will grow through incorporating new and really global types and codes. This should mean taking the responsibility for the quality, not only of the actual code, but the solution structure and maintainability as well: any type under dust vendor should be designed carefully, with the longest terms and absolutely no unnecessary, repeated ideas and responsibilities in mind.

The following section contains the components provided by dust vendor in Domain / Unit (or alike) structure.

## Core

The content of the Core domain is absolutely necessary for any application based on dust - therefore it must contain only the minimal amount of codes and module references. This is actually the only interface through which you can later connect to and communicate with all the other dust components.

* **API (native)**   
We have to write the code of our business logic behind the type declarations in a programming language. This code must be able to reach the frame services, and through it all the other components in the runtime. The native API contains the required interfaces (Java interface declarations, C headers).

* **Kernel (native)**   
The codes that implement the API in the current runtime environment. The kernel should be very fast to minimize the inevitable overhead of using dust, so these components are build together and use each other directly, although the types they refer to are separated to different units. *This is not the final word. Right now I only have a POC Java implementation where I had to separate the type declarations and the generated codes. If the codes (interfaces) match the message components, the lowest level communication can be seen as function calls.*   
Within the planning phase I have to separate myself from the features of any implementation environment, and plan the components as independent segments. Later on, after seeing the requirements, I will have a more precise view on how they should be organized; now it is enough to be requirement oriented.

* **Type management**   
This unit contains the type management type declarations. Domain, Unit, Type, Field, Application. The types in the type declaration must be enough to fully describe the system components ant their organization.

* **Module management**   
The module management is responsible for create a call table or alike, and so be able to dispatch the calls in the system, and loading a binary module and resolve the calls within that module. In fact, the call resolution should not be an issue as long as the components don't call each other directly, but through system calls only.

* **Memory management**   
The memory manager is responsible for accessing the runtime memory of the system, with the most narrow function set. The [[kiss rule]] states that it should "show" the least amount of itself. Currently I plan to support only the following functions: alloc/release a memory block, fill a region with constant data, set and get the content (copy the content, no direct access to the value), block copy and compare operations. Or simpler: **no direct access to the memory at all**. Of course, in Java environment this is not a question - but Java is a good example of that the code might really not need to touch the memory directly.

* **Instance management**   
The instance manager is responsible for storing "objects", that is: aspects, entities, relations. It must make them available through identification, with the help of the type management and dynamic loading. It is the primary user of the memory manager as it dynamically allocates memory for the new instances, and may reorganize the blocks as they disappear. It can keep released instances in the memory to decrease the need of reallocations. This component would surely need heavy optimization, and perhaps closer connection to the hardware (like caching some of its portions). *This feature should go into the memory management as an extension: to require "heavy" and "light" used blocks.*

* **Event management**   

* **Thread management**   

* **Call management**   

## Grammar

* **Formatting**   

* **Evaluation**   

* **Structure**   

* **Stream**   

## Location

* **Vector**   

* **Projection**   

* **Time**   

* **N-dimensional objects, virtual world**   

## CHI

* **Abstract**   

* **Backend**   

* **Frontend base**   

* **Frontend implementation**   

## Actors

* **Access**   

* **Person**   

* **Circle**   

* **Role**   

* **Rights**   

## Organization

* **Task**   

* **Resource**   