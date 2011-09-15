Dust follows the hybrid approach of Java: it handles Objects (as entities containing aspects) and generic values (as fields of the aspects). 

* a field can be accessed through its containing aspect and its name, can be used to get or set its value;
* an aspect instance can be accessed through its containing entity by their type (as any entity may contain one aspect instance for any type at most). You can request a channel to the aspect, send messages and get responses from it; 
* but to get an entity is a more complex question.

