Language Specification
Syntax
The Ember language supports the following declarations and statements:

extern declarations for system calls.

static declarations for constant strings.

fn declarations for functions.

struct declarations for composite types.

let declarations for variables.

Control flow: if/else, while.

Statements: return, assignment, expression statements.

new operator for heap allocation.

Types
i32 (32-bit signed integer)

i64 (64-bit signed integer)

Composite: StructName (pointer), [T; N] (Array pointer)

Memory Management
-manual: Manual mode. Variables with the owning flag are automatically freed at function end via _rt_free. Requires alloc.

-gc: Garbage collection mode. Uses conservative stack scanning with a mark-and-sweep algorithm. Root frames are registered on function entry.

Standard Library (Strings)
Implemented in lexer8.em:

str_len(s: i32) -> i32

str_append(dst: i32, src: i32) -> i32

str_eq(a: i32, b: i32) -> i32

str_to_int(s: i32) -> i32

String literals are supported within expressions (e.g., let s: i32 = "abc";) and are emitted as anonymous _lit<N> .asciz labels.

