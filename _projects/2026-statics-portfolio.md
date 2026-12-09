---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Design of a minimum-weight aluminum truss for a 12 m pedestrian bridge across an Ithaca gorge (ENGRD 2020, Fall 2026)
technologies: [Statics, Method of Joints, Unit-Load Method, Euler Buckling, Structural Design]
image: /assets/images/truss/final-design-drawing.png
imagealt: Dimensioned drawing of the final sloped-top Pratt truss, 12 m span, 2.0 to 2.5 m tall
featured: true
---

<!-- MathJax: renders the equations on this page -->
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['\\(', '\\)']],
      displayMath: [['\\[', '\\]'], ['$$', '$$']]
    }
  };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

{% comment %}
=====================================================================
PHOTO FOLDER: put every picture for this page in  assets/images/truss/
Use exactly the file names below (or change the names here to match).
Each placeholder is marked "PHOTO PLACEHOLDER" and says what to put there.
These comment blocks do not appear on the published page.
=====================================================================
{% endcomment %}

## Executive Summary

The Ithaca community plans a lightweight pedestrian bridge across a narrow gorge. My task was to design the truss: choose a configuration, select the material and member cross-sections, verify a factor of safety of at least 2.0, and minimize total weight.

I analyzed four design iterations, changing one variable at a time. The final design is a **Pratt truss with a sloped top chord** (2.0 m tall at the ends, 2.5 m at midspan), built from **round aluminum tubes**. Including member self-weight, it has a **minimum factor of safety of 2.02**, a **midspan deflection of 7.8 mm** (limit 25 mm), and a **total mass of 83.3 kg** for both trusses, 10% lighter than my baseline design.

## Design Objectives and Requirements

| Parameter | Design specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN (uniformly distributed pedestrian load) |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Supports | Pin and roller |
| Configuration | Planar, pin-jointed, rigid, symmetric truss of straight members |

The load is shared equally by the two longitudinal trusses, and self-weight must be included in the final verification.

## Design Assumptions

- **Deck location:** the deck is supported at the bottom chord joints (through truss), the standard arrangement for footbridges, so pedestrian loads act at the bottom chord joints.
- **Two identical trusses:** each truss carries half of the load, so only one truss is analyzed. Total mass is twice the mass of one truss.
- **Idealizations:** pin joints, loads applied only at joints, members carry axial force only, linear-elastic material.
- **Cross-section:** hollow round tubes. Compression members fail by buckling, which depends on $$I$$, and hollow tubes give the most $$I$$ for the least area.
- **Wall thickness:** $$t = D/10$$, which reduces sizing to one unknown ($$D$$) and keeps the walls thick enough to resist local denting.
- **Minimum size:** $$D = 25$$ mm, $$t = 2.5$$ mm, for durability, handling and practical joint connections.
- **Member grouping:** one tube size per group (top chord, end posts, bottom chord, verticals, diagonals), sized for the worst member in each group, to keep fabrication practical.
- **Total mass:** includes both trusses. The deck, floor beams and lateral bracing are outside the scope of this design.

## Initial Sketches and Candidate Geometries

{% comment %}

Put: your hand sketches of the bridge (the 30 kN distributed load on the
deck, the 2.0 m cross-section) and the truss types you considered
(Pratt, Howe, Warren).
{% endcomment %}
![Initial sketches of the bridge and candidate truss types]({{ "/assets/images/trusses.jpeg" | relative_url }})

I considered three common bridge trusses:

- **Pratt:** under gravity loads the long diagonals are in tension and the short verticals are in compression. Short compression members resist buckling well.
- **Howe:** the reverse of the Pratt. The long diagonals are in compression, which makes buckling more critical.
- **Warren:** fewer members, but its diagonals alternate between tension and compression.

I chose the **Pratt** as my baseline because it keeps compression members short.

## Analysis Method

### Load per joint

Each truss carries half the 30 kN load:

$$
P_{\text{truss}} = \frac{30\,000\ \text{N}}{2} = 15\,000\ \text{N}, \qquad w = \frac{15\,000\ \text{N}}{12\ \text{m}} = 1\,250\ \text{N/m}
$$

Each joint collects the deck load from half a panel on each side (its tributary length). With 6 panels of 2 m:

$$
P_{\text{interior}} = (1\,250)(2) = 2\,500\ \text{N}, \qquad P_{\text{end}} = (1\,250)(1) = 1\,250\ \text{N}
$$

$$
\text{Check: } 2(1\,250) + 5(2\,500) = 15\,000\ \text{N} \ \checkmark
$$

{% comment %}

Put: a diagram of one truss's bottom chord showing how each 2 m panel
splits its load half to each end joint (1,250 N at the ends, 2,500 N
at interior joints).
{% endcomment %}
![Tributary lengths and joint loads]({{ "/assets/images/tributaryloads.jpeg" | relative_url }})

### Rigidity check

For a planar truss to be rigid and statically determinate:

$$
m + r = 2j
$$

where $$m$$ is the number of members, $$r = 3$$ is the number of reactions (pin + roller), and $$j$$ is the number of joints. Every design below has $$m = 21$$, $$j = 12$$: $$21 + 3 = 24 = 2(12)$$ ✓, and all are fully triangulated.

### Method of joints

