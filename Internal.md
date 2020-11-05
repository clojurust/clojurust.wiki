# Internal Object Model

## Collections
The `im` crate will be used to store the informations

## Keywords 
This is a translation array of unique strings to unique numeric
keys# a similar array gives the String equivalent of any key#.
* Keywords: array of `String`s. Index is key#.
* KeyMap: map of 
  * Keyword: `Strings` 
  * Key#: `usize` (?)

Keywords are utf8 chars and use the same validation process as Clojure one for symbols.

Syntax: \[`char`+\[.`char`+\]*/\]`char`+

Created Strings are immutables and maping to index too.

## Object
Object store typed data.
* Value type: key#
* Data: Pointer

## ValueType enum
These are the base types used by the Clojure core and permit to access
data and functions of the Rust base values. Subsequent defined types
and protocols will be defined in higher level descriptions.

### Class
Data description

### Numbers
All numeric values
* Byte i8
* Short i16
* Integer i32
* Long i64
* BigInt i128
* Ratio
* Complex

### Strings
All Strings
* String
* Regex
* StringBuffer (?)

### Protocol
Equivalent of Interface

### Implementation
* 

### Function
This contains all implementation of a function with various arrities
* IFn:
  * Value Type: key# of implementing class    
  * array of Implementations.

### Collections