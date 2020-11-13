# `KEYWORDS` and `KEY_MAP`: `clojure::rust::keyword`
This is an array of unique strings indexed by `usize`
keys#. A reverse map gives the numeric equivalent of any Keyword.
* `KEYWORDS`: array of `String`s. the index is the :key:.
* `KEY_MAP`: map of 
  * `keyword`: `String` is the :key:.
  * `key`: `usize`.

Keywords are utf8 chars and use the same validation process as Clojure one for symbols.

Syntax: [`char`+[.`char`+]*/]`char`+

Created Strings are immutable and maping to index too.
