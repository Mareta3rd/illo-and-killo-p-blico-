# Creative Feedback Layer

## Purpose

The project must not become a deterministic template generator. Canon is a
boundary; creativity remains probabilistic and resourceful inside that
boundary.

The Creative Feedback Layer adds productive resistance to repetition without
turning taste into a binary machine rule.

## Boundary

- Canon Guard owns hard structural and canonical invariants.
- Evaluator owns Core decision policy.
- Creative Feedback produces advisory observations about novelty and mechanism reuse.
- The provider proposes candidate content; it never decides canon.

Creative Feedback never mutates the candidate and never invents canon.

## Reuse has two meanings

1. Identity reuse: a canonical asset can recur when its intention remains explicit.
2. Mechanism reuse: repeating the same causal comic construction can make a new
   gag feel derivative even when its visible prop changes.

The first live Qwen experiment exposed the second case: replacing jamón with
chorizo while preserving essentially the same training/strike/reaction structure
is not meaningful novelty.

## Resourcefulness

The generation principle is:

> Tienes estas reglas del universo. Ahora encuentra una solución que todavía no
> hayas visto.

The system therefore asks the generator to preserve canon while searching for
a different causal chain. A prop substitution is not enough. Consequence,
misdirection, inversion, role switching and environmental interaction are
resources, not mandatory recipes.

## Feedback loop

After a candidate is evaluated, Core derives bounded creative guidance for the
next iteration. A high-confidence mechanism reuse finding requests another
generation rather than silently accepting the derivative candidate.

The feedback does not score the candidate and does not decide aesthetic taste.
It explains why another pass is requested and gives a direction without
prescribing the final gag.

## Current creative memory

`data/creative_mechanisms.json` currently contains one explicit mechanism record
derived from the current semantic Gag 001 documentation. The memory is
deliberately small and authoritative. Historical images are not automatically
converted into creative rules; they should be extracted deliberately and
revalidated before being promoted into the creative memory.

## Manual review of a visual gag

Use the existing [review desk](../tools/revision-colaboracion.html) when a run
produces a collaboration record. Use three independent judgments:

- **Technical quality** checks record integrity, required fields and provenance.
  A valid record makes the proposal reviewable.
- **Brief adherence** checks the requested object, format and distinct alternatives.
  Mentions and counts alone do not show creative quality.
- **Artistic quality** checks the mute frame at thumbnail size. Identify who
  acts, the visible clue that joins the act to the payoff, and how the other
  character participates. Cover the title, dialogue and explanation first.
  If the object can be removed or replaced by an arbitrary prop, revise its
  role. For a surreal mechanism, find the visual cue that makes the change
  feel earned. Reuse this check for feedback, without treating it as a score.

Save the review separately. For a revision, pass forward a specific observation
and the smallest useful change: for example, “the viewer loses the strip between
the ham and the tower; keep that contour visible.” Compare the revision using
the same check before requesting a fresh generation.

For a shortlist, show the unlabeled studies at one size to a reader who has not
seen the brief. Ask what they see and what causes the payoff before explaining
the intent. Keep their wording, retain the previous version, and change one
visible element at a time. This adapts the thumbnail and versioning practice
from the visual workshop. See the [jamón study](../gags/experiments/loncha-infinita.md).

Choose the check to fit the joke. For a physical gag, follow the visible cause
to the consequence. For misdirection, look for the clue that changes the first
reading. For character comedy, check what the poses and expressions reveal.
Ask whether a prop is essential only when it is meant to carry the payoff.
See the [composition and mechanism trials](../gags/experiments/generalizacion-creativa.md).
