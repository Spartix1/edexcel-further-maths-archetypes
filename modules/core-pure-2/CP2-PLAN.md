# Core Pure 2 — Authoring Plan

> **Status:** Planning phase · 7 chapters · 14 PDFs to produce  
> **Standard:** Same as CP1 — 10 exam-standard archetypes per chapter, TikZ diagrams prioritised, clean trig values, Henry.K authorship.

---

## Chapter Overview

| Ch | Topic | Diagram Priority | Difficulty |
|---|---|---|---|
| 1 | Complex Numbers (Advanced) | ★★★★☆ | ★★★★☆ |
| 2 | Series (Maclaurin) | ★☆☆☆☆ | ★★★☆☆ |
| 3 | Methods in Calculus | ★★★☆☆ | ★★★★☆ |
| 4 | Polar Coordinates | ★★★★★ | ★★★★★ |
| 5 | Hyperbolic Functions | ★★☆☆☆ | ★★★☆☆ |
| 6 | Methods in Differential Equations | ★★★☆☆ | ★★★★★ |
| 7 | Modelling with Differential Equations | ★★★★☆ | ★★★★★ |

---

## Chapter-by-Chapter Breakdown

### Ch 1 · Complex Numbers (Advanced)
**Subtopics:** de Moivre's theorem · Euler's relation $e^{i\theta}$ · Expanding $\cos(n\theta)$, $\sin^n\theta$ · $n$-th roots of unity · Half-line loci $\arg(z-a)=\theta$ · Combined modulus-argument loci

**Archetypes:**
- **A (Q1–3):** de Moivre integer powers; exact values at $\pi/6, \pi/4, \pi/3$; $(\cos\theta+i\sin\theta)^n$
- **B (Q4–6):** $\cos(n\theta)$ and $\sin(n\theta)$ as powers of $\cos/\sin$; $\cos^n\theta$ as sum of cosines; Euler's relation
- **C (Q7–10):** $n$-th roots of unity on Argand diagram; solving $z^n = re^{i\theta}$; half-line loci; combined loci

**TikZ diagrams (HIGH priority):**
- Roots of unity equally spaced on unit circle with exact angle labels
- Half-line locus $\arg(z-a) = \pi/3$ from point $a$
- Combined locus — intersection of circle and half-line

> All angles must be exact multiples of $\pi$ — $n$-th roots always land at $\frac{2k\pi}{n}$.

---

### Ch 2 · Series (Maclaurin)
**Subtopics:** Standard Maclaurin series · Validity ranges · Composite and product series · Limits via series

**Archetypes:**
- **A (Q1–3):** Standard series: $e^x$, $\sin x$, $\cos x$, $\ln(1+x)$, $(1+x)^n$; validity ranges
- **B (Q4–6):** Composites: $e^{x^2}$, $\sin(2x)$, $\ln(1+3x)$; products $e^x\sin x$; quotients via division
- **C (Q7–10):** Evaluating limits $\lim_{x\to0}$ using series; binomial approximations; finding coefficients from DEs

**No diagrams needed** — pure algebraic series manipulation.

---

### Ch 3 · Methods in Calculus
**Subtopics:** Leibniz's theorem · Improper integrals · Mean value of a function · Integration using partial fractions

**Archetypes:**
- **A (Q1–3):** Leibniz for $n$-th derivative of product $uv$; improper integrals $\int_0^\infty$; convergence/divergence
- **B (Q4–6):** Mean value $\bar{f} = \frac{1}{b-a}\int_a^b f\,dx$; partial fractions with repeated/irreducible factors
- **C (Q7–10):** Combined: improper integral + partial fractions; Leibniz + binomial; reduction formulae

**TikZ diagrams:**
- Improper integral as shaded area under curve extending to $\infty$
- Mean value as horizontal line through the curve

---

### Ch 4 · Polar Coordinates
**Subtopics:** Converting between polar/Cartesian · Sketching polar curves · Enclosed area · Tangent lines

**Archetypes:**
- **A (Q1–3):** Converting coordinates; sketching $r = a$, $r = a(1+\cos\theta)$ cardioid, $r = a\cos(n\theta)$ rose
- **B (Q4–6):** Area $\frac{1}{2}\int_\alpha^\beta r^2\,d\theta$; area between two polar curves
- **C (Q7–10):** Tangents parallel/perpendicular to initial line via $\frac{dy/d\theta}{dx/d\theta}$; finding tangent points; full curve analysis

