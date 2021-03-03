# `Object` : `clojure::rust::object`
Objects stores typed data. They should be referenced by `Arc` :interrobang:.

Data are stored as a raw pointers: https://doc.rust-lang.org/beta/std/primitive.pointer.html

## SImplementation
Object are definitively immutable. Any change is made through the recreation of another object w/o exception. so locking is not necessary. (?)

If a mutable state is involved, it will be managed in the T structure.

Access to data is managed through three levels

### Level 1 `Object`


For type T
* Value type: Object<Class<T>>: Interface to Type T
* Data: `<usize>`, corresponding to `<*const T>` as a simili `void *`
equivalent.
