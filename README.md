*This project has been created as part of the 42 curriculum by agalvan-, caperale.*

<div align="center">
<pre>
██████╗  ██╗   ██╗ ███████╗ ██╗  ██╗          ███████╗ ██╗    ██╗  █████╗  ██████╗
██╔══██╗ ██║   ██║ ██╔════╝ ██║  ██║          ██╔════╝ ██║    ██║ ██╔══██╗ ██╔══██╗
██████╔╝ ██║   ██║ ███████╗ ███████║          ███████╗ ██║ █╗ ██║ ███████║ ██████╔╝
██╔═══╝  ██║   ██║ ╚════██║ ██╔══██║          ╚════██║ ██║███╗██║ ██╔══██║ ██╔═══╝
██║      ╚██████╔╝ ███████║ ██║  ██║          ███████║ ╚███╔███╔╝ ██║  ██║ ██║
╚═╝       ╚═════╝  ╚══════╝ ╚═╝  ╚═╝ ███████╗ ╚══════╝  ╚══╝╚══╝  ╚═╝  ╚═╝ ╚═╝
</pre>
</div>

<p align="center">
  <b>Adaptive Sorting</b> &middot; <b>Two Stacks</b> &middot; <b>Disorder Metric</b> &middot; <b>Chunk Sort</b> &middot; <b>K-Sort</b> &middot; <b>Benchmarking</b>
  <br>
  <sub>Sorting integers with two stacks and eleven instructions &mdash; the strategy adapts to how disordered the input already is.</sub>
</p>

<p align="center">
  <img alt="Language: C" src="https://img.shields.io/badge/language-C-00599C?style=flat-square">
  <img alt="Build: make" src="https://img.shields.io/badge/build-make-00C853?style=flat-square">
  <img alt="42" src="https://img.shields.io/badge/42-Push__swap-000000?style=flat-square">
  <img alt="Strategies" src="https://img.shields.io/badge/strategies-simple%20%7C%20medium%20%7C%20complex%20%7C%20adaptive-blue?style=flat-square">
</p>

# Push_swap

> *An adaptive two-stack sorter in C: measure the disorder of the input first, then pick the cheapest strategy that can fix it &mdash; and print the instruction sequence that does.*

## Table of Contents

