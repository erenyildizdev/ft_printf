*This project has been created as part of the 42 curriculum by eryildiz.*

# ft_printf

`ft_printf` is a formatted-output library written in C for the 42 School Common Core. It scans a format string, reads the corresponding variadic arguments, and writes the result to standard output.

## Description

The library builds a single static archive, `libftprintf.a`, with `ft_printf` as its entry point. The local subject defines nine mandatory conversions for characters, strings, integers, pointer addresses, and a literal percent sign. The dispatcher has a branch for each of them. The `%p` branch reads an integer where the subject expects a pointer, so its calling convention is specific to this implementation.

## Features

- Direct output to file descriptor `1` through `write`.
- Signed and unsigned decimal output, plus lowercase and uppercase hexadecimal.
- A `(null)` string fallback and an explicit `0x0` representation for a zero address value.
- A running byte count for calls with successful writes and output lengths that fit in `int`.

## Supported Format Specifiers

The argument type column shows the type this implementation reads with `va_arg`.

| Specifier | Output | Argument type | Example argument → output |
| --- | --- | --- | --- |
| `%c` | One character | `int` (promoted character) | `'A'` → `A` |
| `%s` | Null-terminated string | `char *` | `"Ada"` → `Ada` |
| `%p` | Lowercase hexadecimal address with a `0x` prefix | `unsigned long` | `0x2aul` → `0x2a` |
| `%d` | Signed decimal integer | `int` | `-42` → `-42` |
| `%i` | Signed decimal integer | `int` | `7` → `7` |
| `%u` | Unsigned decimal integer | `unsigned int` | `120u` → `120` |
| `%x` | Lowercase hexadecimal integer | `unsigned int` | `42u` → `2a` |
| `%X` | Uppercase hexadecimal integer | `unsigned int` | `42u` → `2A` |
| `%%` | Literal percent sign | None | `%` |

The parser supports the nine single-byte specifiers in the table. The subject's bonus flags, field width, and precision are unimplemented.

## Technical Architecture

[ft_printf.c](ft_printf.c) initializes a `va_list` with `va_start` and scans the input once. It writes ordinary bytes directly. After `%`, it sends the next format byte and the argument list to `ft_types` and advances past both bytes. The dispatcher in [ft_typecheck.c](ft_typecheck.c) selects a helper and retrieves an argument with `va_arg` when the conversion needs one. `ft_printf` adds the results, calls `va_end`, and returns the count. The code uses no `va_copy`.

```mermaid
flowchart TD
    A["ft_printf starts the argument list"] --> B{"Current format byte"}
    B -- "Ordinary byte" --> C["Write one byte to fd 1"]
    B -- "Percent sign" --> D["Pass next byte to ft_types"]
    D --> E["Read an argument if needed and emit the conversion if supported"]
    C --> F["Add the result and advance the format cursor"]
    E --> F
    F --> B
    B -- "Terminator" --> G["End the argument list and return count"]
```

A two-byte conversion can be dispatched as soon as it is encountered, so the parser needs only a cursor, an argument list, and a count. Numeric helpers use recursion or fixed-size local arrays. The formatting path performs no heap allocation and uses no shared output buffer.

## Function Reference

The public entry point is declared in [ft_printf.h](ft_printf.h).

```c
int ft_printf(const char *str, ...);
```

- `str` points to a null-terminated format string.
- The variadic arguments follow the order and types of the argument-consuming conversions.
- The result is an `int` accumulated from literal writes and conversion helpers. For supported formats and successful writes, it is the number of bytes emitted. An empty format returns `0`. I/O failure reporting is inconsistent across paths.

The header also exposes the following implementation helpers.

| Declaration | Responsibility |
| --- | --- |
| `int ft_types(char type, va_list list)` | Dispatches conversions, reads arguments, and returns the helper result. For `%%` it calls `ft_putchar('%')`. [ft_typecheck.c](ft_typecheck.c) |
| `int ft_putchar(int c)` | Writes one byte from the address of its `int` parameter and returns `1`. [ft_functions.c](ft_functions.c) |
| `int ft_putstr(char *str)` | Writes a string byte by byte and returns its length. A null pointer is treated as `(null)`. [ft_functions.c](ft_functions.c) |
| `int ft_putnbr(int num)` | Emits signed decimal digits and returns their count, including the sign. [ft_putnbr.c](ft_putnbr.c) |
| `int ft_putunsigned(unsigned int num)` | Emits unsigned decimal digits and returns their count. [ft_putnbr.c](ft_putnbr.c) |
| `int ft_putnbrhex(unsigned long num)` | Emits lowercase hexadecimal digits and returns their count. [ft_functions.c](ft_functions.c) |
| `int ft_putnbruphex(unsigned long num)` | Emits uppercase hexadecimal digits and returns their count. [ft_functions.c](ft_functions.c) |
| `int ft_putpointer(unsigned long num)` | Emits `0x` followed by lowercase hexadecimal digits. A zero address value takes a separate `write` path for `0x0`. [ft_functions.c](ft_functions.c) |
| `int ft_percent(char c)` | Writes a percent sign when passed `'%'` and returns the character value. The dispatcher uses `ft_putchar` instead. [ft_putnbr.c](ft_putnbr.c) |
| `int ft_typecheck(char c)` | Declared in the header only. The checkout has no definition for this symbol. [ft_printf.h](ft_printf.h) |

## Implementation Highlights

