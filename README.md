# ft_printf

A reimplementation of part of `printf` in C, using variadic arguments and `write`.

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white) ![1337](https://img.shields.io/badge/1337-42%20Network-000000?logo=42&logoColor=white)

## Supported conversions

| Specifier | Prints |
| --- | --- |
| `%c` | a character |
| `%s` | a string |
| `%p` | a pointer address |
| `%d` `%i` | a signed integer |
| `%u` | an unsigned integer |
| `%x` `%X` | hexadecimal, lower or upper case |
| `%%` | a percent sign |

Like `printf`, `ft_printf` returns the number of characters written. Flags, width and precision are not supported.

## Build and use

```bash
git clone https://github.com/boughatat911/42_ft_printf.git
cd 42_ft_printf
make            # libftprintf.a
cc your_program.c libftprintf.a
```

```c
#include "ft_printf.h"

ft_printf("%s has %d items (0x%x)\n", "cart", 42, 42);
```

## Author

[Naoufal Bougrine](https://github.com/boughatat911) ([nbougrin](https://profile.intra.42.fr/users/nbougrin))
