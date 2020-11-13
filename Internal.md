# Internal Object Model: clojure::rust
This will be used for both _compile time_ and _run time_.

:interrobang: WIP: It will envolve as it's tested...

* Compile-Time
Values are created to generate code, constants for runtime calls,
expand macros, verify code.

:interrobang: We have to watch for multiple definitions, with one key!!!
for example macro and function redefinition. Use gensym? AOT?

* Run-Time
Used to ease the Clojure Rust core, cxrates, and dynamic binding.

## Documentation
The created structures are documented in the source code and so
accessible in the rust documentation of the clojurust crate.

This temporary wiki will be integrated in the Rust documentation as 
in envolve in a more definitive version. This wiki is a description of
moving ideas, with history. It will perhaps be kept as is, as a 
representation of the project structure.

## Collections: Vector, Map, Set
The `im` crate will be used to store the informations.

## Primitive Objects
These are the primitive Rust elements that will help to
define Clojure core library.
* [Primitive enum](Primitive)
* [Keyword](Keyword)
* [Class](Class)
  * [Member](Member)
  * [Method](Method)
  * [Implementation](Implementation)
* [Protocol](Protocol)
* [Function](Function) 
* [Object](Object)
* [Global Definitions](State)
