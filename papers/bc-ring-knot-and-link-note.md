# Knot and link structure of the Boerdijk–Coxeter ring in the 600-cell

Oct 16, 2026 · @The User

## Claim

The Boerdijk–Coxeter (BC) ring of 30 tetrahedra in the 600-cell has an unknotted spine, and its three vertex rails form a 3-component link that looks like the torus link T(3,3). I checked this numerically and would like a topologist to confirm or correct it.

1. **Spine.** The closed 30-vertex edge path, as a curve on S³, winds (1, 11) on the Clifford torus. A (1, q) torus curve is an unknot, so the spine is an unknot. It is not a trefoil and not T(3,11).
2. **Each rail.** The 10 vertices with index n ≡ r (mod 3) form a closed 600-cell edge loop that winds (1, 1). Each rail alone is an unknot.
3. **Pairs of rails.** Any two rails have linking number of absolute value 1.
4. **All three rails.** They form a 3-component link with every pairwise linking number equal to the same value, with the crossing count and linking matrix of T(3,3) up to mirror image.

Status: items 1 and 2 rest on exact winding numbers plus a SnapPy knot-group check. Items 3 and 4 rest on a Gauss-integral computation and a SnapPy identification. None of this is a written proof.

## Setup and conventions

The objects are polygons of geodesic arcs on the unit 3-sphere, built from the 600-cell.

- **600-cell.** 120 unit vertices: the 8 permutations of (±1, 0, 0, 0), the 16 points (±½, ±½, ±½, ±½), and the 96 even permutations of (φ/2, ½, 1/(2φ), 0) with all sign choices. Edges join vertices at distance 1/φ. The script confirms 720 edges, degree 12, 600 tetrahedral cells, and 1200 faces each lying in exactly 2 cells.
- **BC ring.** Start from an ordered cell (v1, v2, v3, v4). The next vertex is the fifth vertex of the other cell that shares the face (v2, v3, v4). Slide the window and repeat. For all 24 orderings of one cell the ring closes after 30 vertices.
- **Spine.** The 30 ring vertices in order, joined by consecutive 600-cell edges (geodesic arcs).
- **Rails.** Rail r holds the ring vertices with index n ≡ r (mod 3), r = 0, 1, 2: 10 vertices each, joined by 600-cell edges.
- **Linking sign.** Orientation follows ring order. The sign of a linking number depends on the choice of S³ orientation and stereographic pole, so only the absolute value and the agreement among the three pairs are claimed.
- **Projection.** For Gauss integrals and SnapPy, curves are stereographically projected from a random pole with margin 0.15 from every curve. The Gauss integrals use 6 poles; the SnapPy identification uses the first generic projection found.

## Computation and results

The ring is an orbit of one rigid rotation Q of R⁴. A Procrustes fit of the one-step map has residual 1.1e-15, det Q = 1, and Q³⁰ = I. Q rotates two orthogonal planes:

| Plane | Step per vertex | Torus radius | Turn over 30 steps | Turns |
| --- | --- | --- | --- | --- |
| A | 12° | 0.947274 | 360° | 1 |
| B | 132° | 0.320426 | 3960° | 11 |

So the spine lies on a torus with radii 0.947274 and 0.320426 and has winding (1, 11). Cubing Q gives steps of 36° and 396° ≡ 36°, an isoclinic rotation. Each rail is therefore a (1, 1) curve, and the three rails are the three orbits of Q³.

- **Combinatorics.** There are 240 distinct BC rings as sets of 30 tetrahedra. An exact-cover search finds that 20 of them partition all 600 cells.
- **Edges.** All three rails and the spine are closed paths of 600-cell edges.
- **Linking by Gauss integral.** The integral gives −1.0000 for a Hopf link and 0.0000 for unlinked circles. Over 6 random stereographic poles, Lk(rail 0, rail 1), Lk(0, 2) and Lk(1, 2) each came out at exactly −1.0000 (min = max to four decimals).
- **SnapPy, spine.** 10 crossings simplify to 0, and the knot group has 1 generator and 0 relators, which is the unknot group.
- **SnapPy, single rails.** The random projection of each rail has no crossings, so each is trivially an unknot. No knot-group computation was run for them.
- **SnapPy, pairs.** Each pair has 2 crossings after simplification and linking matrix \[\[0, −1\], \[−1, 0\]\].
- **SnapPy, all three.** 8 crossings simplify to 6, with linking matrix \[\[0, −1, −1\], \[−1, 0, −1\], \[−1, −1, 0\]\]. The reference T(3,3), the closure of (σ₁σ₂)³, has 6 crossings and linking matrix \[\[0, 1, 1\], \[1, 0, 1\], \[1, 1, 0\]\]. The two agree up to mirror image.

