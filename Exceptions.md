back to [[plans]]

Exception management is sometimes a question. I think allowing exceptions fits quite fine in dust's approach of communication, an exception is just another message travelling through the channels, but on the other hand: any component that is not aware of the current exception should be aborted. This means that the abort message will also be sent to that component and it has the opportunity to release all the resources, etc. As the response processing is in focus with dust, the component state is represented not by some local variables in a function, but context information block - thus the release code can be more straightforward.

## Reasons for exception

### Access failure

Anytime your code accesses an entity, writes or even reads data fields, that operation might fail because of your user has no permission to do that. This can be a side effect of an otherwise innocent action, sometimes even there is no way to pass back any error code, so this failure should throw an exception. Your code should normally not be ready for this case, and you should assume that it works fine.

### Locking failure

Anytime your code sets a field value in an entity, the environment locks that instance - and this attempt may fail. In this case the user is warned about this situation where (s)he can decide to wait or cancel the operation. This cancel means your whole operation should be stopped and you have to revert the components to a proper state. This means the lock failure should throw an exception, and *not* just return false. Your code should normally not be ready for the case that it simply can't set a value.