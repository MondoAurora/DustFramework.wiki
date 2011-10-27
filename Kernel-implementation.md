back to [[plans]]

## Basic components

### Thread

* **context** The kernel needs a thread-local Context block, where the actual context/related information is stored. The Context data is privately managed by the Context component, other components may request their data.

* *later* other thread management functions...

### Memory

* **allocate** Allocates the required amount of memory, and returns an identifier that can later be used to refer to this block.

* **get address** Resolves the identifier to actual memory address. (This function is tightly internal to the kernel, or may be accessible for the driver level, but no external access is allowed)

* **manage content** depending on the required operation, this function takes the given identifier, offset and size, and copies the content of that area into or from the provided address.

### Collection

*The kernel seems to use identifiers (long values) for accessing anything; it is quite tempting to have a long keyed ordered map for storing any kernel information. Yes, there will be other keys, cross indexes into the same collection, but that could be solved separately from the core collection management... Not sure about this though.*

### Deployment

The deployment is required to resolve all the identifiers coming from the sources. When you start writing a code, you create a "binary" for a unit, and along this process dust creates header files containing predefined constants for all the data you want to refer to. In the background, it also creates a source containing the declaration of each reference (like types, fields, entity creation or invocation information). This source is used when your binary is loaded, and the actual deployment component loads those declarations and match them with the existing content.

The deployment reference table is then copied into the context with empty references. This context table is used to look up the referred item first when using an identifier. If it is found, the result is returned; if it is missing, then the deployment is searched, the declaration is used to get the referred item, it is stored in the context table and returned.

### Context

The context is responsible for containing the local instances. All entities are provided to the running code as identifiers in the local context collection. To enter to this collection, the entity must be invoked, either by providing creation info for temporal or template entities, searching them by their primary id or other data. The result is that the entity instance, as a memory block, appears in the context, stored in the entity container and the key is returned to the caller.

The context is responsible for locking and proxy creation and communication as well (very important for CHI).

### Entity

## Operations