Only crossing count and linking matrix were compared with T(3,3). That is consistent with the identification but does not prove it.

## How to reproduce

Save the script as `bc_ring_check.py`, then run `pip install numpy snappy` and `python3 bc_ring_check.py`. It takes about 3 seconds and uses a fixed random seed. Without SnapPy it still runs parts A, B and the Gauss integrals, and skips the independent identification.

```python
#!/usr/bin/env python3
"""Knot and link structure of the Boerdijk-Coxeter (BC) ring in the 600-cell.

Self-contained check. Requires numpy. Part C also uses SnapPy/spherogram
(pip install snappy) and is skipped if that is not installed.

  A. Build the 600-cell from scratch and verify its combinatorics.
  B. Trace BC rings with the sliding-window rule, fit the rigid rotation that
     advances the ring by one step, and read off its winding numbers.
  C. Linking numbers (Gauss integral, validated on a Hopf link) and an
     independent identification of the curves with SnapPy.
Run:  python3 bc_ring_check.py
"""
import itertools
import numpy as np

PHI = (1 + 5 ** 0.5) / 2
rng = np.random.default_rng(12345)


# ----------------------------------------------------------------- A. 600-cell
def parity_even(p):
    return sum(p[i] > p[j] for i in range(4) for j in range(i + 1, 4)) % 2 == 0


def build_vertices():
    pts = {}
    def add(v):
        pts[tuple(round(float(x), 9) + 0.0 for x in v)] = np.array(v, float)
    for i in range(4):
        for s in (1, -1):
            v = [0, 0, 0, 0]; v[i] = s; add(v)
    for s in itertools.product((.5, -.5), repeat=4):
        add(s)
    base = [PHI / 2, .5, 1 / (2 * PHI), 0]
    for p in itertools.permutations(range(4)):
        if not parity_even(p):
            continue
        for sg in itertools.product((1, -1), repeat=4):
            add([sg[k] * base[p[k]] for k in range(4)])
    return np.array(list(pts.values()))


V = build_vertices()
n = len(V)
D = np.linalg.norm(V[:, None] - V[None], axis=2)
EDGE = 1 / PHI
adj = (abs(D - EDGE) < 1e-9)
nb = [set(np.nonzero(adj[i])[0]) for i in range(n)]
cells = set()
for i in range(n):
    for j in nb[i]:
        if j <= i: continue
        for k in nb[i] & nb[j]:
            if k <= j: continue
            for l in nb[i] & nb[j] & nb[k]:
                if l > k: cells.add((i, j, k, l))
face_cells = {}
for c in cells:
    for f in itertools.combinations(c, 3):
        face_cells.setdefault(frozenset(f), []).append(frozenset(c))
print("A. 600-cell")
print("   vertices %d, edges %d, vertex degree %s, cells %d, faces %d, faces in exactly 2 cells: %s" % (
    n, int(adj.sum() // 2), sorted({len(x) for x in nb}), len(cells), len(face_cells),
    all(len(v) == 2 for v in face_cells.values())))


# ------------------------------------------------------------ B. BC ring trace
def trace(window):
    cur = tuple(window); seq = list(cur); start = cur
    while True:
        face = frozenset(cur[1:])
        other = [c for c in face_cells[face] if c != frozenset(cur)][0]
        new = next(iter(other - face))
        cur = cur[1:] + (new,); seq.append(new)
        if cur == start: return seq[:-4]
        if len(seq) > 400: raise RuntimeError("no closure")


first = sorted(cells)[0]
lengths = {len(trace(p)) for p in itertools.permutations(first)}
print("B. BC ring (sliding-window rule)")
print("   closure length over all 24 orderings of one cell:", sorted(lengths))
def ring_cells(r):
    return frozenset(frozenset(r[(i + k) % len(r)] for k in range(4)) for i in range(len(r)))
all_rings = {}
for c in cells:
    for p in itertools.permutations(c):
        r = trace(p)
        all_rings[ring_cells(r)] = frozenset(r)
sets = sorted(all_rings, key=lambda s: sorted(map(sorted, s)))
cid = {c: i for i, c in enumerate(sorted(map(frozenset, cells), key=sorted))}
masks = [sum(1 << cid[c] for c in s) for s in sets]
FULL = (1 << len(cells)) - 1
def cover(left, chosen):
    if left == 0: return chosen
    low = left & -left
    for m in masks:
        if m & low and m & ~left == 0:
            out = cover(left & ~m, chosen + [m])
            if out: return out
    return None
part = cover(FULL, [])
print("   distinct BC rings (as sets of 30 tetrahedra): %d; partition of all %d cells into %s disjoint rings: %s" % (
    len(sets), len(cells), len(part) if part else "-", bool(part)))

ring = trace(first)
P = V[ring]
Y = np.roll(P, -1, axis=0)
U, S, Vt = np.linalg.svd(P.T @ Y)
Q = (U @ Vt).T                                  # y = Q x
res = np.linalg.norm(P @ Q.T - Y)
print("   Procrustes fit of one-step rotation: residual %.1e, det Q = %.6f, Q^30 = I: %s" % (
    res, np.linalg.det(Q), np.allclose(np.linalg.matrix_power(Q, 30), np.eye(4))))
ev, W = np.linalg.eig(Q)
planes = []
for k in range(4):
    a = np.degrees(np.angle(ev[k]))
    if a > 1e-6: planes.append((a, W[:, k] / np.linalg.norm(W[:, k])))
planes.sort()
def winding(seq, w):
    ph = np.angle(np.array([np.vdot(w, V[i]) for i in seq]))
    d = np.diff(np.append(ph, ph[0]))
    d = (d + np.pi) % (2 * np.pi) - np.pi
    return np.degrees(d.sum())
for a, w in planes:
    r = np.sqrt(2) * abs(np.vdot(w, V[ring[0]]))
    print("   plane with step %.4f deg: radius %.6f, total turn over the 30-ring %.1f deg = %.0f turns" % (
        a, r, winding(ring, w), winding(ring, w) / 360))
sub = [ring[r::3] for r in range(3)]
for r in range(3):
    print("   rail %d (vertices n = %d mod 3, %d vertices): turns per plane %s" % (
        r, r, len(sub[r]), [round(float(winding(sub[r], w)) / 360, 3) for _, w in planes]))
print("   all 3 rails are closed 600-cell edge-loops:", all(
    adj[sub[r][i], sub[r][(i + 1) % 10]] for r in range(3) for i in range(10)))
print("   spine edges are 600-cell edges:", all(adj[ring[i], ring[(i + 1) % 30]] for i in range(30)))


# ------------------------------------------------------------ C. links, knots
def arc(u, v, m):
    a = np.arccos(np.clip(u @ v, -1, 1)); t = np.arange(m) / m
    return (np.sin((1 - t)[:, None] * a) * u + np.sin(t[:, None] * a) * v) / np.sin(a)

def loop(seq, m):
    return np.vstack([arc(V[seq[i]], V[seq[(i + 1) % len(seq)]], m) for i in range(len(seq))])

def stereo(X, e, B):
    return ((X - np.outer(X @ e, e)) @ B) / (1 - X @ e)[:, None]

def random_pole(curves, margin=0.15):
    while True:
        M = np.linalg.qr(rng.normal(size=(4, 4)))[0]
        e, B = M[:, 0], M[:, 1:]
        if all((1 - X @ e).min() > margin for X in curves): return e, B

def gauss(A, B):
    dA = np.roll(A, -1, 0) - A; dB = np.roll(B, -1, 0) - B
    rA = A + dA / 2; rB = B + dB / 2
    d = rA[:, None] - rB[None]
    num = np.einsum('ijk,ijk->ij', d, np.cross(dA[:, None], dB[None]))
    return (num / np.linalg.norm(d, axis=2) ** 3).sum() / (4 * np.pi)

t = np.linspace(0, 2 * np.pi, 600, endpoint=False)
c1 = np.c_[np.cos(t), np.sin(t), 0 * t]
print("C. linking numbers (Gauss integral)")
print("   validation: Hopf link %.4f, unlinked circles %.4f" % (
    gauss(c1, np.c_[1 + np.cos(t), 0 * t, np.sin(t)]), gauss(c1, np.c_[3 + np.cos(t), 0 * t, np.sin(t)])))
rails_S3 = [loop(sub[r], 60) for r in range(3)]
allc = rails_S3 + [loop(ring, 8)]
vals = {(0, 1): [], (0, 2): [], (1, 2): []}
for trial in range(6):
    e, B = random_pole(allc)
    pr = [stereo(X, e, B) for X in rails_S3]
    for (i, j) in vals: vals[(i, j)].append(gauss(pr[i], pr[j]))
for (i, j), v in vals.items():
    print("   Lk(rail %d, rail %d) over 6 random stereographic poles: min %.4f max %.4f" % (i, j, min(v), max(v)))

try:
    import spherogram
    import snappy  # noqa: F401  (needed for L.exterior())
except ImportError:
    spherogram = None
    print("   (SnapPy/spherogram not installed: skipping the independent identification)")

def planar_pd(curves3d):
    """Planar diagram of closed polylines (list of (m,3) arrays), projected on xy, height z."""
    segs = []
    for c, P3 in enumerate(curves3d):
        m = len(P3)
        for i in range(m): segs.append((c, i, P3[i], P3[(i + 1) % m]))
    p0 = np.array([s[2] for s in segs]); p1 = np.array([s[3] for s in segs])
    r = (p1 - p0)[:, :2]
    cr = lambda a, b: a[..., 0] * b[..., 1] - a[..., 1] * b[..., 0]
    q = p0[None, :, :2] - p0[:, None, :2]
    den = cr(r[:, None], r[None])
    with np.errstate(divide='ignore', invalid='ignore'):
        tt = cr(q, r[None]) / den      # parameter along segment i
        uu = cr(q, r[:, None]) / den   # parameter along segment j
    comp = np.array([s[0] for s in segs]); idx = np.array([s[1] for s in segs])
    msz = np.array([len(curves3d[s[0]]) for s in segs])
    N = len(segs)
    ii, jj = np.nonzero(np.triu(np.ones((N, N), bool), 1) & (abs(den) > 1e-12) &
                        (tt > -1e-6) & (tt < 1 + 1e-6) & (uu > -1e-6) & (uu < 1 + 1e-6))
    cross = []
    for i, j in zip(ii, jj):
        if comp[i] == comp[j]:
            d = abs(idx[i] - idx[j])
            if d == 1 or d == msz[i] - 1: continue
        ti, uj = tt[i, j], uu[i, j]
        if min(ti, 1 - ti, uj, 1 - uj) < 1e-6: return None     # degenerate projection
        zi = p0[i, 2] + ti * (p1[i, 2] - p0[i, 2]); zj = p0[j, 2] + uj * (p1[j, 2] - p0[j, 2])
        cross.append((i, ti, j, uj, zi < zj))                  # True: i is the under strand
    if not cross: return []
    passes = {}
    for k, (i, ti, j, uj, iu) in enumerate(cross):
        passes.setdefault(comp[i], []).append((idx[i] + ti, k, 'u' if iu else 'o'))
        passes.setdefault(comp[j], []).append((idx[j] + uj, k, 'o' if iu else 'u'))
    lab = {}; base = 0
    for c in sorted(passes):
        lst = sorted(passes[c]); m = len(lst)
        for pos, (_, k, role) in enumerate(lst):
            lab[(k, role)] = (base + pos, base + (pos + 1) % m)   # (incoming, outgoing)
        base += m
    pd = []
    for k, (i, ti, j, uj, iu) in enumerate(cross):
        u, o = (i, j) if iu else (j, i)
        du = (p1[u] - p0[u])[:2]; do = (p1[o] - p0[o])[:2]
        iu_, ou_ = lab[(k, 'u')]; io_, oo_ = lab[(k, 'o')]
        pd.append([iu_, io_, ou_, oo_] if cr(du, do) > 0 else [iu_, oo_, ou_, io_])
    return pd

def identify(curves_S3, label):
    for attempt in range(8):
        e, B = random_pole(curves_S3)
        P3 = [stereo(X, e, B) for X in curves_S3]
        R = np.linalg.qr(rng.normal(size=(3, 3)))[0]
        pd = planar_pd([X @ R for X in P3])
        if pd is not None: break
    else:
        print("   %s: no generic projection found" % label); return
    if not pd:
        print("   %s: projection has no crossings (trivial)" % label); return
    L = spherogram.Link(pd); n0 = len(L.crossings); nc = len(L.link_components); L.simplify('global')
    out = "   %s: %d component(s), %d crossings -> %d after simplification" % (label, nc, n0, len(L.crossings))
    if nc > 1:
        out += ", linking matrix %s" % (L.linking_matrix(),)
    else:
        G = L.exterior().fundamental_group()
        out += ", knot group: %d generator(s), %d relator(s)" % (G.num_generators(), len(G.relators()))
    print(out)

if spherogram:
    print("   independent identification with SnapPy/spherogram (planar diagram from a random generic projection)")
    identify([loop(ring, 8)], "spine (all 30 vertices)")
    for r in range(3): identify([loop(sub[r], 14)], "rail %d alone" % r)
    for (i, j) in [(0, 1), (0, 2), (1, 2)]: identify([loop(sub[i], 14), loop(sub[j], 14)], "rails %d and %d" % (i, j))
    identify([loop(sub[r], 14) for r in range(3)], "all three rails")
    ref = spherogram.ClosedBraid([1, 2] * 3)
    ref.simplify('global')
    print("   reference T(3,3) = closure of (s1 s2)^3: %d components, %d crossings, linking matrix %s" % (
        len(ref.link_components), len(ref.crossings), ref.linking_matrix()))
```