Every unknown member force is drawn **pointing away from the joint** (assumed tension). The components come from coordinates: for a member running from the current joint to the joint at its other end,

$$
F_x = F\,\frac{\Delta x}{L}, \qquad F_y = F\,\frac{\Delta y}{L}
$$

At each joint, $$\sum F_x = 0$$ and $$\sum F_y = 0$$. A positive result means tension (T), a negative result means compression (C).

### Member sizing

For each group, with $$\sigma_y$$ the yield strength, $$E$$ the elastic modulus and FS = 2.0:

$$
A_{\text{req}} = \frac{2.0\,\lvert F \rvert_{\max}}{\sigma_y} \qquad \text{(yielding, all members)}
$$

$$
I_{\text{req}} = \frac{2.0\,\lvert F \rvert L^2}{\pi^2 E} \qquad \text{(Euler buckling, compression members, pinned ends)}
$$

The governing buckling member is the one with the largest $$\lvert F \rvert L^2$$. For a round tube with outer diameter $$D$$ and $$t = D/10$$ (inner diameter $$d = 0.8D$$):

$$
A = \frac{\pi}{4}\left(D^2 - d^2\right) = 0.2827\,D^2, \qquad I = \frac{\pi}{64}\left(D^4 - d^4\right) = 0.02898\,D^4
$$

so

$$
D_A = \sqrt{\frac{A_{\text{req}}}{0.2827}}, \qquad D_I = \left(\frac{I_{\text{req}}}{0.02898}\right)^{1/4}
$$

$$D$$ is the larger of the two, rounded up to the next millimeter (and at least 25 mm). Each member is then checked:

$$
\text{FS}_{\text{yield}} = \frac{\sigma_y}{\lvert F \rvert / A} \ge 2.0, \qquad
P_{cr} = \frac{\pi^2 E I}{L^2}, \qquad
\text{FS}_{\text{buckling}} = \frac{P_{cr}}{\lvert F \rvert} \ge 2.0
$$

### Deflection: unit-load (virtual work) method

To find the vertical deflection at midspan joint D, I solved the truss a second time with all real loads removed and a single imaginary **1 N downward load at D**, giving unit-load member forces $$f$$ (dimensionless, N per N). By virtual work, the external work of the unit load equals the internal work in the members:

$$
1 \cdot \delta = \sum f\,\Delta L = \sum \frac{F\,f\,L}{A\,E}
$$

so

$$
\delta = \sum_{\text{members}} \frac{F\,f\,L}{A\,E} \le 25\ \text{mm}
$$

### Mass

$$
m_{\text{total}} = 2 \sum_{\text{members}} \rho\,A\,L
$$

## Material Selection

| Property | Aluminum (used in Iterations 1–3) | Structural steel (Iteration 4) |
|---|---|---|
| Yield strength $$\sigma_y$$ | 95 MPa | 250 MPa |
| Elastic modulus $$E$$ | 70 GPa | 200 GPa |
| Density $$\rho$$ | 2,700 kg/m³ | 7,850 kg/m³ |
| Allowable stress $$\sigma_y/2$$ | 47.5 MPa | 125 MPa |


I started with **aluminum** for its high strength- and stiffness-to-weight ratios and its natural corrosion resistance, which suits Ithaca's wet winters. Steel was tested in Iteration 4 for comparison. Brass and bronze were ruled out as too dense for their strength, and titanium as too expensive for a municipal footbridge.

---

## Iteration 1: Baseline Flat Pratt Truss (h = 2.5 m)

**Reasoning:** a Pratt truss keeps compression members short. A 2.5 m height is the middle of the allowed range, and 6 panels give a diagonal angle of 51.3°, inside the efficient 45–60° range.

{% comment %}
PHOTO PLACEHOLDER 3: iteration1-geometry.png
Put: dimensioned drawing of Iteration 1 with joints labeled A–G (bottom)
and H–L (top), 6 panels x 2 m, 2.5 m tall.
{% endcomment %}
![Iteration 1 geometry with joint labels]({{ "/assets/images/iteration1.jpeg" | relative_url }})

### Geometry

| Joint | A | B | C | D | E | F | G | H | I | J | K | L |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| x (m) | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 2 | 4 | 6 | 8 | 10 |
| y (m) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2.5 | 2.5 | 2.5 | 2.5 | 2.5 |

| Group | Members | Length | Angle |
|---|---|---|---|
| Bottom chord | AB, BC, CD, DE, EF, FG | 2.0 m | 0° |
| Top chord | HI, IJ, JK, KL | 2.0 m | 0° |
| End posts | AH, GL | 3.2016 m | 51.3° |
| Verticals | BH, CI, DJ, EK, FL | 2.5 m | 90° |
| Diagonals | HC, ID, KD, LE | 3.2016 m | 51.3° |

$$
L_{\text{diag}} = \sqrt{2^2 + 2.5^2} = 3.2016\ \text{m}, \qquad \sin\theta = \frac{2.5}{3.2016} = 0.78087, \qquad \cos\theta = \frac{2}{3.2016} = 0.62470
$$

### Free-body diagram and reactions

