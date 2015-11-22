# Introduction

For a library to be truly extensible, it should be easy to read and understand, specially for developers. A uniform code style throughout the framework is a good way to make potential contributors feel home within the code. It makes it easier for them to find patterns in the code and amend it. For this, we want all the code in Artenus to follow a uniform pattern for styling, documentation, and even naming. This page describes the most important aspects of this pattern.

# Packages

Do not introduce any new top-level packages, unless absolutely necessary, in which case it must also be agreed upon by all developers. If you need to add extra features which cannot fit in any of the existing top-level packages, you can add them to the `extra` package.

The `internal` package is meant for concrete implementations that are normally not meant to be exposed to game developers. Contents of this package are not documented in public framework documentations. If you have some interfaces or abstract classes and you want several implicit concrete implementation for them, this package will be the best place for the implementations. Here are some rules for using this package:

* Always create a sub-package corresponding to the package the abstract class or interface resides in. For example, if the interface is called `com.annahid.libs.artenus.extras.MyInterface`, a concrete implementation can be called `com.annahid.libs.artenus.internal.extras.ConcreteMyInterface`.
* Minimize the number of public elements within this top-level package, and leave as many classes as you can as package-private.
* Never put interfaces in the internal package tree. They don't belong here! Abstract classes are allowed if absolutely necessary, but not recommended.

# Commenting

Commenting is an important part of the code. Not only it helps documenting the framework for game developers, it also helps contributors to get a hang of what is going on. For this very reason, we need to keep comments consistent, and treat it as important as real code. This section describes Javadoc commenting rules.

## Classes

When documenting classes, always add the `@author` directive to specify who actually wrote the class. This makes it more convenient for other developer to contact the person about the class if necessary.

When documenting a non-abstract class, always start with a verb. The first sentence must omit the subject, but following sentences should be written in normal English. Below are a few examples:

Correct:
<div style='color:#008800'>`Performs physical simulation in the framework. It handles everything related to physics.`</div>
Incorrect:
<div style='color:red'>`This class performs physical simulation in the framework.`</div>
<div style='color:red'>`Physics simulator for the framework.`</div>