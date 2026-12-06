# Exotic four-spheres: the smooth 4D Poincaré conjecture and OpenAI's claimed disproof

A single-page tutorial on the smooth 4D Poincaré conjecture and the December 4, 2026
OpenAI manuscripts that claim to disprove it by constructing exotic smooth 4-spheres.

**Live page:** https://az9713.github.io/exotic-four-spheres-tutorial/

## What it covers

1. The conjecture, and where it stands in every other dimension
2. Why dimension 4 is different (the Whitney trick fails; Freedman vs. Donaldson)
3. Earlier candidates that failed: Gluck twists, Cappell–Shaneson spheres, the Rasmussen-s approach
4. Route A: Khovanov skein lasagna modules on knot-bar spheres
5. Route B: monopoles and the Yamabe invariant (−8√2π for the new sphere vs. 8√6π for the round one)
6. The six manuscripts (OpenAI family 381, 465 pages) at a glance
7. What the Lean proof certifies, and what it does not
8. Did they solve it? Status of each claim
9. Seven aha moments
10. Open questions
11. Sources

Every claim on the page is tagged by how it is backed: read in the source, reported by others,
or unverified.

## Status

The negation of the conjecture is stated in Lean (the statement comes from Google DeepMind's
Formal Conjectures project), and outside groups report that the proof builds using only Lean's
standard axioms. That build was not reproduced for this page. The Lean proof follows a third
route, different from both papers' arguments, so the Khovanov argument, the Yamabe value, the
infinitely-many-spheres result and the knotted 2-sphere have not had expert review.

## Sources

Primary:
- OpenAI, [`openai/math`](https://github.com/openai/math), family 381 manuscripts, commit `231fff3` (Dec 4, 2026)
  - [`history.md`](https://github.com/openai/math/blob/main/history.md)
  - [Lean scope note `381.md`](https://github.com/openai/math/blob/main/lean/docs/381.md)
  - [Exotic four-spheres detected by Khovanov homology (PDF)](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf)
- Google DeepMind, [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures), `FormalConjectures/Millennium/Poincare.lean` (source of the Lean statement)

Coverage:
- [The Decoder, Dec 6, 2026](https://the-decoder.com/an-openai-model-could-close-a-chapter-in-mathematics-spanning-more-than-a-century-if-its-claimed-proof-holds-up/)
- [MadRobot, Dec 5, 2026](https://madrobot.blog/2026/12/05/openai-smooth-poincare-conjecture-exotic-four-sphere/)
- [i10x, Dec 5, 2026](https://i10x.ai/news/openai-smooth-4d-poincare-conjecture-exotic-four-spheres-lean)

Background:
- M. Freedman, *The topology of four-dimensional manifolds*, J. Diff. Geom. 17 (1982)
- S. Donaldson, J. Diff. Geom. 18 (1983)
- R. Gompf and A. Stipsicz, *4-Manifolds and Kirby Calculus*, AMS (1999)
- A. Scorpan, *The Wild World of 4-Manifolds*, AMS (2005)
- J. Rasmussen, *Khovanov homology and the slice genus*, Invent. Math. 182 (2010)
- Freedman, Gompf, Morrison, Walker, *Man and machine thinking about the smooth 4-dimensional Poincaré conjecture* (2010)
- Morrison, Walker, Wedrich, skein lasagna modules; Ren and Willis, *Khovanov homology and exotic 4-manifolds*

## Viewing locally

Open `index.html` in a browser. Math is rendered with KaTeX from cdnjs, so the page needs a
network connection for formulas.
