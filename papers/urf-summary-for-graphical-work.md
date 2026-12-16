# URF summary for graphical work

Dec 12, 2026 · @The User

## What URF is

URF (the Three-Mode Substrate) is a body of geometry grown from one assumption: keep the three generating circles (radius s) of a Reuleaux triangle. Everything below is built from that, in order: the fork law, a forced lift to 3D, a Reuleaux tetrahedron (the "pod"), a Boerdijk–Coxeter (BC) helix of pods, and a packing of helices.

There are two document lineages and they stay separate.

- **Lineage A** is pure geometry: exact numbers, computed checks, no physics claims.
- **Lineage B** is Chris Peterson's speculative physical reading (the proton, a nuclear superfluid, pressure). It is his declaration, not derived from A.

Nothing flows from B into A. Authors: Chris Peterson, with Chris Turner and Timothy Furner. Units: s = 1 throughout unless stated.

## Ground rules for anyone drawing this

- Label every claim as derived, computed, stated, assumed, open or null. Do not upgrade one to another.
- Draw Lineage A shapes as exact geometry. If a picture uses Lineage B (proton, pressure, colours meaning charge), caption it "speculative reading".
- Do not say the structure is a proton, the strong force, or a heart. "Looks like a heart" is resemblance only.
- Do not say the BC spine is a trefoil or T(3,11). It is an unknot; the three rails form a T(3,3) link.
- Nothing is ever zero except as an observer's description of one instant. Draw singular points as limits, not as states.
- Do not tune numbers to match a target. Misses are recorded as nulls.
- Mirror ambiguity is one bit only (up/down in the 3D lift). Pick a handedness and keep it fixed.

## Lineage A geometry (derived or computed)

| Item | Value |
| --- | --- |
| Fork opening angle | θ(d) = 2π/3 − 2·arcsin(d/2s); 120° is the unreachable limit at d = 0 |
| Real body bulge past flat tetrahedron | 0.184 s at each face centre |
| Cap geometry | centroid-to-vertex √6/4 = 0.612; outer 1.612; inner 0.388; thickness √6/2 |
| Pod | base triangle ABC, apexes D and Z at height √(2/3) = 0.8165 above and below; body = ball(A)∩ball(B)∩ball(C)∩(ball(D)∪ball(Z)), unit radius |
| Chord through base centroid | 0.915–1.000 in plane; 0.915–1.633 in 3D (D–Z axis 2√(2/3)) |
| BC helix screw per tetrahedron | 131.81° = arccos(−2/3) |
| Rise per tetrahedron | 1/√10 = 0.3162 |
| Rail radius | 3√3/10 = 0.5196 |
| Spine (inner path) radius | √2/10 = 0.1414; ratio spine/rail = √6/9 = 0.272 |
| Pitch per turn | 0.8635 |
| Register ladder | 1, 10, 61 with closure errors 11.81°, 1.897°, 0.429° (mod 120°) |
| Closure at 30 tetrahedra | exact only on S³ (600-cell); flat helix is 5.69° off |
| Topology | spine is the unknot, winding (1,11); each rail an unknot; any two rails Hopf-linked (±1); three rails T(3,3) |
| Void of one isolated unit | 19% with solid balls, on the skin, three openings 120° apart; 12% interior with a membrane shell |
| Seven units at hex spacing 2R = 1.039 | central void 19% → 0.0% (the join) |
| Gap at each vertex | π sr; four bodies close 4π |
| Surviving points after corner removal | 15 (4 centres, 6 arc midpoints, 4 face centres, 1 centroid) |
| Self-similarity | √6/9 contraction; centroid is the unique fixed point |
| Reuleaux polygons | odd n only; fork angle 360°/n (120°, 72°, 51.43°, 40°, …) |

## Visual vocabulary

**Shapes.** Reuleaux triangle (three arcs, each centred on the opposite vertex); Reuleaux tetrahedron (the pod, a lumpy four-cap body with three-fold symmetry about the D–Z axis); a BC helix of 16 pods (three rails twisting around a thin spine); seven helices packed on a hexagonal grid at spacing 1.039.

**Proportions to keep.** Rail radius 0.5196, spine radius 0.1414, rise 0.3162 per step, twist 131.81° per step. Pod apex height 0.8165. Bulge 0.184. Unit ball radius 1 around each helix vertex.

**Layers of the density field** (unit balls on the 16 helix vertices; count = how many balls cover a point):

| Layer | Rule (single helix) | Sim colour | Shape |
| --- | --- | --- | --- |
| Skin | count ≥ 2 | purple #7b5ea7 | open surface, three openings |
| Mid | count ≥ 4 | red #e0654f | open surface |
| Core ("heart") | count ≥ 6 | yellow #f5d76e | closed, three-lobed, volume 0.42, max radius from axis 0.512 |

