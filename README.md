# ft_printf

C implementation of `printf`. `ft_printf` writes to standard output (file descriptor 1) and returns how many characters it wrote. The Makefile builds those sources into the static library `libftprintf.a`.

The file headers are the 42 School header, and `libftprintf.a` is the library name that project uses. Author: asandy.

## Conversions

`ft_printf` walks the format string and writes ordinary characters unchanged. A `%` is handled by `ft_checker`, which reads exactly one conversion character:

| Conversion | What it writes |
| --- | --- |
| `%c` | The character (passed as an `int`). |
| `%s` | The string. A null pointer is written as `(null)`. |
| `%p` | `0x` and the address in lowercase hexadecimal. A null pointer is written as `0x0`. |
| `%d`, `%i` | A signed decimal integer, with a leading `-` when it is negative. |
| `%u` | An unsigned decimal integer. |
| `%x` | An unsigned integer in lowercase hexadecimal. |
| `%X` | An unsigned integer in uppercase hexadecimal. |
| `%%` | One `%`. |

Flags (`-`, `+`, space, `#`, `0`), field width, precision, and length modifiers are not read. Any other character after `%` writes nothing; both that character and the `%` are skipped.

Every `%` needs a conversion character after it. If `%` is the last byte of the format string, the loop still steps past the terminating `'\0'` and reads past the end of the string.

Decimal and hexadecimal values are printed recursively, one digit per `write`.

## Build

Run Make from `ft_printf/`. Recipes use `cc -Wall -Wextra -Werror`.

| Target | Effect |
| --- | --- |
| `all` | Compile `ft_printf.c` and `ft_printer.c`, then archive them as `libftprintf.a`. This is the default. |
| `clean` | Delete `ft_printf.o` and `ft_printer.o`. |
| `fclean` | `clean`, then delete `libftprintf.a`. |
| `re` | `fclean`, then `all`. |

```sh
cd ft_printf
make
```

`make` does not finish with the current sources. `main` in `ft_printf.c` declares `int d = 100` and never uses it, so `-Werror` stops the build (`-Wunused-variable`). `ft_printer.c` compiles with the same flags.

When both objects exist, the archive step is:

```sh
ar -rc libftprintf.a ft_printf.o ft_printer.o
```

Both object rules depend on `ft_printf.h`.

## Example

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello %s, score: %d%%\n", "Ada", 42);
    return (0);
}
```

That call writes

```
Hello Ada, score: 42%
```

and returns `22`.

`ft_printf.c` already defines `main`, and the Makefile archives that file into `libftprintf.a`. Linking the library with another `main` fails (`multiple definition of 'main'`) until the copy in `ft_printf.c` is removed.

The `main` in the repository calls `ft_printf("%%", NULL)` and then `printf("%%", NULL)`. Each call writes one `%`, so the program prints `%%` with no newline. That `main` includes `<stdio.h>` for `printf`. `ft_printf` itself uses `unistd.h` and `stdarg.h` only.

## Layout

```
.
├── README.md
└── ft_printf
    ├── Makefile
    ├── ft_printf.h     prototypes
    ├── ft_printf.c     ft_printf, ft_checker, and main
    └── ft_printer.c    print_char, print_str, print_number,
                        print_unb, print_hex, print_address
```

The header also declares those printers and `ft_checker`, so they are part of the library interface.

## Tools

- C
- `stdarg.h` for the variable arguments
- `write` from `unistd.h` for output
- Make, `cc`, and `ar` to produce the static library
