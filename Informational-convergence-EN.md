# Informational convergence

🌐 [PT](A-convergencia-informacional) · **EN** · [ES](La-convergencia-informacional-ES) · [中文](信息收敛-ZH)

> **Knowledge, unlike work, does not divide into parts.**

## The problem, with the arithmetic

A complex module has **30 tasks**. Each requires **understanding the anatomy** before operating:
where things are, what depends on what, which invariant cannot be broken.

Call that cost **C** — say two hours and some tens of thousands of tokens. Execution itself, once the
anatomy is understood, is short: minutes. Call it **E**.

| strategy | cost |
|---|---|
| **naive fan-out** — 30 agents, each reads everything | `30·(C + E)` → **sixty hours of comprehension alone** |
| **convergence** — one reads, the others operate | `C + A + 30·(E + ε)` |

Where **A** is the cost of writing the anatomy and **ε** is what each operator still pays to read the
artefact instead of the whole source.

Convergence pays when:

```
(N − 1)·C  >  A  +  N·ε
```

With C in hours, A in tens of minutes and ε in minutes, the break-even lands at **N ≈ 2**. That is
why the practice shows up early and not only at scale: **from two tasks over the same ground onwards,
re-reading the ground is already waste.**

Parallelising **execution** makes sense. Parallelising **comprehension** is paying N times for a good
that is not rival.

## The cost of entry, measured in this house

The number that makes this concrete is not the anatomy's — it is the **mere act of entering**.

| | |
|---|---|
| sessions with usage accounting | **2,333** |
| context on the **first turn**, before any useful work | median **28,671** tokens · p90 **68,565** |
| summed across all sessions | **84.0 M tokens** — 55.1 M new, 28.9 M from cache |
| fraction of that first turn read from cache | **34%** |

**84 million tokens spent just to begin.** That is not the anatomy of a module: it is the floor — what
is paid before looking at the problem. The anatomy comes *after* that, on top.

Note the direction of the last number: cache solves repetition *within* a session; **between**
sessions, two thirds are paid again. That is exactly the gap convergence exists to cover.

## The doctrine, in three Greek words

The vocabulary already existed, and it is the siege's — which is no coincidence, because the problem
is the same: **you do not assault ground that has not been surveyed.**

```
ΚΑΤΑΣΚΟΠΟΣ   ──►   ΑΝΑΤΟΜΗ   ──►   ΕΡΓΑ
  the scout        the anatomy      the works
  surveys          is written       proceed
   (pays C)         (costs A)      (N × (E+ε))
```

**κατάσκοπος** — the scout sent ahead to survey the ground. One, not thirty. What he produces is not
opinion: it is **addressable description**, with the path to every thing he claims exists.

**ἀνατομή** — literally *"cutting through"*, the dissection. The converged artefact: dependencies,
invariants, where to cut. **Not a summary**: a summary is what is lost; the anatomy is what **lets
you operate without re-reading**.

**ἔργα** — the works. In a siege, those raised against the wall; here, the tasks claimed and executed
by the operators, each on their own, all from the same anatomy.

**Poliorketikos is already the planning of the operational layer.** When the siege is well drawn, the
tasks operators claim already arrive with the breaking point identified — and that is why research is
not a separate stage of the work: **it is what makes the work short.**

## The risk, which is the hard part

> **Convergence trades cost for correlated failure.**

The naive fan-out has an accidental virtue: thirty independent readers **disagree**. The divergence
between them is an error-correcting code nobody designed. One reader and thirty executors do not have
it: **if the anatomy is wrong, all thirty err the same way, in the same direction, with confidence.**

This is the same class of failure as bottleneck 4 of this house — *all reviewers from the same model
family* — at a different level. It is not an analogy: it is the same structure. Reducing the diversity
of reading reduces the cost and reduces the detection, and both fall together.

## The four gates the doctrine requires

1. **The anatomy passes a dokimasia.** It is a page like any other: it declares `sources` with
   resolvable addresses and declares `refutes` — *what would show it is wrong*.
2. **Whoever wrote the anatomy does not approve it.** Law 2, with no exception for process artefacts.
3. **The operator has a duty to diverge.** If the anatomy says the file is at X and it is not, the
   task **stops** and the anatomy is contested. An operator who silently works around the map's error
   destroys the only sensor the doctrine has.
4. **One control task, read from the source.** At least one of the N is executed **without** the
   anatomy, by someone who read the original. If the two converge, the compression is faithful; if
   they diverge, what was saved was debt.

The fourth is what keeps the doctrine from being unfalsifiable. It costs one extra C — and that is
exactly the price of knowing whether the other N−1 were right.

## What this page does not claim

- **It does not claim convergence was measured here.** The *cost of entry* was (84.0 M tokens, 2,333
  sessions); the *gain* from convergence was not.
- **It does not claim the anatomy replaces the source.** It is lossy compression, and gate 4 exists
  because all lossy compression loses something — the open question is *what*.
- **It does not claim parallelising is bad.** It claims parallelising *comprehension* is waste.

**The falsification condition**: this page falls if, in a module with ≥10 tasks, execution from the
anatomy produces **more** defects per task than execution with a full reading of the source — measured
by blind review, with the same rubric in both arms.

---

**See also** · [The axis of dispositions](The-axis-of-dispositions-EN)