In the seven-helix packing, skin ≥ 2 still holds, mid is about ≥ 4, but the core needs about ≥ 8 (not a single fixed count).

**Skeleton colours.** Rails 0xe0654f, 0x5fb892, 0x5a8ad0; spine 0xc060a0. Bodies drawn as translucent spheres, 0x6a78c0.

**Style Chris prefers.** Space Grotesk and JetBrains Mono, amber and teal accents, always-live animation, single self-contained HTML file, Three.js, marching cubes for iso-surfaces. Hyper-realistic physical look is welcome when labelled as illustration.

## Lineage B physical reading (speculative)

These are Chris's declarations. None is derived from Lineage A.

- Length scale s = 0.8414 fm (proton charge radius); k = ħc/s = 234.5 MeV; one unit of pressure k/s³ = 393.7 MeV/fm³ = 6.31×10³⁴ Pa.
- The three-lobed core (heart) carries the mass; its lobe-tip radius is 0.512 s.
- The medium is a nuclear superfluid. Roles: A = +, B = −, C = neutral, D combines all three, Z is D's mirror.
- Layer signs of pressure: heart +, skin −, membrane 0 (the membrane is electromagnetic, no pressure). Skin outer edge at 0.696 s (heart edge + 0.184 s). Skin pressure is stronger at lobe tips.
- Pressure law (from the dynamical-phase note): P(d)/k = \[1/√(1−d²/4)\] / \[½ d² sinθ(d)\]. It diverges at d → 0 and d → √3 because the area element goes to zero; an area floor ε (0.0339 or 0.0200) keeps it finite. Soft point at d = 1.2003 s, |P|/k = 2.403. Read as a radial profile (r = d).
- A second pod state at L = √2 s is read as "the same proton under pressure"; rest state L = 1 is an assumption, not confirmed.
- Inward push comes from neighbouring pods, acting at the heart edge.
- John Sefton's 3:4:2 bar model is his, not derived here.

## Results and nulls to date

The physical reading has not matched the measured proton. Do not draw it as if it had.

| Test | Outcome |
| --- | --- |
| Central pressure vs measured \~10³⁵ Pa (Burkert et al. 2018) | clean chain gives 5.6×10³⁵ to 9.45×10³⁵ Pa, 5.6× to 9.5× too high; only the superseded d = 1 reading passed, weakly |
| Pressure sign change vs \~0.6 fm (measured spread 0.33–0.6 fm) | model gives 0.27–0.43 fm; 7 comparisons, none in the primary band |
| Layered profile (heart +, skin −) | one smooth sign change, qualitatively like the data; position and size miss |
| Area floor | soft point shifts −0.003 to −0.005; one interior minimum; ε is a free parameter |
| Heart squeeze (twist changed) | definition-driven, inconclusive; core threshold does not scale cleanly |
| Density field rebuild | skin ≥ 2, mid ≥ 4, core ≥ 6 reproduce the sim layers on a single helix; packed core needs ≥ 8 |
| Energy-law hunt | no target hit; no fixed second-state number or fixed scale |
| BC spine knot | trefoil and T(3,11) claims falsified; spine is the unknot |
| Frustration-engine closure at 30 | false; 0.8605 is the centroid-path ratio relabelled |
| SPARC rotation curves (175 disks) | median χ²/dof 1.22, mixed 2.12 against a baryonic slot; RAR check pending |
| abc conjecture | no link to this work |

## Open decisions and graphical projects

**Open.** How the core threshold scales with twist; leakage, tension carrier, warp and bar drive are undeclared; ε is free; rest state L = 1 unconfirmed; which region pushes inward; Void/join in n = 5 and 7 Reuleaux polygons not computed; reverse ray trace (16.9% void, three windows) not characterised.

**Good things to draw or animate:**

1. The fork sweeping from 120° down as d grows, with the Crux (unreachable 120°) marked.
2. Pod construction: three balls plus apex balls D and Z, with the 0.184 bulge highlighted.
3. BC helix growing pod by pod, three rails and the thin spine, in a fixed handedness.
4. Nested core, mid and skin iso-surfaces with the three-lobed heart and three skin openings.
5. Seven-helix packing with the 19% void closing to 0%.
6. Radial pressure profile P(r) with its single sign change, plotted against the measured band, with the misses visible.
7. Register ladder 1, 10, 61 as closure-error dials.

Keep every picture labelled derived (Lineage A) or speculative (Lineage B).
