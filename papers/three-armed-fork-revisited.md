# The Three-Armed Fork, Revisited

## Corrected Derivations, the Reuleaux Tetrahedron, and Three Nested Gaps

Chris Peterson · Nov 19, 2026

## Abstract

This paper keeps the skeleton of the June 2026 three-armed-fork paper, corrects six of its derivations, and adds one new structure: three nested gaps whose sizes are exact and decrease in sequence (0.2887, 0.2041 and 0.1835 s). The single load-bearing assumption is unchanged: the three generating circles of the Reuleaux triangle are retained (Assumption 1.1) \[assumed\]. Under it the fork angle law θ(d) = 2π/3 − 2·arcsin(d/2s) holds, but its gradient at d = s is −2/(s√3), not −1/(s√3) \[derived, checked\]. The lift to a regular tetrahedron is available rather than forced \[derived\], and the tetrahedral centre and the Boerdijk–Coxeter connector lie on medians, not on fork arms \[derived, checked\]. The four-ball body on the lifted centres is the Reuleaux tetrahedron, which is not of constant width (1.0000 to 1.0249 s) \[computed\]. Three gaps follow: the hollow of the flat triangle (s/(2√3) = 0.2887 s), the hollow of the flat tetrahedron (s/(2√6) = 0.2041 s, exactly 1/√2 of the first), and the skin, the bulge of the four-ball surface past a flat face (s(1 − √(2/3)) = 0.1835 s) \[derived\]. The Boerdijk–Coxeter helix provably never closes in flat space, and the quantity the June paper called writhe is total torsion \[derived, checked\]. The 30-step ring on the 3-sphere is an unknot with three mutually linked rails (a T(3,3) link), not a trefoil; its register ladder is 1, 10, 61 \[computed\]; and the helix hand is a single free bit, the same as the D versus Z choice \[derived\]. Probes in superfluid flow and hard-body packing are reported separately as Lineage-B material, including their null results. No geometric length is compared to any physical number.

## 0. Methodological protocol

Every statement carries one of nine labels where it is introduced, and no label is promoted without the work shown.

| Label | Meaning |
| --- | --- |
| \[derived\] | Follows from the stated assumptions by algebra shown in the text or an appendix |
| \[checked\] | Derived, and recomputed by an independent numerical script (Appendix C) |
| \[computed\] | A numerical result; method and sample size stated |
| \[cited\] | Taken from the literature and not re-derived here |
| \[assumed\] | Introduced as a premise |
| \[analogical\] | A structural resemblance, no mechanism claimed |
| \[speculative\] | A physical reading; Lineage B only |
| \[open\] | Unresolved |
| \[null\] | Sought and not found, or found wrong and corrected |

**Load-bearing assumptions.** Assumption 1.1 (full circles, §1) and Assumption 2.3 (a fourth centre is admitted, §2). The June paper had only the first and presented the second as a theorem; §2 explains the change.

**Two lineages.** Lineage A is pure geometry (§§1–8). Lineage B is the physical reading, in which the construction is treated as a medium with parents as vortex cores, and appears only in §9 and §11. Geometry here supplies structure, not substance: nothing in Lineage A says what the structures are made of.

**No physical-number comparison.** No length, angle or ratio in this paper is compared with a measured quantity. Before any such comparison the role of the length and every number to be tried must be declared in advance, and every comparison counted. That declaration has not been made (§11).

**Corrections.** This paper supersedes the June 2026 version. Every change is logged in Appendix B with its old and new statement, so that a reader holding the earlier paper can see exactly what moved.

## 1. The fork

The fork angle between the two in-plane arms at a vertex is θ(d) = 2π/3 − 2·arcsin(d/2s), falling from 120° (never reached) at d = 0 through 60° at d = s to 0 at d = s√3 \[derived, checked\].

**Assumption 1.1 (full circles).** The three generating circles of the Reuleaux triangle are treated as geometrically present in their entirety, not discarded after the arcs are drawn. This is a choice about what to include in the construction, not a mathematical necessity \[assumed\].

**Set-up.** Let A = (0, 0), B = (s, 0), C = (s/2, s√3/2), with circles K\_A, K\_B, K\_C of radius s about each. At A the circles K\_B and K\_C both pass through A. For d in (0, s√3\] let P\_B(d) be the point of K\_B at distance d from A with positive y, and P\_C(d) the point of K\_C at distance d from A on the side of B. The in-plane arms at A are the segments A→P\_B(d) and A→P\_C(d).

**Fork angle law.** Seen from A, P\_B lies at polar angle +arccos(d/2s), because it is at distance s from B. P\_C lies at polar angle π/3 − arccos(d/2s), because it is at distance s from C, which sits at 60°. The angle between the arms is the difference of the two, so

```latex
\theta(d) = 2\arccos\frac{d}{2s} - \frac{\pi}{3} = \frac{2\pi}{3} - 2\arcsin\frac{d}{2s}
```

This is equivalent to the June paper's law; the polar-angle route is shorter and replaces its Appendix B \[derived, checked at d → 0, s and s√3\].

**Gradient (corrected).** Differentiating,

```latex
\frac{d\theta}{dd} = -\frac{1}{s}\left(1-\frac{d^2}{4s^2}\right)^{-1/2}, \qquad \left.\frac{d\theta}{dd}\right|_{d=s} = -\frac{2}{s\sqrt{3}} \approx -1.1547/s
```

The June paper gave −1/(s√3), a factor of two too small. A central-difference check returns −1.1547 \[derived, checked\]. The gradient is quoted in the helix discussion of §7, so that sentence is corrected there as well.

