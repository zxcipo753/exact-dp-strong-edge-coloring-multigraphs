# The correspondence Erdős–Nešetřil conjecture for large maximum degree: exact parity-sharp DP-strong edge coloring of loopless multigraphs

Qian Peng (corresponding author, [qianpeng@student.unimelb.edu.au](mailto:qianpeng@student.unimelb.edu.au)) and Peiwei Wu

December 13, 2026 · [Preprint](main.pdf) · [LaTeX source](main.tex) · [Citation](CITATION.cff) · [CC BY 4.0](LICENSE)

## Theorem 1

Set

$$
e_0=2^{-10^{166}},\quad \beta=e_0^{10},\quad z=\beta^2,\quad
\alpha=z^8,\quad \gamma=\alpha^{20},\quad
\Delta_0=\alpha^{-10000}=e_0^{-1600000}.
$$

For every integer $\Delta\ge\Delta_0$ and every finite loopless multigraph $G$ of maximum degree at most $\Delta$, every correspondence cover of $L(G)^2$ with at least $K$ local options per edge copy admits a proper coloring, where

$$
\chi_{\mathrm{DP}}(L(G)^2)\le K=\Delta^2+\lfloor\Delta/2\rfloor^2
\le\lfloor5\Delta^2/4\rfloor .
$$

Degrees count multiplicities. Two distinct edge copies conflict if they meet or some edge joins their endpoints. Each copy is a row of the simple conflict graph $L(G)^2$. Each conflict can carry an arbitrary matching of forbidden option pairs. There is no cycle-consistency assumption, additive error, graph-order condition or separate multiplicity cap. This includes simple graphs and implies the ordinary and list bounds.

