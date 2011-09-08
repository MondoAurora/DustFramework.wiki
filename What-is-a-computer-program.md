## Algorithm + Data = Program

This equation has been around for a generation, and basically true: we have some data that we want to transform or react to using an algorithm; that gives a program. Consequentially, if we want to create a program, we need a tool to describe the data and the algorithm. WRONG! This equation is true if we view it from a distance, but it deserves a closer look before solving it.

### Algorithm

*The Algorithm* can be separated to two parts: the "new" part, which I have to invent right now because I am the first one meeting this problem; and the "old" part, which is a well-known story, seen and solved by other fellow programmers already. In the case of a generic programming task, *the truly "new" part is very small, and most of all my codes repeat existing algorithms or connects my tiny "new" to them*. Having a good way to bundle my algorithm, and help others to bundle theirs, programming on global scale could become far more efficient than it is today, it surely worths serious complexity in the framework, as later it allows to stop repetition!

### Data

*The Data* can also be separated to two kinds: the temporal work data of the algorithm (in C, this is on the stack), and the data structures representing an entity or state in the "external world" - like a person record, the current temperature or a message. Except for the internal temporal variables, *data structures are independent from the implementation* of the algorithms. A log, a workflow, a GUI, a barcode-based document management system, etc. can be described fully by their entity structures and message flow on a sheet of paper without coding, and doing this well is the greater "invention" in the process. Coding is just the answer to the questions of the design – if the questions are good, the response is simple, well-structured and thus time-proof.

### The neglected

The third part of the equation, and the easiest to forget about is *the plus sign*, but this is extremely important: how and when to connect data and algorithm? Do we write code that represent the data and compile it? Or generate the code from an external declaration like UML or other modeling source? Or instead of using program code to build an object hierarchy, we use a static "renderer" code to dynamically generate the object hierarchy from a declaration? What is the life cycle of "persistent data" anyway? Are separate "new" and "load" operations valid for a "Person" at all, or I should rather "invoke" it from its persistent storage?

### The forgotten

Furthermore, there is a fourth part that remains totally out of the game so far: the running environment. By now we have a written but not a running program, and I suppose that at the time of the creation of the D+A=P equation, portability was not a serious issue: the programs were written using the instruction set of a processor directly or using an assembler. Today we use higher level programming languages that can be compiled on different platforms, but *as long as the platform (OS, JRE) itself appears in our code, that code is platform-specific*, even though the tasks are the same on the abstract service level. 

## The problem

These questions come from the real life, yet our tools focus (and get their revenue) on solving the old equation and forget about its flaws.

We have different operating systems. They all define "the computer" (keyboard, mouse, file system, display, etc.), as the running environment – yet this definition is all too obsolete today. At the same time, they are different, and this appears in the code – or we can use bigger frameworks or virtual machine based languages that define "the computer" themselves and provide the same runtime environment on different operating systems. 

We use programming languages that support both data declaration and algorithm implementation – so they "eat" our solution and make it hard to reuse in a different language. When we have to create a system that runs in multiple environments, it goes totally out of control: huge server components or cloud implementations, both poison the user architecture and code with their content. 

We use HTML/Javascript to create a remote GUI, which is hard to produce and even harder to make it look and behave the same in different browsers and operating systems on the client machine. *The HTML language and the browsers were not designed for this task at all* – and we use a pathetically wrong approach just because we could not create a commonly accepted way for GUI declaration and rendering... but, we can use big frameworks again for this task (and be unable to use an otherwise perfect component if it uses a different framework). 

Houston, we have a problem...