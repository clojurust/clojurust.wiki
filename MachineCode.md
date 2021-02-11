# Test a way to dynamically compile Clojure code in machine code
* _Inline assemblers_, need Rust compilation  
  * [Rust asm! macro (inline llvm directives)](https://doc.rust-lang.org/beta/unstable-book/library-features/asm.html).
  * [Rust llvm_asm! macro](https://doc.rust-lang.org/unstable-book/library-features/llvm-asm.html).
  * [Rust global_asm! nacro](https://doc.rust-lang.org/unstable-book/library-features/global-asm.html).
* _Runtime assembler_, can generate code during execution.
    * [Registery assembler (only x86-64 long mode instructions, enable dynamic relocation)](https://crates.io/crates/assembler).
*  Some difficulties
    * Assemblers, need assembly code adaptation according to the harware.

