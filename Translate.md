# Translating Java Code to Rust: clojure::lang
* There are already some partial implementations.
  * [ClojureRS, a Rust implementation of Clojure](https://github.com/clojure-rs/ClojureRS).
  * [MAL (make a lisp) Rust version, some Clojure way](https://github.com/kanaka/mal/tree/master/impls/rust).
  * [Ketos is a Lisp dialect compiled to bytecode and interpreted by pure Rust code](https://github.com/murarth/ketos).
* Some difficulties
  * We should use ARc to improve threading changes.
  * SImplementation of Clojure protocols with class, traits, functions dispatch, and type coercion at the object trait level.
  * This should be implemented with macros for ease of programming, and code generation.
  * SImplementation of RT calls.
  * Base Object class doesn't exist create a trait? generic struct?
    * New idea Object, Class, Interfaces of their own due to missing real dynamic dispatch in Rust:
      * Create Key/Value database descriptions with persistant collections.
      * Create a map of String/Key# for keywords.
      * Key# incremental index on definition array index.
      * Definition array on values
      * Create an enum of value types for this database.
      * This permits to update dynamically all data structure in run time.
    * Old ideas (deprecated but kept for possible future usage)
      * For type coertion T -> S w/o v-table problem:
        * [downcast-rs](https://crates.io/crates/downcast-rs).
        * [oso](https://www.osohq.com/post/rust-reflection-pt-1).
        * [Rust compile time reflection](https://www.xspdf.com/resolution/50722130.html).
        * [reflect](https://github.com/8BitMate/reflect).
      * For Dynamic Casting for Trait.
        * [Dynamic Casting for Traits](http://idubrov.name/rust/2018/06/16/dynamic-casting-traits.html).
        * [query_interface. Implement Object](https://docs.rs/query_interface/0.3.5/query_interface/index.html).

  * For all data structures, it's possible to use the excellent crate from _Bodil Stokke, Esq._
    * [Immutable Data Structures for Rust, Rc version](https://crates.io/crates/im).
    * [Immutable Data Structures for Rust, Arc version](https://crates.io/crates/im-rc).
