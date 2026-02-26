# Calculator (Flex + Bison)

This project is a simple calculator parser built with **Flex** and **Bison**, then compiled with **GCC**.

## Build Steps

Run these commands from the project root:

```bash
# 1) Generate lexer source from lexer.l
flex lexer.l

# 2) Generate parser source/header with debug + token table output
bison -d -t parser.y

# 3) Compile generated and parser sources into an executable
gcc -o output lex.yy.c parser.tab.c
```

## What each command does

- `flex lexer.l` creates `lex.yy.c`.
- `bison -d -t parser.y` creates:
	- `parser.tab.c` (parser implementation)
	- `parser.tab.h` (token definitions for lexer/parser sharing)
	- enables parser debugging support via `-t`
- `gcc -o output lex.yy.c parser.tab.c` links everything into the `output` executable.

## Run

After building:

```bash
./output
```