{% comment %}
PHOTO PLACEHOLDER 4: iteration1-fbd.png
Put: whole-truss FBD with supports replaced by A_x, A_y (pin at A) and
G_y (roller at G), joint loads 1,250 N at A and G and 2,500 N at B–F,
dimensions and x–y axes.
{% endcomment %}
![Free-body diagram of the whole truss]({{ "/assets/images/iteration1fbd.jpeg" | relative_url }})

$$
\sum F_x = 0: \quad A_x = 0
$$

$$
\sum M_A = 0: \quad G_y(12) - 2\,500(2 + 4 + 6 + 8 + 10) - 1\,250(12) = 0 \quad\Rightarrow\quad G_y = \frac{90\,000}{12} = 7\,500\ \text{N}
$$

$$
\sum F_y = 0: \quad A_y + 7\,500 - 5(2\,500) - 2(1\,250) = 0 \quad\Rightarrow\quad A_y = 7\,500\ \text{N}
$$

### Member forces (method of joints)

{% comment %}
PHOTO PLACEHOLDER 5: iteration1-joint-fbds.png
Put: your hand-drawn joint FBDs for joints A, B, H, C, I, J (all member
forces drawn away from the joint, plus loads and reactions).
{% endcomment %}
![Joint free-body diagrams]({{ "/assets/images/trussfbds.jpeg" | relative_url }})

**Joint A**

$$
\sum F_y: \ 0.78087\,F_{AH} + 7\,500 - 1\,250 = 0 \ \Rightarrow\ F_{AH} = -8\,003.9\ \text{N (C)}
$$

$$
\sum F_x: \ F_{AB} + 0.62470\,F_{AH} = 0 \ \Rightarrow\ F_{AB} = +5\,000\ \text{N (T)}
$$

**Joint B**

$$
\sum F_x: \ -F_{BA} + F_{BC} = 0 \ \Rightarrow\ F_{BC} = +5\,000\ \text{N (T)}, \qquad
\sum F_y: \ F_{BH} - 2\,500 = 0 \ \Rightarrow\ F_{BH} = +2\,500\ \text{N (T)}
$$

**Joint H**

$$
\sum F_y: \ -0.78087(-8\,003.9) - 2\,500 - 0.78087\,F_{HC} = 0 \ \Rightarrow\ F_{HC} = +4\,802.3\ \text{N (T)}
$$

$$
\sum F_x: \ -0.62470(-8\,003.9) + 0.62470(4\,802.3) + F_{HI} = 0 \ \Rightarrow\ F_{HI} = -8\,000\ \text{N (C)}
$$

**Joint C**

$$
\sum F_y: \ 0.78087(4\,802.3) + F_{CI} - 2\,500 = 0 \ \Rightarrow\ F_{CI} = -1\,250\ \text{N (C)}
$$

$$
\sum F_x: \ -5\,000 + F_{CD} - 0.62470(4\,802.3) = 0 \ \Rightarrow\ F_{CD} = +8\,000\ \text{N (T)}
$$

**Joint I**

$$
\sum F_y: \ -(-1\,250) - 0.78087\,F_{ID} = 0 \ \Rightarrow\ F_{ID} = +1\,600.8\ \text{N (T)}
$$

$$
\sum F_x: \ -(-8\,000) + F_{IJ} + 0.62470(1\,600.8) = 0 \ \Rightarrow\ F_{IJ} = -9\,000\ \text{N (C)}
$$

**Joint J**

$$
\sum F_x: \ F_{JK} = F_{JI} = -9\,000\ \text{N (C)}, \qquad \sum F_y: \ -F_{JD} = 0 \ \Rightarrow\ F_{JD} = 0
$$

DJ is a zero-force member: at joint J, IJ and JK are collinear and J is unloaded. It is kept for stability (removing it would give $$m + r < 2j$$) and to carry self-weight. The right half follows by symmetry.

**Checks.** Joint D: $$\sum F_x = -8\,000 + 8\,000 - 1\,000 + 1\,000 = 0$$ ✓ and $$\sum F_y = 1\,250 + 1\,250 + 0 - 2\,500 = 0$$ ✓. Method of sections at midspan:

$$
M_D = 7\,500(6) - 1\,250(6) - 2\,500(4) - 2\,500(2) = 22\,500\ \text{N·m}, \qquad F_{IJ} = \frac{22\,500}{2.5} = 9\,000\ \text{N (C)} \ \checkmark
$$

### Unit-load forces (1 N at D)

{% comment %}
PHOTO PLACEHOLDER 6: unit-load-fbd.png
Put: whole-truss FBD with all pedestrian loads removed and a single
1 N downward load at D, reactions A_x, A_y, G_y.
{% endcomment %}
![Unit-load free-body diagram]({{ "/assets/images/unitloadfbd.jpeg" | relative_url }})

Reactions: $$A_x = 0,\ A_y = G_y = 0.5\ \text{N}$$. Using the same joint order:

$$
f_{AH} = \frac{-0.5}{0.78087} = -0.6403, \quad f_{AB} = 0.4, \quad f_{BC} = 0.4, \quad f_{BH} = 0
$$

$$
f_{HC} = \frac{0.5}{0.78087} = 0.6403, \quad f_{HI} = -(0.4 + 0.4) = -0.8, \quad f_{CI} = -0.5, \quad f_{CD} = 0.4 + 0.4 = 0.8
$$

