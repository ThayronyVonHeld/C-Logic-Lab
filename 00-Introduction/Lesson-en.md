# 00 – Introduction

> Portuguese version: [Lesson-pt.md](Lesson-pt.md). The exercises and code comments in this repository are in Portuguese.

## What programming is

Programming means describing, step by step, how to solve a problem so a computer can run it. That set of steps is an **algorithm**. A cake recipe is one: ingredients (input), instructions (processing) and the finished cake (output).

## Programming logic

Almost every program here follows the same path:

1. **Input:** the program asks for data (`scanf`).
2. **Processing:** it does math and makes decisions (operators, `if`, loops).
3. **Output:** it shows the result (`printf`).

Before writing code, describe the steps in plain words. For a student's average: read grade 1, read grade 2, add them, divide by 2, print the result (see [Ex. 5](../01-Fundamentals/Exercises%20-%20Basic%20Sequence/Passo%201%20-%20Sequencias%20Basicas/Exercicio%205%20-%20Media%20entre%20notas/A5.c)).

## Your first C program

```c
#include <stdio.h>

int main() {
    printf("Hello, World!\n");
    return 0;
}
```

- `#include <stdio.h>` brings in input/output functions such as `printf` and `scanf`.
- `int main()` is where the program starts.
- `printf` writes to the screen. `\n` starts a new line.
- `return 0;` tells the system the program ended without errors.

This is [exercise 1](../01-Fundamentals/Exercises%20-%20Basic%20Sequence/Passo%201%20-%20Sequencias%20Basicas/Exercicio%201%20-%20Ola%20Mundo/A1.c).

## Compile and run

C must be **compiled**: a program (the compiler) translates your code into an executable.

```bash
gcc -Wall program.c -o program     # compile
./program                          # run (on Windows: program.exe)
```

- **Linux:** `sudo apt install build-essential`.
- **macOS:** `xcode-select --install`.
- **Windows:** install MinGW (or use WSL).

If the program uses `math.h` (`sqrt`, `pow`), add `-lm` at the end of the command.

In this repository, the scripts in `scripts/` do it for you: `./scripts/run.sh 34` compiles and runs exercise 34.

## Reading a compiler error

```text
A24.c:19:59: error: 'valor_viagem2' undeclared (first use in this function)
```

Read it left to right: **file**, **line**, **column** and the **message**. Always start with the first error, because the following ones are often a consequence of it.

## How to use this repository

1. Read the topic lesson (`Lesson-en.md` or `Lesson-pt.md`).
2. Try the exercises of the Step without looking at the finished code. Each Step README summarizes what every exercise asks.
3. Run your solution and test it with different values, including extreme ones.
4. Check the guides in `docs/` when you get stuck.

Next topic: [01 – Fundamentals](../01-Fundamentals/Lesson-en.md).
