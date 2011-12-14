Collections in many cases are actually

* caches, which means that they serve as entry point to a larger pool of "things" that emerge into the memory and are kept there for a while, and can be released at a later time, but re-invoked without the caller noticing any difference, and

* factories, which means that the request for an entity may actually mean creating, storing and then returning the entity to the caller, in the same, synchronized manner.

This is very important. The caller does not want to synchronize a larger code block and manage this all the time. It actually wants an identified collection, a map of things that will always return an entity instance if there is one with that identifier. In many cases the caller is also responsible for creating that instance if missing, but the synchronization would be a burden, not to mention that the instance should be stored back to the collection which means it has to be traversed twice, first when looking for the instance and when putting the newly created one. This can be very wrong in a big collection stored in many pages of a B-Tree like structure.

The solution is: you can create a map with a lazy constructor function address which will be called back on any missing item. The search function should be extended with a void* pContext pointer that will be passed to that function. Of course, if the collection has no constructor function OR the pContext is null, then the collection cannot create the missing entity and you get null. It is true that you must separate the creation code from the usage of the map, and provide the structure that contains the context of the item creation - but for this price you don't have to deal with 

* the problematic synchronization issue at the entity request
* the repetition of this creation stuff, if you have to ask for that lazy-created instance at multiple locations in your code.

I think this is a good deal.