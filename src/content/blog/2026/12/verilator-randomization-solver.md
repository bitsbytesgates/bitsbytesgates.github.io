---
title: 'Verilator Needs a Randomization Solver, Not Just Any Solver'
date: 2026-12-06
series: dv-solve in Verilator
seriesOrder: 1
tags: [Verilator, SystemVerilog, Constrained Random, EDAPack, Open Source EDA]
syndicate: derived
image: /imgs/2026/12/labs_dvs_banner.png
---

<p align="center">
<img src="/imgs/2026/12/labs_dvs_banner.png" width="660" alt="Verilator needs a randomization solver, not just any solver: dv-solve's values come out uniform, Z3's bunch at small values"/>
</p>

Verilator's support for SystemVerilog constrained randomization has come a
long way, quickly. Classes, `rand` and `randc`, `dist`, `soft`, `solve ...
before`, `foreach`, array reductions and `randomize() with` all work today,
and more and more UVM testbenches run on it. That's the work of the Verilator maintainers
and contributors over the last couple of years, and it's a big part of why
Verilator is now a serious option for UVM-style verification, not just for
fast RTL simulation.

They made a sensible choice for the solving: hand it to an existing SMT
solver, Z3 by default, over a standard text interface. It meant that
randomization worked on every platform, with any SMT-LIB solver, without
writing a solver first. And they've gone well beyond "ask Z3 for an
answer": the SMT back-end has its own sampling layer, based on published
work on uniform sampling with SMT solvers, to get varied values out of a
solver that isn't designed to give them. None of what follows would be
possible without that foundation: dv-solve plugs in behind the same front
end.

