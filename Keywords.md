# `Keywords`: `clojure::rust::keywords`
## `Keywords` interface
* `Keywords::init_static()`: Initialize keywords.
* `Keywords::get(&'static str) -> usize`:: Get index of a string, create the entry if not in the map.
* `Keywords::to_string(usize) -> &'static str`: Returns the string matching the index. Empty string if non existant.
* `Keywords::len() -> usize`: size of keywords vector.

## Internal structure
All these data are private and are only accessible by the 
`Keywords` interface.

This is an array of unique strings indexed by `usize`
keys. A reverse map gives the numeric equivalent of any string.
* `keywords_vect`: array of `&'static str`s. the index is the :key:.
* `keywords_map`: map of 
  * key: `String`.
  * value: `usize` index of vect position of key.

Keywords are `utf8` `&'static str`. they are immutable and the maping to index too.