**The third arm.** The point D = (s/2, s/(2√3), s√(2/3)) is at distance s from A, B and C. The arm A→D has length s and rises at arctan√2 = 54.74° above the base plane; its projection on the plane is the centroid of ABC, which is why it is invisible from a flat viewpoint \[derived\]. (Measured from the vertical the same edge is at arctan(1/√2) = 35.26°; the two are complements, as the June paper's null result N8 records.)

**Proposition 1.2.** At d = s the three arm tips reach B, C and D together, and the four points A, B, C, D form a regular tetrahedron of edge s \[derived\].

## 2. The Crux, and the lift as a choice

The Crux is a statement about arc-count, and it is true by definition rather than by a deeper argument; the lift to three dimensions is therefore an added step, not a consequence \[derived; this demotes Theorem 5.1 of the June paper\].

**Definition 2.1.** A Reuleaux triangle has identity at a point P if all three circles K\_A, K\_B, K\_C pass through P.

**Proposition 2.2 (the Crux).** At each of the six intersection points of the three circles exactly two circles are present, so no Reuleaux triangle has identity at any of them. The barrier is arc-count, not scale \[derived\]. At vertex A, K\_B and K\_C pass through A while K\_A does not (it is centred at A and passes through B and C), giving arc-count 2/3. The limit d → 0 collapses the fork to a point and is a limit, not an occupiable position.

The June paper called this a theorem. Given Definition 2.1 it is a direct reading of the six coordinates in §3, and it is more honest to say so.

**What the Crux does not force.** The June paper's Theorem 5.1 concluded that a fourth centre D off the plane is a necessary consequence. The argument had five steps, and step 4 ("a fourth centre D off-plane is required") does not follow from steps 1–3: the planar construction is complete without D, the six points exist in the plane, and nothing in two dimensions asks for a fourth circle. The missing premise is a wish for a point of arc-count 3, and that is a choice.

**Assumption 2.3 (the lift).** A fourth centre is admitted that is equidistant, at distance s, from A, B and C \[assumed\].

**Proposition 2.4.** Under Assumption 2.3 the fourth centre is one of two points, D = (s/2, s/(2√3), +s√(2/3)) and its mirror Z = (s/2, s/(2√3), −s√(2/3)), and ABCD is a regular tetrahedron of edge s \[derived\]. The two apexes are s√(8/3) = 1.633 s apart, exactly twice the apex height. Neither is preferred by the geometry; choosing D rather than Z is a choice of orientation. That choice is the only handedness freedom in the whole chain: the construction is mirror-symmetric, so no preferred hand of the BC helix can be derived from Assumption 1.1, and every plausible source of ambiguity (which side D sits on, relabelling A, B, C, reversing vertex order, which vertex is dropped first) flips the helix hand by the same amount, matching the sign of the labelled tetrahedron's orientation \[derived; computed in the project record, not re-run here\].

The pair D, Z matters again in §4, where the same length appears as the Boerdijk–Coxeter connector.

## 3. The hexagram and the medial triangle

The three circles meet in six points forming a hexagram of two inverted triangles, side s and side 2s, sharing a centroid; it is a hexagram but not a regular one \[derived, corrected from the June paper\].

Pairwise subtraction of the circle equations gives the six points: A = (0, 0), B = (s, 0), C = (s/2, s√3/2) (Type 1, the vertices) and P\_AB = (s/2, −s√3/2), P\_AC = (−s/2, s√3/2), P\_BC = (3s/2, s√3/2) (Type 2, external) \[derived\].

With G = (s/2, s√3/6) the centroid of ABC, every Type 1 point is at distance s/√3 from G and every Type 2 point at 2s/√3. The ratio is exactly 2 \[derived\]. A regular hexagram has all six points on one circle, so the June paper's phrase "regular hexagram" was wrong by its own distances (4.4) and (4.5). The correct statement is that ABC is the medial triangle of the outer triangle P\_AB P\_AC P\_BC: A, B and C are the midpoints of its sides, and the outer triangle is the anticomplementary triangle of the inner one \[derived\].

| Property | Type 1 (A, B, C) | Type 2 (P\_AB, P\_AC, P\_BC) |
| --- | --- | --- |
| Arc-count | 2/3 | 2/3 |
| Fork angle | tends to 2π/3, never closes | π/3 exactly |
| Distance from G | s/√3 | 2s/√3 |

**Question 3.1 (open).** Two classes with identical arc-count behave oppositely at the fork. The arc-count alone does not predict this divergence, and no explanation is offered here \[open\].

## 4. The tetrahedron: arms, medians and the connector

The fork arms are edges of the tetrahedron, while its centre and the Boerdijk–Coxeter connector lie on medians, so lengths along the two must not be mixed in one parameter \[derived, checked\].

For the regular tetrahedron ABCD of edge s:

| Quantity | Value | In units of s |
| --- | --- | --- |
| Apex height h | s√(2/3) | 0.8165 |
| Centroid G\_tet = (A+B+C+D)/4, height above ABC | h/4 | 0.2041 |
| Inradius (centroid to a face) | s/(2√6) | 0.2041 |
| Circumradius (centroid to a vertex) | s√6/4 | 0.6124 |
| Edge inclination from the base plane | arctan√2 | 54.74° |
| Angle between a median and each edge at its vertex | arccos√(2/3) | 35.26° |

The inradius equals h/4 because the centroid divides each median 3:1 \[derived\].

**Arms versus medians.** A fork arm runs along an edge (A→B, A→C, A→D). A median runs from a vertex to the centroid of the opposite face. They are different lines, meeting at 35.26°. G\_tet lies on all four medians and on no arm, as the June paper's null result N6 already recorded.

**The connector is a median length.** In the Boerdijk–Coxeter chain (§7) the distance between vertex n and vertex n+4 is s√(8/3) \[derived, checked\]. I find that v\_{n+4} − v\_n makes an angle of 35.26° with each of the three edges at v\_n, which places it along the median, and its length is twice the apex height. Equivalently v\_{n+4} is the reflection of v\_n through the opposite face, since the tetrahedron on the next four vertices shares that face and has only two points at distance s from all three of its vertices. So the connector has the same length as the distance between the two apexes D and Z of §2 (both are 2h) \[derived, checked\].

The June paper stated that the fork arm, extended to this distance, reaches the next apex. That is wrong: the arm points along an edge and the next apex lies along a median.

**Consequence for the parameter table.** The June paper listed d = s√6/4, s√(2/3) and s√(8/3) as values of the fork parameter d at which structures appear. The fork parameter is a distance along an arm; these three are lengths along medians (circumradius, height, twice the height). They remain correct lengths but are not thresholds of d, and the fork law is not to be evaluated at them. (Evaluating it anyway at d = s√(8/3) gives 120° − 109.47° = 10.53°, which uses the tetrahedral angle, but that is a formal coincidence of the formula and no meaning is claimed.) The threshold structure of d is therefore smaller than the June paper stated: d = 0 (the Crux), d = s (the tetrahedron), d = s√3 (closure) \[derived\].

## 5. The four-ball body

Lifting the three circles to four unit-radius balls (radius s) centred on A, B, C, D gives, as their common intersection, the Reuleaux tetrahedron, a convex body of volume 0.4222 s³ that is not of constant width \[derived, computed\]. This is a classical object \[cited\]; it is not the Meissner body, which is the constant-width relative \[cited\].

Let B be the intersection of the four balls and U their union.

**Volume and size.**

| Quantity | Value | Label |
| --- | --- | --- |
| Volume of B | (3√2 − 49π + 162·arctan√2)/12 · s³ = 0.4222 s³ | closed form recalled \[cited\]; agrees with sampling \[computed\] |
| Volume of the flat tetrahedron | s³/(6√2) = 0.1179 s³ | \[derived\] |
| Ratio B to flat tetrahedron | 3.58 | \[derived\] |
| Radius of the equal-volume sphere | 0.4654 s | \[computed\] |
| Centroid to nearest surface | 1 − √6/4 = 0.3876 s | \[derived\] |
| Centroid to vertex | √6/4 = 0.6124 s | \[derived\] |

**Shape.** The surface of B is four spherical faces meeting along six circular edges at four vertices. At each edge the interior dihedral angle is 120°. Each vertex is bounded by three planes meeting pairwise at 120°, so its tangent cone subtends 3·(2π/3) − π = π steradians \[derived\]. The bulge of each spherical face past the flat tetrahedron face is 1 − √(2/3) = 0.1835 s at the face centre \[derived\]. This is the skin of §6.

**Not constant width.** The width of B in a direction is the distance between its two supporting planes perpendicular to it. Scanning directions, I find a minimum of 1.0000 s (vertex to the opposite spherical face), a maximum of 1.0249 s (between the midpoints of opposite edges) and a mean of 1.0066 s \[computed\]. The width therefore varies by 2.5%. A working plot of the lift made while preparing this paper was first captioned as if the body had constant width; that was an error, caught by this scan, and no statement of constant width appears here. A sphere of diameter s matches the minimum width only.

**The membrane, three definitions.** The June paper's §5.3 gave "inner body radius ≈ 0.46 s, outer shell radius ≈ 1.37 s, thickness ≈ 0.91 s" without defining them. The project record (4 October) identifies 0.46 s and 1.37 s as mean radii over the lumpy four-cap surface. That is a different average from the equal-volume radii, which are 0.465 s for B and 1.387 s for U (sampled union volume about 11.18 s³) \[computed\]. Neither is an error, but the June paper did not say which it meant. The "thickness" is only the difference of the two radii and is not a physical thickness. The membrane defined as "inside some but not all four balls" is the region U minus B, of volume about 10.76 s³, roughly 25 times the body itself. Other natural readings are the inradius 0.388 s and the circumradius of U, 1 + √6/4 = 1.612 s \[derived\]. Which of these, if any, is the membrane is a declaration the author has not made (§11). The June paper's question of whether the membrane is a physical field stays \[open\].

## 6. Three nested gaps

The construction contains three gaps, each defined by a single exact length, and they get smaller as the dimension rises: 0.2887 s, 0.2041 s, 0.1835 s \[derived\]. Only their sizes are claimed here; what they are gaps in is the subject of §11.

**Definitions.** Take a regular simplex of edge s in dimension n (n = 2 the triangle ABC, n = 3 the tetrahedron ABCD) and the intersection of unit balls centred on its vertices.

1. *Gap 1, the hollow of ABC.* The largest disc that fits inside the flat triangle. Its radius is the inradius, s/(2√3) = 0.2887 s.
2. *Gap 2, the hollow made by the lift.* The largest sphere that fits inside the flat tetrahedron, radius s/(2√6) = 0.2041 s. It appears only when D is admitted (Assumption 2.3).
3. *Gap 3, the skin.* The distance from the centre of a flat face of the tetrahedron to the sphere surface of the four-ball body beyond it, 1 − √(2/3) = 0.1835 s (§5).

The 29 October role statement describes the skin as the flat-faced tetrahedron whose faces bulge 0.184 s. Gap 3 is that bulge: the author confirmed on 21 November 2026 that it is the skin of 0.1835 s and not a region beyond the sphere surface.

**Layers of the lifted body, outside in (22 November 2026).** The author re-read the gaps as radial layers of the four-ball body: the membrane (outer edge of the union of the four balls), the skin (the four-ball intersection) and the heart (the inscribed sphere, 0.2041 s), and stated that nothing in this part of the model is symmetrical, so each gap is direction-resolved. Distances from the body's centre, in units of s \[computed on rays, closed forms derived where given\]: toward a face, membrane edge 1.0206 (= 5h/4), skin 0.3876 (= 1 − 3h/4), heart 0.2041 (= h/4), with h = √(2/3); toward an edge, membrane edge 1.2196 and skin 0.5125; toward a vertex, membrane edge 1.6124 and skin 0.6124. Membrane edge → skin: 0.6330 (face; = 2h − 1, the D–Z separation minus one side), 0.7071 (edge, numerical), 1.0000 (vertex). Skin → heart: 0.1835 (face), 0.3084 (edge), 0.4083 (vertex). Toward a face, the skin→heart distance equals the bulge of Gap 3 exactly, since 1 − 3h/4 − h/4 = 1 − h \[derived\]; in the other directions it does not. Declared by the author on 22 November 2026: Gap 1 is the outer edge of the membrane to the skin; Gap 2 is the heart; Gap 3 is the skin to the skeleton, the straight-edged flat tetrahedron A, B, C, D (the sim's "arc skeleton"). Skin → skeleton, from the centre outward: toward a face 0.3876 − 0.2041 = 0.1835 (the Gap 3 bulge above); toward an edge 0.5124 − 0.3536 = (√3 − √2)/2 = 0.1589 \[derived\]; toward a vertex 0, since the vertices of skin and skeleton coincide \[derived\]. Gap 2 (provisional, my reading of the author's 29 October wording "a gap between ABC" and the role heart = A, B, C, not yet confirmed): the void spanned by the points A, B, C in their own plane, 1/(2√3) = 0.2887 s from the triangle's centre to an edge and 1/√3 = 0.5774 s to the points themselves, so it is direction-resolved like the others \[derived\]. On this reading 0.2041 s is not a gap: it is where the skeleton's flat faces sit, the inner boundary of Gap 3. The earlier hollow-based Gap 1 and Gap 2 above predate this ordering and are superseded where they conflict \[open\].

**General formulas.** For the regular n-simplex of edge s,

```latex
r_n = \frac{s}{\sqrt{2n(n+1)}}, \qquad \sigma_n = s\left(1-\sqrt{\frac{n+1}{2n}}\right)
```

where r\_n is the inradius (the hollow) and σ\_n is the bulge of a ball face past the flat facet (the skin). Both follow from the simplex height √((n+1)/(2n)) s and the fact that the centroid divides it in ratio 1 : n \[derived, checked at n = 2 and 3\].

| n | Simplex | Hollow r\_n (s) | Skin σ\_n (s) |
| --- | --- | --- | --- |
| 1 | segment | 0.5000 | 0.0000 |
| 2 | triangle ABC | 0.2887 | 0.1340 |
| 3 | tetrahedron ABCD | 0.2041 | 0.1835 |
| ∞ | limit | 0 | 1 − 1/√2 = 0.2929 |

The skin of the triangle (0.1340 s) is the bulge of a Reuleaux arc past its chord, which is the 2D counterpart of Gap 3.

**What follows, and what does not.**

- The hollow falls with dimension and the skin grows with it. At n = 3 the hollow (0.2041 s) is still larger than the skin (0.1835 s); by n = 4 they have crossed (hollow 0.1581 s, skin 0.2094 s) \[derived\]. The three gaps are ordered by size only in the sequence 1, 2, 3 above, not as a general trend.
- The ratio of the first two gaps is r\_2 / r\_3 = √2 exactly, a special case of r\_n / r\_{n+1} = √((n+2)/n) \[derived\].
- The ratio r\_3 / σ\_3 = 1.112 is not a recognised constant and no significance is claimed for it. Any proposal to match a gap to a physical quantity falls under the declaration rule of §0.
- The decrease 0.2887, 0.2041, 0.1835 has three points and is an observation, not evidence.

The figure below shows all three gaps in one view \[derived\].

&#91;image: Figure 1. The three gaps: hollow of ABC (left), hollow of ABCD (centre), skin bulge (right), in units of s\]

*Figure 1. Left: hollow of the flat triangle ABC (gold disc, radius 0.2887 s) inside the Reuleaux triangle. Centre and right: a section of the four-ball body through edge CD and the midpoint M of edge AB, showing the inscribed sphere of the tetrahedron (0.2041 s) and the skin bulge past the flat face (0.1835 s). Blue = real body, red dashed = flat triangle or tetrahedron.* \[derived\]

## 7. The Boerdijk–Coxeter helix

Chaining regular tetrahedra face to face with every edge equal to s gives a helix with screw angle arccos(−2/3) = 131.81°, rise s/√10 and radius 3s√3/10 per step, and that helix provably never closes in flat space \[derived, checked\].

**Derivation (corrected).** Place vertex n at v\_n = (R cos nθ, R sin nθ, nH). The distance between v\_n and v\_{n+k} satisfies |v\_n − v\_{n+k}|² = 2R²(1 − cos kθ) + k²H². The six edges of each tetrahedron fall into three types, k = 1, 2, 3. Setting all three equal to s² gives three equations for the three unknowns R, H, θ. The June paper's §6.1 quoted only two (k = 1 and 3) and called the result unique; two equations cannot fix three unknowns, and the k = 2 equation is needed. The solution is

```latex
\cos\theta = -\tfrac{2}{3}, \qquad R^2 = \tfrac{27}{100}s^2, \qquad H^2 = \tfrac{1}{10}s^2
```

and substitution returns s² for all three types (5/3· 0.54 + 0.1, 10/9· 0.54 + 0.4, 5/27· 0.54 + 0.9, each 1) \[derived, checked\]. The screw angle has the closed form arccos(−2/3) = 2·arctan√5 = 131.81° \[derived\]. The identity π − 2·arctan√2 that appeared in an early draft is false (it equals 70.53°), as the June paper's N9 records.

**The gradient does not drive the helix.** The June paper said the fork gradient at d = s drives the helical twist. The derivation above does not use it, and the June paper's N4 reported that a twist taken from the gradient gave the wrong inter-layer edge (0.860 s; that figure used the uncorrected gradient and is not recomputed here). I withdraw the sentence: the fork and the helix share the tetrahedron, not a derivation \[derived\].

**The helix never closes in flat space (now proven).** The June paper called the irrationality of arccos(−2/3)/2π "almost certain" with no proof. It is a theorem. Write z = e^{iθ} = (−2 + i√5)/3. Then 3z + 2 = i√5, so 9z² + 12z + 9 = 0, that is 3z² + 4z + 3 = 0. This is the minimal polynomial of z, since it is irreducible over the rationals (discriminant −20), and its leading coefficient is 3, so z is not an algebraic integer. Every root of unity is an algebraic integer, so z is not a root of unity and θ/π is irrational \[derived\]. This is the same conclusion as Niven's theorem on rational values of cosine at rational multiples of π \[cited\]. The helix therefore never repeats in R³, which is the 3D Crux.

**Torsion is not writhe.** The June paper defined Wr = H·θ/ℓ = 33.71° per tetrahedron, with ℓ = √(R²θ² + H²) the arc length of one step, and treated it as the writhe in the Călugăreanu–White–Fuller relation Lk = Tw + Wr. Numerically that quantity is the integral of the torsion over one step, τ·ℓ with τ = Hθ/ℓ², and it equals 0.5883 rad = 33.71° \[derived, checked\]. Torsion is a local property of the curve; writhe is a global one and, for an open curve, depends on how the curve is closed. For an ideal helix with pitch angle α (here tan α = H/(Rθ) so α = 14.82°), the standard Fuller expression gives (1 − sin α) turns per turn, about 98° per tetrahedron, with the closure convention assumed and the axis straight \[computed\]. I do not claim that value as a result; I record that the June figure was the wrong quantity.

**The stacking series is an assumption.** The June paper's total ΔT = 2·Wr = 67.42° and T\_eff = arccos(−2/3)·(1 + 2H/ℓ) = 199.23° are the arithmetic of a geometric series whose ratio 1/2 ("curvature halves at each level") was stated, not derived. The arithmetic reproduces (131.81° + 67.42° = 199.23°), but because the quantity summed is torsion and the ratio is assumed, these are relabelled \[assumed\]. The hexagonal bundle of helices has a C₆ cross-section, and the June paper's remark that it is a BC helix "at scale 2s" is not supported: a BC helix has three strands and C₃ symmetry \[derived\].

## 8. Closure in S³

The 30-step ring on the 3-sphere has been built from the raw 600-cell, and it overturns the June paper's trefoil: the spine is an unknot, winding (1,11), and the three rails form a T(3,3) torus link \[computed, checked: rebuilt from scratch for this draft\].

**Construction.** The 120 vertices were taken as unit quaternions, and 720 edges and 600 tetrahedral cells were verified (every face shared by exactly two cells). A BC ring was traced from the raw cell adjacency by face propagation. It closed after exactly 30 steps on 30 distinct vertices, reproducing the known 20 rings of 30 \[cited, reproduced\]. The rigid rotation taking vertex n to vertex n+1 (fit residual about 6 × 10⁻¹⁶, so an exact symmetry) is an element of SO(4) with rotation angles of exactly 12° and 132° per tetrahedron. Over 30 steps these give 360° and 3960°, that is 1 and 11 full turns \[computed\].

**Spine.** A curve winding once around one direction of a torus is an unknot whatever the other winding, so the spine (all 30 vertices, true edges) is an unknot \[derived from the computed (1,11)\].

**Rails.** Take every third vertex. The rotation Q³ has both angles equal to 36° (isoclinic), so each rail closes after 10 steps with winding (1,1), an unknot. Pairwise linking numbers between the three rails are exactly ±1 (computed with a calculator first validated on a Hopf link and on unlinked circles, stable over six random projections), so the three rails are three parallel (1,1) curves, each pair linked once: the T(3,3) torus link \[computed\]. Re-run for this draft with a fresh construction of the 600-cell (120 vertices, 720 edges, 600 cells, 1200 faces, each face in exactly two cells), the ring closes at 30 steps on 30 distinct vertices with rotation angles 12° and 132° (fit residual 7 × 10⁻¹⁴) and an isoclinic 36° for Q³. The Gauss linking integral on geodesic arcs, projected stereographically from six random points, gives |Lk| = 1 for all three pairs every time (the sign follows the projection's orientation), and the same code returns 1 for a Hopf link and 0 for unlinked circles \[checked\].

**Independent checks (22 November 2026).** Two further tests were declared before running (four comparisons). (a) A different ring rule: the 120 vertices are the unit icosians, and a symmetry x → a·x·b with a of angle 72° and b of angle 60° has rotation angles 132° and 12°. All 480 ordered pairs give orbits of 30 distinct vertices, but only 120 of them are genuine BC rings (every four consecutive vertices a tetrahedral cell), 60 distinct vertex sets through one vertex; my stated prediction that every orbit is a ring failed. The face-propagation ring is one of these algebraic rings once based at a vertex of its own (the first run failed because it was not based at vertex 1; the fix was a post-hoc normalisation) \[checked\]. (b) A link calculation with no integral: each rail spans a 2-plane (singular values 2.236, 2.236, 0), so it is a great circle; the three are Clifford-parallel (identical distance 0.5257 for all pairs), and the pairwise determinants det\[a1,a2,b1,b2\] are all −0.2764, nonzero and of one sign. Hence each pair links ±1 with the same sign, giving T(3,3) \[checked\]. The Gauss integral's sign changes between projections, so sign agreement could not be compared directly; the magnitude agrees.

**Relation to the flat helix.** The S³ screw is exactly 132° (11 turns in 30 steps) against the flat screw 131.8103°, an offset of 0.190°. Register ladder: The continued fraction of θ\_BC/(2π/3) begins \[1; 10, 6, 4, 2, 2, 1, 1, 1, 1, …\] (60-digit computation), with convergents 1/1, 11/10, 67/61, 279/254. Their denominators 1, 10, 61, 254 are the step counts at which the screw comes closest to a whole number of 120° repeats, with residuals 11.810°, 1.897°, 0.429° and 0.180° \[computed, checked\]. Since 30 = 3 × 10, the 30-step closure is the first near-register (n = 10) tripled by the three-fold symmetry, and its 5.69° gap is 30 times the 0.190° per-step offset \[derived\]. The first six partial quotients agree with the project record. Its later terms (…, 2, 1, …) do not: at 60 and at 200 digits the expansion continues 1, 1, 1, 1, 16, 1, 2, 1, so the earlier note's later terms were in error \[checked\]. The ladder itself depends only on the first terms and is unaffected.

| Statement | Status |
| --- | --- |
| A 30-tetrahedron BC ring closes on S³ | \[cited, reproduced\] |
| The ring spine is the unknot, winding (1,11) | \[computed, checked\] |
| Each rail is an unknot, winding (1,1) | \[computed, checked\] |
| Any two rails link with Lk = ±1; all three form T(3,3) | \[computed, checked\] |
| The ring is the trefoil (2,3) (June paper) | \[null\] |
| The ring is T(3,11) (Substrate paper) | \[null\] |

The "3" that both earlier papers used is the residue-class grouping of the rendering, not a winding number of the generating rotation. The genuinely nontrivial structure is the linking between rails, not any single strand's self-knotting.

## 9. Computational probes (Lineage B, kept separate)

The probes below ask what a body of this shape does in a fluid or among its own kind. They test no claim of §§1–8 and do not support or refute a physical reading; they are recorded because their nulls matter as much as their hits \[computed\].

**9.1 Corner flow exponents.** For potential flow outside a convex edge of interior dihedral angle α, the velocity potential near the edge goes as r^λ with λ = π/(2π − α). At the 120° edge of the four-ball body λ = 3/4, so the speed scales as r^(−1/4) and is singular at the edge \[derived\]. A finite-element solution returned λ = 0.7502, consistent with this \[computed\]. At a vertex (solid angle π sr) the same method gives λ = 0.8414, a speed singularity of r^(−0.159) \[computed\]. The vertex is a weaker singularity than the edge, so edges are where a flow first fails to be smooth.

**9.2 Orientation, not size, in a Gross–Pitaevskii obstacle lab.** A split-step Fourier solver on a 64³ grid (spacing 0.5, time step 0.025, obstacle height V₀ = 10, with a strict plaquette-winding vortex detector) was used to find when a moving obstacle first sheds a vortex. Spheres matched to the body in volume, width and shadow area all had onsets of about 21.0 to 21.75 (the lab's units). The Reuleaux tetrahedron moving vertex-first had the earliest onset (14.75), a generic orientation 15.5, edge-first 17.5, and face-first the latest (25.5), later than any sphere \[computed\]. So the onset tracks shape and orientation, not volume or projected area. A coarse grid and one run per orientation limit this; the full table, the local Mach-number map and the pre-registration are in the project record (prereg\_size\_mach\_2026-11-15). Of seven pre-registered predictions, six passed and one failed.

A follow-up asked whether the density-fixed shell around the body reaches Mach 1 at a consistent speed. Ranks correlated (ρ = 0.875) but two of five predictions failed, so the shell Mach number is a correlate of onset, not a criterion for it \[computed\]. A third probe (a wake test) found that vortex rings shed behind the body carry its symmetry, but a raft-like arrangement was not observed (three passes, one letter-only pass, one fail).

**9.3 Hard-body packing.** Monte Carlo at constant pressure, bodies of hard shape without any other interaction:

| System | Result | Label |
| --- | --- | --- |
| 2D Reuleaux triangle, second virial coefficient | B₂/A = 2.1144 (numerical 2.1150; hard discs 2.0) | \[derived, checked\] |
| 3D four-ball body, second virial coefficient | B₂ = 1.919 ± 0.001 s³, B₂/V = 4.546 (hard spheres 4) | \[computed\] |
| 3D four-ball body, bond-order q₆ at high pressure | 0.34 to 0.44 (FCC reference 0.575, liquid or glass 0.3 to 0.4) | \[null\] |
| 2D, three-fold order parameter | cancels for alternating orientations, so the prediction failed | \[null\] |

In the 3D runs neither the body nor the sphere control crystallised in the run length, so no packing advantage is claimed. The simple constant-width formula for the second virial coefficient does not apply to this body (it is not constant width, §5), so the value above is a direct numerical integration.

**Process notes.** Two pre-registration documents were uploaded after some runs had begun, and several pilot runs were looked at early; both facts were disclosed at the time and the affected claims are marked as such in the project record.

## 10. Summary of results

Every result in Lineage A, with its status and its change from the June 2026 paper.

| Result | Exact form | Status | vs June paper |
| --- | --- | --- | --- |
| Fork angle law | θ(d) = 2π/3 − 2·arcsin(d/2s) | \[derived, checked\] | unchanged, shorter proof |
| Fork gradient at d = s | −2/(s√3) | \[derived, checked\] | corrected (factor 2) |
| Third-arm inclination | arctan√2 = 54.74° | \[derived\] | unchanged |
| Crux | arc-count 2/3 at all six points | \[derived\] | demoted from theorem to proposition |
| Lift to ABCD | available, not forced; apexes D and Z | \[assumed\] + \[derived\] | corrected |
| Six intersection points | 3 vertices + 3 external | \[derived\] | unchanged |
| Hexagram | two triangles, sides s and 2s, ratio 2:1, not regular | \[derived\] | corrected |
| Medial triangle | ABC is the medial triangle of the outer one | \[derived\] | unchanged |
| Tetrahedral centre | G\_tet at height h/4; circumradius s√6/4 | \[derived\] | unchanged; lies on medians |
| Connector | s√(8/3) = 2h = \|DZ\|, along a median | \[derived, checked\] | corrected (median, not arm) |
| Four-ball body | volume 0.4222 s³, widths 1.0000 to 1.0249 s | \[derived, computed\] | new; not constant width |
| Membrane radii | 0.465 s, 1.387 s (equal-volume), definitions stated | \[computed\] | clarified (mean vs equal-volume); thickness withdrawn |
| Gap 1, hollow of ABC | s/(2√3) = 0.2887 s | \[derived\] | new |
| Gap 2, hollow of ABCD | s/(2√6) = 0.2041 s | \[derived\] | new |
| Gap 3, skin | s(1 − √(2/3)) = 0.1835 s | \[derived\] | new |
| Gap ratio | r₂/r₃ = √2 | \[derived\] | new |
| General simplex formulas | r\_n = s/√(2n(n+1)); σ\_n = s(1 − √((n+1)/(2n))) | \[derived, checked n = 2, 3\] | new |
| BC helix parameters | cosθ = −2/3; H = s/√10; R = 3s√3/10 | \[derived, checked\] | three equations, not two |
| BC screw angle | arccos(−2/3) = 2·arctan√5 = 131.81° | \[derived\] | unchanged |
| Helix never closes in R³ | θ/π irrational | \[derived\] | upgraded from "almost certain" |
| Quantity called writhe | total torsion per step, 33.71° | \[derived, checked\] | relabelled |
| Stacking total 67.42°, 199.23° | geometric series with assumed ratio 1/2 | \[assumed\] | relabelled |
| 30-tetrahedron ring on S³ | closes | \[cited\] | reproduced from the 600-cell |
| Spine and rail knot types | spine unknot (1,11); rails T(3,3) | \[computed\] | corrected: not the trefoil |
| Register ladder | denominators 1, 10, 61, 254; residuals 11.810°, 1.897°, 0.429°, 0.180° | \[computed, checked\] | new; project record's later quotients corrected |
| Chirality of the BC helix | one free bit, equal to the D versus Z choice; not derivable from Assumption 1.1 | \[derived\] | new |

## 11. Open questions and declarations still required

The geometry above is fixed; what it means physically is not, and four declarations by the author gate any further test.

**Declarations needed before any comparison with a measured quantity.**

1. *Which single length is the extent being asked about.* Candidates computed here, all in units of s: vertex to centroid 0.612; vertex to the opposite face centre 0.8165; vertex to the far surface 1.0; centroid to the face surface 0.388; the skin bulge 0.1835; the hollows 0.2887 and 0.2041; and the densest overlap core of the many-body picture. None is chosen.
2. *Which skin.* For the geometry, Gap 3 is declared to be the 0.1835 s bulge past a flat face (§6). For the physical role, the record still holds two other readings of "skin": the sphere casing the author has called the membrane, and the tension between the rails of the helix bundle. They are different objects, and which one the physical role uses is not yet declared.
3. *What the membrane quantitatively is.* §5 gives three definitions. The role statement that the membrane is electromagnetic, read as leakage from the strong field, has no quantitative content yet \[speculative\].
4. *What the squeeze variable is.* The author's proposed mechanism, a sonoluminescence-like release inside the three-dimensional body when it is squeezed past a threshold, with light projected from vertex C and a link to the D–Z lift, is a physical hypothesis \[speculative; proposed by the author\]. It needs a defined variable, a threshold and a tolerance before it can be tested.

The pre-registration rule applies to all four: roles and numbers are declared first, and every comparison attempted is counted.

**Geometric questions.**

- Which premise, if any, forces the fourth centre (§2)? \[open\]
- Why do the Type 1 and Type 2 intersection classes behave oppositely (Question 3.1)? \[open\]
- Does the stacking ratio 1/2 have a derivation, and what is the writhe of a bundle of BC helices (§7)? \[open\]
- The unknot (1,11) and T(3,3) result reproduced under a fresh script (§8); it was then confirmed by an algebraic icosian ring rule and a determinant linking calculation, with one stated prediction failing as written (§8) \[checked\]. Open: whether the 60 ring orbits are all equivalent under 600-cell symmetry.
- Closed on 21 November 2026: Gap 3 is the skin, 0.1835 s, and not a region beyond the sphere surface \[closed\].

  Confirm Gap 2, the heart, as the ABC void (0.2887 s to an edge, 0.5774 s to the points) \[open\]. The earlier §6 gap definitions and the abstract still use the hollow-based Gap 1 and Gap 2 and need rewriting once it is declared \[open\].
- Is the shape and orientation dependence of the onset in §9.2 robust at finer grids, and does it survive in a medium with different compressibility? \[open\]

## Appendix A. Derivations of the new items

**A1. Simplex heights, hollows and skins.** For the regular n-simplex of edge 1 the height from a vertex to the opposite facet is h\_n = √((n+1)/(2n)), and the centroid divides it in ratio 1 : n, so the inradius is r\_n = h\_n/(n+1) = 1/√(2n(n+1)). The unit ball centred on the vertex opposite a facet reaches distance 1 from that vertex, while the facet is at distance h\_n, so the ball bulges past the facet by σ\_n = 1 − h\_n. For n = 2 these give 0.2887 and 0.1340; for n = 3, 0.2041 and 0.1835. The ratio r\_n/r\_{n+1} = √((n+2)/n) gives √2 at n = 2.

**A2. The connector.** The tetrahedron on vertices v\_{n+1}, v\_{n+2}, v\_{n+3}, v\_{n+4} shares the face (v\_{n+1}, v\_{n+2}, v\_{n+3}) with the one before it. Exactly two points lie at distance s from all three vertices of that face, namely v\_n and its reflection through the face plane. Hence v\_{n+4} is that reflection, and |v\_n − v\_{n+4}| is twice the distance from v\_n to the face, 2h = s√(8/3). The reflection lies along the line through v\_n perpendicular to the face, which is the median.

**A3. Torsion of one step.** For the helix (R cosφ, R sinφ, cφ) with c = H/θ, the speed is √(R² + c²) per radian and the torsion is τ = c/(R² + c²). Over one step (φ from 0 to θ) the integral of the torsion is cθ/√(R² + c²) = H/√(R² + c²) = Hθ/ℓ. With R = 0.5196 s, c = 0.1378 s, H = 0.3162 s this is 0.5883 rad = 33.71°, the June paper's value.

**A4. Volumes and widths.** Volumes of B and U were estimated from 6 × 10⁶ uniform points in a box (fixed seed), which gave 0.4213 s³ for B (closed form 0.4222) and about 11.18 s³ for U. Widths were obtained from the exact support function of B (candidate points: the four vertices, the points on each spherical face along the direction, and points on the six edge circles) as width(u) = h(u) + h(−u), scanned over a dense set of directions.

## Appendix B. Corrections and null results

| ID | June 2026 statement | Correction | Section |
| --- | --- | --- | --- |
| C1 | Gradient at d = s is −1/(s√3) | −2/(s√3) | 1 |
| C2 | Wr = Hθ/ℓ is the writhe | It is the total torsion per step | 7 |
| C3 | Irrationality of arccos(−2/3)/2π is almost certain, no proof | Proven (non-integer root of unity argument) | 7 |
| C4 | Fork arm extended reaches the next apex; G\_tet and s√(8/3) are values of d | Both lie on medians; not thresholds of d | 4 |
| C5 | The six points form a regular hexagram | Not regular; distances s/√3 and 2s/√3 | 3 |
| C6 | Membrane 0.46 s, 1.37 s, thickness 0.91 s | Radii were surface means; equal-volume radii 0.465 s and 1.387 s given; thickness withdrawn | 5 |
| L1 | Lift is necessary (Theorem 5.1) | The lift is an assumption (2.3) | 2 |
| L2 | Two equations determine the helix uniquely | Three are needed | 7 |
| L3 | Closure is the trefoil, 2 and 3 forced | Wrong: spine is the unknot (1,11); rails form T(3,3) | 8 |
| L4 | The C₆ bundle is a BC helix at scale 2s | Unsupported; BC helix is C₃ | 7 |
| L5 | "Never drawn in 150 years" | Removed; the four-ball body is a classical object | 5 |

Null results N1–N3, N5, N7–N9 of the June paper stand unchanged. N4 used the uncorrected gradient and is not recomputed. N6 is now a result in its own right (§4).

New nulls from this work:

- **N10.** A plot of the lift was first labelled constant width. The width scan shows 1.0000 to 1.0249 s \[null; corrected\].
- **N11.** Generalised Descartes recursion for 3D sphere packing (k′ = Σk − k with curvature-centre analogue) is correct for the first generation of gap spheres (inner 0.2247 r, outer 2.2247 r) but produces overlapping spheres from the second generation, because a 3D interstice is not bounded by four spheres only. No tetrahedral Apollonian packing is claimed \[null\].
- **N12.** Neither the four-ball body nor the sphere control crystallised in 3D hard-body Monte Carlo (§9.3) \[null\].
- **N13.** The 2D three-fold order parameter cancels for alternating orientations \[null\].

## Appendix C. Reproduction

All numbers marked \[checked\] or \[computed\] were produced by short scripts in the project workspace, and the lab, Monte Carlo and pre-registration records are in the project: claude/prereg\_size\_mach\_2026-11-15, claude/prereg\_hard\_body\_mc\_2026-11-16, claude/prereg\_rt\_packing\_2026-11-18, claude/prereg\_sonic\_shell\_2026-11-16, claude/prereg\_wake\_2026-11-16, and the interactive lab claude/superfluid\_edge\_lab.html. The checks of §§1, 4, 5 and 7 are one script that evaluates the fork law and its gradient, the four-ball volumes and radii, the BC helix edges, connector angles, torsion and the irrationality test (the orbit of z under repeated multiplication never returns closer than 4.8 × 10⁻⁴ to 1 within 2000 steps, consistent with the proof). The 600-cell reconstruction, ring rotation angles and linking numbers of §8 come from a second script, run on 21 November 2026, that builds the 120 vertices as unit quaternions with no input from the earlier work.

## References

Cited from memory and not re-fetched for this draft; page numbers and years should be confirmed before submission.

- Boerdijk, A. H. (1952). Some remarks concerning close-packing of equal spheres. Philips Research Reports 7, 303–313.
- Călugăreanu, G. (1961). Sur les classes d'isotopie des nœuds tridimensionnels et leurs invariants. Czechoslovak Mathematical Journal 11, 588–625.
- Coxeter, H. S. M. (1974). Regular Complex Polytopes. Cambridge University Press.
- Fuller, F. B. (1978). Decomposition of the linking number of a closed ribbon. Proceedings of the National Academy of Sciences 75(8), 3557–3561.
- Kawohl, B. and Weber, C. (2011). Meissner's mysterious bodies. The Mathematical Intelligencer 33(3), 94–101.
- Meissner, E. (1911). Über Körper konstanter Breite. Vierteljahrsschrift der Naturforschenden Gesellschaft in Zürich 56, 42–50.
- Niven, I. (1956). Irrational Numbers. Carus Mathematical Monographs 11, Mathematical Association of America.
- Peterson, C., Turner, C. and Furner, T. (2026). The three-armed fork: a generative parameter for planar, spatial and topological structure from the Reuleaux construction. June 2026. Superseded by the present paper.
- Reuleaux, F. (1876). Theoretische Kinematik: Grundzüge einer Theorie des Maschinenwesens. Vieweg, Braunschweig.
- Sadoc, J. F. and Mosseri, R. (1999). Geometrical Frustration. Cambridge University Press.
- White, J. H. (1969). Self-linking and the Gauss integral in higher dimensions. American Journal of Mathematics 91(3), 693–728.
- Yaglom, I. M. and Boltyanskii, V. G. (1961). Convex Figures. Holt, Rinehart and Winston.
