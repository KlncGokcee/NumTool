# NumTool 🔢

**A command-line number theory calculator written in C.**

NumTool reads commands from an input file (or interactively from the terminal), stores them in a dynamically allocated command list, runs number-theory algorithms on them, validates every input, and writes the results to an output file. It is built to handle large values (e.g. modulus `1000000007`, prime test on `2147483647`) efficiently.

## ✨ Supported Commands

| Command | Description | Algorithm |
|---|---|---|
| `GCD a b` | Greatest common divisor | Euclidean algorithm |
| `POW base exp mod` | Modular exponentiation `(base^exp) % mod` | Binary (fast) exponentiation |
| `PRIME n` | Primality test | Optimized trial division (6k ± 1) |
| `INV a m` | Modular inverse of `a` mod `m` | Extended Euclidean algorithm |
| `PHI n` | Euler's totient function φ(n) | Prime factorization |
| `CHECK a m` | Verifies that the computed modular inverse is correct | — |

Several commands can be written on one line, separated by `;`. Lines that start with `#` are comments.

## ⚠️ Error Handling

Invalid input does not crash the program; it produces an explicit error code:

- `ERROR_INVALID_INPUT` – missing or out-of-range arguments
- `ERROR_NO_INVERSE` – the modular inverse does not exist (e.g. `INV 4 8`)

## 🚀 Build & Run

```bash
make            # compiles with gcc -Wall -Wextra -std=c99 -O2
./numtool input.txt output.txt   # file mode
./numtool                        # interactive terminal mode
make clean
```

Example `input.txt`:
```
GCD 48 18; POW 2 10 1000
PRIME 29
INV 3 11; PHI 36
```

## 📁 Project Structure

```
main.c        # Control flow: argument checks, file I/O, command dispatch
parser.c/.h   # Parses command lines into CommandRecord structs
math_utils.c/.h # Number theory algorithms
Makefile      # Build automation (also CMakeLists.txt)
```

## 👥 Authors

[Gökçe Kılınç](https://github.com/KlncGokcee) & Mustafa Sarı