Expected output of the last full run, after the label fix above (the lines in part C may differ slightly in wording if you edit the script):

```text
A. 600-cell
   vertices 120, edges 720, vertex degree [12], cells 600, faces 1200, faces in exactly 2 cells: True
B. BC ring (sliding-window rule)
   closure length over all 24 orderings of one cell: [30]
   distinct BC rings (as sets of 30 tetrahedra): 240; partition of all 600 cells into 20 disjoint rings: True
   Procrustes fit of one-step rotation: residual 1.1e-15, det Q = 1.000000, Q^30 = I: True
   plane with step 12.0000 deg: radius 0.947274, total turn over the 30-ring 360.0 deg = 1 turns
   plane with step 132.0000 deg: radius 0.320426, total turn over the 30-ring 3960.0 deg = 11 turns
   all 3 rails are closed 600-cell edge-loops: True
   spine edges are 600-cell edges: True
C. linking numbers (Gauss integral)
   validation: Hopf link -1.0000, unlinked circles 0.0000
   Lk(rail i, rail j) over 6 random stereographic poles: min -1.0000 max -1.0000   (each pair)
   spine (all 30 vertices): 1 component(s), 10 crossings -> 0 after simplification, knot group: 1 generator(s), 0 relator(s)
   rails 0 and 1: 2 component(s), 2 crossings -> 2 after simplification, linking matrix [[0, -1], [-1, 0]]
   all three rails: 3 component(s), 8 crossings -> 6 after simplification, linking matrix [[0, -1, -1], [-1, 0, -1], [-1, -1, 0]]
   reference T(3,3) = closure of (s1 s2)^3: 3 components, 6 crossings, linking matrix [[0, 1, 1], [1, 0, 1], [1, 1, 0]]
```

