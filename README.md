# Competitive Programming

My solutions to competitive programming problems, starting with the [CSES Problem Set](https://cses.fi/problemset/).

## Layout

```
cses/                            one folder per CSES section, numbered in site order
  01-introductory-problems/
    1068-weird-algorithm.cpp     <task id>-<title>.cpp
  02-sorting-and-searching/
    1621-distinct-numbers.cpp
codeforces/                      (later) one folder per contest
  4/
    A-watermelon.cpp             <problem index>-<title>.cpp
template.cpp                     starting point for every new solution
tools/new                        creates a solution file in the right place
tools/run                        compiles into build/ (not committed) and runs
```

Other judges (AtCoder, LeetCode, ...) get their own top-level folder and follow the same pattern.

## Conventions

- **Platform first, then the platform's own grouping.** CSES groups problems by section, Codeforces by contest. Mirroring the site means there is never a question of where a file goes.
- **`<id>-<title>` file names**: the id as the site writes it (`1068`, `A`), then the title in lowercase with hyphens. The id is unique and never changes; the title makes the listing readable.
- **One self-contained file per problem**, exactly the code that got Accepted. Judges take a single file, so reused code (DSU, segment tree, ...) is pasted in rather than `#include`d.
- **Header comment with the problem name and link** (`tools/new` adds it). Link to the statement instead of copying it. A line on the key idea helps when you come back later.
- **Commit accepted solutions, one problem per commit**, e.g. `cses: 1068 Weird Algorithm`.
- **Codeforces: never push during a live contest.** This repo is public; if someone copies your code mid-contest, both of you can get flagged for cheating. Push after the contest ends.

## Workflow

```sh
tools/new cses 1068              # or paste the task URL
# -> cses/01-introductory-problems/1068-weird-algorithm.cpp

tools/run cses/01-introductory-problems/1068-weird-algorithm.cpp             # paste the sample input, then Ctrl-D
tools/run cses/01-introductory-problems/1068-weird-algorithm.cpp input.txt   # or read it from a file

git add cses && git commit -m "cses: 1068 Weird Algorithm"
```

`tools/run` compiles with GCC and `-std=c++20 -O2` like the judge (pick C++20 when you submit), plus local-only checks that stop on out-of-bounds indexing and report `int` overflow. It also raises the stack to 256 MB, what Codeforces gives you, because the default 8 MB crashes on deep recursion such as a DFS over 10^6 grid cells. On macOS, plain `g++` is Apple clang, which has no `<bits/stdc++.h>`; install real GCC with `brew install gcc`.
