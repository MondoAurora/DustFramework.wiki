The whole type management subsystem in dust is not different from any other components. The types are entities with Type primary aspect which has generic fields like the type name and references like the unit or the array of field defining entities. Later, when the runtime has to handle any aspect, it checks its type in the type repository, and if it is missing, it contacts the type source. Naturally, the root type entities (that define the root types) are preloaded in the runtime by an initialization code.

## Identification

Types must be uniquely identified, but at the same time the type structure must be easily extended, because any developer should be able create their own types. This is why dust has a strictly organized hierarchical type identification scheme as follows.

### Vendor

Each type has a Vendor, who created and is responsible for providing the type itself. The set of vendors is maintained globally, if you want to be a dust vendor, you must register yourself at dust - but you need to do this only if you want to go public with your development. Dust has two registered vendor names at start:
* dust: the content managed by dust organization. This contains "interface declarations" and reference implementations of all the core components (that are required to run an application) and most of the environment connectors, like persistence, event, stream, gui, etc.
* private: these are "your" temporal types. When you start working with dust, you are the "private" vendor of your application, you can create and refer to your types in your applications. However, if you want to go public, and let others see and use your types and codes, you have to move your private types into a registered vendor's collection.

### Domain

The vendors collect their work according to the application domain, like core, gui, stream, etc.