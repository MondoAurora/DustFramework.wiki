What kind of dust applications can be created?

## Fixed static

This is the smallest environment.

* Using the code generation features, all the type information is generated from the declarations, so there is no need for dynamic type loading, and the reading process at all: the types are burned into the type management. Naturally, in this environment you very rarely need any type management based functionality (like accessing fields and entities by their identifiers and not generated constants), so the whole type management "upper service layer" is left out, only the core functions are present.

* The same applies to the binaries: the source codes are compiled and linked into one single binary; the connector core components that link the binary calls to each other are just generated source code variable arrays. Although the whole dust API is usable, the services behind are merely jump tables generated in source code from the declarations. Of course the dynamic binary loader is also missing.

* The component instances, like the event management drivers, the event handlers and the event instances themselves are also generated in source code, the entity tables are filled in advance, the message generation API functions just return the existing message instances, which you can fill and send to the handlers. This is why there is no memory or entity instance management is required, and the application configuration is also stored in the generated source code, so you don't need to read any external settings and may leave stream and grammar components out.

The advantage of this scenario is that the resulted system is just a little bigger than a totally custom code, so you can use many dust features and create a totally dust-compatible application, that you can develop, test and run in another dust scenario with plenty of extended features (debugging, logging, profiling, etc.), then build a very slim version for the target scenario without changing a line or setting in your components.

The native target is embedded system with very limited resources, existing or easily implemented driver support, and existing standard C compiler. *In a very special scenario, when there is no given C support, you can also use algorithm declaration features and create the grammar to compile the algorithm nodes directly to processor instructions or even to logical gates and circuit structures? This is interesting because most of the core features are also skipped, only the type management and the call infrastructure has to be re-implemented in the target environment, and as core components should be implemented in dust-C, they can be interpreted, therefore converted to algorithm structures and compiled to the target environment immediately.*