$$
f_{ID} = \frac{0.5}{0.78087} = 0.6403, \quad f_{IJ} = -(0.8 + 0.4) = -1.2, \quad f_{JK} = -1.2, \quad f_{JD} = 0
$$

Check at D: $$2(0.78087)(0.6403) - 1 = 0$$ ✓

### Sizing (aluminum)

| Group | Yield: $$A_{\text{req}}$$ | $$D_A$$ | Buckling: $$I_{\text{req}}$$ | $$D_I$$ | Tube $$D \times t$$ | Governs |
|---|---|---|---|---|---|---|
| Top chord (IJ: 9,000 N, 2.0 m) | 189.5 mm² | 25.9 mm | 104,216 mm⁴ | 43.6 mm | 44 × 4.4 mm | Buckling |
| End posts (AH: 8,003.9 N, 3.2016 m) | 168.5 mm² | 24.4 mm | 237,497 mm⁴ | 53.5 mm | 54 × 5.4 mm | Buckling |
| Bottom chord (CD: 8,000 N) | 168.4 mm² | 24.4 mm | — | — | 25 × 2.5 mm | Minimum size |
| Verticals (BH: 2,500 N; CI: −1,250 N, 2.5 m) | 52.6 mm² | 13.6 mm | 22,616 mm⁴ | 29.7 mm | 30 × 3.0 mm | Buckling |
| Diagonals (HC: 4,802.3 N) | 101.1 mm² | 18.9 mm | — | — | 25 × 2.5 mm | Minimum size |

Sample (top chord):

$$
I_{\text{req}} = \frac{2(9\,000)(2.0)^2}{\pi^2 (70\times10^9)} = 1.042\times10^{-7}\ \text{m}^4, \qquad
D_I = \left(\frac{1.042\times10^{-7}}{0.02898}\right)^{1/4} = 0.0436\ \text{m}
$$

### Stress, deflection and mass

| Member | $$F$$ (N) | $$f$$ | $$A$$ (mm²) | FS yield | $$P_{cr}$$ (N) | FS buckling | $$FfL/AE$$ (mm) | Mass (kg) |
|---|---|---|---|---|---|---|---|---|
| AB, BC, EF, FG | +5,000 | 0.4 | 176.7 | 3.36 | — | — | 0.323 each | 0.954 each |
| CD, DE | +8,000 | 0.8 | 176.7 | 2.10 | — | — | 1.035 each | 0.954 each |
| HI, KL | −8,000 | −0.8 | 547.4 | 6.50 | 18,761 | 2.35 | 0.334 each | 2.956 each |
| IJ, JK | −9,000 | −1.2 | 547.4 | 5.78 | 18,761 | 2.08 | 0.564 each | 2.956 each |
| AH, GL | −8,003.9 | −0.6403 | 824.5 | 9.79 | 16,610 | 2.08 | 0.284 each | 7.127 each |
| BH, FL | +2,500 | 0 | 254.5 | 9.67 | — | — | 0 | 1.718 each |
| CI, EK | −1,250 | −0.5 | 254.5 | 19.3 | 2,595 | 2.08 | 0.088 each | 1.718 each |
| DJ | 0 | 0 | 254.5 | — | — | — | 0 | 1.718 |
| HC, LE | +4,802.3 | 0.6403 | 176.7 | 3.50 | — | — | 0.796 each | 1.528 each |
| ID, KD | +1,600.8 | 0.6403 | 176.7 | 10.5 | — | — | 0.265 each | 1.528 each |

Sample deflection term (CD):

$$
\frac{F f L}{A E} = \frac{(8\,000)(0.8)(2.0)}{(176.7\times10^{-6})(70\times10^9)} = 1.035\times10^{-3}\ \text{m}
$$

$$
\delta = \sum \frac{F f L}{A E} = 8.02\ \text{mm} \le 25\ \text{mm} \ \checkmark, \qquad m_{\text{total}} = 2(46.5) = 93.0\ \text{kg}
$$

**Mass by group (one truss):** end posts 14.25 kg, top chord 11.82 kg, verticals 8.59 kg, diagonals 6.11 kg, bottom chord 5.73 kg.

**What Iteration 1 showed:** the two end posts are the heaviest group (31% of the mass), because they are the longest compression members and buckling capacity falls with $$1/L^2$$. Every compression group is governed by buckling, and deflection is far below the limit.

---

## Iteration 2: Lower the Height to 2.0 m

**Reasoning:** to shorten the heavy, buckling-governed end posts, which have length $$\sqrt{2^2 + h^2}$$. Buckling size depends on $$\lvert F\rvert L^2$$:

$$
h = 2.5:\ (8\,003.9)(3.2016)^2 = 82\,040 \qquad\qquad h = 2.0:\ (8\,838.8)(2.8284)^2 = 70\,710 \ \ (-14\%)
$$

The expected cost is higher chord forces, since chord force $$\approx M/h$$.

**Geometry:** top joints at $$y = 2.0$$ m. End posts and diagonals: $$L = 2.8284$$ m, $$\theta = 45°$$, $$\sin\theta = \cos\theta = 0.70711$$. Reactions are unchanged: $$A_y = G_y = 7\,500$$ N.

**Method of joints:**

$$
\text{A: } F_{AH} = \frac{-6\,250}{0.70711} = -8\,838.8\ \text{N}, \quad F_{AB} = +6\,250\ \text{N} \qquad
\text{B: } F_{BC} = +6\,250\ \text{N}, \quad F_{BH} = +2\,500\ \text{N}
$$

