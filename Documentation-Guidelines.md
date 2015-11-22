Commenting is an important part of the code. Not only it helps documenting the framework for game developers, it also helps contributors to get a hang of what is going on. For this very reason, we need to keep comments consistent, and treat it as important as real code. This section describes Javadoc commenting rules.

# General rules

Some general rules apply almost everywhere:

* Always capitalize the first letter of each sentence.
* End the first sentence of each documentation with period, unless you are documenting a method argument.
* Following sentences should also be punctuated correctly, but they can end with exclamation marks, too!
* Document as many elements as you can. Packages, classes, and public and protected methods are absolute necessities.
* Use the code Javadoc directive ({@code ...}) whenever you refer to code, a class name, a method name, etc. Also consider using {@link ...}.
* There is no need to document overridden method, unless they change the behavior described in the base documentation, have a different meaning within the overridden context, or otherwise invalidate the documentation already provided.

# Packages

Every package in the framework MUST contain the `package-info.java` file to document it. When documenting packages, always start with a verb. The first sentence must omit the subject, but following sentences should be written in normal English. Apart from the very first sentence in the first paragraph, use full English sentences. The more information you put here, the better the user understands the framework. Here is an example:

> Contains the physics simulation framework. Using the classes and interfaces in this package, you can integrate 2-dimensional physics into the game.

# Top-level items

## Concrete classes

When documenting non-abstract classes, always add the `@author` directive to specify who actually wrote the class. This makes it more convenient for other developer to contact the person about the class if necessary.

For a non-abstract class, always start with a verb. The first sentence must omit the subject, but following sentences should be written in normal English. Below are a few examples:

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

## Enumerations

Documentation for enums must always start with a noun that best represents their purpose. It can also start with an adjective directly followed by a noun. If your implementation always uses a default value if the user does not explicitly specify the enum, you should also include that in the documentation. Below are some good and bad examples:

**Correct:**

> Events that can happen during the stage's life-cycle.

> Animation trend specifies how animation frames are repeated. The default is LOOP.

**Incorrect:**

> Provides event values.

> Used by image animation to determine how animation frames are repeated.

# Constants

Like enumerations, constants in the framework are documented starting with a noun. However, the difference here is that this noun is singular as a constant represents only a single value. It is better to show this with examples:

**Correct:**

> Dialog result indicating the dialog is still active.

> Animation trend that involves playing frames in a loop.

**Incorrect:**

> Represents an active dialog.

Individual enum values are also considered constants, and documented as such. However, the first noun that appears in this case should refer to the enumeration itself, and not the value:

**Correct:**

> Animation trend that involves playing frames in a loop.

**Incorrect:**

> Loop animation trend.

# Fields

Like class documentation, field documentation starts with a verb. It follows almost the same rules as ordinary classes. For almost all private fields you can start with "Holds", followed by what the field actually holds, in English; do not repeat the field name here! As for boolean fields, the current framework documentation starts the sentence with "Indicates".

**Correct:**

> Holds the vertical component of the point.

> Represents the vertical component of the point.

**Incorrect:**

> Holds xCoord.

> Horizontal component.

For public and protected fields, start with a less generic verb, as they are documented for users of the framework. It is particularly recommended not to use the "Holds" pattern for them. Come up with a more comprehensive description.

# Constructors

Always start the documentation for constructor with "Creates". You can then specify how the instance is actually created by the particular constructor. Below are some examples:

**Correct:**

> Creates a new instance of Artenus activity.

> Creates a {@code RectangleShape} with given dimensions.

> Creates a rectangle shape with given dimensions.

**Incorrect:**

> Constructs a new instance of Artenus activity.

> Instantiates this rectangle shape.

## Protected constructors

They can either be documented like other constructors, or with something more specific such as:

> Called by sub-classes to ...

## Singleton constructors

If a private constructor's only purpose is to prevent instantiation, specify this in its documentation. In fact, the documentation for such methods can only consist of one sentence:

> Prevents external instantiation.

# Methods

Method documentation should also always start with a verb. The first sentence should be a complete description of what the method does. Examples are similar to those for ordinary classes, so we omit them here.

## Private methods

It is best to specify the context these methods are called in. The documentation, while following general standards followed above, can be loose as these methods are not documented to game developers. But provide enough information for contributors to understand what they do.

## Abstract methods

For abstract methods, provide enough documentation to help the user or contributor understand what they are used for and the context they are called in. Below is an example:

> Initializes the game. Subclasses should implement this method and use it as an entry point to load textures and other resources into the framework.

## Getters and setters

Setters should always start with "Sets", boolean getters (is...) should always start with "Indicates", and other getters should always start with "Gets". Below are some examples:

**Correct:**

> Gets the current dialog.

> Sets the current dialog.

> Indicates whether the dialog is visible.

**Incorrect:**

> Returns the current dialog.

> Assigns a new dialog.

> Gets a boolean indicating whether the dialog is visible.

Singleton instance getter methods are also documented just like any other getter. For example:

> Gets the currently running instance of {@code Artenus}.

## Arguments and return values

Documentation for these elements should just be a single clause, and not a full sentence. It should just explain what they are in as few words as possible. Like any other documentation, the first letter should be capitalized. If you need to have more than one sentence for an argument, separate your sentences with semicolon (;) and not period. Also, do not capitalize the sentence after the semicolon.

The only exception where you are allowed (and even advised) not to capitalize the sentence is when you reference a keyword. For example (for a boolean return value):

> {@code true} if an element was removed as a result of this call, {@code false} otherwise

The same rules apply to checked exceptions of a method.