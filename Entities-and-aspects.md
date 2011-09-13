The current Object Oriented paradigm handles "things" in the external world as they can be classified as a real instance of a predefined type, and this connection can't be altered later. However, "things" in the real world tend to get new attributes and behaviors along the way, and those new features are on the same level as the original type. A Person becomes a Firefighter, a Father, a Resident, and many more, some of which we did not even know when defined the Person type. These attributes may have complex connections, like the Farmer must be a Resident, etc. which must be handled manually.

### Entity

In dust I have another approach on this topic and separate the Entity and Aspect terms. The Entity represents "the real thing", it lives in parallel with that object. This Entity has one primary and any other Aspects, but only one of each type. The primary aspect represents what this entity really is: a person, a chair or a satellite; the globally unique identifier of the entity is the [[POID]] of its primary aspect. However, the same entity can have any number of other aspects, some of which were not known when it was designed, or even totally alien to that entity which is only decorated by them. For example, a Person can have several X-Ray scan and blood test results in a hospital - they are linked to the Patient aspect of that Person, which is stored locally at the hospital and available only there. Another example: any entity can be displayed on a GUI Desktop, and to do it, a Location and an Icon aspect must be assigned to them. The Icon can be general for the primary type (or some other aspects may have overlay Icons as well), while the Location is stored on the level of that specific Desktop as you can have different placement for the same entity on different Desktops.

### Aspect

The Aspect is most like an Object instance of a declared Type. Its declaration contains the following items:

* fields - they are generic (boolean, int, String, etc.) values
* references - they are links to other entity instances. The target can be 
** single, in which case there can be only one instance referred
** set of entities, each mentioned once
** array, and ordered collection of entities, the same item may appear multiple times

