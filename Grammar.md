The Grammar component is the dynamic counterpart of the type management: just like the type system can define the data structures, the grammar can define algorithms. The first target is to create a language description system, the grammar itself is in fact an algorithm declaration, a "program" that is able to parse a text file into data objects and vice versa. 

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

### Formatting

## Usage

### Serialization

### Code generation

### Weird verification idea

*The same infrastructure should be able to interpret an execution language, and as this whole system is based on entity instances and messages, this should either be a language like C itself. It sounds weird, but now I think the proper grammar subsystem should be able to read a properly formatted simple C source and interpret it - as the C source is in fact an algorithm description serialized according to the C language syntax.*
