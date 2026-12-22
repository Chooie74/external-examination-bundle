# The Support-Two Classification: the Step 22 Theorem, and a Separate Open Problem

*A standalone note assembled from the programme's own record, Dec 21, 2026.
Documentary assembly only: every statement below is taken from the cited
record documents, with file and section given throughout. Nothing here is
new mathematics, and no proof step has been reconstructed beyond what the
cited documents themselves state.*

**Status (Mark's qualification, Dec 21, 2026): this note is filed as an
internal theorem statement and proof roadmap — not as an independently
verified or fully self-contained proof. Section 3 maps the recorded proof
components and points to their sources; components the record does not
contain in summarisable form (notably the F = 2 rank assembly, Addenda
55–110) are mapped, not reproduced. The theorem's verification rests on
the record's own audit chain (auditor-confirmed, referee-cleared), not on
any check performed by this note.*

---

## 1. The theorem

What began as the **corrected conjecture of Step 22** (step22-post.md §B,
Nov 14, 2026) is now a theorem: the classification was closed
unconditionally for all d ≥ 5 in **Addendum 114** (addendum114-post.md,
Nov 18, 2026), whose §1 states the completed result. The Step 22 statement,
verbatim:

> **Conjecture (corrected).** For all d ≥ 5 and all non-family (S₁, S₂):
> (i) free ≤ 2, except at the even-d shadow pair (d+1, d−1) and the two
> d = 8 pairs (11, 7), (9, 5), where free = 3; (ii) when free ≤ 2,
> rank(Cmat) = free, hence dim V = 0; (iii) hence a nonzero-defect
> two-term certificate exists only at d = 8, at the two named pairs (at
> the shadow pair dim V = 1 but the defect vanishes by Lemma B; at family
> pairs the solution is the family).
> — step22-post.md §B

The completed theorem (Addendum 114 §1, restated in the notation of §2
below; F is the same count as Step 22's "free"):

> Fix d ≥ 5; blocks, block pairs, and certificates as in Addendum 112
> §§0–1. For every block pair {S₁, S₂}:
>
> (i) **Non-family pairs** (d ∉ {S₁, S₂}): F ≤ 3, with F = 3 only at the
> even-d shadow pairs {d−1, d+1} and at d = 8 for {11, 7} and {9, 5};
> rank(Cmat) = F at every pair with F ≤ 2 (so V = 0); at the shadow pair
> dim V = 1 with the defect vanishing identically on V; at the two d = 8
> pairs dim V = 1 with the defect nonzero on V ∖ {0} — the only genuine
> two-term certificates (output pairs (s₁, s₂) = (8, 4) and (6, 2), both
> κ = −1); every other non-family pair has V = 0.
>
> (ii) **Family pairs** {S, d}: ker M(S, d) = span{r_d} for every S ≠ d;
> dim V = 1, the kernel vector being the one-term family cycle sitting in
> block d; no two-term certificate touches block d.
>
> (iii) **One-term:** the unique one-term certificate, up to scale, is the
> family cycle r_d at s = d − 3.
>
> In short: a support-two certificate exists iff it is the family one-term
> certificate, or (d = 8) one of the two exceptional two-term
> certificates; the shadow configuration is kernel-present but
> defect-blind. The classification is complete, with no remaining
> obligation.
> — addendum114-post.md §1

Scope boundary, as recorded: this closes the finite-dimensional
support-two classification. It does not establish any Vey/GVH connection,
and no support-three work is implied (addendum114-post.md §4).

---

## 2. Definitions

All definitions are as in the record: step20-uniform-theorem.md §0
(notation of Steps 18–19), step21-audit.md §B.2 (the component
reduction), and addendum112-post.md §0 (the final terminology).

**Monomials and cycles.** Fix an integer d ≥ 5. The monomials are
m_a = q^a p^{d−a}, a ∈ [0, d]. A **cycle** is a formal sum
r = Σ ρ_{a,b} m_a ∧ m_b (a < b) satisfying, per index sum S = a + b, the
cycle equation Σ_{a+b=S} ρ_{a,b}(a − b) = 0 (step20-uniform-theorem.md §0).

**Blocks and block pairs.** A **block** is an index sum S ∈ [3, 2d−3];
its vertices are the pairs {a, b}, a < b, a + b = S. A **block pair** is
an unordered pair {S₁, S₂} of distinct blocks. A block pair is a **family
pair** if d ∈ {S₁, S₂}, and **non-family** otherwise (standing
terminology since Step 21; addendum112-post.md §0). The number of pairs
in block S is n(S) = ⌈S/2⌉ − max(0, S − d) (step20-uniform-theorem.md §3).

**The shadow pair.** At even d, the pair (S₁, S₂) = (d+1, d−1) is the
**shadow pair**: it is the unique non-family pair where counting alone
forces a solution space of dimension ≥ 1, since n(d+1) + n(d−1) = d
exceeds the d − 1 equations of the system (step20-uniform-theorem.md §3).
At odd d no non-family pair has this excess.

**Corrections, the matrix M, and the solution space V.** A correction is
a degree-(−4) map C with C(m_i) = Σ_{j=0}^{d−4} c_{i,j} q^j p^{d−4−j};
δC(r) denotes its induced action on a cycle. All vanishing statements
are in the rank-test sense: δC(r) = 0 for *every* correction C
(addendum112-post.md §0). For a block pair, M = M(S₁, S₂) is the
endpoint+cycle matrix (the system of endpoint rows, one per
i ∈ [2, d−2], together with the two block cycle equations), and
**V = ker M** (addendum112-post.md §0). By Lemma A (§3.1 below), the
existence question for two-term certificates at an output pair reduces
to this system on the two defect blocks.

**Free components and Cmat.** Every endpoint row contains at most two
nonzeros, and every variable lies in at most two endpoint rows, so the
endpoint subsystem is the weighted incidence system of a graph of
maximum degree ≤ 2: every component is a path or a cycle. Propagating
ratios along a component either kills it (a pin, or an inconsistent
cycle) or leaves exactly one free scalar, with all variable values
explicit rational multiples of it. A component that survives is a **free
component**; **free(d, S₁, S₂)** (written F in the later record) is the
number of surviving components. Writing the two cycle equations in
these scalars gives the 2 × free matrix **Cmat**, and

  dim V = free − rank(Cmat).

(step21-audit.md §B.2, where the structure statement is labelled PROVED
by inspection of the row formula; addendum112-post.md §0 for the final
form.)

**The defect.** Λ₃(m_a ∧ m_b) is the single monomial
q^{a+b−3} p^{2d−a−b−3} with coefficient P3(a, b), the P³
falling-factorial sum; hence for u_s = q^s p^{2d−6−s}, the coefficient
[u_s]Λ₃(r) sees only the block a + b = s + 3. The **defect** of a cycle
r on block S is D(r) = [u_{S−3}]Λ₃(r) (step20-uniform-theorem.md §0;
addendum112-post.md §0).

**Two-term certificate.** At a distinct output pair (s₁, s₂), s₁ > s₂:
cycles r¹, r² on blocks S_k = s_k + 3 and weights λ₁λ₂ ≠ 0 with
δC(λ₁r¹ + λ₂r₂) = 0 for all C and λ₁D(r¹) + λ₂D(r²) ≠ 0. Equivalently,
in the gauged form of Lemma A: a kernel vector (x, z) ∈ V at (S₁, S₂)
with both block components nonzero and defect combination
D₁(x) − D₂(z) ≠ 0; a kernel vector supported on one block alone is a
one-term phenomenon, not a two-term certificate (addendum112-post.md
§1). In the ungauged equations the proportionality constant is
κ = −λ₂/λ₁ ≠ 0 (step20-uniform-theorem.md §0).

---

## 3. The proof, as recorded

The proof is an assembly. Addendum 114 §2 lists the dependencies
explicitly ("all frozen, discharged, or referee-cleared"); Addendum 112
§2 gives the cell-by-cell assembly for the rank half, and §4 the
inherited lemmas with their hypotheses. What follows is that
architecture, component by component, summarised only as far as the
cited documents state it. Two standing cautions from the record itself:
no proof in the chain uses a census as an ingredient — the companion
scripts are exact-rational corroboration over finite ranges
(addendum114-post.md §3) — and the Step 19 d = 15 degeneracy-count
discrepancy is unrepaired census bookkeeping that touches nothing in
the theorem (addendum114-post.md §3).

### 3.1 Lemma A — reduction to the defect blocks (Step 20 §2)

**Statement.** If a two-term certificate exists at a distinct output
pair (s₁, s₂), then one exists with r¹ supported on the single block
S₁ = s₁ + 3 and r² on S₂ = s₂ + 3, with the same (s₁, s₂, κ) and the
same defects.

**Proof as recorded.** Group the row equations by S′ = t₂ + i: at each
column, row 1 uses a pair of block S′ + Δ of r¹ and row 2 the matching
pair of block S′ of r², so the full system is the direct sum over S′ of
the block-pair systems; the cycle condition also splits by index sum,
and [u_{s_k}]Λ₃ sees only block s_k + 3. Truncating r¹ to its block at
s₁ + 3 and r² to its block at s₂ + 3 changes nothing in the equations
at S′ = s₂ + 3, makes both sides 0 at every other S′, preserves the
cycle conditions, and leaves the defects unchanged
(step20-uniform-theorem.md §2, where the lemma is labelled PROVED).
A companion non-collapse statement (same section, from Step 18): at a
non-family pair a genuine certificate has both rows and both cycles
nonzero.

### 3.2 The structure theorem (Step 21 §B.2)

The endpoint subsystem is a weighted path/cycle incidence system
(§2 above): this is what collapses the (d − 1)-equation system to one
path propagation plus the 2 × free matrix Cmat, and gives
dim V = free − rank(Cmat) (step21-audit.md §B.2). In the final
framework this is discharged as D1/D2 (Addendum 111): D2 identifies M
with the matrix derived from the bracket, and D1 proves the component
structure and the dimension formula from D2's row structure; neither
uses a census as an ingredient (addendum112-post.md §4).

### 3.3 Lemma B — the shadow pair is defect-blind (Step 20 §3)

**Statement.** If a + b = d + 1 then P3(a, b) = P3(a − 1, b − 1).

**Proof as recorded.** In the falling-factorial sum for P3(a, b) with
b = d + 1 − a, the l-th term is
(−1)^l C(3,l) [a]_{3−l} [d−a]_l [d+1−a]_l [a−1]_{3−l}; for
P3(a−1, d−a) it is the same four factors in the other order
(step20-uniform-theorem.md §3, labelled "Lemma B (P3 shift identity,
PROVED)"; Addendum 114 §2 lists it as "Lemma B (Step 21)").

**Consequence.** Under the index shift a ↦ a − 1 from block d + 1 to
block d − 1, the defect functionals agree coefficient by coefficient,
so a shifted pair can never be a certificate, at any d
(step20-uniform-theorem.md §3).

### 3.4 The counting theorem P1 — free ≤ 2 outside the exceptions (Step 23)

**Statement.** For every block pair, the bound
F ≤ iso + Σ_k ⌊n_k/2⌋ (the Step 21/22 framework bound: a free
component's two ends are candidate vertices sharing a key; an isolated
candidate is a free singleton) satisfies: iso + Σ_k ⌊n_k/2⌋ ≤ 2, except
= 3 exactly at (i) (S₁, S₂) = (d+1, d−1) with d even, and (ii) (11, 7)
and (9, 5) at d = 8. Hence F ≤ 2 outside the even-d shadow pairs and
the two d = 8 pairs, for all d ≥ 5 (step23-p1-closure-post.md).

**Proof architecture as recorded.** A *candidate* is a vertex no slot
of which is pinned and at least one slot of which is dead-free (WINDOW
or GZERO_OWN, in the slot-type arithmetic of the post's SETUP).
**Lemma 1:** every candidate is a boundary pair (containing an element
of {0, 1, d−1, d}) or the root pair (ρ(S), S − ρ(S)),
ρ(S) = [S(d−4) + 2d] / [2(d−2)] — a vertex with no boundary element
that is not the root pair has G ≠ 0 at both slots, so both slots are
EDGE or PIN and it is not a candidate. **Lemma 2:** ρ(S) is integral
only for the degenerate S = d case and, when d ≡ 0 (mod 4), for
S = (d+2)/2 and S = (3d−2)/2, with the root pairs stated there; in
particular corner blocks (S = d ± 1) never carry a root pair, and an
isolated candidate is exactly a corner pair, so iso ≤ 2. The theorem
then splits: iso = 2 is the shadow shape (bound 3 iff d even);
iso = 0 reduces to excluding six path-end candidates, which forces
both root pairs end-capable, hence the single shape
{(d+2)/2, (3d−2)/2} with d ≡ 0 (mod 4), where one root pair's slot is
PIN_MISSING, so n ≤ 5; iso = 1 gives four configurations (corner value
× root block), two killed by a PIN_MISSING slot and the two survivors
(families α and β, both with Δ = d/2) having their second key equality
hold ⟺ d = 8, producing exactly (9, 5) and (11, 7)
(step23-p1-closure-post.md, Lemmas 1–2 and THEOREM). Addendum 112 §2(i)
restates the conclusion as F ≤ 3 with F = 3 only at the named
exceptions; Addendum 114 §2 records P1 as "frozen; referee pass
PROVED."

### 3.5 The rank half at F ≤ 2 — P4(i) and the Addenda 57–110 assembly

**Statement.** rank(Cmat) = F at every pair with F ≤ 2; equivalently
dim V = 0 (addendum112-post.md §2(ii); addendum114-post.md §1(i)).

**Assembly as recorded.** At F = 1 this is **P4(i)** (Addendum 56,
step23-p4ii-addendum56-post.md) via the per-component theorem
(Addendum 57 §3.2: every free path has both block sums ≠ 0; a free
singleton's column is a nonzero axis vector). At F = 2 the assembly is
by component-type cell, as mapped in addendum112-post.md §2: same-block
doubles excluded (Addendum 58); opposite-block singletons have
independent axis columns (ι-symmetric subcase also Addendum 85 §1);
the {S, P} cell by det Cmat = ± U_A(σ)·U_B(P) with U_A(σ) ≠ 0
(Addendum 108 §1) and Far(P) = U_B(P) ≠ 0 by the (Z)/(M) end-data
system and the five-family sign-split (Addenda 108–110); the
ι-symmetric {P, P} cell by the staircase classification (Lemma F′,
Addenda 87–88, 90); the strict {P, P} cells by the closed-form slope
Λ(e) and Lemma E separation at equal nv (Addenda 64–66), the (†)
criterion with B2-A/B2-B at nv ≥ 4 (Addenda 79, 81, 82), and the
both-fail/self-conjugate dichotomy with mixed-staircase closed forms
at unequal nv (Addenda 83, 94–106). Addendum 112 §4 lists the full
dependency set.

This component of the proof is spread across Addenda 55–110 and is
**not** reproduced here: the record's own map of it is
addendum112-post.md §2 (assembly) and §4 (dependencies), and any
summary shorter than that map would misrepresent it. Its audit status
as recorded: the Gemi cold read (Nov 17) returned PROVED WITH
RESERVATIONS on the assembled free = 2 classification, both
reservations discharged the same day, and Claude's cross-check was
AGREE WITH NOTES (addendum112-post.md §4); Addendum 114 §2 records
"the free = 2 assembly (Addenda 57–110 — cold read Nov 17 returned
PROVED WITH RESERVATIONS, both reservations discharged the same day)."

### 3.6 The shadow pair — P2, P3, and Lemma B

At the shadow pair (d even), Addendum 112 §2(iii) records: dim V = 1,
V is spanned by the shifted pairs, and the defect vanishes identically
on V — citing **P2** (shadow anatomy: F = 3 at all even-d shadow pairs,
path-order lemma) and **P3** (c(d) < 0; every shadow solution is a
shifted pair), both "complete/frozen" (addendum112-post.md §4), with
the defect-vanishing by Lemma B (§3.3). Step 22 §C shows the mechanism
in range: along the big component the step ratios pair off as
reciprocals, the end-to-end ratio product is exactly 1 at every even
d = 6..30, and the Cmat entry c(d) ≠ 0 (verified to d = 60), where
c(d)'s invariant content is its nonvanishing, not a closed form
(step22-post.md §C).

### 3.7 Family pairs — Addendum 113

As of Addendum 112, one obligation survived the non-family theorem: a
uniform proof that ker M(S, d) = span{r_d} at family pairs
(addendum112-post.md §3, where the proved part — block d's two corner
vertices are isolated free singletons whose columns give exactly the
family ratio — and the 754-pair exact verification at d = 5..30 are
also recorded). It was discharged by **Addendum 113** (the family-pair
kernel identity, with its §2 erratum), confirmed by audit on Nov 18
(addendum114-post.md, preamble and §2), and enters the completed
theorem as Addendum 114 §1(ii): ker M(S, d) = span{r_d} for every
S ≠ d, dim V = 1, and no two-term certificate touches block d.

### 3.8 The one-term case — Step 18

The unique one-term certificate, up to scale, is the family cycle r_d
at s = d − 3, proved for all d ≥ 5 by the finite symbolic bracket
derivation (addendum112-post.md §2(v) and §4; addendum114-post.md
§1(iii)). Step 18 also supplies the coefficient formula used throughout
(addendum114-post.md §2).

### 3.9 Closure

Addendum 114 §1 states the completed classification (§1 above);
§2 lists the dependencies as frozen, discharged, or referee-cleared;
§3 records that the companion scripts are corroboration only and no
proof uses a census as an ingredient — Addendum 114 §1: "The
classification is complete, with no remaining obligation."

---

## 4. A worked example: the pair (11, 7) at d = 8

The pair (S₁, S₂) = (11, 7) at d = 8 is one of the theorem's two
exceptional cases, and it exercises every clause. Sources:
step21-audit.md §C.1–C.2; step22-post.md §D; addendum114-post.md §1(i).

**The system.** Block 11 has n(11) = ⌈11/2⌉ − (11 − 8) = 3 pairs and
block 7 has n(7) = 4 pairs, so M = M₈(11, 7) is a 7 × 7 system
(d − 1 = 7 equations in 7 unknowns). It is singular in the mildest
possible way: **M₈(11, 7) has rank 6**, and its unique row dependency
is supported on exactly two endpoint rows,

  E₅ − (4/5)E₂ = 0,

with left null vector (0, 0, −4/5, 0, 0, 1, 0) over the rows
[C₁, C₂, E₂, …, E₆]. Rows E₂ and E₅ both see only the single variable
z(2, 5): E₂ because block 11 has no pair through 2, E₅ because
G₁(5) = F₈(6) = 0 kills its x-entry (step21-audit.md §C.1).

**The components.** free = 3 at this pair. The third component is
created by that G-root: G₁(5) = 0 (t*₁ = 6) cuts x(5, 6) off the main
path, leaving the split component {x(5, 6), z(1, 6)}
(step21-audit.md §C.2). All three 2 × 2 minors of Cmat are nonzero —
{99/7, 56, 7} at (11, 7) — so rank(Cmat) = 2 and
dim V = free − rank(Cmat) = 3 − 2 = 1 (step21-audit.md §C.1). No scalar
identity fails at d = 8: the certificate exists purely because three
path scalars meet only two cycle equations (step21-audit.md §C.1).

**The defect.** On the one-dimensional solution space the defect is
nonzero: the genuine defect is **11232** (the census value in the
κ = 1 gauge, step20-uniform-theorem.md §5; the audited witnesses
satisfy the ungauged equations with **κ = −1**, output pair
(s₁, s₂) = (8, 4), addendum114-post.md §1(i)). The defect is a mixture
over all three free components, not a single component's value: with
α from ker Cmat, the contributions α_k·D_k are −153664/11
(D = −28224), −439040/11 (D = 10080, the split component), and +70560
(D = 70560), assembling to 11232 up to the basis multiple 49/33
(step22-post.md §D).

**What it illustrates.** Clause (i): free = 3 at a non-shadow pair
occurs only here and at (9, 5) — P1 (§3.4) shows the configuration is
one of exactly two d = 8 survivors of the counting theorem's case
analysis (family β). Clause (ii): the rank equality rank(Cmat) = free
holds at every F ≤ 2 pair and fails exactly here, at F = 3, leaving
dim V = 1. Clause (iii): with the defect nonzero on V ∖ {0}, this is a
genuine two-term certificate — one of only two in the whole
classification, the other being (9, 5) at d = 8 with defect 4212,
output pair (6, 2), κ = −1 (addendum114-post.md §1(i)). And the
mechanism is not generic: the same G-root vanishes at d = 12, 16, …
in the analogous family, with no certificate — the root is necessary
for the mechanism, not sufficient (step21-audit.md §C.2); at d ≥ 12
the split component is instead killed by a pinning row whose
evaluation in family II is exactly −d²/2 (step22-post.md §D).

---

## 5. A separate open problem: the non-cancellation statement (NC)

*This section concerns a different statement, in a different framework,
from the theorem of §§1–4. It is included so that the two are not
conflated.*

The **non-cancellation statement (NC)** (step53-det-attack-2026-11-19.md
§4) belongs to the pinned-component framework of Steps 50–53. Under the
hypotheses of Step 50 §0
(step50-local-family-lemma-2026-11-19.md §0):

- **(H1)** C* is a path component (its census link graph is a path;
  a fortiori the nz-graph is a forest, being a subgraph).
- **(H2)** P_nz(C*) = 3: exactly three pins.
- **(H4)** All three pins lie in one nz-piece (connectivity), and two
  of them, q, r, form a coincident pair: same vertex v, distinct
  blocks a ≠ b.
- **(H5)** Nondegenerate configuration: with p0 the third pin, h the
  third block index ({a, b, h} = {0, 1, 2}), the configuration total
  τ := (M_pin)_{h,p0} is a sum of ≥ 2 nonzero terms over the block-h
  columns; in particular τ ≠ 0 (Step 30/9k: every such total is
  nonzero).

**(NC) states:** under (H1), (H2), (H4), (H5), neither (R1) nor (R2)
occurs; equivalently g₀·Π(v₀,μ)·Σ_A ≠ Π(v,μ)·τ_B, where (R1) is term
absence on both sides and (R2) is exact cancellation or balance with
terms present (step53-det-attack-2026-11-19.md §4). The local lemma
(L3) is conditional on (NC) (same section).

**Scope note on (H5).** The nonvanishing τ ≠ 0 does not follow from
the ≥ 2 nonzero terms (such a sum can cancel); in the record it rests
on the census fact cited at Step 50: the Finite Nonvanishing Theorem
(Step 45, clause (i): every configuration total is nonzero) for
d ≤ 18, extended by the Step 46/9k enumeration's exact-rational
assertion through d = 24. The general multi-term nonvanishing lemma
remains open (Step 30). Downstream, (H5) is invoked as a package —
"τ ≠ 0 by (H5)" — which is legitimate as use of the hypothesis as
written, but the census fact is not a general proof.

**Status.** Everything else in (NC) is discharged: (R1) is proved in
general (Step 54), the one-sided cases are proved (Step 53 §3.1), and
the obligation (E) is proved via (E) ⟺ (AV) (Steps 56–59). (NC)
currently rests on exactly two named statements
(r2a-route-memo-2026-11-20.md §6; successor-thread-opening-2026-11-22.md):

- **(R2a)** — the exclusion in general of internal cancellation in the
  segment sums: excluded over d ≤ 36 by finite exact certificate, not
  proved in general.
- **(R2b-res3)** — the delimited residual of the cross-segment balance
  case left by the Steps 60–62 valuation-gap reductions (32 pairs in
  range; still open).

These two are the complete remaining proof obligations for (NC) under
its stated hypotheses, (H5) included. That completeness is conditional
in exactly that sense: it does not discharge the separate general
nonvanishing lemma, and it does not establish that (H5)'s nonvanishing
holds universally. (NC) is a conditional non-cancellation statement,
not a general nonvanishing theorem.

**Separateness.** (NC) is a separate statement in a different framework
from the Step 22 theorem of §§1–4; the record states no logical
relationship between (NC) and the Step 22 theorem — no document asserts
that either implies, is implied by, restates, or replaces the other —
and none is asserted here.