$$
\text{H: } 6\,250 - 2\,500 = 0.70711\,F_{HC} \Rightarrow F_{HC} = +5\,303.3\ \text{N}; \quad 6\,250 + 3\,750 + F_{HI} = 0 \Rightarrow F_{HI} = -10\,000\ \text{N}
$$

$$
\text{C: } 3\,750 + F_{CI} = 2\,500 \Rightarrow F_{CI} = -1\,250\ \text{N}; \quad F_{CD} = 6\,250 + 3\,750 = +10\,000\ \text{N}
$$

$$
\text{I: } F_{ID} = \frac{1\,250}{0.70711} = +1\,767.8\ \text{N}; \quad F_{IJ} = -(10\,000 + 1\,250) = -11\,250\ \text{N} \qquad
\text{J: } F_{JK} = -11\,250\ \text{N}, \ F_{JD} = 0
$$

Checks: joint D $$\sum F_y = 2(0.70711)(1\,767.8) - 2\,500 = 0$$ ✓; section $$22\,500/2.0 = 11\,250$$ N ✓.

**Unit-load forces:** $$f_{AH} = -0.7071,\ f_{AB} = f_{BC} = 0.5,\ f_{BH} = 0,\ f_{HC} = 0.7071,\ f_{HI} = -1.0,\ f_{CI} = -0.5,\ f_{CD} = 1.0,\ f_{ID} = 0.7071,\ f_{IJ} = -1.5,\ f_{JD} = 0$$.

**Sizing:**

| Group | $$A_{\text{req}}$$ | $$D_A$$ | $$I_{\text{req}}$$ | $$D_I$$ | Tube | Governs |
|---|---|---|---|---|---|---|
| Top chord (IJ: 11,250 N, 2.0 m) | 236.8 mm² | 28.9 mm | 130,270 mm⁴ | 46.0 mm | 47 × 4.7 mm | Buckling |
| End posts (AH: 8,838.8 N, 2.8284 m) | 186.1 mm² | 25.7 mm | 204,700 mm⁴ | 51.6 mm | 52 × 5.2 mm | Buckling |
| Bottom chord (CD: 10,000 N) | 210.5 mm² | 27.3 mm | — | — | 28 × 2.8 mm | Yield |
| Verticals (BH: 2,500 N; CI: −1,250 N, 2.0 m) | 52.6 mm² | 13.6 mm | 14,474 mm⁴ | 26.6 mm | 27 × 2.7 mm | Buckling |
| Diagonals (HC: 5,303.3 N) | 111.6 mm² | 19.9 mm | — | — | 25 × 2.5 mm | Minimum size |

**Checks, deflection and mass:**

| Member | $$F$$ (N) | $$f$$ | FS yield | FS buckling | $$FfL/AE$$ (mm) | Mass (kg) |
|---|---|---|---|---|---|---|
| AB, BC, EF, FG | +6,250 | 0.5 | 3.37 | — | 0.403 each | 1.197 each |
| CD, DE | +10,000 | 1.0 | 2.11 | — | 1.289 each | 1.197 each |
| HI, KL | −10,000 | −1.0 | 5.93 | 2.44 | 0.458 each | 3.373 each |
| IJ, JK | −11,250 | −1.5 | 5.27 | 2.17 | 0.772 each | 3.373 each |
| AH, GL | −8,838.8 | −0.7071 | 8.22 | 2.07 | 0.330 each | 5.839 each |
| BH, FL | +2,500 | 0 | 7.83 | — | 0 | 1.113 each |
| CI, EK | −1,250 | −0.5 | 15.7 | 2.13 | 0.087 each | 1.113 each |
| DJ | 0 | 0 | — | — | 0 | 1.113 |
| HC, LE | +5,303.3 | 0.7071 | 3.17 | — | 0.857 each | 1.350 each |
| ID, KD | +1,767.8 | 0.7071 | 9.50 | — | 0.286 each | 1.350 each |

$$
\delta = 9.77\ \text{mm} \ \checkmark, \qquad m_{\text{total}} = 86.6\ \text{kg} \quad (-6.9\%\ \text{vs. Iteration 1})
$$

**What Iteration 2 showed:** the end posts became lighter (14.25 → 11.68 kg per truss) and so did the verticals (8.59 → 5.57 kg). But the midspan chord forces rose as predicted: the top chord grew from 44 to 47 mm, and the bottom chord became yield-governed at 28 mm. A low height helps at the ends but hurts at midspan, where the bending moment is largest.

---

## Iteration 3: Sloped Top Chord (2.0 m at the ends, 2.5 m at midspan)

**Reasoning:** the bending moment is zero at the supports and largest at midspan, so height is only needed in the middle. I kept H and L at 2.0 m (short end posts, as in Iteration 2), raised midspan joint J back to 2.5 m (lower chord forces, as in Iteration 1), and set I and K at 2.25 m for a straight slope. All heights stay within 2.0–3.0 m, and the truss stays symmetric with 21 members.

