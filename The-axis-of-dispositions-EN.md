# φιλομαθής ↔ φιλοπράκτωρ — the axis of dispositions

🌐 [PT](O-eixo-das-disposicoes) · **EN** · [ES](El-eje-de-las-disposiciones-ES) · [中文](禀性之轴-ZH)

> ⚠️ **An etymological note, owed before the argument.**
> `φιλομαθής` is attested and classical — Plato uses it in the *Republic*.
> **`φιλοπράκτωρ` is not an attested Greek compound**: it is a modern coinage. `πράκτωρ` exists
> (*the doer, the executor*; also *the collector*), and `φιλοπράγμων` exists but tends to the
> pejorative (*meddlesome*). The attested word for "lover of labour" is `φιλόπονος` — hence John
> Philoponus. We keep `φιλοπράκτωρ` for semantic precision — we want *the one who loves to execute*,
> not *the one who loves to meddle* — and **mark it as a modern compound wherever it appears**. A
> beautiful name with an invented etymology would be exactly the defect this house exists to catch.

## What they are not

**Not layers.** The four layers are *acts* that change the state of the world. These two are
**adjectives** — literally, in Greek — and an adjective qualifies *who operates*, not what is
operated on.

**Not agents.** No member of this house is only one of the two. A scout who never wanted to deliver
would never close the anatomy; an operator who never wanted to understand would execute the wrong
map with confidence.

## The tension, productive in both directions

| alone | what happens |
|---|---|
| **φιλομαθής** without φιλοπράκτωρ | endless research. The siege never ends; the wall is studied until it falls on its own |
| **φιλοπράκτωρ** without φιλομαθής | execution on an unexamined map. These are the thirty agents erring in the same direction |

The tension **does not resolve by picking a side**. It resolves institutionally — and the whole
pipeline is that resolution:

```
                    φιλομαθής ──────────────────────► φιλοπράκτωρ

ΠΟΛΙΟΡΚΗΤΙΚΟΣ    ████████████████░░░░░░░░░░░░░░░░     strategic and tactical
  ΚΑΤΑΣΚΟΠΟΣ     ██████████████████████░░░░░░░░░░     peak φιλομαθής
    ΑΝΑΤΟΜΗ      ░░░░░░░ ◄── the hinge ──► ░░░░░░     where one becomes the other
      ΕΡΓΑ       ░░░░░░░░░░░░██████████████████████   peak φιλοπράκτωρ
    ΒΑΣΙΛΕΙΑ     ████████░░░░░░░░░░░░░░████████████   admitting is judging and deciding
      ΦΑΝΗΣ      ████████████████████████████████████ revealing serves both
```

**The ἀνατομή is the hinge**: the only artefact in the house whose function is to *convert one
disposition into the other*. Everything the scout learned enters it as learning and leaves it as
instruction. That is why it passes a dokimasia like any page, and why the operator has a **duty to
diverge**.

And it is why **orchestration is not a phase**: during the operational layer, whoever orchestrates
stays φιλομαθής — reading what the operators return, and it is that reading which catches a wrong
anatomy before thirty works go up crooked.

## The ratio, measured

If the dispositions are real they leave a trace. The trace is the proportion between **reading** and
**acting** across 58,337 recorded tool calls.

The classifier is declared, for anyone who wants to redo the count: `Read`, `Grep`, `Glob`,
`WebFetch`, `WebSearch` count as reading; `Edit`, `Write`, `NotebookEdit` count as acting; `Bash` is
classified by its leading verb.

| | read | act | ratio |
|---|---:|---:|---|
| unambiguous tools | 8,380 | 6,363 | **1.32 : 1** — reads slightly more than it does |
| with `Bash` (43,595 calls) | 13,834 | 44,503 | **0.31 : 1** — three acts per read |
| per session (≥20 calls, n=96) | | | median **13%** reading · p90 **46%** |

### The disagreement is the finding

The two lines disagree by **4.3×**. Among file tools the house is balanced and slightly φιλομαθής;
with `Bash` it looks strongly φιλοπράκτωρ. But looking at *what Bash does* undoes the easy reading:

| what `Bash` runs | share |
|---|---:|
| **measuring and testing** — `cargo test`, `playwright`, `--check`, `wc -l` | **18%** |
| building | 3% |
| `git` that writes | 2% |
| the rest | 77% |

**Almost a fifth of all action in this house is measurement.** And measuring is neither learning nor
doing: it is the third gesture, the gnomon's.

> The two dispositions are a pair; a pair needs a hinge or it becomes oscillation.
> The hinge is **measurement** — and that is why **ΠΑΛΑΜΗΔΗΣ sits at the waist of the pyramid**,
> beside the method, and not at the base with the acts.

The house is **φιλοπράκτωρ on the surface and gnomonic underneath.**

## What this measurement does not say

- **It does not say the ratio is right.** 0.31:1 may be discipline or may be haste, and this page
  cannot tell them apart.
- **It does not say reading beats acting.** A house at 3:1 in favour of reading would be a sick
  φιλομαθής — the siege that never ends.
- **The `Bash` classifier is crude.** It reads the leading verb, and a `cargo test` counts as action
  when it is in fact measurement. The 18% above corrects part of that; the rest stands as a
  **declared limitation**, not as hidden noise.

**The falsification condition**: this page falls if, across a sample of ≥40 sessions classified by
blind review into "delivered" / "did not deliver", the distribution of the ratio is
indistinguishable between the groups. In that case the tension is real as vocabulary and irrelevant
as an instrument.

---

**See also** · [Informational convergence](Informational-convergence-EN) · [The duet](The-duet-EN)
