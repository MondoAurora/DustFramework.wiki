The first implementation environment (and probably the only one made by me) is written in plain old C language. The first thing to do is to make the dust API, through which all the other components will be accessible.

## Basic concepts

### No parameters

The dust surrounds the running code invisibly. Your code never knows or passes anything related to the environment, you can't play tricks with the environment, it is like the 'this' pointer in a C++ code: you can see it but you can't change it, and you don't have to pass it in parameters because it is there in all the member functions (although you have to pass it to static or external functions). 

Dust knows the current context internally, through a thread local pointer to a context information block. You can't access this information directly (although 