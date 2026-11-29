# Two-Pass Assembler

An assembler written in C that translates assembly files for a 12-bit machine into machine code.
University course project.

## How it works

1. **Pre-assembler:** finds macros and expands them (`.am`)
2. **First pass:** builds the symbol table and starts encoding instructions
3. **Second pass:** completes label addresses and writes the output files

## Output files

| File | Content |
| --- | --- |
| `.am` | Source code after macro expansion |
| `.ob` | Machine code |
| `.ent` | Entry labels |
| `.ext` | External labels |

## Build and run

Requires `gcc` and `make`.

```bash
make
./assembler file1 file2
```

File names are given without the `.as` extension.