The rail rows of part B (one per rail, each reading `turns per plane [1.0, 1.0]`) and the per-pair lines are abbreviated above.

## What I would like checked

The weakest step is the passage from a numerical picture to a statement about isotopy. In order of how much I would like a second opinion:

1. **Spine is a (1, 11) torus curve.** Is the PL geodesic polygon isotopic in S³ to the (1, 11) curve on the torus of radii 0.947274 and 0.320426? The orbit of a rotation lies exactly on that torus, but the polygon cuts chords between orbit points. I did not bound the margin that rules out a crossing change.
2. **Unknot from (1, q).** I use that a (1, q) curve on the standard torus bounds a disc, for every q. Please confirm the framing of the two generators: which one has winding 11 does not matter for the conclusion, but I want to be sure.
3. **Rails as (1, 1) curves.** The same isotopy question for the 10-gon rails, and that they are pairwise Hopf-linked (each rail is a fibre of the Hopf fibration, because Q³ is isoclinic). If so, Lk = ±1 is a theorem and the Gauss integral is only a check.
4. **T(3,3) identification.** Three Hopf fibres form T(3,3), and I compared only the crossing count (6) and linking matrix. A stronger comparison, such as link Floer homology, the Alexander polynomial, or SnapPy's `is_isometric_to`, has not been run.
5. **Mirror and orientation.** The Gauss integral and SnapPy both give −1 where my reference braid gives +1. I attribute this to orientation and diagram conventions, not geometry, and would like that confirmed.
6. **SnapPy diagrams.** The planar diagrams come from a random projection and my own over/under code. A bug there would be independent of the Gauss integral, which agrees, but an independent diagram builder would be better.

Where I am confident: the combinatorics (part A and the 20-ring partition) and the winding numbers are exact arithmetic on the vertex set. Everything about isotopy class is numerical evidence or a standard argument I have not written out.

## Prior work and what is not claimed

The objects here are classical. The Boerdijk–Coxeter helix (the tetrahelix, popularised by Fuller) is a long-known stacking of tetrahedra, and Coxeter described its closing as a ring of 30 tetrahedra in the 600-cell. The partition of the 600-cell into 20 such rings is also standard, and my script reproduces it.

I did not find the knot and link classification above in earlier literature. A literature search turning up nothing is not evidence that it is new; it may be known, or follow at once from the Hopf-fibration structure of the 600-cell. I would be glad to be pointed to a source.

Not claimed: any physical or structural interpretation of the ring, and any statement about other rings or other polytopes. The note covers the one ring traced from the first cell; I did not check the other 19 rings individually.
