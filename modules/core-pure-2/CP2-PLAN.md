# Core Pure 2 — Authoring Plan

> **Status:** Planning phase · 7 chapters · 14 PDFs to produce  
> **Standard:** Same as CP1 — 10 exam-standard archetypes per chapter, TikZ diagrams prioritised, clean trig values, Henry.K authorship.

---

## Chapter Overview

```mermaid
flowchart LR
  CP2["Core Pure 2"]
  C1["Ch 1\nComplex Numbers\n(Advanced)"]
  C2["Ch 2\nSeries\n(Maclaurin)"]
  C3["Ch 3\nMethods in\nCalculus"]
  C4["Ch 4\nPolar\nCoordinates"]
  C5["Ch 5\nHyperbolic\nFunctions"]
  C6["Ch 6\nDifferential\nEquations"]
  C7["Ch 7\nModelling\nwith DEs"]

  CP2 --> C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
```

---

## Chapter-by-Chapter Breakdown

### Ch 1 · Complex Numbers (Advanced)
**Difficulty:** ★★★★☆ · **Diagram priority:** HIGH

| Section | Archetypes |
|---|---|
| A (Q1–3) | de Moivre's theorem — integer powers; $(\cos\theta+i\sin\theta)^n$; exact values at $\pi/6, \pi/4, \pi/3$ |
| B (Q4–6) | Expressing $\cos(n\theta)$, $\sin(n\theta)$ as powers of $\cos\theta$, $\sin\theta$; expressing $\cos^n\theta$ as sum of cosines; Euler's relation $e^{i\theta}$ |
| C (Q7–10) | $n$-th roots of unity on Argand diagram; solving $z^n = re^{i\theta}$; half-line locus $\arg(z-a)=\theta$; combined modulus-argument locus |

**Key TikZ diagrams:**
- Roots of unity equally spaced on unit circle (labelled with exact angles)
- Half-line locus $\arg(z-a) = \pi/3$ from point $a$ on Argand diagram
- Combined locus (intersection of circle and half-line)

**Trig rule:** All angles must be exact multiples of $\pi$ — $n$-th roots always land at $\frac{2k\pi}{n}$.

---

### Ch 2 · Series (Maclaurin)
**Difficulty:** ★★★☆☆ · **Diagram priority:** LOW

| Section | Archetypes |
|---|---|
| A (Q1–3) | Standard Maclaurin series: $e^x$, $\sin x$, $\cos x$, $\ln(1+x)$, $(1+x)^n$; validity ranges |
| B (Q4–6) | Composites: $e^{x^2}$, $\sin(2x)$, $\ln(1+3x)$; products $e^x\sin x$; quotients via division |
| C (Q7–10) | Using series to evaluate limits $\lim_{x\to0}$; binomial approximations; finding coefficients from DEs |

**No diagrams needed** — pure algebraic series manipulation.

---

### Ch 3 · Methods in Calculus
**Difficulty:** ★★★★☆ · **Diagram priority:** MEDIUM

| Section | Archetypes |
|---|---|
| A (Q1–3) | Leibniz's theorem for $n$-th derivative of product $uv$; improper integrals $\int_0^\infty$; convergence/divergence |
| B (Q4–6) | Mean value of a function $\bar{f} = \frac{1}{b-a}\int_a^b f(x)\,dx$; partial fractions with repeated/irreducible factors; integrating rational functions |
| C (Q7–10) | Combining techniques: improper integral + partial fractions; Leibniz + binomial; reduction formulae via integration by parts |

**Key TikZ diagrams:**
- Improper integral as area under curve extending to $\infty$ (shaded, axis labelled)
- Mean value as a horizontal line cutting through the curve at the same average height

---

### Ch 4 · Polar Coordinates
**Difficulty:** ★★★★★ · **Diagram priority:** VERY HIGH

| Section | Archetypes |
|---|---|
| A (Q1–3) | Converting between polar/Cartesian; sketching $r = a$, $r = a(1+\cos\theta)$ (cardioid), $r = a\cos(n\theta)$ (rose) |
| B (Q4–6) | Area enclosed $\frac{1}{2}\int_\alpha^\beta r^2\,d\theta$; area between two polar curves |
| C (Q7–10) | Tangents parallel/perpendicular to initial line using $\frac{dy}{d\theta}/\frac{dx}{d\theta}$; finding tangent points; full curve analysis |

**Key TikZ diagrams (top priority — must be accurate):**
- Cardioid $r = a(1+\cos\theta)$ with labelled key points
- Rose curve $r = a\cos(2\theta)$ showing 4 petals with shading on one petal
- Polar area sector with angle labels $\alpha$, $\beta$, shaded region
- Tangent line at a specific point on a polar curve

---

### Ch 5 · Hyperbolic Functions
**Difficulty:** ★★★☆☆ · **Diagram priority:** MEDIUM

