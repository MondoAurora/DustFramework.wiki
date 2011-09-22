The first implementation-related decision that I have to make is: what runtime should be the first target (with only a guess on their long term impact). Currently I see the following options.

## Java

### Pros

* I know this environment the best, so writing code, debugging is the fastest. 
* I have running POC implementation on different fields in Java, so several components will be available by a simple source copy and a bit of refactor.
* Java is very productive, contains all the required features, like collections, thread management, classloading, etc.
* There is no need for memory management, so a whole class of nasty errors disappear.
* It is easy to connect to external components (email, COM, LDAP, database, ...) simple to log information, etc.
* I know and like Swing...

### Cons

* The final environment will be surely the C language for its simplicity and because it requires no huge runtime, so anything that I do in Java is just a POC version to be thrown out.
* I might make mistakes in the design phase because of not seeing a whole class of tasks because they are supported by Java.
* It can cause bad decisions when creating the kernel native interface and the structure of the generated codes.
* Using Swing might turn me away from existing issues that are covered in Swing in a way that perhaps will not fit to the final C version.


