As for identifying the good code in a project, here's what we look for:


**EXTERNALLY**

* Is it clear what the class or method in question does?
* Is it clear how to use it?
* Does it do something necessary?
* Is it difficult to misuse it?
* Does it make it clear when it has been misused? (Preferably at compile time, but if not then at least clear logging/assertions/exceptions at runtime)

**INTERNALLY**

* Is it clear how it works?
* Does it actually work the way it's clear that it does? (You'd be surprised how much code clearly does one thing but actually does something different on close inspection)
* Is it clear what its preconditions, postconditions, and invariants are?
* Does it check them?
* Does it depend, even indirectly, on the smallest set of things it can? ("Low Coupling")
* Does it only contain things related to what it does, and are all the things it does related? ("High Coherence")
* For the things that it does need to depend on, are they accessed through well-defined boundaries that also have these properties?

**MVC**

MVC should be used correctly throughout the app. A proper class design should result in a correct MVC implementation. If you don’t know what MVC is, this document is not for you.