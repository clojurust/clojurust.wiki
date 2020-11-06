# Internal Object Model
This will be used for both _compile time_ and _run time_.

:interrobang: WIP: It will envolve as it's tested...

* Compile-Time
Values are created to generate code, constants for runtime calls,
expand macros, verify code.

:interrobang: We have to watch for multiple definitions, with one key!!!
for example macro and function redefinition. Use gensym? AOT?

* Run-Time
Used to ease the Clojure Rust core, cxrates, and dynamic binding.

## Collections
The `im` crate will be used to store the informations.

## Keywords 
This is a translation array of unique strings to unique numeric
keys# a similar array gives the String equivalent of any key#.
* Keywords: array of `String`s. :key: is key#.
* KeyMap: map of 
  * :key: Keyword: `Strings` 
  * Key#: `usize` (?)

Keywords are utf8 chars and use the same validation process as Clojure one for symbols.

Syntax: [`char`+[.`char`+]*/]`char`+

Created Strings are immutables and maping to index too.

## Object
Object store typed data. They should be referenced by `Arc` :interrobang:.
* Value type: key#
* Data: (A)Rc<std::Ptr>

## ValueType enum
These are the base types used by the Clojure core and permit to access
data and functions of the Rust base values. Subsequent defined types
and protocols will be defined in higher level descriptions.

### Class
Data description

### Protocol
Equivalent of Interface

### Function Template
Gives the template of a function

### Function
This contains all implementation of a function with various arrities
* IFn:
  * Value Type: key# of Function Implemention    
  * array of Implementations.
* Getter:
* Setter:

### Function Implementation
Links a Function Template to an actual function pointer
