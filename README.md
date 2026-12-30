# grn-lean
### Machine-checked mathematics for genetic circuit design

[![CI](https://github.com/zharia/grn-lean/actions/workflows/ci.yml/badge.svg)](https://github.com/zharia/grn-lean/actions/workflows/ci.yml)
![Lean](https://img.shields.io/badge/Lean-4.31.0-blue)
![Mathlib](https://img.shields.io/badge/Mathlib-v4.31.0-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![proofs: sorry-free](https://img.shields.io/badge/proofs-sorry--free-brightgreen)
[![built on: crnt-lean](https://img.shields.io/badge/built%20on-crnt--lean-8A2BE2)](https://github.com/marpaia/crnt-lean)

**A formal-verification library for gene-regulatory networks, connecting the logic of synthetic biology with the rigour of machine-checked mathematics.**

A living cell is not merely a bag of chemical reactions. It is a dynamic information-processing system. Genes are switched on and off; proteins regulate other genes; molecules activate or repress production; and networks of these interactions can sense their surroundings, retain a state, or produce repeating patterns of activity.

Those behaviours are useful to biology and biotechnology. They are also difficult to predict reliably. A simulation can show what a model does under a particular set of conditions, but a collection of successful simulations does not, by itself, establish what must happen across every permitted parameter choice.

**`grn-lean` addresses that gap.** It represents gene-regulatory circuits mathematically and uses the Lean theorem prover to check proofs about their structure and dynamics. Its aim is to turn important design claims into explicit, inspectable mathematical results—not merely plausible outcomes from a numerical run.

> **In one sentence:** `grn-lean` helps establish, with machine-checked proofs, what the wiring and mathematical model of a genetic circuit can guarantee, what they rule out, and what still needs to be investigated.

## Start here: biology without the jargon

### What is a gene-regulatory network?

A **gene** is a stretch of DNA that can contribute to producing a functional product, often a protein. Some proteins influence whether other genes are expressed. They may increase production (activation) or reduce it (repression).

A **gene-regulatory network (GRN)** is the web of these influences. It can be pictured as a circuit:

- **Genes and gene products** are the components.
- **Regulatory interactions** are the connections between components.
- **Activation** turns a downstream response up.
- **Repression** turns a downstream response down.
- **Feedback** occurs when a chain of influences eventually affects an earlier part of itself.

The analogy with electronic circuits is useful: both have components, connections, inputs and outputs. But biological components are molecules, their behaviour is governed by biochemical processes, and their responses are often continuous, noisy and dependent on context.

### Three behaviours that matter

<details>
</details>

| Biological role | Plain-language description | Circuit intuition |
| --- | --- | --- |
| **Sensor** | Responds to a changing input, such as the concentration of a molecule. | A signal-processing circuit. |
| **Switch** | Can settle into distinct states, potentially retaining a choice after the original signal changes. | A memory element. |
| **Oscillator** | Produces recurring changes in activity over time. | A biological clock or pulse generator. |

These are not just abstract curiosities. Cells use regulatory networks to detect conditions, make decisions about their state, coordinate processes and generate rhythms. Synthetic biology seeks to design and repurpose such networks for useful tasks.

## Why prove anything if we can simulate it?

Simulation is indispensable. It lets researchers explore a model, test hypotheses and see how a proposed circuit behaves under chosen conditions. But a simulation normally answers a bounded question:

*What happens for this model, with these parameter values, initial conditions and numerical settings?*

Formal verification asks a different question:

*Can we prove that a stated property follows from the mathematical assumptions, rather than merely observing it in selected runs?*

That difference matters when a design has many possible parameter values. A parameter sweep samples some of them; a mathematical theorem can establish a statement over an entire specified domain.

Lean is an interactive theorem prover. It checks proof terms using a small trusted logical kernel. In practical terms, this means that a result is not accepted merely because a program printed “true”: the proof itself must satisfy Lean's rules. The proofs in this project are designed to be inspectable, reproducible and free of unfinished `sorry` placeholders.

Formal proof does **not** make a biological model automatically true. It establishes that a conclusion follows from the definitions and assumptions formalised in the project. The quality of the biological model, the accuracy of measured parameters and the provenance of experimental data remain essential.

## What this project does

`grn-lean` formalises the Hill-kinetic gene-regulatory network model used by [LOICA](https://github.com/RudgeLab/LOICA), and provides a machine-checkable analysis of its signed interaction graph.

It currently brings together three layers:

1. **A faithful mathematical representation.** The network structure, operator roles, wiring and kinetic parameters are represented in Lean, with a JSON interface for designs produced by external tools.
2. **Structural certificates.** The project checks graph properties associated with monotone sensor behaviour, positive feedback and negative feedback. These checks are independent of numerical simulation and, once the signed graph is established, do not depend on choosing one particular parameter point.
3. **Dynamical theorems.** The project proves selected consequences for the Hill-kinetic model, including results about monotone dose-response behaviour, uniqueness of an EC50 under stated conditions, and properties of equilibria.

A **certificate is a proven necessary-condition test, not a promise that a circuit will exhibit the desired behaviour**. For example, a positive feedback loop is necessary for the multistationarity associated with a switch in the relevant theory; finding that loop does not, by itself, prove that the particular design is bistable. Likewise, the oscillator certificate detects a negative loop, but the full dynamical oscillation result remains open in this project.

This distinction—between a structural clue, a necessary condition and a sufficient dynamical guarantee—is fundamental to reading the results correctly.

## Why this project can make the world a better place

Biology is becoming an engineering discipline. Researchers can increasingly design genetic circuits rather than only observe naturally occurring ones. That creates extraordinary opportunities, but it also raises the standard of evidence needed to trust a design.

A rigorous mathematical foundation can help make that work more reliable.

- **Better scientific decisions.** Researchers can distinguish properties established by proof from behaviours merely observed in a simulation. That makes uncertainty more visible and design decisions more defensible.
- **Less wasted experimental effort.** Structural analysis can identify designs that lack a necessary feature for a target behaviour before time and resources are spent on extensive simulation or laboratory work. It is a screening aid, not a replacement for experiments.
- **More reproducible research.** Explicit models, machine-checked theorems and shared conformance cases make assumptions easier to inspect, compare and challenge.
- **A stronger foundation for synthetic biology.** Formal methods developed for software and engineered systems can be brought to bear on biological circuits, helping researchers reason systematically about sensors, switches and other designed behaviours.
- **A path towards safer engineering.** Better ways to state and verify design properties can contribute to more disciplined evaluation of engineered biological systems. This project does not certify biosafety or establish clinical suitability; those require additional scientific, experimental and regulatory work.
- **Open, reusable scientific infrastructure.** By making the formalisation available under an open-source licence, the project gives other researchers and developers a foundation they can inspect, test, extend and build upon.

The larger aspiration is to help move biological engineering from *“the simulation seems to work”* towards *“we know precisely which properties follow from this model, under these assumptions, and we can show why.”*

That is a modest-sounding shift with significant consequences. Better evidence supports better experiments; better experiments support better science; and better science gives society a firmer foundation on which to develop useful technologies.

## What this project does not claim

Scientific precision is part of the project's purpose. Accordingly:

- A proof about a formal model is not proof that the model captures every feature of a living cell.
- A graph certificate for a necessary condition is not proof that the corresponding behaviour will occur.
- A successful simulation is not a formal proof.
- A formal proof is not experimental validation, clinical evidence, or a biosafety assessment.
- The oscillator certificate currently identifies a negative feedback loop; the full theorem connecting the relevant structural condition to attracting oscillation is not yet established here.

The project states its assumptions and open boundaries alongside its results. That is a strength, not a weakness: a useful verification system must make clear both what it establishes and where its evidence ends.

## Who is this for?

- **Biologists and synthetic-biology researchers** who want to understand what can be established about a regulatory circuit beyond a set of simulation runs.
- **Computational and systems biologists** interested in formal models of gene regulation and dynamical systems.
- **Mathematicians and formal-methods researchers** working with graph theory, nonlinear dynamics, theorem proving and verification.
- **Software and tool developers** building design, simulation or analysis workflows around LOICA and related representations.
- **Curious readers** who want to see how mathematical proof can contribute to the understanding and engineering of living systems.

You do not need to know Lean to understand the motivation or the biological concepts. The technical sections below are intended for readers who want to inspect the formalisation and reproduce its results.

---

## The design/validation handoff

A LOICA network serializes to JSON; `grn-lean` reads it and returns the signed interaction graph and
each certificate. Where LOICA hands back trajectories for one parameter set, `analyze` hands back a
verdict over all of them.

```bash
# a serialized design in, a machine-checked structural verdict out
lake exe analyze examples/design.json
```

```json
{
  "signedInteractionGraph": [
    ["aTc", "TF1", 1],
    ["TF1", "GFP", -1]
  ],
  "billOfParts": [["Rc", "https://synbiohub.org/public/Cello/aTc_sensor"]],
  "fullyGrounded": false,
  "monotone": true,
  "positiveLoop": false,
  "negativeLoop": false,
  "certifies": { "sensor": true, "switch": false, "oscillator": false }
}
```

The JSON encoding of the design object round-trips field-for-field (see `GRN.Interop`): every node's
kinetics (`alpha`, `K`, `n`, degradation and initial concentration) and its Component grounding are
carried in, and `analyze --echo` prints the parsed design back in the input schema so a sender can
confirm the design that was checked is the design it sent. Losslessness is what makes the verdict a
statement about the sender's design rather than about a projection of it, and it is what lets the
dynamical layer build a vector field from an imported network instead of from defaults.

### Grounding is provenance, and that is a theorem

When a design is built from characterized parts, each node carries the `componentId` of the SBOL
Component its kinetics were measured from, and `analyze` reports the resulting bill of parts so a
verdict is attributable to the parts it was read from. Grounding never *moves* a verdict, and the
library discharges that rather than asserting it:

```lean
theorem certifies_regroundNodes (g : GRN) (f : String → Option String) (r : Regime) :
    certifies (g.regroundNodes f) r = certifies g r
```

For an arbitrary reassignment of Component identity, every certificate is unchanged. Regrounding a
design in a different parts library, or stripping its provenance entirely, therefore cannot manufacture
a certificate or destroy one — the verdict follows from wiring and kinetics, and a Component annotation
is a record of where those kinetics came from.

## The same object LOICA integrates

`GRN.Basic` mirrors LOICA's model one for one: the three `GeneProduct` roles (`regulator`, `reporter`,
`supplement`) and the five operators (`Source`, `Receiver`, `Hill1`, `Hill2`, `Sum`), wired by directed
edges whose `port` index follows LOICA's own input ordering, so a `hill2` operator's `alpha` vector is
read with the same convention `simulate.py` integrates it under.

The edge sign is LOICA's own algebra rather than a modeling choice layered on top: `Receiver` and
`Hill1` both express `e = (α₀ + α₁·r)/(1 + r)`, so the regulation is activating exactly when
`α₁ > α₀` and repressing exactly when `α₁ < α₀`, which is what `GRN.pairSign` decides.
`notes/loica-vector-field.md` transcribes the full ODE LOICA integrates, per-operator rates included,
and that transcription is the specification the Lean vector field is built against. A certificate
proved here is therefore a claim about the system LOICA actually simulates, not about a nearby
idealization of it.

## What is checked, and the one boundary

The certificates in `GRN.Certificate` operate on the integer-signed interaction graph, contain no
`Float`, and reduce in the Lean kernel: the worked circuits in `GRN.Examples` are verified with
`by decide`, i.e. by kernel-produced proof terms.

```lean
example : hasNegativeLoopEdges repressilatorEdges = true := by decide   -- a proof, not a test
example : isMonotone sensor = true := by decide                         -- and directly on the GRN
example : certifies toggle .switch = true := by decide
```

Kinetics are exact rationals (`ℚ`), so the check runs end-to-end in the kernel: the JSON decimals of a
serialized design parse to `ℚ` without loss, and the edge sign is read by _comparing_ alpha entries (`α₀ < α₁`), which
reduces in the kernel, where subtracting would not, since `ℚ` normalizes via `Nat.gcd`. The only
residual trust is that the rational parsed from a datum equals the intended measured value; that is data
provenance, not a gap in the proof.

A design tool reading the same kinetics in floating point is a second implementation of the sign rule,
and two implementations drift. `conformance/cases.json` is the shared contract that stops them: for a
corpus of designs it pins the signed interaction graph and every certificate, and both the Lean reading
here and the Python reading in the tool that emits these designs are tested against it, so a change to
either that moves a verdict fails its own test suite. The corpus covers the shapes where a sign rule can
plausibly disagree with itself — a `hill2` operator non-monotone in an input, one whose input has no
effect, a `sum` whose declared `inputCount` disagrees with its wiring, tied basal and saturating levels,
and grounded kinetics whose decimals are not exactly representable in binary floating point.

```bash
lake build analyze && python3 conformance/check.py
```

## Layout

- `GRN.Basic`, the design object: LOICA's species (`regulator`/`reporter`/`supplement`) and operators
  (`source`/`receiver`/`hill1`/`hill2`/`sum`).
- `GRN.InteractionGraph`: the signed species-to-species graph and the edge-sign rule.
- `GRN.Certificate`: the decidable monotonicity, positive-loop, and negative-loop certificates.
- `GRN.Examples`: worked circuits (sensor, toggle, repressilator) with kernel-checked certificates.
- `GRN.Interop` / `Analyze`: the lossless JSON bridge (both directions) and the `analyze` executable.
- `conformance/`: the shared sign-rule contract and its checker.
- `GRN.Dynamics.VectorField`, the dynamical layer: the Hill-kinetic vector field over `ℝ` and the
  dynamical theorems (below). Outside the `import GRN` umbrella, so the core stays light.

## Build

```bash
lake exe cache get  # prebuilt Mathlib oleans
lake build          # library + kernel-checked examples
lake build analyze  # the design/validation executable
lake exe analyze examples/design.json
```

The package is pinned to `leanprover/lean4:v4.31.0`, on Mathlib `v4.31.0`, and depends on
[crnt-lean](https://github.com/marpaia/crnt-lean) (same pins) for the dynamical-systems substrate.
Both are fetched by `lake`, so a fresh clone builds with no further setup.

## From checked graph fact to proven dynamical guarantee

The structural certificates are kernel-checked _graph_ predicates. The dynamical layer proves the _implication_: that each
predicate entails the dynamical property for the Hill-kinetic vector field (`notes/loica-vector-field.md`).
Every result below is sorry-free.

- **Sensor: the functor, end to end.** An arbitrary acyclic, well-posed `GRN` is interpreted into a
  feedforward system whose steady state is unique and constructive (`grn_unique_steady`), nonnegative, and
  monotone in the inducer (`grn_doseResponse_mono`). Through the actual well-founded-recursion steady state
  the reporter's dose-response has a **unique EC50** (`grn_reporter_ec50`); a strict monotone path from the
  inducer to the reporter, a chain of strictly-activating regulation edges read off the graph, discharges
  the strict-monotonicity side condition, so the unique EC50 follows from the wiring alone
  (`grn_reporter_ec50_of_strictPath`, in `GRN.Dynamics.Reachability`, with a fully concrete activating
  cascade worked in `GRN.Dynamics.ReachabilityExample`). For a mixed activation/repression
  (reconvergent) circuit the balancing spin read off the monotonicity certificate gives a directional
  dose-response (`grn_reconvergent_doseResponse_of_monotone`). The analytic content (Hill monotonicity and
  strictness, cascade composition, EC50 uniqueness) is in `GRN.Dynamics.Sensor`.
- **Sensor: assembled ODE.** For the full coupled field `F x = e(x) − γ·x`, a topological enumeration read
  off the acyclic interaction graph (`topoEquiv`) makes the negated-field Jacobian triangular with positive
  diagonal, hence a P-matrix, so Gale–Nikaido gives **at most one steady state on any concentration box**
  (`grn_assembled_sensor_unique_acyclic`). The constructive and assembled steady states coincide
  (`steadyPoint_eq_equilibrium`), and the nonnegative orthant is forward-invariant
  (`nonneg_orthant_invariant`).
- **Switch.** For a monotone, sign-consistent interaction graph with no positive feedback cycle, every
  cover term of the assembled Jacobian is sign-definite, so the Jacobian is nonsingular and the equilibrium
  is locally isolated (`grn_switch_isolation`): multistationarity requires a positive cycle (Thomas /
  Soulé). The cover-sign core (`GRN.Dynamics.JacobianSigns`) reuses crnt-lean's determinant engine.
- **Oscillator: open.** The negative-cycle-for-oscillation rule is _not_ a determinant/injectivity fact
  (the repressilator has a unique equilibrium yet oscillates), so the determinant machinery does not reach
  it. It splits into two guarantees needing disjoint machinery: the _necessary-condition_ direction
  ("no negative cycle ⟹ no attracting oscillation") is monotone-cyclic-feedback theory (Mallet-Paret–Smith,
  Hirsch), absent from crnt-lean; the _realization_ direction (a negative-loop design does oscillate) is a
  Hopf bifurcation, whose spectral stack (Routh–Hurwitz, crossing gates, center-manifold reduction,
  normal-form limit cycle) does live in crnt-lean, gated on differentiable flow-dependence. Neither is
  asserted; the determinant companion (`jacobian_det_neg_of_signDefinite`) is a structural building block.

These theorems assume well-formedness of the design: `WellPosed` (positive degradation and rate
constants, alpha vectors carrying their levels) and `Node.Regular`. The switch additionally assumes
the interaction graph is monotone with a well-defined sign pattern (each edge `±1`, parallel edges
consistent).

These reuse the field-agnostic dynamical-systems substrate in
[crnt-lean](https://github.com/marpaia/crnt-lean) (LaSalle and Nagumo invariance, Gale–Nikaido /
P-matrix univalence, and the sign-definite-determinant-from-cycle-covers engine), added as a dependency
at that point. The interaction-graph and Thomas-circuit content is new: `crnt-lean` reasons about
mass-action reaction networks, whose kinetics cannot represent repression, so the Hill-kinetic view is
formalized here.

## Relationship to crnt-lean

`crnt-lean` is the mass-action reaction-network theory `grn-lean` borrows general dynamics and
fixed-point math from.

## License

Released under the MIT License. See [`LICENSE`](LICENSE).
