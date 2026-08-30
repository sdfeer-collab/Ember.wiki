Common Errors

Error: unexpected token in argument list
Cause: Windows CRLF or BOM in source file
Solution: Run "perl -pi -e 's/^\xEF\xBB\xBF//; s/\r//g' file"

Error: Undefined symbols for architecture arm64: "hf_asm_pool*"
Cause: Missing HeapForge object files during linking
Solution: Include "$(cat build/hf_objs.txt)" in the link command

Error: parse error at ";"
Cause: Variable table (vtab) reached 16-slot limit (add_var rejection)
Solution: Extract complex expressions into lvalues or reduce local variables

Error: zsh: command not found: #
Cause: Shell misinterpretation of multi-line command comments
Solution: Do not paste multi-line comments directly into the terminal; use script files

Error: emberc_output.s contains only the prompt message
Cause: Incorrect redirection of seed compiler output
Solution: Seed compiler writes to output.s directly; do not use ">" redirection