- [Description](#description)
- [The Two-Stack Model](#the-two-stack-model)
- [Measuring Disorder](#measuring-disorder)
- [Sorting Strategies](#sorting-strategies)
- [The Adaptive Decision](#the-adaptive-decision)
- [Instructions](#instructions)
- [Benchmark Mode](#benchmark-mode)
- [Teamwork](#teamwork)
- [Project Structure](#project-structure)
- [Resources](#resources)
- [AI Usage](#ai-usage)

## Description

**Push_swap** is a classic algorithmic project from the **42 curriculum**. The program receives a set of distinct integers on **stack A** and must sort them in ascending order using an auxiliary **stack B** and a fixed set of eleven instructions. The output is not the sorted numbers &mdash; it is the **sequence of instructions** that sorts them, and the challenge is to make that sequence as short as possible.

This implementation goes one step further than a single fixed algorithm: it is **adaptive**. Before moving anything, it measures how disordered the input is (the fraction of inverted pairs, from `0.0` for sorted to `1.0` for fully reversed) and delegates to one of three engines &mdash; **simple**, **chunk** (medium) or **K-sort** (complex) &mdash; depending on that measurement. Each engine can also be forced from the command line, and a `--bench` mode reports the disorder, the chosen strategy and a per-instruction operation count on **stderr**, leaving stdout as a clean instruction stream.

The stacks are **doubly linked lists** (`t_node` with `next`/`prev`, the value `nbr` and its rank `index`), and every value is **index-compressed** up front: each node stores its rank in `0..n-1`, so the sorting engines reason about relative order instead of raw values, including negative ones.

## The Two-Stack Model

Only these eleven instructions may be emitted. Each one is implemented in `operations/` and counts itself into the benchmark counters as it prints.

| Instruction | Effect |
| --- | --- |
| `sa` / `sb` | Swap the top two elements of stack A / B |
| `ss` | `sa` and `sb` at the same time |
| `pa` / `pb` | Push the top element of B onto A / of A onto B |
| `ra` / `rb` | Rotate A / B up (top element goes to the bottom) |
| `rr` | `ra` and `rb` at the same time |
| `rra` / `rrb` | Reverse-rotate A / B (bottom element goes to the top) |
| `rrr` | `rra` and `rrb` at the same time |

Because rotations are the only way to reach elements buried in a stack, the whole game is about **minimising rotations**: every strategy below is, at heart, a different answer to "which element do I bring to the top next, and from which direction is it cheaper?".

## Measuring Disorder

The **disorder tendency** (`ft_disorder_tendency.c`) is the ratio of **inversions** to total pairs: for every pair `(i, j)` with `i` before `j`, count a mistake when `value[i] > value[j]`, then divide by the number of pairs.

$$
\text{disorder} = \frac{\text{inverted pairs}}{\text{total pairs}} \in [0, 1]
$$

A sorted input scores `0.0`, a reversed one `1.0`, and a random shuffle lands near `0.5`. This single number is what the adaptive mode uses to choose an engine &mdash; no heuristics about input size, just how much work the input actually needs.

## Sorting Strategies

| Strategy | Flag | Complexity label | Idea |
| --- | --- | --- | --- |
| **Simple** | `--simple` | $O(n^2)$ | Repeatedly rotate the minimum of A to the top and `pb` it; push everything back with `pa` |
| **Medium (chunk)** | `--medium` | $O(n^{3/2})$ | Split the rank range into chunks of $\sqrt{n}$; push chunk by chunk to B, then rebuild A from the maximum down |
| **Complex (K-sort)** | `--complex` | $O(n \log n)$ | Sliding window of width $1.4\sqrt{n}$ over the ranks, building a "butterfly" shape in B, then extract maxima back to A |
| **Adaptive** | `--adaptive` (default) | depends | Measure disorder and delegate to one of the three engines above |

### Simple sort

`ft_simple_sort.c` is selection sort adapted to stacks: find the minimum node in A, `ra` until it is on top, `pb` it to B, and repeat until A is empty; then `pa` everything back, which lands in ascending order. It is quadratic, but for nearly sorted inputs the minimum is never far from the top, so very few rotations are wasted &mdash; exactly the regime the adaptive mode assigns it to.

Tiny inputs get dedicated handling in adaptive mode: two elements are fixed with a single `sa` (`ft_sort_two`) and three elements with a fixed decision tree over their relative order (`ft_sort_three` in `ft_sorts.c`, at most two instructions).

### Chunk sort (medium)

`ft_chunk_sort.c` divides the rank spectrum into **chunks of $\sqrt{n}$** elements (`chunk_size = ft_sqrt(stack_len)`). Elements whose rank falls inside the current chunk are located in A &mdash; choosing the candidate that is cheapest to rotate to the top &mdash; and pushed to B; when the chunk is exhausted, the window advances. Once everything sits in B, `ft_arrange` repeatedly extracts the maximum back to A, rotating B in whichever direction (`rb`/`rrb`) brings it to the top sooner. Segmenting the input keeps the rotation distance to the next wanted element short, which is where the $O(n^{3/2})$ behaviour comes from: $\sqrt{n}$ chunks, each costing roughly $n$ rotations in the worst case.

### K-sort (complex)

`ft_ksort.c` uses a **sliding window** over the ranks with width $k = 1.4\sqrt{n}$ and a counter `push` of how many elements have already left A:

- rank $\le$ `push`: `pb` then `rb` &mdash; the smallest elements sink to the bottom of B;
- `push` $<$ rank $\le$ `push + k`: plain `pb` &mdash; mid-range elements stay near the top of B;
- rank $>$ `push + k`: `ra` and look at the next element.

This grows B into a **butterfly / hourglass shape**: the largest elements end up near the top and bottom edges, the smallest in the middle. The return phase (`ft_arrange`, shared with chunk sort) then always finds the current maximum close to one of the two ends of B, so rebuilding A costs few rotations. It is the engine assigned to the most disordered inputs.

## The Adaptive Decision

With no strategy flag (or with `--adaptive`), `ft_adaptative_sort` in `ft_init_sort.c` decides as follows:

```mermaid
flowchart TD
    A["Parse &amp; validate input<br/>(duplicates, int range)"] --> B["Index-compress values<br/>to ranks 0..n-1"]
    B --> C{"Forced flag?"}
    C -->|"--simple"| S["Simple sort<br/>O(n^2)"]
    C -->|"--medium"| M["Chunk sort<br/>O(n^3/2)"]
    C -->|"--complex"| K["K-sort<br/>O(n log n)"]
    C -->|"none / --adaptive"| D{"Tiny input?"}
    D -->|"n = 2"| T2["ft_sort_two (sa)"]
    D -->|"n = 3"| T3["ft_sort_three<br/>(decision tree)"]
    D -->|"n = 5"| M
    D -->|"otherwise"| E["Measure disorder<br/>inversions / total pairs"]
    E --> F{"disorder &lt; 0.2 ?"}
    F -->|yes| S
    F -->|no| G{"disorder &lt; 0.5 ?"}
    G -->|yes| M
    G -->|no| K
    S --> H["Instruction stream on stdout"]
    M --> H
    K --> H
    T2 --> H
    T3 --> H
    H --> I{"--bench ?"}
    I -->|yes| J["Disorder, strategy &amp;<br/>per-op counts on stderr"]
```

| Disorder | Engine | Why |
| --- | --- | --- |
| `< 0.2` | Simple $O(n^2)$ | Nearly sorted: minima sit close to the top, selection is cheap |
| `0.2 ≤ disorder < 0.5` | Chunk $O(n^{3/2})$ | Moderate disorder: chunking bounds the rotation distance |
| `≥ 0.5` | K-sort $O(n \log n)$ | Heavy disorder: the butterfly layout minimises the return phase |

## Instructions

### Build

```bash
git clone https://github.com/agalvan-dc/Push_Swap.git push_swap
cd push_swap
make        # builds the bundled libft, then ./push_swap
```

Compiled with `cc -Wall -Wextra -Werror`. Other targets: `make clean`, `make fclean`, `make re`.

### Usage

Numbers can be passed as separate arguments or as one quoted string; strategy and bench flags go before them.

```console
$ ./push_swap 2 1
sa
$ ./push_swap 3 2 1
sa
rra
$ ./push_swap "4 67 3 87 23" | wc -l     # count the instructions
$ ./push_swap --complex --bench "1 5 2 4 3 85 54"
```

Invalid input &mdash; duplicates, non-numeric tokens, or values outside the `int` range (`ft_parse_num` checks against `2147483647` / `-2147483648`) &mdash; prints `Error` to stderr and exits non-zero.

## Benchmark Mode

Adding `--bench` (combinable with any strategy flag) keeps stdout untouched and writes a report to **stderr** (`ft_bench.c`):

| Field | Meaning |
| --- | --- |
| `[bench] dissorder:` | Initial disorder as a percentage |
| `[bench] strategy:` | Engine used, with its complexity label (e.g. `Adaptive / O(nlog(n))`) |
| `[bench] total ops:` | Total instructions emitted |
| `[bench] sa: … sb: … pa: … pb: …` | Per-instruction counts for swaps and pushes |
| `[bench] ra: … rb: … rr: … rra: … rrb: … rrr: …` | Per-instruction counts for rotations |

This makes it trivial to compare engines on the same input, e.g. `./push_swap --simple --bench $ARG` versus `./push_swap --complex --bench $ARG`, and to see where the operation budget is actually spent.

## Teamwork

This is a two-person project, split by module:

| Member | Responsibility |
| --- | --- |
| `caperale` | Simple and medium (chunk) sorting engines; base implementation and control of all stack operations |
| `agalvan-` | Complex (K-sort) engine; robust command-line parsing architecture; integrated `--bench` benchmarking and disorder metrics |

## Project Structure

```text
.
├── Makefile                  # builds libft/ first, then push_swap
├── ft_push_swap.c            # main: join/split args, validate, init, dispatch
├── ft_push_swap.h            # t_node, t_benchmark, t_chunk + all prototypes
├── ft_parsing.c              # flag/argument parsing, duplicate & range checks
├── ft_check.c                # argument and mode validation helpers
├── ft_disorder_tendency.c    # inversion-ratio disorder metric
├── ft_init_sort.c            # strategy selection + adaptive thresholds
├── ft_simple_sort.c          # selection-style simple sort
├── ft_sorts.c                # dedicated sort_two / sort_three
├── ft_chunk_sort.c           # chunk sort (medium)
├── ft_chunk_sort_utils.c     # chunk processing helpers
├── ft_costs.c                # rotation-cost calculations
├── ft_ksort.c                # K-sort (complex) + ft_arrange return phase
├── ft_bench.c                # --bench report on stderr
├── operations/               # sa/sb/ss, pa/pb, ra/rb/rr, rra/rrb/rrr
└── libft/                    # bundled libft (see the libft repo)
```

## Resources

- [cppreference &mdash; C reference](https://en.cppreference.com/w/c) &mdash; standard library reference used throughout.
- [42 Norminette](https://github.com/42School/norminette) &mdash; the coding standard the code is written against.
- Background reading on the ideas behind the engines: **inversion counting** as a disorder measure, **bucket/chunk partitioning** by rank, and **radix-style range sorting**, which the K-sort window is inspired by.

## AI Usage

AI was used as a technical support tool in this project, specifically for:

- **Norminette compliance:** syntactic refactoring of long functions to fit the 42 coding standard without losing readability or performance.
- **Documentation:** structuring and writing this README (including its translation and restructuring into English), summarising the team split and the algorithm rationale.
