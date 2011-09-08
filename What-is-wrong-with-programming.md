As been said in [[what is programming]], software creation is quite similar to any other engineering: we create tools and machines to do different tasks for us, but in a very different environment. This is because the result of the programming process is

* non-material: contrary to a hammer, a lamp or a chair, where each and every instance of it must be created from raw materials with repeated processes, a software can be copied, reused without any count and location limit. If I write a memory game, it can be copied and played by unlimited number of people anywhere on the planet, without any "creation" action that would be required for the same memory game with paper cards.
* non-aging: all the material goods age, get worn, require care to extend its life cycle but finally break. A software is not affected by the time in this way: if we have the hardware that can run our software, it runs exactly the same way millions of times without aging, and will never "break". It gets unusable only if we can't provide the runtime environment (hardware and service software components) anymore.

So, if you really solve a problem well, you have solved it for anyone who can run that software, as long as they have the environment that you used. In "business language": **if you do your job well in programming, you lose your job**. (If this sounds weird, just remember that Windows XP was "too good" to be replaced by Vista, resulting a serious disaster to Microsoft).

## The symptoms

### OS / Runtime lock

We have different operating systems. They all define "the computer" (keyboard, mouse, file system, display, etc.), as the running environment – yet this definition is all too obsolete today. At the same time, they are different, and this appears in the code – or we can use bigger frameworks or virtual machine based languages that define "the computer" themselves and provide the same runtime environment on different operating systems. 

### Language lock

We use programming languages that support both data declaration and algorithm implementation – so they "eat" our solution and make it hard to reuse in a different language. When we have to create a system that runs in multiple environments, it goes totally out of control: huge server components or cloud implementations, both poison the user architecture and code with their content. 

### Ridiculous solutions

We use HTML/Javascript to create a remote GUI, which is hard to produce and even harder to make it look and behave the same in different browsers and operating systems on the client machine. *The HTML language and the browsers were not designed for this task at all* – and we use a pathetically wrong approach just because we could not create a commonly accepted way for GUI declaration and rendering... but, we can use big frameworks again for this task (and be unable to use an otherwise perfect component if it uses a different framework). 

## Houston, we have a problem...