- **Recursive signed decimal.** `ft_putnbr` emits a minus sign for negative values and prints the quotient before the remainder. It special-cases `-2147483648` to avoid negating that value as a 32-bit `int`. With d digits, it uses O(d) time and O(d) stack depth. [ft_putnbr.c](ft_putnbr.c)
- **Iterative base conversion.** Unsigned decimal and both hexadecimal helpers collect remainders in fixed-size stack arrays, then emit the digits in reverse order. Hexadecimal helpers select digits from case-specific lookup strings. Zero is emitted explicitly. Each conversion takes O(d) time and uses fixed auxiliary storage. [ft_putnbr.c](ft_putnbr.c) · [ft_functions.c](ft_functions.c)
- **Byte counting.** The parser writes ordinary text one byte at a time. String and digit helpers count attempted byte writes, while the zero-address path takes its count from a single three-byte write. An empty string contributes zero and `%%` consumes no argument. [ft_printf.c](ft_printf.c) · [ft_functions.c](ft_functions.c) · [ft_typecheck.c](ft_typecheck.c)

## Project Structure

The tracked files sit at the repository root. The tree groups the four implementation files by pattern.

```text
.
├── Makefile
├── README.md
├── ft_printf.h
└── ft_*.c
```

The [Makefile](Makefile) lists the four sources, and [ft_printf.h](ft_printf.h) contains the entry point and helper declarations.

## Instructions

Use an environment with `make`, `gcc`, `ar`, `rm`, and a C runtime with `<unistd.h>` and `write`. Run `make` from the repository root. The [Makefile](Makefile) sets `CC = gcc` and `CFLAGS = -Wall -Wextra -Werror`. Its implicit C compilation rules produce four object files, and `ar -rcs` writes them to `libftprintf.a` at the root. The archive consists of this repository's sources and has no Libft dependency.

| Command | Result |
| --- | --- |
| `make` or `make all` | Builds the default archive target. |
| `make libftprintf.a` | Requests the archive target directly. |
| `make clean` | Removes the four object files. |
| `make fclean` | Removes object files and the archive. |
| `make -j1 re` | Cleans and rebuilds in serial order. |

Header dependencies are undeclared, so use the rebuild target after changing `ft_printf.h`. Include `"ft_printf.h"` in callers and place the archive after the caller's source or object on the link command.

## Usage Examples

The expected results below are derived from the source for targets where `ft_putchar` emits the intended character byte and the dispatcher advances the same argument list across calls.

### Format several values and check the count

Save as `example.c`. On successful writes, the call emits 65 bytes, including the newline. The program checks the returned byte count.

```c
#include "ft_printf.h"

int main(void)
{
    int count;

    count = ft_printf(
        "user=%s grade=%c score=%d delta=%i total=%u hex=%x/%X done=100%%\n",
        "Ada", 'A', -42, 7, 120u, 42u, 42u);
    return (count == 65 ? 0 : 1);
}
```

```sh
make
gcc -Wall -Wextra -Werror -I. example.c ./libftprintf.a -o example
./example
```

Expected output

```text
user=Ada grade=A score=-42 delta=7 total=120 hex=2a/2A done=100%
```

### Display an address

Save as `address.c` on a target where `uintptr_t` is available and fits in `unsigned long`. The cast matches the type this checkout reads for `%p`. The output begins with `address=0x`, followed by lowercase hexadecimal digits that depend on the address at runtime.

```c
#include <limits.h>
#include <stdint.h>
#include "ft_printf.h"

_Static_assert(UINTPTR_MAX <= ULONG_MAX, "address must fit in unsigned long");

int main(void)
{
    int value = 42;

    ft_printf("address=%p\n", (unsigned long)(uintptr_t)&value);
    return (0);
}
```

```sh
make
gcc -std=c11 -Wall -Wextra -Werror -I. address.c ./libftprintf.a -o address
./address
```

## Testing and Verification

The repository has no bundled tests or test target. Static review checked the subject requirements against the parser, all nine dispatch branches, the header, and the Makefile. The available Windows environment lacked a compatible build toolchain, so compilation, archive inspection, and runtime behavior remain unverified.

On a supported environment, run `make` and `ar t libftprintf.a`, then compile and run the examples. For further smoke checks, compare valid shared conversions and their return counts with `printf` using empty strings, zero, signed integer boundaries, and `UINT_MAX`. Exercise the address conversion using the integer argument type shown above.

## Known Limitations

- `%p` expects `unsigned long` in this implementation. Multi-argument behavior depends on the platform's `va_list` representation, and single-character output depends on the byte order of `int`.
- An unknown specifier and its leading `%` are skipped without consuming an argument. A trailing `%` can advance the parser past the terminator, and a null format pointer is dereferenced.
- Most conversion helpers count attempted writes and discard I/O errors. The final count can therefore misrepresent the bytes written on failure.

## Technical Skills

- Variadic argument retrieval and format-string dispatch in C.
- Recursive decimal formatting and iterative base conversion.
- File descriptor output, byte counting, and platform-dependent representation.
- Modular source organization and Makefile-based static library builds.

## Resources

- [ft_printf.h](ft_printf.h) for interface declarations.
- [ft_printf.c](ft_printf.c) and [ft_typecheck.c](ft_typecheck.c) for parsing and dispatch.
- [ft_functions.c](ft_functions.c) and [ft_putnbr.c](ft_putnbr.c) for output and numeric formatting.
- [Makefile](Makefile) for build and cleanup rules.

AI assistance was used to review the local subject and code, draft this README, and check the documentation against the repository.

## Author

**Eren Yıldız**
