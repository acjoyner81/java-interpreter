# java-interpreter

A Java implementation of the Lox programming language from
[Crafting Interpreters](https://craftinginterpreters.com/) — the `jlox`
tree-walk interpreter.

## Project layout

```
src/
└── com/craftinginterpreters/lox/   # source root mirrors the package name
    ├── Lox.java                    # entry point and REPL
    └── TokenType.java              # token kinds
bin/                                # compiled .class output (git-ignored)
```

## Build and run

From the project root:

```sh
javac -d bin src/com/craftinginterpreters/lox/*.java
```

Run the interactive prompt:

```sh
java -cp bin com.craftinginterpreters.lox.Lox
```

Run a script file:

```sh
java -cp bin com.craftinginterpreters.lox.Lox path/to/script.lox
```

## Interactive prompt

The prompt prints `>` and reads one line at a time. To leave it, press
`Ctrl-D` (EOF on macOS/Linux). `Ctrl-C` interrupts; `Ctrl-Z` only
*suspends* the process.

## Status

`Lox.java` currently scans a line and prints its tokens. The `Token` and
`Scanner` classes referenced by `Lox` have not been added yet, so the project
does not compile until those are written.
