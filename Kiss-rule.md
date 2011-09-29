The KISS principle [as known in Wikipedia](http://en.wikipedia.org/wiki/KISS_principle) is a very important concept in dust framework, I prefer the *Keep It Simple and Stupid* version.

When planning any service, you have to see two very different sides:

* what that service ultimately MUST do, and
* what fancy service you can write around it which would be very useful, needed in many cases and hard to code.

To understand both of them very deeply is extremely important! Both sides are critical for a proper service design. **But...*** You must understand that the nicest feature is just a hated burden when

* the target is an embedded application, and the next coder fights for the free bytes in memory
* the hardware simply cannot support some of your fancy stuff properly...

In this way, you, with that "nice service", force your colleagues somewhere to create a fake version of your library, that looks like that, but serves only what they need - and thus dig their own grave, because the next tool that they want to use but depends on your library will most likely fail, and has to be rewritten in fake-compatible way, and so on. **A single feature, a single setting that is not absolutely necessary for the service you create, can poison all of its using environment, and it is very-very hard to clean that illness away.**

If you don't want your colleagues pay for your sloppiness, **separate** the service! Create one "core" that is ultimately necessary, and create "tools" for those who can afford having that higher level in their runtime environment. Yes, there will be plenty of components that require the higher level, but 

* it will be a clean scenario, and there is no motivation to create a "fake version" of your service, and
* on the other hand: there will surely be a motivation to create "core level" version of those other components that depend on your "core" service. Embedded developers will surely love the result.

Of course, complexity has its price that has to be payed somewhere. A separated core/tools version pays is runtime: they can't see each other directly, the tools level can't manipulate the core data and can't use high level services that the current hardware (covered by the core service) may allow. However, with this scenario, nothing prevents you in writing a standalone "tools-level" service with embedded core level, working with and using the services of the current hardware, to get the maximum performance out of your environment, and still providing both core and tools level service for the environment using you. This is the perfect choice for those who can allow the hardware/vendor/etc dependency that you bring in - but this decision is made at the deployment of the application, and not before starting coding!

In writing dust, the KISS principle is at the highest priority. I am sure that I can't write the best code for the tasks I face - I see many of them for the first time in my career. Perhaps I can't even design them properly, miss features and requirements because of the lack of direct experience. The best thing I can do is to keep the design simple and stupid, separate core from tools and use tools whenever I can to keep my stupidity withing the closest boundaries, do not let them poison other "innocent components" that would only use a broken one. Even if this means slower service: slowness can later be cured, while removing a vendor lock by narrowing a service is a painful process.