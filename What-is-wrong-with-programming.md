## The symptoms

### OS / Runtime lock

We have different operating systems. They all define "the computer" (keyboard, mouse, file system, display, etc.), as the running environment – yet this definition is all too obsolete today. At the same time, they are different, and this appears in the code – or we can use bigger frameworks or virtual machine based languages that define "the computer" themselves and provide the same runtime environment on different operating systems. 

### Language lock

We use programming languages that support both data declaration and algorithm implementation – so they "eat" our solution and make it hard to reuse in a different language. When we have to create a system that runs in multiple environments, it goes totally out of control: huge server components or cloud implementations, both poison the user architecture and code with their content. 

### Ridiculous solutions

We use HTML/Javascript to create a remote GUI, which is hard to produce and even harder to make it look and behave the same in different browsers and operating systems on the client machine. *The HTML language and the browsers were not designed for this task at all* – and we use a pathetically wrong approach just because we could not create a commonly accepted way for GUI declaration and rendering... but, we can use big frameworks again for this task (and be unable to use an otherwise perfect component if it uses a different framework). 

## Houston, we have a problem...