The planned content structure of 'dust' vendor. 'dust' itself will be a community, hopefully with several members who contribute codes into it, and with admins on each domain who control the versions and modifications. This vendor should be open for later extensions on Domain and Unit level, dust will grow through incorporating new and really global types and codes. This should mean taking the responsibility for the quality, not only of the actual code, but the solution structure and maintainability as well: any type under dust vendor should be designed carefully, with the longest terms and absolutely no unnecessary, repeated ideas and responsibilities in mind.

The following section contains the components provided by dust vendor in Domain / Unit (or alike) structure.

## Core

The content of the Core domain is absolutely necessary for any application based on dust - therefore it must contain only the minimal amount of codes and module references. This is actually the only interface through which you can later connect to and communicate with all the other dust components.

### API (native)

We have to write the code of our business logic behind the type declarations in a programming language. This code must be able to reach the frame services, and through it all the other components in the runtime. The native API contains the required interfaces (Java interface declarations, C headers).

### Kernel (native)

The codes that implement the API in the current runtime environment. The kernel should be very fast to minimize the inevitable overhead of using dust, so these components are build together and use each other directly, although the types they refer to are separated to different units. *This is not the final word. Right now I only have a POC Java implementation where I had to separate the type declarations and the generated codes. If the codes (interfaces) match the message components, the lowest level communication can be seen as function calls.*

### Type management

This unit contains the type management type declarations and their business logic (type resolution, type information made available for the callers). This is a public interface, external components can also use it, because CHI functions depend on this.

## Grammar

### Formatting

### Evaluation

### Structure

### Stream

## CHI

### Abstract

### Backend

## Actors

### Access

### Person

### Circle

### Role

### Rights

## Location

### Vector

### Projection

### Time

## Organization

### Task

### Resource