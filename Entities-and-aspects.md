The current Object Oriented paradigm handles "things" in the external world as they can be classified as a real instance of a predefined type, and this connection can't be altered later. However, "things" in the real world tend to get new attributes and behaviors along the way, and those new features are on the same level as the original type. A Person becomes a Firefighter, a Father, a Resident, and many more, some of which we did not even know when defined the Person type. These attributes may have complex connections, like the Farmer must be a Resident, etc. which must be handled manually.

### Entity

In dust I have another approach on this topic and separate the Entity and Aspect terms. The Entity represents "the real thing", it lives in parallel with that object. This Entity has one primary and any other Aspects, but only one of each type. The primary aspect represents what this entity really is: a person, a chair or a satellite; the globally unique identifier of the entity is the [[POID]] of its primary aspect. However, the same entity can have any number of other aspects, some of which were not known when it was designed, or even totally alien to that entity which is only decorated by them. For example, a Person can have several X-Ray scan and blood test results in a hospital - they are linked to the Patient aspect of that Person, which is stored locally at the hospital and available only there. Another example: any entity can be displayed on a GUI Desktop, and to do it, a Location and an Icon aspect must be assigned to them. The Icon can be general for the primary type (or some other aspects may have overlay Icons as well), while the Location is stored on the level of that specific Desktop as you can have different placement for the same entity on different Desktops.

### Aspect

The Aspect is most like an Object instance of a declared Type. Its declaration contains the following items:

* fields - they are generic (boolean, int, String, etc.) values;
* references - they are links to other entity instances. The target can be ```Single```, in which case there can be only one instance referred, ```Set``` of entities, each mentioned once or ```Array```, and ordered collection of entities, the same item may appear multiple times.

The Type declaration also contains ```Subtype```s, that are normal type declarations but are strongly related to their parent type: members of, messages to or response from or resources. The resource declaration is important for templates, where the resource text contains references to data fields.

The entity has no behavior, that is provided by its aspects. An entity can be found either by its [[POID]] or a filter, which is a search on one or more of its aspects; and when I send a message to an entity, the proper aspect of that entity will handle it. I am calling a Fireman who lives nearby to handle the fire in my kitchen - this results some Person entities who have a Fireman aspect and the Location of their Resident aspect are close to my house, and send those entities a Fireman.ExtinguishFire message with its Location set to my Kitchen.

### Inheritance

Inheritance plays an important role in any complex OO design. Its advantage is that several more detailed object types can be managed through a generic interface, the ancestor can contain common fields or provide utility functions optionally based on private data to the descendants. On the other hand, inheritance tree can be complex, multiple inheritance is always an issue, and wrapping is another, when the parent class must do something before or after the descendant does its job, when you may either say "the descendant should always call super function", or make the function final and create protected inner worker functions. In dust if the entity has multiple aspects with the same parent, it would be hard to decide who should handle a message of the parent type.