**TikZ diagrams (VERY HIGH priority — most demanding in CP2):**
- Cardioid $r = a(1+\cos\theta)$ with labelled key points
- Rose curve $r = a\cos(2\theta)$ showing 4 petals, one petal shaded
- Polar area sector with angle labels $\alpha$, $\beta$ and shaded region
- Tangent line construction on a polar curve

---

### Ch 5 · Hyperbolic Functions
**Subtopics:** Exponential definitions · Osborn's rule · Inverse hyperbolics (logarithmic form) · Calculus of hyperbolics

**Archetypes:**
- **A (Q1–3):** Definitions; identities $\cosh^2 x - \sinh^2 x = 1$; solving $\sinh x = k$; Osborn's rule
- **B (Q4–6):** Inverse hyperbolics: $\text{arsinh}\,x = \ln(x+\sqrt{x^2+1})$; differentiating $\sinh$, $\cosh$, $\tanh$ and inverses
- **C (Q7–10):** Integrating via hyperbolic substitutions; $\int\frac{dx}{\sqrt{x^2+a^2}}$; $\int\frac{dx}{\sqrt{x^2-a^2}}$; mixed calculus

**TikZ diagrams:**
- $y = \sinh x$ and $y = \cosh x$ on same axes (catenary shape)

---

### Ch 6 · Methods in Differential Equations
**Subtopics:** Integrating factor (1st order) · Homogeneous 2nd order (3 cases) · Non-homogeneous CF + PI

**Archetypes:**
- **A (Q1–3):** First-order linear DE with integrating factor $I = e^{\int P\,dx}$; particular solutions from ICs
- **B (Q4–6):** Second-order homogeneous — 3 auxiliary equation cases: distinct real, repeated, complex roots
- **C (Q7–10):** Second-order non-homogeneous CF + PI; PI types: constant, polynomial, $e^{ax}$, $\sin/\cos$; full solution with ICs

**TikZ/pgfplots diagrams:**
- Family of solution curves for a first-order DE
- Underdamped, critically damped, overdamped curves side by side

---

### Ch 7 · Modelling with Differential Equations
**Subtopics:** SHM · Damped oscillations · Coupled first-order DEs · Limiting behaviour

**Archetypes:**
- **A (Q1–3):** SHM: $\ddot{x}+\omega^2 x=0$; amplitude, period, phase; contextual displacement problems
- **B (Q4–6):** Damped oscillations: $\ddot{x}+2k\dot{x}+\omega^2 x=0$; identifying damping regime from discriminant
- **C (Q7–10):** Coupled DEs: $\dot{x}=ax+by$, $\dot{y}=cx+dy$; elimination to 2nd-order; limiting behaviour as $t\to\infty$

**pgfplots diagrams (HIGH priority):**
- Clean SHM sinusoidal oscillation
- Underdamped: decaying oscillation with exponential envelope $\pm Ae^{-kt}$
- Overdamped: smooth exponential decay
- Coupled system: $x(t)$ and $y(t)$ solution curves on same axes

---

## Production Order

| Order | Chapter | Reason |
|---|---|---|
| 1st | Ch 2 · Maclaurin | Easiest — no diagrams, pure algebra |
| 1st | Ch 5 · Hyperbolic | Parallel with Ch 2 — algebraic, simple curves |
| 2nd | Ch 1 · Complex Advanced | Argand diagrams build on CP1 Ch 1–2 |
| 2nd | Ch 3 · Calculus Methods | Improper integrals — moderate diagrams |
| 3rd | Ch 6 · Diff Eqns | Must come before Ch 7 |
| 3rd | Ch 7 · Modelling | Builds directly on Ch 6 techniques |
| Last | Ch 4 · Polar | Hardest diagrams — cardioids, roses, tangents |

---

## Marks Structure (per chapter)

| Section | Questions | Marks per Q | Total |
|---|---|---|---|
| A — Procedural | Q1–3 | 4–5 | ~14 |
| B — Analysis | Q4–6 | 5–6 | ~17 |
| C — Multi-step | Q7–10 | 7–8 | ~30 |
| **Total** | **10** | — | **~65** |
