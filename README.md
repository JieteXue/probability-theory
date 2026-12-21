# Probability Theory

This project contains probability theory notes written with the reusable
`mathematics.cls` document class.

## Compilation

The main document is:

```text
probability-theory.tex
```

Compile it with `latexmk`:

```bash
latexmk -pdf -interaction=nonstopmode -file-line-error \
  -outdir=build probability-theory.tex
```

All compilation artifacts are written to `build/`. The global VS Code
LaTeX Workshop configuration also uses a project-local `build/` directory
when the `latexmk` recipe is selected.

## Directory Structure

```text
probability-theory/
├── probability-theory.tex
├── mathematics.cls
├── chapters/
│   ├── chap_01.tex
│   ├── chap_02.tex
│   ├── chap_03.tex
│   ├── chap_04.tex
│   ├── chap_05.tex
│   ├── chap_06.tex
│   ├── chap_07.tex
│   └── chap_08.tex
├── build/
└── README.md
```

- `mathematics.cls` is a reusable mathematics document class containing the
  page layout, mathematical packages, colors, boxed environments, and
  theorem environments.
- `probability-theory.tex` is the project entry point and defines the title,
  author, and chapter order.
- `chapters/` contains the manuscript source.
- `build/` contains the generated PDF and LaTeX auxiliary files and is
  excluded from Git.

## Reference

The main reference for this project is:

> Geoffrey Grimmett and David Stirzaker, *Probability and Random Processes*,
> Fourth Edition, Oxford University Press, 2020.

Publisher page:
[Oxford University Press: *Probability and Random Processes*](https://india.oup.com/product/probability-and-random-processes-9780198847595)

## Chapter Overview

1. Events and Probability
2. Random Variables and Distributions
3. Expectation and Moment Inequalities
4. Convergence and Limit Theorems
5. Characteristic Functions
6. Markov Chains and Branching Processes
7. Martingales
8. Random Walks and Diffusions

Chapter 4 now collects the convergence theorems for expectations
(monotone convergence, Fatou's lemma and dominated convergence) next to
the other limit theorems. Chapter 5 develops characteristic functions
and their use in weak convergence. Chapter 6 treats Markov chains,
including invariant measures, positive recurrence, ergodic theorems and
branching processes. Chapter 7 develops martingales, stopping times and
martingale convergence.

Chapter 8 connects simple random walks with diffusion processes. It
develops the discrete backward and forward heat equations, the Gaussian
heat kernel of Brownian motion, the local moment conditions for a
diffusion, and their realization by a stochastic differential equation.

This organization is still subject to revision as the notes grow, but each
chapter now has a coherent theme and can be developed independently.

## Template Interface

The main document uses the reusable class with:

```latex
\documentclass{mathematics}
```

The title page reads the title, author, and date supplied by the main
document. The front matter is generated with:

```latex
\makefrontmatter
```

This allows the same class to be reused for notes on other mathematical
subjects.
