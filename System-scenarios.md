What kind of dust applications can be created?

## Fixed static

This is the smallest environment.

* Using the code generation features, all the type information is generated from the declarations, so there is no need for dynamic type loading, and the reading process at all: the types are burned into the type management. Naturally, in this environment you very rarely need any type management based functionality (like accessing fields and entities by their identifiers and not generated constants), so the whole type management "upper service layer" is left out, only the core functions are present.

* The same applies to the binaries: the source codes are compiled and linked into one single binary; the connector core components that link the binary calls to each other are just generated source code variable arrays. Although the whole dust API is usable, the services behind are merely jump tables generated in source code from the declarations. Of course the dynamic binary loader is also missing.

* The component instances, like the event management drivers, the event handlers and the event instances themselves are also generated in source code, the entity tables are filled in advance, the message generation API functions just return the existing message instances, which you can fill and send to the handlers. This is why there is no memory or entity instance management is required, and the application configuration is also stored in the generated source code, so you don't need to read any external settings and may leave stream and grammar components out.

The advantage of this scenario is that the resulted system is just a little bigger than a totally custom code, so you can use many dust features and create a totally dust-compatible application, that you can develop, test and run in another dust scenario with plenty of extended features (debugging, logging, profiling, etc.), then build a very slim version for the target scenario without changing a line or setting in your components. The native target is embedded system with very limited resources, existing or easily implemented driver support, and existing standard C compiler. It is also important that this scenario works well in single threaded, single run environments, where the external events are processed in one single action, no temporal varying state information should be handled, because that can't be supported by this fixed memory assignment.

*In a very special scenario, when there is no given C support, you can also use algorithm declaration features and create the grammar to compile the algorithm nodes directly to processor instructions or even to logical gates and circuit structures? This is interesting because most of the core features are also skipped, only the type management and the call infrastructure has to be re-implemented in the target environment, and as core components should be implemented in dust-C, they can be interpreted, therefore converted to algorithm structures and compiled to the target environment immediately.*

## Fixed dynamic

This is the next level, adding dynamic instance and thus memory management to the static version. The assumed target is a more complex environment with multiple threads, dynamic state information, queued events. If it has no stream communication (that is: it does not have to load configuration or parameters, will not run networked to other systems, you can still leave stream/grammar components out, and if you do so, you have to rely on code generated type scheme and all component binaries linked into a single executable file.

Having generated code only is an advantage if you have a fixed environment where you have nothing to adjust or modify later (or when you really have to, you can recompile the application), because this is slightly faster (don't have to load and process any streams), smaller (does not need some components) and you don't have to think about accidental configuration errors. The assumed typical target environment is where you would use regularly updated firmwares, like more complex gadgets having simple settings menu and continuous data processing: BIOS, set top boxes, network components, etc. where you have a memory-like (byte addressable) persistent storage and don't need stream conversions. Naturally, this can either be a block on a hard drive at a fixed location.

If you include stream processing, you can easily use configurations, from setting parameters; storing application structure externally (and so you can modify it later after deployment / compilation); and let different systems interconnect.

The limitation of this scenario is that the type scheme is fixed, no new types are allowed to be handled and all binaries are linked into the same executable.

## Dynamic

Dynamic applications has an extendable type scheme, only the boot types are generated and compiled into the executable. Stream support is included, so networking is supported. New types can arrive, the running system can download the declarations and the binaries. The dynamic binary loader is able to load new libraries, connect them to the dust system. This is the natural, default scenario *as soon as I can manage binary loading...*