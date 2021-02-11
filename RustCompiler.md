# Test a way to create Rust code to compile Clojure code
* This would be the simplest solution.
* Compiler could carry on optimization.
* Compilation could be a first part test of correct code.
* Dynamic loading could be managed through FFI for both C and Rust.
  * Rust: 
    * [abi_stable_crates](https://github.com/rodrimati1992/abi_stable_crates).
    * [Rust FFI Guide](https://michael-f-bryan.github.io/rust-ffi-guide/overview.html).
    * [Plugins in Rust](https://github.com/Michael-F-Bryan/plugins_in_rust).
    * [Generates code for loading dynamic libraries at runtime](https://github.com/Michael-F-Bryan/libloading-bindgen)
  * C: 
    * [libc](https://doc.rust-lang.org/nomicon/ffi.html).
* A loader, call, and callback management should be written.
* In case of compilation, static linking could be used.
* Managing raw types could be tricky.

