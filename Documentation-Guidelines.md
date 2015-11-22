Commenting is an important part of the code. Not only it helps documenting the framework for game developers, it also helps contributors to get a hang of what is going on. For this very reason, we need to keep comments consistent, and treat it as important as real code. This section describes Javadoc commenting rules.

# General rules

Some general rules apply almost everywhere:

* Always capitalize the first letter of each sentence.
* End the first sentence of each documentation with period, unless you are documenting a method argument.
* Following sentences should also be punctuated correctly, but they can end with exclamation marks, too!

# Top-level items

## Concrete classes

When documenting non-abstract classes, always add the `@author` directive to specify who actually wrote the class. This makes it more convenient for other developer to contact the person about the class if necessary.

When documenting a non-abstract class, always start with a verb. The first sentence must omit the subject, but following sentences should be written in normal English. Below are a few examples:

**Correct:**

> Performs physical simulation in the framework. It handles everything related to physics.

**Incorrect:**

> This class performs physical simulation in the framework.

> Physics simulator for the framework.

You can also use a passive verb for a class. In this case you must also start with the passive verb. Here are some examples for correct and incorrect versions:

**Correct:**

> Used internally by the framework to handle events.

**Incorrect:**

> Internally used by the framework to handle events.

> This class is for internal framework use.

## Abstract classes

Abstract classes should be documented differently. As they are not concrete, they basically do nothing, so the documentation reader should get this hint by reading the first word. We start documenting abstract classes using either "Abstract" and "Superclass". The latter is preferred. Below are some examples:

**Correct:**

> Superclass for all sprites.

> Abstract class for unified services.

**Incorrect:**

> Represents a sprite.

> Sprites have this class as their base class.

## Interfaces

Documentation for interfaces is a little more strict than classes. There are only two patterns allowed for the first sentence:

> Interface for [all] <plural subject> that <verb> ...

> Interface for [all] <plural noun>.

**Correct:**

> Interface for all classes that handle motion events.

> Interface for post-processing filters.

**Incorrect:**

> Implemented by classes that handle events.

> Handles events.

# Constants

