The Grammar component is the dynamic counterpart of the type management: just like the type system can define the data structures, the grammar can define algorithms. The first target is to create a language description system, but the grammar in this special case is still an algorithm declaration: a "program" that is able to parse a text file into data objects and vice versa. 

The grammar can be separated into the following layers:

### Structure

The components of this layer are responsible for representing the structure of the algorithm - or in this context, the language constructs. This includes:

* Constant: they are constant expressions of the language like reserved words in C, XML tag separators, etc. They appear in the text written in the target language; they are used as anchors, decision points when reading a text by the language.
* Delegation: this is a reference to another rule in the grammar in case of a language definition - generally in an algorithm, delegation is the "procedure call" with no return value. The process goes on with another element, and the control returns when the target element finishes.
* Evaluation: similar to the delegation, but on another level, this is the function call. It has a return value with which the language should do something (do something depending on the result, or write it out/read it from the stream).
* Optional: it contains an Evaluation and a "normal" structure item. If the Evaluation is true, the content is executed, otherwise it is skipped. 
* Repeat: similar to the Optional, but it is repeated as long as the Evaluation results true.
* Switch: besides the Evaluation it contains multiple cases identified by a value. The item to be executed has the key that equals to the result of the Evaluation. There is an optional 'default' case. In fact the Optional element can be expressed with a Switch having a 'true' and a default cases. The [KISS principle](http://en.wikipedia.org/wiki/KISS_principle) says that this must mean using the same code: the switch should be implemented as a jump table; the result of the Evaluation should be 'decoded' into the table index, and the Optional has a jump table of one or two items, 'then' being the required first, and 'else' is the optional second one.
* Sequence: a separated ordered array of structure nodes, which are executed each after the other.

### Evaluation

Evaluation is reaching out to the current data context and connect to a [[Variant]] value (connect, because evaluation can be a bidirectional connection in the case of a writable value, although some of them, like expressions are read/only). Evaluations are different from the Structure as they do not affect the structure of the algorithm, but they can be referred to in the declaration of some Structure nodes, and can affect the behavior of the algorithm (like the generated text).

Evaluations can be a:

* Constant value: their type and optionally the actual formatting should must be available at "runtime", this means that the type can either be burnt into the declaration or available like from a comparison of a known field reference;
* Reference: the identification is done by the given path starting from the 'this' aspect of the current context and can either end with a field name (in this case the type is known from the type subsystem, and the value can be used or returned), or not, in which case the 'result' is an entity that can be passed on to Calls;
* Expression: the normal logical and mathematical expressions apply here and works only for generic values;
* Call: a message can be built and sent to a target entity here, and the result is passed back (either as an entity or the result of an expression executed on that entity).

### Formatting

Formatting contains the rules of the fromString / toString operation of the current [[variant]]. Naturally there is a default formatting for each generic value that can be automatically applied, but some languages require fixed string representation for dates for example, which should, and so can be provided here, as the part of the grammar.

## Usage

### Serialization

One of the most important features of any system is to have a proper way for configuration and later communication in a human readable format. Configuration affects providing installation and running parameters either in configuration files or startup parameters; while communication means a kind of shell where the user or another application (like a system monitor or remote manager application) can 'talk' to our system. In all cases, we need a simple, easy to parse syntax that is also easy to learn and use. 

This is the serialization grammar, which is declared within dust. A strange situation, because this grammar is used to read types and grammars, and although this grammar is declared as a hierarchy of the above mentioned grammar nodes, it can't be read by the dust runtime at boot. The serialization grammar therefore must be generated in the current programming language as source code, and compiled into the runtime. Of course this is not required if the runtime does not use config files for boot and keep its configuration elsewhere (like in the Registry or an LDAP system), and can read all the required boot data through them (so, it still can read its startup arguments and config files, but reads the boot data, including the serialize syntax from that other source).

### Code generation

The type subsystem must be connected to the programming language (interfaces and enum constants for Java, header files with constants for C language). This is the generic task, but there are boot-time components like the serialization syntax and the core type definitions (the object instances that declare the types themselves) - they must exist as real source codes. That source contains the structure information in compiled form, directly injected into the runtime to make it able to boot up. These sources are generated, "secondary" sources, the primary form of those components are their declaration in the type management, grammar, etc. modules.

This code is generated by the grammar module using another language definitions for the target programming language (Java, C). One can create the constants for the Type declarations, the other can create the direct creation of entities. The injection code should be part of the boot process (because it should be protected and available only at boot time).

### Weird verification idea

*The same infrastructure should be able to interpret an execution language, and as this whole system is based on entity instances and messages, this should either be a language like C itself. It sounds weird, but now I think the proper grammar subsystem should be able to read a properly formatted simple C source and interpret it - as the C source is in fact an algorithm description serialized according to the C language syntax.*

*This means that the C grammar declaration (that is required anyway to generate the above mentioned sources) can be extended with an interpreter environment, and you can write and run your sources within the dust system, without compilation, as a script language. This is true for most of the components, as your codes will connect to other components and transfer messages - with the exception of low level, hardware dependent modules. Of course for a proper running speed, you will have to compile them. On the other hand, "compilation" is yet another transformation from streams to objects and objects to other (now binary runnable) streams, so compilation can be integrated as another Converter within [[stream handling]].*