{% comment %}
PHOTO PLACEHOLDER 7: iteration3-geometry.png
Put: dimensioned drawing of Iteration 3 (top joints H, I, J, K, L at
heights 2.0, 2.25, 2.5, 2.25, 2.0 m), joints labeled.
{% endcomment %}
![Iteration 3 geometry]({{ "/assets/images/truss/iteration3-geometry.png" | relative_url }})

| Member | $$L$$ (m) | Direction $$(\Delta x/L,\ \Delta y/L)$$ |
|---|---|---|
| End posts AH, GL | 2.8284 | (±0.70711, 0.70711) |
| Top chord HI, IJ, JK, KL | 2.0156 | (0.99228, ±0.12403) |
| Diagonals HC, LE | 2.8284 | (±0.70711, −0.70711) |
| Diagonals ID, KD | 3.0104 | (±0.66436, −0.74741) |
| Verticals BH and FL, CI and EK, DJ | 2.0, 2.25, 2.5 | vertical |

Reactions are unchanged: $$A_y = G_y = 7\,500$$ N. Joints A and B are the same as in Iteration 2: $$F_{AH} = -8\,838.8$$ N, $$F_{AB} = F_{BC} = +6\,250$$ N, $$F_{BH} = +2\,500$$ N.

**Joint H.** HI now has a vertical component, so both equations contain both unknowns:

$$
\sum F_x: \ 6\,250 + 0.70711\,F_{HC} + 0.99228\,F_{HI} = 0 \qquad (1)
$$

$$
\sum F_y: \ 3\,750 - 0.70711\,F_{HC} + 0.12403\,F_{HI} = 0 \qquad (2)
$$

$$
(1) + (2): \ 10\,000 + 1.11631\,F_{HI} = 0 \ \Rightarrow\ F_{HI} = -8\,958.1\ \text{N (C)}, \qquad F_{HC} = \frac{3\,750 - 1\,111.1}{0.70711} = +3\,732.0\ \text{N (T)}
$$

**Joint C**

$$
\sum F_y: \ 2\,638.9 + F_{CI} - 2\,500 = 0 \ \Rightarrow\ F_{CI} = -138.9\ \text{N (C)}, \qquad
\sum F_x: \ F_{CD} = 6\,250 + 2\,638.9 = +8\,888.9\ \text{N (T)}
$$

**Joint I**

$$
\sum F_x: \ 8\,888.9 + 0.99228\,F_{IJ} + 0.66436\,F_{ID} = 0 \qquad (3)
$$

$$
\sum F_y: \ 1\,250 + 0.12403\,F_{IJ} - 0.74741\,F_{ID} = 0 \qquad (4)
$$

$$
\text{From (4) into (3):} \ 10\,000 + 1.10253\,F_{IJ} = 0 \ \Rightarrow\ F_{IJ} = -9\,070.0\ \text{N (C)}, \qquad F_{ID} = \frac{1\,250 - 1\,125.0}{0.74741} = +167.2\ \text{N (T)}
$$

**Joint J**

$$
F_{JK} = F_{JI} = -9\,070.0\ \text{N (C)}, \qquad F_{JD} = 2(0.12403)(9\,070) = +2\,250\ \text{N (T)}
$$

DJ is no longer a zero-force member: the two sloped halves of the top chord push down on J, and DJ holds it up.

**Checks.** Joint D: $$\sum F_y = 2(0.74741)(167.2) + 2\,250 - 2\,500 = 0$$ ✓. Method of sections (cut through IJ, ID and CD, moments about I):

$$
-7\,500(4) + 1\,250(4) + 2\,500(2) + 2.25\,F_{CD} = 0 \ \Rightarrow\ F_{CD} = \frac{20\,000}{2.25} = 8\,888.9\ \text{N} \ \checkmark
$$

**Unit-load forces:** $$f_{AH} = -0.7071,\ f_{AB} = f_{BC} = 0.5,\ f_{BH} = 0,\ f_{HI} = -0.8958,\ f_{HC} = 0.5500,\ f_{CI} = -0.3889,\ f_{CD} = 0.8889,\ f_{IJ} = -1.2093,\ f_{ID} = 0.4683,\ f_{JD} = 0.3000$$. Check at D: $$2(0.74741)(0.4683) + 0.3 - 1 = 0$$ ✓

**Sizing:**

| Group | $$A_{\text{req}}$$ | $$D_A$$ | $$I_{\text{req}}$$ | $$D_I$$ | Tube | Governs |
|---|---|---|---|---|---|---|
| Top chord (IJ: 9,070 N, 2.0156 m) | 190.9 mm² | 26.0 mm | 106,668 mm⁴ | 43.8 mm | 44 × 4.4 mm | Buckling |
| End posts (AH: 8,838.8 N, 2.8284 m) | 186.1 mm² | 25.7 mm | 204,700 mm⁴ | 51.6 mm | 52 × 5.2 mm | Buckling |
| Bottom chord (CD: 8,888.9 N) | 187.1 mm² | 25.7 mm | — | — | 26 × 2.6 mm | Yield |
| Verticals (BH: 2,500 N; CI: −138.9 N, 2.25 m) | 52.6 mm² | 13.6 mm | 2,035 mm⁴ | 16.3 mm | 25 × 2.5 mm | Minimum size |
| Diagonals (HC: 3,732 N) | 78.6 mm² | 16.7 mm | — | — | 25 × 2.5 mm | Minimum size |