The earlier [list multigraph theorem](https://doi.org/10.5281/zenodo.25129811) gave a correspondence extension when the restricted matchings could be completed to bijections with identity transport on all simple cycles of $L(G)^2$ of length at most

$$
4\cdot10^{122}\lceil\log_2(2\Delta^2)\rceil+1 .
$$

Theorem 1 removes that hypothesis. The argument builds on the [ordinary simple-graph result](https://doi.org/10.5281/zenodo.25125693), the [simple-graph list result](https://doi.org/10.5281/zenodo.25127746), the [ordinary multigraph result](https://doi.org/10.5281/zenodo.25128587) and the isolated marks used in [Wu and Peng’s work on list edge coloring and hypergraph matchings](https://doi.org/10.5281/zenodo.25122068).

### Sharpness

Replace each vertex of a five-cycle by an independent part and each cycle edge by a complete bipartite link. All rows conflict pairwise. Identity matchings already require $K$ options.

| Degree | Cyclic part sizes | Number of rows |
| --- | --- | --- |
| $2a$ | $(a,a,a,a,a)$ | $5a^2$ |
| $2a+1$ | $(a,a,a+1,a+1,a)$ | $5a^2+4a+1$ |

For odd degree this saves exactly $a$ over $\lfloor5\Delta^2/4\rfloor$. Adding a disjoint bundle of $\Delta$ parallel copies gives equality with parallel edges in either parity. In the odd case join a vertex of the first part to a new vertex, then join that vertex to another new vertex by $\Delta-1$ parallel copies to obtain a connected nonsimple example.

## Proof guide

- **Sections 1–3.** If each nearly complete set of rows has a reciprocal weight gap, sample possible changes of a partial coloring at both ends. Delete moves whose new choices conflict across different ends. The dominator tree gives an entering path and a return cycle whose only common vertex has two nonadjacent predecessors.
- **Sections 4–5.** High reciprocal weight forces a five-part core. Adding a small number of joins controls unlinked red pairs at prescribed endpoints. A two-moment estimate on weighted position counts uses the six integer columns and a separate signed calculation for failed linkages.
- **Sections 6–7.** Enlarge the core, fix any coloring of the exterior and keep one ordinary copy per occupied link pair. Across a missing link, two nonconflicting rows with few triangle discrepancies can align their prohibitions at almost all ordinary rows. Frequent discrepancies at one row instead give compatible pairs of options that forbid the same slot there.
- **Sections 8–9.** Signed part-size deviations settle the last ordinary rows at the exact odd bound. A random order puts nonneighbors of every unmarked extra in each full dyadic block. A conditional loss estimate and a martingale tail bound preserve enough options for all these extras simultaneously.
- **Section 10.** For every odd $\Delta\ge5$ a simple graph and a full $K$-cover admit a partial coloring with one uncolored crossing edge. No option there is free or can be freed by uncoloring a single unfrozen neighbor. Rebuilding the core extends the very same fixed exterior.

## Reproducing the finite calculation

The standalone verifier [`verify_exact_dp_strong_en.py`](verify_exact_dp_strong_en.py) is 2,740,145 bytes. It uses only the Python 3 standard library, performs no file I/O or network access, and uses exact integer and rational arithmetic. The compressed integer payload is embedded in the program. The AST audit gave **0/0/0/0** for assertions, floating or complex literals, true division, and forbidden I/O, OS, random or floating-point imports or names, respectively.

~~~sh
python3 -W error -I -B verify_exact_dp_strong_en.py
python3 -O -W error -I -B verify_exact_dp_strong_en.py
~~~

The recorded runs produced byte-identical standard output (865 bytes, ending in `PASS` and a newline). Both took about 16 seconds and used less than 150 MiB of peak resident memory.

| Interpreter and flags | Peak RSS (bytes) | Approx. MiB |
| --- | ---: | ---: |
| `python3 -W error -I -B` | 126,926,848 | 121.05 |
| `python3 -O -W error -I -B` | 126,648,320 | 120.78 |

| SHA-256 input | Digest |
| --- | --- |
| Program (2,740,145 bytes) | `bd5eb39e7b46b05f0c4f9f91835619704859975d4b9c3fb063255b8c404e3490` |
| Decoded integer payload (6,412,487 bytes) | `370fed35f57c6c7dd52f6b2194acc0ec0632d111d62c62d691323efe42ee2240` |
| Standard output (865 bytes) | `7e720900641e93ccf822832ea861e79aaa54eb22382cd137fcb971fa458fd892` |

### Integer certificate

The proof uses the finite integer certificate in Section 5.3 and the additional failed-linkage calculation in Section 5.4. The 6 integer columns share 379,707 state classes. The data contain 12,789 degree rows, 4,151 square vectors in 153 groups, 627 lower and 680 upper interval rows, and 21 auxiliary polynomial rows.

| Target | Positive per column | Zero per column | Negative per column |
| --- | ---: | ---: | ---: |
| $H_1$ | 366,550 | 13,157 | 0 |
| $H_2$, columns 1–4 | 377,649 | 2,058 | 0 |
| $H_2$, column 5 | 377,629 | 2,078 | 0 |

All 8 defect classes have coefficients at least $10^{-8}$ of the column scale in every column. The extra failed-linkage table has 22 touched classes, 132 entries and 0 negative entries. Independent inverse enumeration of 30 marked shapes gives the same coefficients. The verifier rejects 56 named semantic negative controls for their specified reasons.

### Auxiliary finite checks

| Check | Count |
| --- | ---: |
| Signed size identities | 33,614 |
| Odd profiles | 200 |
| Exterior incidence profiles | 7,988 |
| Vertex covers of the five-cycle | 11 |
| Odd double-link extensions | 18 |
| Reachable five-vertex rooted digraphs | 46,592 |
| Disjoint-route pair checks | 61,248 |
| Complete twisted assignments | 24 |
| Blocked simultaneous pair savings | 441 |
| Triangle-option gauge tests | 8,704 (4,386 moved) |
| Sampled arcs | 1,676 kept / 1,044 deleted |
| Frozen exteriors with nontranslation matchings | 12 |
| Greedy histories for a protected row | 11,010 |
| Blocked first shifts with verified fresh extensions | 5 |

The 200 odd profiles cover one and three units at five degrees. Separate finite checks exercise the five-unit classification. Section 11 describes these and the other tests. The graph-theoretic, structural, probabilistic and asymptotic arguments are analytic. No formal verification of those arguments is claimed.

## Author contributions and use of AI

Qian Peng and Peiwei Wu conceived the research program, shaped the mathematical framework and proof strategy, and take responsibility for the content of the paper. An AI assistant (Antigravity) contributed to proof exploration, verification scripting, and manuscript drafting.
