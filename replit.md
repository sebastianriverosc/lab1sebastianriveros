# C Linear Data Structures Lab

## Project Overview
An educational C lab for implementing and testing **Linear Data Structures** (Lists and Stacks). Students complete function stubs in `exercises.c` that solve common algorithmic problems.

## Structure
- `exercises.c` — Student work file (only file to be modified)
- `arraylist.h` / `arraylist.c` — Generic List ADT implementation
- `stack.h` — Stack ADT wrapping the List ADT
- `test.c` — Test suite with scoring
- `test.sh` — Automation script: compiles, runs tests, optionally pushes to GitHub

## Running the Project
The main workflow runs `bash test.sh`, which:
1. Detects changes in `exercises.c`
2. Compiles with `gcc -g test.c -Wall -Werror -o a.out`
3. Runs tests and shows score
4. Optionally pushes results to GitHub (requires GitHub PAT)

## Dependencies
- GCC (via Replit Nix environment)
- GDB (installed as system dependency for crash debugging)
- Git, Bash

## Workflow
- **Start application**: runs `bash test.sh` as a console workflow