**Checks, deflection and mass:**

| Member | $$L$$ (m) | $$F$$ (N) | $$f$$ | FS yield | FS buckling | $$FfL/AE$$ (mm) | Mass (kg) |
|---|---|---|---|---|---|---|---|
| AB, BC, EF, FG | 2.0 | +6,250 | 0.5 | 2.91 | — | 0.467 each | 1.032 each |
| CD, DE | 2.0 | +8,888.9 | 0.8889 | 2.04 | — | 1.181 each | 1.032 each |
| HI, KL | 2.0156 | −8,958.1 | −0.8958 | 5.81 | 2.06 | 0.422 each | 2.979 each |
| IJ, JK | 2.0156 | −9,070.0 | −1.2093 | 5.73 | 2.04 | 0.577 each | 2.979 each |
| AH, GL | 2.8284 | −8,838.8 | −0.7071 | 8.22 | 2.07 | 0.330 each | 5.839 each |
| BH, FL | 2.0 | +2,500 | 0 | 6.72 | — | 0 | 0.954 each |
| CI, EK | 2.25 | −138.9 | −0.3889 | 121 | 11.1 | 0.010 each | 1.074 each |
| DJ | 2.5 | +2,250 | 0.3 | 7.46 | — | 0.136 | 1.193 |
| HC, LE | 2.8284 | +3,732.0 | 0.55 | 4.50 | — | 0.469 each | 1.350 each |
| ID, KD | 3.0104 | +167.2 | 0.4683 | 100 | — | 0.019 each | 1.436 each |

$$
\delta = 8.02\ \text{mm} \ \checkmark, \qquad m_{\text{total}} = 81.2\ \text{kg} \quad (-12.7\%\ \text{vs. Iteration 1})
$$

**What Iteration 3 showed:** the end posts stayed light and the top chord returned to 44 mm. This was the lightest design so far. Every compression member is still governed by buckling, which depends on $$E$$, so material was the next variable to test.

---

## Iteration 4: Steel Instead of Aluminum

**Reasoning:** buckling has controlled every compression group, and steel's $$E$$ is about 2.9 times aluminum's, so its compression tubes can be much smaller. Steel is also about 2.9 times denser. This iteration tests which effect wins, using Iteration 3's geometry.

Because the truss is statically determinate, member forces depend only on geometry and loads, so Iteration 3's $$F$$ and $$f$$ values apply unchanged. Only the sizing, deflection and mass change.

| Group | $$A_{\text{req}}$$ | $$D_A$$ | $$I_{\text{req}}$$ | $$D_I$$ | Tube | Lowest FS | Mass, one truss (kg) |
|---|---|---|---|---|---|---|---|
| Top chord | 72.6 mm² | 16.0 mm | 37,334 mm⁴ | 33.7 mm | 34 × 3.4 mm | 2.07 (buckling) | 20.69 |
| End posts | 70.7 mm² | 15.8 mm | 71,645 mm⁴ | 39.7 mm | 40 × 4.0 mm | 2.07 (buckling) | 20.09 |
| Bottom chord | 71.1 mm² | 15.9 mm | — | — | 25 × 2.5 mm | 4.97 (yield) | 16.65 |
| Verticals | 20.0 mm² | 8.4 mm | 712 mm⁴ | 12.5 mm | 25 × 2.5 mm | 17.7 (yield) | 15.26 |
| Diagonals | 29.9 mm² | 10.3 mm | — | — | 25 × 2.5 mm | 11.8 (yield) | 16.20 |

Sample (end post):

$$
P_{cr} = \frac{\pi^2 (200\times10^9)(74\,192\times10^{-12})}{(2.8284)^2} = 18\,306\ \text{N}, \qquad \text{FS} = \frac{18\,306}{8\,838.8} = 2.07, \qquad m = 7\,850(452.4\times10^{-6})(2.8284) = 10.04\ \text{kg}
$$

$$
\delta = 3.56\ \text{mm} \ \checkmark, \qquad m_{\text{total}} = 177.8\ \text{kg} \quad (+119\%\ \text{vs. Iteration 3})
$$

**What Iteration 4 showed:** the compression tubes shrank, but each one still weighs more because steel is denser. Three of the five groups sit at the minimum size, where steel just adds weight. Steel is much stiffer, but stiffness was never the limiting requirement. **Aluminum is the better choice.**

---

## Comparison of Design Iterations

| # | Change | Reasoning | Mass (kg) | $$\delta$$ (mm) | Lowest FS |
|---|---|---|---|---|---|
| 1 | Baseline: flat Pratt, h = 2.5 m, aluminum | Starting point | 93.0 | 8.0 | 2.08 |
| 2 | Height lowered to 2.0 m | Shorten the heavy, buckling-governed end posts | 86.6 | 9.8 | 2.07 |
| 3 | Sloped top chord, 2.0 → 2.5 m | Short ends, more height where the moment is largest | **81.2** | 8.0 | 2.04 |
| 4 | Steel on Iteration 3 geometry | Higher $$E$$ to shrink buckling-governed tubes | 177.8 | 3.6 | 2.07 |

{% comment %}
PHOTO PLACEHOLDER 8: iteration-comparison.png  (optional)
Put: a bar chart of total mass for Iterations 1–4, or side-by-side
sketches of the four designs.
{% endcomment %}
![Comparison of the four iterations]({{ "/assets/images/truss/iteration-comparison.png" | relative_url }})

