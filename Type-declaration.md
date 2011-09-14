The whole type management subsystem in dust is not different from any other components. The types are entities with Type primary aspect which has generic fields like the type name and references like the unit or the array of field defining entities. Later, when the runtime has to handle any aspect, it checks its type in the type repository, and if it is missing, it contacts the type source. Naturally, the root type entities (that define the root types) are preloaded in the runtime by an initialization code.

## Identification

Types must be uniquely identified, but at the same time the type structure must be easily extended, because any developer should be able create their own types. This is why dust has a strictly organized hierarchical type identification scheme as follows.

### Vendor

Each type has a Vendor, who created and is responsible for providing the type itself. The set of vendors is maintained globally, if you want to be a dust vendor, you must register yourself at dust - but you need to do this only if you want to go public with your development. Dust has two registered vendor names at start:
* dust: the content managed by dust organization. This contains "interface declarations" and reference implementations of all the core components (that are required to run an application) and most of the environment connectors, like persistence, event, stream, gui, etc.
* private: these are "your" temporal types. When you start working with dust, you are the "private" vendor of your application, you can create and refer to your types in your applications. However, if you want to go public, and let others see and use your types and codes, you have to move your private types into a registered vendor's collection.

With this approach, a proper naming scheme can be achieved without the chance of conflicts: the Vendor level is managed, and each Vendor can manage their type hierarchy as they will. 

Another alternative to think about: the vendors can be the programmers on the lowest level. So, if you log in, you don't need the private area, but you have your own area as a vendor, and work on it. Multiple programmers can form a common Vendor as a team to collect and publish their work. In this way, Vendor is not a primary aspect of an entity, but can be added to a Person or a Community. This makes no further difference for a type because it refers to an entity as its vendor, and that is no problem if it is a Person or a Community anyway. In this case the vendor will not have a "nice name" or alias, but it will be a [[POID]] - but we can survive this as the runtime will find the Person or Team for us and provide any details about them. In fact, the dust vendor will also be a Community...

### Domain

The vendors collect their work according to the application domain, like core, gui, stream, etc. for dust as a generic service provider; for other vendors the domain level can be their toolkits and applications. As a rule of thumb, the domains cover totally different fields of interest.

### Unit

Each domain contain one or more units, which are the lowest level collectors of types. The neighbor units work on different subtasks of the same domain; the Types in a unit are close to each other, they are most likely refer to each other and use each other's services. At a later time, visibility settings could be added at this level, similarly to the Java ```package``` protection.

## Type declaration

### Fields (generic attributes of this type instance)

### Required types

### Fields (the array of fields of the declared type)

### References

### Subtypes

