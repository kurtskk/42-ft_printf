This project has been created as part of the 42 curriculum by kgagliar.

# ft_printf

## Description

ft_printf is an Output project from the 42 curriculum. The goal is to recode the standard `printf` function in C from scratch, handling a subset of its format specifiers using variadic functions. The function parses a format string, identifies conversion specifiers, and dispatches each one to a dedicated output function, returning the total number of characters printed.

The project enforces understanding of variadic arguments, format string parsing, and low-level output using `write`.

## Project Structure

```
ft_printf/
├── ft_printf.c          # Core logic — format string parser and dispatcher
├── ft_printf.h          # Header — includes and function prototypes
├── ft_print_percent.c   # Handles %% — prints a literal percent sign
├── ft_putchar.c         # Handles %c — prints a single character
├── ft_putstr.c          # Handles %s — prints a string
├── ft_putnbr.c          # Handles %d / %i — prints a signed integer
├── ft_putint.c          # Handles %u — prints an unsigned integer
├── ft_puthex.c          # Handles %x / %X — prints hexadecimal (lower/upper)
├── ft_putptr.c          # Handles %p — prints a pointer address
└── Makefile
```

## Supported Conversions

| Specifier | Description |
|-----------|-------------|
| `%c` | Single character |
| `%s` | String — prints `(null)` if pointer is NULL |
| `%d` / `%i` | Signed decimal integer |
| `%u` | Unsigned decimal integer |
| `%x` | Unsigned hexadecimal — lowercase |
| `%X` | Unsigned hexadecimal — uppercase |
| `%p` | Pointer address — printed as `0x...`, or `(nil)` if NULL |
| `%%` | Literal percent sign |

## How It Works

`ft_printf` iterates over the format string character by character. When it encounters a `%` followed by a valid specifier, it calls `ft_printf_parser`, which uses `va_arg` to pull the next argument from the variadic list and dispatches it to the appropriate output function. Every output function returns the number of characters it wrote, which accumulates into the final return value.

```
ft_printf("Hello %s, you are %d years old\n", name, age);
         └──────┬──────────────────────────┘
                │  iterates char by char
                │  detects % → calls parser
                │  parser dispatches to ft_putstr / ft_putnbr
                └─ returns total chars printed
```

### Hexadecimal output

`ft_puthex` handles both `%x` and `%X` by receiving the format character as a parameter. It converts the number recursively — dividing by 16 and building the digit string from the character set `0-9a-f` or `0-9A-F` depending on the specifier.

### Pointer output

`ft_putptr` casts the pointer to `unsigned long` and prints it in lowercase hexadecimal prefixed with `0x`. A NULL pointer prints `(nil)` instead.

## Output

`ft_printf` compiles into a static library `libftprintf.a`, which can be linked into any project:

```bash
make
gcc main.c -L. -lftprintf -o program
```

## Instructions

### Compile

```bash
make
```

### Clean

```bash
make clean    # removes object files
make fclean   # removes object files and library
make re       # full rebuild
```

## Usage

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("char: %c\n", 'A');
    ft_printf("string: %s\n", "hello");
    ft_printf("int: %d\n", -42);
    ft_printf("unsigned: %u\n", 42u);
    ft_printf("hex lower: %x\n", 255);
    ft_printf("hex upper: %X\n", 255);
    ft_printf("pointer: %p\n", (void *)0x1234);
    ft_printf("percent: 100%%\n");
    return (0);
}
```

## Resources

- [Variadic functions in C](https://www.geeksforgeeks.org/variadic-functions-in-c/)
- [printf format string reference](https://cplusplus.com/reference/cstdio/printf/)
- [ft_printf — 42 project guide](https://harm-smits.github.io/42docs/projects/ft_printf)
