# Compiler — LALR(1) Parser

**[Uni · Compiler Design · 2022]**

A Python implementation of an LALR(1) parsing table generator and parser for a Pascal-like language. The project covers the full front-end pipeline: lexical analysis → LALR(1) table construction → shift/reduce/accept parsing.

## Structure

```
compiler-lalr-parser/
├── samples.py        Pascal grammar: productions, terminals, non-terminals
├── lexical.py        Token scanner — reads source file, produces token stream
├── generator.py      Orchestrator: lex → table lookup → parse
├── input.txt         Sample Pascal source file to parse
└── parsing/
    ├── grammar.py    Grammar data structures (Production, Symbol)
    ├── lalr_one.py   LALR(1) table construction from LR(0) item sets
    └── lr_zero.py    LR(0) item set and closure/goto computation
```

## Grammar

The grammar defined in `samples.py` covers core Pascal constructs:

- Program structure (`program`, `block`, `declaration-list`)
- Type declarations (`integer`, `real`, `array`)
- Statements (`if/else`, `while`, `assignment`)
- Expressions and arithmetic (`factor`, `term`, `simple-expression`)
- Subprogram declarations and calls

## How It Works

1. `lexical.py` scans the Pascal source and produces a flat token list
2. `lalr_one.py` builds the canonical LR(0) item sets, then merges lookaheads to produce the LALR(1) ACTION and GOTO tables
3. `generator.py` drives a shift/reduce stack machine through the token stream

## Run

```bash
python generator.py
```

Reads `input.txt` and outputs the parse trace. Requires Python 3.8+, no external dependencies.
