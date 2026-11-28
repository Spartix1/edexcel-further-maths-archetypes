# Further Pure Mathematics 1 — Authoring Plan

> **Status:** Planning phase · 8 chapters · 16 PDFs to produce  
> **Standard:** 10 exam-standard archetypes per chapter, TikZ diagrams prioritised, Henry.K authorship.

---

## Chapter Overview

| Ch | Topic | Diagram Priority | Difficulty |
|---|---|---|---|
| 1 | Vectors (Advanced) | ★★★★☆ | ★★★★☆ |
| 2 | Conic Sections (Parabola & Rectangular Hyperbola) | ★★★★★ | ★★★★☆ |
| 3 | Properties of Conics & Loci | ★★★★☆ | ★★★★★ |
| 4 | Inequalities | ★★★☆☆ | ★★★☆☆ |
| 5 | The $t$-Formulae | ★☆☆☆☆ | ★★★☆☆ |
| 6 | Taylor Series | ★☆☆☆☆ | ★★★☆☆ |
| 7 | Methods in Calculus (Advanced) | ★★☆☆☆ | ★★★★☆ |
| 8 | Numerical Methods | ★★★☆☆ | ★★★☆☆ |

---

## Chapter-by-Chapter Breakdown

### Ch 1 · Vectors (Advanced)
**Subtopics:** Cross product $\mathbf{a}\times\mathbf{b}$ · Scalar triple product · Volume of parallelepiped/tetrahedron · Vector equation of planes · Distance from point to plane

**Archetypes:**
- **A (Q1–3):** Cross product computation; magnitude; unit normal; area of parallelogram and triangle
- **B (Q4–6):** Scalar triple product $\mathbf{a}\cdot(\mathbf{b}\times\mathbf{c})$; volume of parallelepiped; coplanarity test
- **C (Q7–10):** Plane equations (vector, Cartesian, normal form); intersection of line and plane; foot of perpendicular from point to plane; angle between line and plane; angle between planes

**TikZ diagrams:**
- Parallelepiped defined by three vectors with volume labelled
- Plane with normal vector, point on plane, and foot of perpendicular from an external point
- 3D line–plane intersection diagram

---

### Ch 2 · Conic Sections (Parabola & Rectangular Hyperbola)
**Subtopics:** Parabola $y^2=4ax$ and $x=at^2, y=2at$ · Rectangular hyperbola $xy=c^2$ and $x=ct, y=c/t$ · Tangents and normals · Focus and directrix

**Archetypes:**
- **A (Q1–3):** Parametric tangents/normals to parabola; equations at a given parameter $t$
- **B (Q4–6):** Chord of contact; focal chord properties; normal to rectangular hyperbola
- **C (Q7–10):** Intersection of tangent/normal with other curves; focal properties; combined parabola and hyperbola problems

**TikZ/pgfplots diagrams (VERY HIGH priority):**
- Parabola $y^2=4ax$ with focus $S(a,0)$, directrix $x=-a$, labelled tangent and normal at parameter $t$
- Rectangular hyperbola $xy=c^2$ with tangent and chord labelled
- Focus–directrix property diagram with PS = PM illustrated

---

### Ch 3 · Properties of Conics & Loci
**Subtopics:** Chords and midpoints · Intersection of tangents · Finding loci from moving parameters

**Archetypes:**
- **A (Q1–3):** Equation of chord joining two points on parabola; midpoint of chord
- **B (Q4–6):** Chord of contact from external point; locus of midpoint of variable chord
- **C (Q7–10):** Locus problems — eliminate parameter $t$ to find Cartesian equation; intersection of two tangents giving a point on the directrix; combined parabola + hyperbola loci

**TikZ diagrams:**
- Parabola with two tangent lines meeting at a point, showing the chord of contact

---

### Ch 4 · Inequalities
**Subtopics:** Rational inequalities · Modulus inequalities · Graphical methods

**Archetypes:**
- **A (Q1–3):** Solve $\frac{f(x)}{g(x)} > 0$ by critical values and sign table; solve $|x+a| < |x+b|$
- **B (Q4–6):** Inequalities requiring multiplying by $(g(x))^2$; $\frac{ax+b}{cx+d} \geq k$; modulus with quadratics
- **C (Q7–10):** Combining rational and modulus inequalities; proving inequalities algebraically; graphical interpretation with sketch