| Section | Archetypes |
|---|---|
| A (Q1–3) | Definitions via exponentials; hyperbolic identities (Osborn's rule); $\cosh^2 x - \sinh^2 x = 1$; solving $\sinh x = k$ |
| B (Q4–6) | Inverse hyperbolic functions: $\text{arcsinh}\,x = \ln(x+\sqrt{x^2+1})$; calculus — differentiating $\sinh$, $\cosh$, $\tanh$ and their inverses |
| C (Q7–10) | Integrating using hyperbolic substitutions; $\int\frac{1}{\sqrt{x^2+a^2}}dx$; $\int\frac{1}{\sqrt{x^2-a^2}}dx$; mixed calculus problems |

**Key TikZ diagrams:**
- $y = \sinh x$ and $y = \cosh x$ on the same axes (with the characteristic catenary shape)
- Comparison diagram: exponential vs hyperbolic vs trig curves

---

### Ch 6 · Methods in Differential Equations
**Difficulty:** ★★★★★ · **Diagram priority:** MEDIUM

| Section | Archetypes |
|---|---|
| A (Q1–3) | First-order linear DE with integrating factor $I = e^{\int P\,dx}$; particular solutions from initial conditions |
| B (Q4–6) | Second-order homogeneous: 3 cases (distinct real, repeated, complex roots); writing general solution (CF) |
| C (Q7–10) | Second-order non-homogeneous CF + PI; PI types: constant, linear, quadratic, $e^{ax}$, $\sin/\cos$; full general solution with initial conditions |

**Key TikZ diagrams:**
- Solution curve families for a first-order DE (several integral curves through the slope field)
- Underdamped, critically damped, overdamped oscillation curves side by side

---

### Ch 7 · Modelling with Differential Equations
**Difficulty:** ★★★★★ · **Diagram priority:** HIGH

| Section | Archetypes |
|---|---|
| A (Q1–3) | Simple harmonic motion $\ddot{x} + \omega^2 x = 0$; amplitude, period, phase |
| B (Q4–6) | Damped oscillations: $\ddot{x} + 2k\dot{x} + \omega^2 x = 0$; identifying damping regime from discriminant |
| C (Q7–10) | Coupled first-order DEs: $\dot{x} = ax + by$, $\dot{y} = cx + dy$; solving via elimination to get a 2nd-order DE; interpreting limiting behaviour as $t\to\infty$ |

**Key TikZ diagrams (using pgfplots):**
- SHM: clean sinusoidal oscillation
- Underdamped: decaying oscillation with exponential envelope $\pm Ae^{-kt}$
- Overdamped: smooth exponential decay — no oscillation
- Coupled system: phase portrait or time-domain solution curves for $x(t)$ and $y(t)$

---

## Production Order

Chapters ordered by dependency and diagram complexity:

```mermaid
flowchart LR
  Ch2["Ch 2\nMaclaurin\n(easiest — no diagrams)"]
  Ch5["Ch 5\nHyperbolic\n(algebraic + simple curves)"]
  Ch1["Ch 1\nComplex Adv.\n(Argand diagrams)"]
  Ch3["Ch 3\nCalc Methods\n(improper integrals)"]
  Ch6["Ch 6\nDiff Eqns\n(CF + PI)"]
  Ch7["Ch 7\nModelling\n(damping curves — highest diagram demand)"]
  Ch4["Ch 4\nPolar\n(hardest diagrams — do last)"]

  Ch2 --> Ch5 --> Ch1 --> Ch3 --> Ch6 --> Ch7 --> Ch4
```

> [!TIP]
> Ch 2 and Ch 5 can be authored in parallel — no shared dependencies.

> [!IMPORTANT]
> Ch 4 (Polar) has the most demanding TikZ diagrams of any CP2 chapter — cardioids, rose curves, and tangent constructions. Allocate extra time and verify coordinates carefully.

> [!NOTE]
> Ch 7 builds on Ch 6 — write Ch 6 fully before starting Ch 7, as the DE-solving techniques in Ch 6 feed directly into the modelling contexts of Ch 7.

---

## Marks & Structure (per chapter)

| Section | Questions | Marks per Q | Total |
|---|---|---|---|
| A — Procedural | Q1–3 | 4–5 | ~14 |
| B — Analysis | Q4–6 | 5–6 | ~17 |
| C — Multi-step | Q7–10 | 7–8 | ~30 |
| **Total** | **10** | — | **~65** |

---

## Diagram Quality Checklist

For every diagram in CP2:
- [ ] Accurate curve shapes (no approximate sketches)
- [ ] All key points labelled with **exact** coordinates
- [ ] Axes drawn with arrows and labels
- [ ] Shaded regions use `opacity` fill + contrasting colour
- [ ] Caption in `\scriptsize\itshape\color{medgray}` below figure
- [ ] Polar curves drawn with `\foreach` loops or parametric `pgfplots` data

---

## Ready to start?

Say **"start CP2"** and I'll begin authoring Ch 2 (Maclaurin Series) and Ch 5 (Hyperbolic Functions) in parallel as the first batch.