**Iteration 3 was selected as the final design.**

---

## Final Design Verification with Self-Weight

Each member's weight $$W = \rho A L g$$ was split equally between its two end joints and added to the pedestrian loads. For example:

$$
W_{AH} = 2\,700(764.5\times10^{-6})(2.8284)(9.81) = 57.28\ \text{N} \ \Rightarrow\ 28.64\ \text{N to A and to H}
$$

$$
P_H = \tfrac{1}{2}\left(W_{AH} + W_{HI} + W_{HB} + W_{HC}\right) = \tfrac{1}{2}(57.28 + 29.22 + 9.36 + 13.24) = 54.55\ \text{N}
$$

| Joint | A, G | B, F | C, E | D | H, L | I, K | J |
|---|---|---|---|---|---|---|---|
| Self-weight load (N) | 33.70 | 14.81 | 22.01 | 30.07 | 54.55 | 41.53 | 35.07 |

The total self-weight is 398 N per truss, about 2.7% of the pedestrian load.

**First check (Iteration 3 tubes):** re-solving with the added loads gave $$F_{CD} = 9\,121.4$$ N (FS yield = 1.99 ✗) and $$F_{IJ} = -9\,307.2$$ N (FS buckling = 1.985 ✗). Two groups were resized:

$$
\text{Bottom chord: } A_{\text{req}} = \frac{2(9\,121.4)}{95\times10^6} = 192.0\ \text{mm}^2 \ \Rightarrow\ D = 26.06 \to 27\ \text{mm}
$$

$$
\text{Top chord: } I_{\text{req}} = \frac{2(9\,307.2)(2.0156)^2}{\pi^2(70\times10^9)} = 1.095\times10^{-7}\ \text{m}^4 \ \Rightarrow\ D = 44.09 \to 45\ \text{mm}
$$

**Second check:** with the larger tubes, the self-weight rises to 408 N per truss and the final forces are $$F_{CD} = 9\,128.4$$ N, $$F_{IJ} = -9\,314.4$$ N and $$F_{AH} = -9\,079.5$$ N. The required diameters are still 26.07 mm and 44.09 mm, so no further changes are needed. Reactions: $$A_y = G_y = 7\,704$$ N.

## Final Design

{% comment %}
PHOTO PLACEHOLDER 9: final-design-drawing.png  (also used as the project's main picture in the front matter)
Put: clean dimensioned engineering drawing of the final truss: 6 panels
x 2 m = 12 m, top joint heights 2.0 / 2.25 / 2.5 / 2.25 / 2.0 m, joints
labeled, tube size noted for each member group, pin at A, roller at G.
{% endcomment %}
![Final design drawing]({{ "/assets/images/truss/final-design-drawing.png" | relative_url }})

**Pratt truss with a sloped top chord**: 6 panels × 2 m, top joints at 2.0 / 2.25 / 2.5 / 2.25 / 2.0 m, aluminum round tubes, deck at the bottom chord.

| Group | Members | Tube $$D \times t$$ | Worst member | Force (N) | Lowest FS | Governs | Mass, one truss (kg) |
|---|---|---|---|---|---|---|---|
| Top chord | HI, IJ, JK, KL | 45 × 4.5 mm | IJ, JK | −9,314.4 | 2.17 (buckling) | Buckling | 12.46 |
| End posts | AH, GL | 52 × 5.2 mm | AH, GL | −9,079.5 | 2.02 (buckling) | Buckling | 11.68 |
| Bottom chord | AB … FG | 27 × 2.7 mm | CD, DE | +9,128.4 | 2.15 (yield) | Yield | 6.68 |
| Verticals | BH, CI, DJ, EK, FL | 25 × 2.5 mm | BH, FL | +2,515.6 | 6.67 (yield) | Minimum size | 5.25 |
| Diagonals | HC, ID, KD, LE | 25 × 2.5 mm | HC, LE | +3,830.1 | 4.38 (yield) | Minimum size | 5.57 |

| Requirement | Result |
|---|---|
| FS ≥ 2.0 for every member, including self-weight | ✓ lowest 2.02 (end-post buckling) |
| Midspan deflection ≤ 25 mm | ✓ 7.84 mm |
| Rigid ($$m + r = 2j$$), symmetric, height 2.0–3.0 m | ✓ |
| **Total mass, both trusses** | **83.3 kg** |

## Engineering Recommendations

- **Buckling governs.** The end posts and top chord set most of the weight. Further savings would come from shortening or bracing those members.
- **Deflection has spare margin** (7.8 of 25 mm), so stiffness is not a limiting requirement for this design.
- **Uneven loading.** The middle diagonals ID and KD carry only about 170 N under the symmetric design load. A crowd on one half of the bridge could put them in compression, so a real design should check unbalanced loading.
- **Assumptions affect the result.** Many members sit at the 25 mm minimum size, and the wall ratio $$t = D/10$$ was assumed. Thinner walls or a different minimum size would change the final mass.
- **Connections.** Welding heat-treated aluminum alloys weakens them near the weld, so bolted gusset-plate connections are recommended.
- **Out of scope:** the deck, floor beams, lateral bracing and connections were not designed here.
