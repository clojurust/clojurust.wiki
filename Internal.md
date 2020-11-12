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

* Documentation
The created structures are documented in the source code and so
accessible in the rust documentation of the clojurust crate.

## Collections
The `im` crate will be used to store the informations.

### `KEYWORD` and `KEY_MAP` : `clojure::rust::keyword`
This is a translation array of unique strings to unique numeric
keys# a similar array gives the String equivalent of any key#.
* `KEYWORDS`: array of `String`s. the index is the :key:.
* `KEY_MAP`: map of 
  * `keyword`: `String` is the :key:.
  * `key`: `usize` (?)

Keywords are utf8 chars and use the same validation process as Clojure one for symbols.

Syntax: [`char`+[.`char`+]*/]`char`+

Created Strings are immutables and maping to index too.

### `Object` : `clojure::rust::object`
Objects stores typed data. They should be referenced by `Arc` :interrobang:.

Data are stored as a raw pointers: https://doc.rust-lang.org/beta/std/primitive.pointer.html
* Value type: key#
* Data: (A)Rc\<*const u8\>

### `ValueType` enum
These are the base types used by the Clojure core and permit to access
data and functions of the Rust base values. Subsequent defined types
and protocols will be defined in higher level descriptions.

### `Class`
Data structure description
* `name`: URL of Class through keywords index :key:.
* `super`: Super class
* `functions`: map  `Function`s, and `Members`s.

### Graph of Hierarchies
Describe graph of links between Classes, Protocols heritage.

### `Protocol`
Equivalent to Interface in the Clojure world.
* `protocols` array of protocols.
  * `name`: as index of keyword.
  * `classes`: array of `Class`es as name of `Class` as keyword index. 

### `Function`
This contains all implementation of a function with various arrities.
* `name`: `usize` index of keyword for function name :key:.
* `implementation`: array of `Implementation`s.

### `Method`
This contains all implementation of a method with various arrities.
* `name`: `usize` index of keyword for function name :key:.
* `implementation`: array of `Implementation`s.

### `Member`
This contain access to member values of a Class.
* `name`: `usize` index of keyword for member name :key:.
* `getter`: `Implementation` of getter.
* `setter`: `Implementation` of setter.

### `Implementation`
Links a Function Templates to actual functions.
