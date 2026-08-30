Prerequisites
macOS (Apple Silicon) with Xcode Command Line Tools (providing as and ld).

Step 1: Build the Seed Compiler
Execute the build script. This compiles the seed assembly and required HeapForge objects.

bash
./build.sh
Output: build/basilisk-seed

Step 2: Build the Self-Hosting Compiler
The seed compiler reads input.em and writes to output.s.

bash
cp emberc.em input.em
./build/basilisk-seed
Assemble and link the generated assembly. Note: HeapForge object files must be linked.

bash
as -arch arm64 -o emberc.o output.s
ld -arch arm64 -syslibroot $(xcrun --show-sdk-path) -e _main -o emberc emberc.o $(cat build/hf_objs.txt) -lSystem
Step 3: Build and Run Applications
For the Brainfuck interpreter:

bash
cp bf.em input.em
./emberc -manual > output.s
as -arch arm64 -o bf.o output.s
ld -arch arm64 -syslibroot $(xcrun --show-sdk-path) -e _main -o bf bf.o $(cat build/hf_objs.txt) -lSystem

./bf exit42.bf
echo $?  # Expected output: 42
Bootstrapping Fixed Point Verification
Compile the compiler with itself: ./emberc < emberc.em > gen1.s

Compile gen1.s with the binary to produce gen2.s.

Compile gen2.s with the binary to produce gen3.s.

Verify: diff gen2.s gen3.s returns zero. Verify binary hashes are identical.

Page 5: Development Methodology
Development Methodology
Incremental Update Strategy
Project Basilisk follows a strict "add-only" policy for compiler extensions. New features are implemented in new files (lexer7.em, lexer8.em, etc.) without modifying existing stable files (seed.s, emberc.em, lexer6.em).

If a new version fails validation or breaks the fixed point, the file is deleted and the previous version remains valid. This methodology eliminates the need for complex version control rollbacks or dependency resolution.

Optimization
The current target is a pure stack machine model with fixed 128-byte frames.

Expressions are evaluated in postfix order using stack operations (str x0, [sp, #-16]! / ldr x9, [sp], #16).

Peephole optimization and register allocation are deferred to later phases (lexer9.em, lexer10.em).