**TikZ diagrams:**
- Number line with sign chart
- Sketch of $y = \frac{f(x)}{g(x)}$ with asymptotes and solution region shaded

---

### Ch 5 · The $t$-Formulae (Weierstrass Substitution)
**Subtopics:** $t = \tan\frac{\theta}{2}$ · Expressing $\sin\theta$, $\cos\theta$, $\tan\theta$ in terms of $t$ · Solving trig equations · Evaluating integrals

**Archetypes:**
- **A (Q1–3):** Deriving $\sin\theta = \frac{2t}{1+t^2}$, $\cos\theta = \frac{1-t^2}{1+t^2}$; applying to solve $a\cos\theta + b\sin\theta = c$
- **B (Q4–6):** Definite integrals $\int\frac{d\theta}{a+b\cos\theta}$ via substitution; converting to rational integral in $t$
- **C (Q7–10):** More complex trig equations; mixed substitution problems; identifying range of validity

**No diagrams needed** — algebraic chapter.

---

### Ch 6 · Taylor Series
**Subtopics:** Taylor series around $x = a$ · Series solutions to DEs · Higher derivatives at a point

**Archetypes:**
- **A (Q1–3):** Taylor series of $e^x$, $\ln x$, $\sin x$ centred at $x=a$; first 4 terms; validity
- **B (Q4–6):** Using Taylor series to find approximate values; series from a given DE by computing successive derivatives
- **C (Q7–10):** Taylor series solution to second-order DEs; comparing with Maclaurin; error estimation

**No diagrams needed** — algebraic chapter.

---

### Ch 7 · Methods in Calculus (Advanced)
**Subtopics:** Leibniz's theorem for $n$-th derivative · L'Hôpital's Rule · Reduction formulae

**Archetypes:**
- **A (Q1–3):** Leibniz theorem: $n$-th derivative of products like $x^2 e^x$, $x\sin x$; evaluating at $x=0$
- **B (Q4–6):** L'Hôpital's Rule for $\frac{0}{0}$ and $\frac{\infty}{\infty}$ forms; iterated application; exponential limits
- **C (Q7–10):** Reduction formulae: $I_n = \int_0^{\pi/2}\sin^n x\,dx$; prove recurrence $I_n = \frac{n-1}{n}I_{n-2}$; evaluate $I_n$ for specific $n$

**No diagrams needed.**

---

### Ch 8 · Numerical Methods
**Subtopics:** Euler's method · Improved Euler (Heun's) method · 2nd-order Runge-Kutta

**Archetypes:**
- **A (Q1–3):** Euler's method step-by-step tabulation; 3–4 steps; comparing with exact solution
- **B (Q4–6):** Improved Euler (Heun's predictor–corrector); same DE, same steps; error comparison
- **C (Q7–10):** Applying numerical methods to DEs arising from modelling contexts; choosing step size; assessing accuracy; second-order DEs reduced to systems

**TikZ diagrams:**
- Euler's method staircase approximation vs true solution curve
- Improved Euler — showing predictor step, corrector step, and the averaged slope

---

## Production Order

| Order | Chapters | Reason |
|---|---|---|
| 1st | Ch 5 · $t$-Formulae, Ch 6 · Taylor | No diagrams — fast to author |
| 2nd | Ch 4 · Inequalities, Ch 7 · Calculus Advanced | Moderate — algebraic focus |
| 3rd | Ch 1 · Vectors Advanced | Builds on CP1 Ch 9 Vectors |
| 3rd | Ch 8 · Numerical Methods | Moderate diagrams |
| 4th | Ch 3 · Properties of Conics | Requires Ch 2 knowledge |
| Last | Ch 2 · Conic Sections | Heaviest diagrams — parabola, hyperbola, foci |

---

## Marks Structure (per chapter)

| Section | Questions | Marks per Q | Total |
|---|---|---|---|
| A — Procedural | Q1–3 | 4–5 | ~14 |
| B — Analysis | Q4–6 | 5–6 | ~17 |
| C — Multi-step | Q7–10 | 7–8 | ~30 |
| **Total** | **10** | — | **~65** |