This post is about the next step. An SMT solver is a general tool, and
randomization asks something particular of it. I've been integrating
[dv-solve](https://github.com/fvutils/dv-solve), a constraint solver built
for the randomization that silicon design and verification needs, into
Verilator. It's now the default randomization back-end in **Verilator
Labs**, a binary release of Verilator with experimental work applied. This
post explains why a randomization solver does better than a general SMT
solver, shows what that looks like on nine ready-to-run examples, and asks
you to try it on your own constraints.

<!--more-->

If you read [DV-Solve: A Random-First Solver](/blog/dv-solve-intro/), you've
seen dv-solve under Verilator before, running as an external SMT-LIB solver
behind upstream Verilator 5.054's pipe. That route still works. Verilator
Labs is different: there dv-solve is compiled into the model, with no text
and no pipe, and that is the path this post measures.

The short version, measured on the examples that ship with the release:

<p align="center">
<img src="/imgs/2026/12/labs_dvs_time_per_call.png" width="720" alt="Time per randomize() call on nine examples, dv-solve against Z3, on a log scale. dv-solve is faster on every one, from 4.6x on 02-mem-map to 63,000x on 03-mul-div-64"/>
</p>

dv-solve is faster on every one: from 4.6x to 63,000x per call. On
several examples it also gives values that are spread the way the language
standard asks, where the SMT back-end doesn't.

## How Verilator solves constraints today

When a class is randomized with upstream Verilator, on every `randomize()`
call the generated model:

1. writes the problem out as SMT-LIB2 text: a declaration for each random
   variable and an `assert` for each constraint, with the current values of
   state variables printed in as constants;
2. sends the text down a pipe to a `z3` child process;
3. asks Z3 to check it, and then asks again several times, adding random
   XOR (parity) constraints and bit-pinning assumptions, so that it doesn't
   get the same answer every call;
4. reads the values back as text with `get-value`, and parses them into the
   class's fields.

<p align="center">
<img src="/imgs/2026/12/labs_dvs_two_paths.svg" width="720" alt="The two back-ends: SMT-LIB text to a Z3 process on every call, against a problem translated once at verilation time and solved in-process"/>
</p>

On the first example below (a simple bus item with four fields and three
constraints), a log of the solver traffic over 200 calls holds about 880
`check-sat` queries (about 700 of them on the first call, where Verilator
works out how many XOR constraints the problem needs) and 400 KB of text,
about 2 KB per call.

Each of those steps costs time on every call. 

## Time is the smaller problem

The bigger problem is that an SMT solver is built to answer a different
question. An SMT solver's job is to find *a* solution, or show there isn't
one, as quickly as possible. It finds one by following its own heuristics,
so asked the same question twice it gives the same answer, and the answers
it does give lean towards values that are easy for it to reach: zero, small
numbers, values with few bits set.

A testbench wants the opposite. IEEE 1800 asks that `randomize()` return
values spread uniformly over all the legal solutions, so that over many
calls the tests reach the whole legal space. Verilator's XOR and bit-pinning
rounds exist to push Z3 towards that, and they are a careful piece of work:
the XOR rounds follow UniGen, an algorithm from the research literature for
near-uniform sampling with a SAT or SMT solver, and the bit-pinning fixed a
real bias towards small values on wide ranges. They help a lot. But they
work around the solver rather than with it: each round is another query, and
the spread you get still depends on what the solver likes to return.

Here is `burst_len` from the first example. The constraints leave it nearly
free (0 to 255), so it should come out close to flat:

<p align="center">
<img src="/imgs/2026/12/labs_dvs_burst_len.png" width="720" alt="burst_len histograms over 0 to 255: dv-solve close to flat, Z3 bunched at small values and at the powers of two 1, 8, 32 and 128"/>
</p>

With dv-solve it is close to flat. With Z3 it bunches up at small values and
at powers of two (1, 8, 32 and 128 come up most often): the solver's
favourite values, shaken up by Verilator's sampling rounds but still
visible. Both back-ends meet every constraint on every call, and the number
of distinct values is similar, so a check for legal values or a distinct
count would not see this. Your
coverage would: some bins get hit early and often, others late.

The same thing shows up as fewer distinct values. Here are the immediate
field of the RISC-V instruction example, and the divisor of a 64-bit
multiply/divide:

<p align="center">
<img src="/imgs/2026/12/labs_dvs_distinct.png" width="720" alt="Distinct values seen against the number of calls, for the RISC-V imm field and the 64-bit divisor: dv-solve keeps finding new values, Z3 flattens out"/>
</p>

## SystemVerilog semantics need a randomization solver

SystemVerilog adds features to plain constraints that an SMT solver knows
nothing about, and that the caller has to build around it:

- `dist` with weights, including weights that depend on the object's state;
- `soft` constraints with priorities, dropped lowest first when they conflict;
- `solve ... before`, which changes the *distribution* of the solutions, not
  the set of them;
- `randc`, which cycles through all values before repeating.

`solve ... before` shows what goes wrong when this machinery lives outside
the solver. In example 07, `solve mode before addr` should give each of the
three modes a third of the calls. In example 08, `solve fmt, funct3 before
...` should give each instruction format half the calls, and each operation
an equal share:

<p align="center">
<img src="/imgs/2026/12/labs_dvs_solve_before.png" width="720" alt="solve...before: dv-solve gives each mode and each operation its share; the SMT back-end never picks SMALL, makes 92% of instructions R-type and uses 4 of the 8 funct3 values"/>
</p>

dv-solve draws the "before" variables first, as the standard describes. The
SMT back-end with Z3 4.15.4 never picks `SMALL` in 3,000 calls, makes 92%
of the instructions R-type, and only ever uses 4 of the 8 `funct3` values.
To be fair to Z3 and to Verilator: this is a bug in Verilator's SMT path,
not in Z3 (with Z3 4.8.12 it goes wrong in a different way), and one worth
fixing there. But it is the kind of bug that comes with layering
SystemVerilog semantics on top of a solver that doesn't know about them. Every value is legal, so no check catches it; your tests
just never generate small-mode transfers.

## Why not call Z3 through its API?

Linking Z3 (or Boolector, or Bitwuzla) into the model and calling it through
its C API would remove the text and the pipe. It wouldn't remove the rest:

- the solver still returns *a* model, so the sampling rounds stay, and each
  is still a separate solve;
- `dist`, `soft` priorities, `solve ... before` and `randc` still need
  machinery around the solver;
- the problem still has to be rebuilt through the API on every call ("create
  a variable, create a constraint, ...").

It would be faster than the pipe. It wouldn't be a randomization solver.

## dv-solve

[dv-solve](https://github.com/fvutils/dv-solve) (Apache-2.0) is a constraint
solver whose job is randomization for silicon design and verification. It
samples solutions uniformly over the legal space, and handles weighted
distributions, soft constraints with priorities, ordering and cyclic values
itself, rather than leaving them to the caller.

SystemVerilog is one front end, not the only one. The same solver serves
other languages with the same needs: we're using it for Portable Stimulus
(PSS) today, where test scenarios are constrained-random too. Work that
makes it faster or better at sampling for one language helps the others.

In Verilator Labs it's compiled into the model:

- **At verilation time**, Verilator translates each `randomize()` call
  site's constraints into a dv-solve problem and writes it into the
  generated C++. Random variables are referenced in place, and the parts of
  constraints that only depend on state become "holes" filled in at the
  call. A construct that dv-solve can't handle is a compile-time error that
  names it, not a failure halfway through a simulation.
- **At run time**, the model fills the holes and calls dv-solve in-process.
  The problem is parsed once, on the first call, then cached. There is no
  text to write or parse per call, no pipe and no child process, and the
  values are written straight into the fields.

## The results

Nine examples, each run for 1,000 calls with 3 seeds on each back-end. Every
result on both back-ends met every constraint, checked by the testbench
(0 unsatisfied calls, 0 bad results).

| Example | dv-solve ms/call | Z3 ms/call | dv-solve faster | Spread (distinct values in 1,000 calls: dv-solve / Z3) |
|---|---|---|---|---|
| 01-bus-transaction | 0.0007 | 2.4 | 3,500x | Similar counts (burst_len 251 / 232), different shape: see the histogram above |
| 02-mem-map | 1.8 | 8.2 | **4.6x** | Region bases 530-584 / 309-401 |
| 03-mul-div-64 | 0.0008 | 49 | 63,000x | Divisor b: 993 / 208 |
| 04-dist-state | 0.0027 | 0.88 | 330x | Same: `dist` buckets, every value reached |
| 05-array-sum | 0.081 | 17 | 210x | Same (Z3 needs a workaround: see known issues) |
| 06-soft | 0.0041 | 1.2 | 290x | Same |
| 07-solve-before-randc | 0.0007 | 2.4 | 3,200x | mode: 3 / 2 (Z3 never picks SMALL) |
| 08-riscv-instr | 0.024 | 9.6 | 400x | funct3: 8 / 4; imm: 409 / 76 |
| 09-soc-mem-map | 0.0062 | 13 | 2,100x | 930-980 / 600-880 per field |

Times are the solver time per call reported by Verilator
(`+verilator+solver+stats+<file>`), averaged over 3,000 calls. For Z3 that
includes writing the problem, the pipe and reading the answer back. The
first call to Z3 is much slower (0.4 s to 6 s here: starting the process and
setting up the sampler) and is included in the average. Measured on an
x86_64 Linux machine, serially, with Verilator Labs 2026.02 and the bundled
Z3 4.15.4. The full output is in [labs-dvs-results.md](/code_html/2026/12/labs-dvs-results/) ([raw](/code/2026/12/labs-dvs-results.md)).

On the examples where both back-ends reach a similar number of values (04,
05, 06), the difference is the time alone. On 07 the SMT back-end reaches
*more* `addr` values (929 against 661), but only because it never picks the
small window and so draws every address from the larger ones.

### Where dv-solve is behind

Example 02 places eight aligned memory regions that must not overlap. dv-solve
takes about 1.8 ms per call there, less than 5x faster than Z3, where every
other example is hundreds to tens of thousands of times faster. Pairwise
non-overlap constraints are a known weak spot, and we expect to do much
better. If your constraints look like this, we especially want to hear from
you.

There's more in [known issues](https://github.com/EDAPack/verilator-labs-bin/blob/main/docs/launch/known-issues.md). In short:

- dv-solve ships on Linux (x86_64 and aarch64) only in this round. The macOS
  and Windows Labs builds use the SMT back-end, as upstream does.
- There's no automatic fallback. If dv-solve can't handle a construct, the
  error says so, and `--solver-smt` switches the whole build back to Z3.
- The same seed gives different values on the two back-ends. Both are legal.
- Deep class hierarchies with many `randomize() with` call sites can make
  noticeably more C++ than the SMT back-end.

## Get Verilator Labs

Verilator Labs is my "mad scientist" build of Verilator: upstream plus
experimental work that isn't upstream yet, built and released so it can be
used without building it yourself. Its version string says `labs`, so bug
reports don't end up with the upstream project.

Download it from the [release
page](https://github.com/EDAPack/verilator-labs-bin/releases/tag/v5.055-labs.2026.02):

```bash
tar xzf verilator-manylinux_2_28_x86_64-<version>.tar.gz
export PATH=$PWD/verilator/bin:$PATH
verilator -V | grep 'Solver back-end'   # Solver back-end = dvs
```

or name it in an [IVPM](https://github.com/fvutils/ivpm) `ivpm.yaml`:

```yaml
deps:
  - name: verilator
    url: https://github.com/edapack/verilator-labs-bin
    src: gh-rls
```

The release also has a source tarball with build instructions, and bundles
Z3 for `--solver-smt`. dv-solve is the default; nothing needs turning on.

## Try the examples

The examples behind every plot in this post ship with the release:

```bash
cp -r "$(dirname "$(command -v verilator)")/../share/verilator/examples/dvs/verilator-dvs-examples" .
cd verilator-dvs-examples/01-bus-transaction
make                 # build and run on dv-solve: 1000 randomize() calls
make SOLVER=smt      # the same on Z3
make compare         # both back-ends, 5 seeds, side by side
make plot            # histograms and distinct-value plots (needs matplotlib)
```

| Example | What it shows |
|---|---|
| 01-bus-transaction | A familiar item with linked fields: the baseline |
| 02-mem-map | Non-overlapping memory regions: where dv-solve is behind |
| 03-mul-div-64 | 64-bit multiply and divide: hard for a bit-vector solver |
| 04-dist-state | `dist` with weights that depend on state |
| 05-array-sum | Dynamic arrays with `size()`, `foreach` and `sum()` |
| 06-soft | Soft constraints with priorities, overridden by `with` |
| 07-solve-before-randc | `solve ... before` and `randc` |
| 08-riscv-instr | RISC-V instruction-encoding constraints |
| 09-soc-mem-map | A chained SoC memory map |

Each example is one `example.sv` with the class, a check of every result,
and a `Makefile` of one line. The `template/` directory is a skeleton for
your own class: put it in, fill in four short functions, and you get the
same run, comparison and plots.

## Tell us how it went

I'm looking for three things: constraints that dv-solve doesn't support or
gets wrong, calls that are slow, and values that don't spread the way you
expect. In any example directory, or your copy of the template:

```bash
make bug-report SEED=<n>
```

packs the sources, the versions, and for both back-ends the build log, run
log, solver statistics and a log of every solve into one `.tar.gz`. Attach
it to an issue at
<https://github.com/edapack/verilator-labs-bin/issues>; there's a form for
each kind of report.

I'm also looking for collaborators: on dv-solve itself, on the Verilator
integration, on the gaps listed in the known issues, and on bringing
dv-solve to other verification languages and tools, as we're doing for
PSS. If any of this is your kind of problem, get in touch.

