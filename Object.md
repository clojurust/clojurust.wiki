# `Object` : `clojure::rust::object`
Objects stores typed data. They should be referenced by `Arc` :interrobang:.

Data are stored as a raw pointers: https://doc.rust-lang.org/beta/std/primitive.pointer.html
* Value type: key# as `usize`
* Data: `(A)Rc\<*const u8\>`, perhaps `<*const ()>` as a simili `void *`
equivalent.

