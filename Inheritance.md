Inheritance plays an important role in any complex OO design. Its advantage is that several more detailed object types can be managed through a generic interface, the ancestor can contain common fields or provide utility functions optionally based on private data to the descendants. 

On the other hand, inheritance tree can be complex, multiple inheritance is always an issue, and wrapping is another, when the parent class must do something before or after the descendant does its job, when you may either say "the descendant should always call super function", or make the function final and create protected inner worker functions. In dust if the entity has multiple aspects with the same parent, it would be hard to decide who should handle a message of the parent type.

### Flat model

As in dust the OO Object term is expressed as [[entities and aspects]], I can have multiple aspects in the same entity, and the "parent class" or "implemented interface" can be expressed as a neighbor aspect in the same entity. Although this concept is weakly tested yet, it seems to solve all the use cases of the inheritance. Now I have parent "P", child 1 and 2 C1, C2.

### Parent adds members

C1 declares P as a required aspect, so when creating an entity having aspect C1, aspect A is added automatically,  and you have to provide the data in P. C1 can access P values through the runtime similarly to its own fields.

### Parent provides util services

Again, C1 requires P as neighbor, and calls P functions on itself ("self" is the entity, and the call is transferred to aspect P). You have to know that P does not know C1, it can modify its own data only - but can send response messages that can be handled by C1.

### Parent declares public functions

In this case, P declares itself "abstract", which means another aspect must relay P messages to itself. On the other hand, C1 is declared as P implementer, so when C1 aspect is added to an entity, it also gets P added, and any call to P will be routed to C1. There is no partial abstract/implementer connection and cross/calling. If the parent both declares a public interface and provides fields and util functions, it has to be separated to P1 abstract and P2 util types, where P2 requires P1; and as P1 can't exist in itself, C1 has to be added to the entity and will be called when P2 uses P1 functions.

### Multiple inheritance

Parent fields and util functions work fine: C1 and C2 both require and can use P being present as a neighbor aspect. The problem comes when C1 and C2 are both implementers of the abstract P. This conflict must be resolved through entity configuration, and should be totally hidden from C1 and C2 codes, as they can't surely "know" each other, and the entity can later be extended with new, conflicting aspects. So, this is not C1/C2 code level. The solution is a dispatcher that can be added automatically to the entity to dispatch P messages and have the conflicting children as members. It can be configured how to deal with the messages: dispatch to C1 or C2 or both in which order, and how to deal with errors along the child process, perhaps on message level.

### Wrapper

The wrapper C1 is a special implementer of P, it requires another P implementer (C2) in the entity. C1 can access C2 as its member of type P, while the P messages are routed to C1. C2 will never know that it is wrapped into C1, and C1 does not know anything else about C2 but that it is a P implementer.