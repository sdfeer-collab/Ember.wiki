Architecture
The compiler stack is implemented as a four-layer architecture:

Seed Compiler (seed.s)

Hand-written in AArch64 assembly.

Reads input.em and outputs output.s.

Performs memory allocation through the HeapForge runtime.

Uses direct system calls via svc #0x80 on macOS.

Self-Hosting Compiler (emberc.em)

Written in Ember.

Capable of compiling itself. The output is a Mach-O ARM64 assembly file.

Lexer/Compiler Extensions (lexer6.em, lexer7.em, lexer8.em)

Incrementally developed compiler versions.

lexer7.em adds structures and arrays.

lexer8.em adds the standard string library.

Runtime and Applications (bf.em, fib.em)

Brainfuck interpreter and test programs compiled by the self-hosting compiler.

Memory Model
Bump Heap: Each generated program includes a 64KB static _heap_base and a _heap_ctr pointer in the __DATA section.

Allocation: The new operator is expanded inline. It loads the current counter, increments it by the size (compile-time constant), and stores the old pointer as the result.

Scalar Types: i32 and i64. Composite types (struct, array) are handled as 64-bit pointers.

Variable Table (vtab)
The variable table is stored in a 16-bit flags structure.

bit0: Owning flag (for -manual mode; composite variables are always 0).

bit1: i64 scalar.

bits[3:2]: Kind (0=Scalar, 1=Struct pointer, 2=Array pointer).

bits[15:4]: Payload (Struct table index or log2 of element width).

