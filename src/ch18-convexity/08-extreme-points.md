# Extreme Points

Everything so far has gone from points to convex sets: a set of points has a convex hull, and Carathéodory's theorem says how few points each element of the hull needs. This section asks the reverse question: given a convex set, which of its points cannot be manufactured from the others? A triangle is the hull of its three corners, and no smaller set will do. The corners are the **extreme points**, and the main theorem, due to Minkowski, says that a compact convex set is always the hull of its extreme points. We then find the extreme points of three unit balls and of the density matrices, show that the permutation matrices are extreme among the doubly stochastic matrices, and end with a compact convex set whose extreme points do not form a closed set.

Throughout, the field is \( \nR \), and \( V \) is a finite-dimensional real inner product space: \( \nR^n \) with the dot product, or \( M_n(\nR) \) with the Frobenius inner product \( \inner{\A}{\B} = \tr(\B\tp\A) \) of Chapter 11 §01. **Compact** is meant as in §03, and closed bounded sets are compact by @cor-closed-bounded-compact. Conversely a compact set is closed, as a subsequence has the limit of the whole sequence, and bounded, as a sequence with \( \norm{\elem{x}_k} > k \) has no convergent subsequence, convergent sequences being bounded; both facts belong to the elementary algebra of limits that Chapter 16's introduction imports.

## Points that are not in between

A convex set contains the segment between any two of its points (@def-convex-set). In a filled triangle, a point in the middle of an edge sits between the two ends of that edge, and an interior point sits between many pairs. A corner sits between no pair: any segment of the triangle through a corner has the corner as an end. So the corners are the points you cannot do without: delete one from the list of points whose hull you take, and the hull shrinks.

*An extreme point of a convex set is a point that is not strictly between two other points of the set.*

::: {#def-extreme-point}
[Extreme Point]

Let \( C \subseteq V \) be a convex set. A point \( \elem{x} \in C \) is an **extreme point** of \( C \) if, **whenever** \( \elem{x} = t\elem{y} + (1 - t)\elem{z} \) with \( \elem{y}, \elem{z} \in C \) and \( 0 < t < 1 \) **strictly**, then \( \elem{y} = \elem{z} = \elem{x} \). The set of extreme points of \( C \) is written \( \operatorname{ext} C \).
:::

In words: the only way to put \( \elem{x} \) strictly inside a segment of \( C \) is the useless way, with both ends equal to \( \elem{x} \). The word **strictly** matters. With \( t = 1 \) allowed, every point would be \( 1 \cdot \elem{x} + 0 \cdot \elem{z} \) for any \( \elem{z} \in C \), and no point of a set with two elements or more would be extreme.

To test the definition, midpoints are enough.

::: {#lem-extreme-midpoint}
[The Midpoint Test]

Let \( C \subseteq V \) be convex and \( \elem{x} \in C \). Then \( \elem{x} \) is an extreme point of \( C \) if and only if, whenever \( \elem{x} = \frac12(\elem{y} + \elem{z}) \) with \( \elem{y}, \elem{z} \in C \), we have \( \elem{y} = \elem{z} \).
:::

::: {.idea}
If \( \elem{x} \) sits at parameter \( t \le \frac12 \) on a segment \( [\elem{z}, \elem{y}] \), shorten the segment to \( [\elem{z}, \elem{y}'] \) with \( \elem{y}' \) at parameter \( 2t \); then \( \elem{x} \) is its midpoint.
:::

::: {.proof}
\( (\imp) \) Take \( t = \frac12 \) in @def-extreme-point.

\( (\impby) \) Let \( \elem{x} = t\elem{y} + (1 - t)\elem{z} \) with \( \elem{y}, \elem{z} \in C \) and \( 0 < t < 1 \). Swapping the names of \( \elem{y} \) and \( \elem{z} \) if necessary, we may assume \( t \le \frac12 \). Put \( \elem{y}' = 2t\elem{y} + (1 - 2t)\elem{z} \). Since \( 0 < 2t \le 1 \), \( \elem{y}' \) lies on the segment from \( \elem{z} \) to \( \elem{y} \), so \( \elem{y}' \in C \) by convexity. Moreover
\[
\tfrac12(\elem{y}' + \elem{z}) = t\elem{y} + (1 - t)\elem{z} = \elem{x} ,
\]
so the hypothesis gives \( \elem{y}' = \elem{z} \), that is, \( 2t(\elem{y} - \elem{z}) = \elem{0} \). As \( t \ne 0 \), \( \elem{y} = \elem{z} \), and then \( \elem{x} = t\elem{y} + (1 - t)\elem{y} = \elem{y} \). So \( \elem{y} = \elem{z} = \elem{x} \), as claimed.
:::

Now some examples, simplest first.

1. **A single point.** \( C = \{\elem{x}\} \) is convex, and \( \elem{x} \) is extreme: any \( \elem{y}, \elem{z} \in C \) equal \( \elem{x} \).
2. **A closed segment** \( C = \{t\elem{a} + (1 - t)\elem{b} : 0 \le t \le 1\} \) with \( \elem{a} \ne \elem{b} \) has exactly two extreme points, \( \elem{a} \) and \( \elem{b} \). A point \( \elem{x} \) with parameter \( 0 < s < 1 \) is not extreme, since \( \elem{x} = s\elem{a} + (1 - s)\elem{b} \) with \( \elem{a} \ne \elem{b} \). The end \( \elem{a} \) is extreme: if \( \elem{a} = \frac12(\elem{y} + \elem{z}) \) with \( \elem{y}, \elem{z} \) at parameters \( r, r' \in [0, 1] \), then comparing coefficients along the line gives \( \frac12(r + r') = 1 \), which forces \( r = r' = 1 \) and \( \elem{y} = \elem{z} = \elem{a} \). (The coefficient comparison is legitimate because \( t \mapsto t\elem{a} + (1-t)\elem{b} = \elem{b} + t(\elem{a} - \elem{b}) \) is injective, as \( \elem{a} - \elem{b} \ne \elem{0} \).)
3. **The closed half-plane** \( H = \{(x_1, x_2) \in \nR^2 : x_2 \ge 0\} \) has **no** extreme points. Every \( \cvec{x} \in H \) is the midpoint of \( \cvec{x} + \cvec{e}_1 \) and \( \cvec{x} - \cvec{e}_1 \), both in \( H \), and they differ.
4. **The empty set** is convex and compact with no extreme points. It satisfies the main theorem below only because \( \conv\emptyset = \emptyset \), which is why the theorem's last sentence says "non-empty".

The closed disk \( B_2 \subseteq \nR^2 \) is a richer example: its extreme points are the whole unit circle. The section on unit balls below proves this for every \( n \).

**A non-example by minimal change.** Take the closed triangle \( T = \conv\{(0,0), (2,0), (0,2)\} \) and slide from the corner \( (2, 0) \) along the edge to its midpoint \( (1, 1) \). The point \( (1,1) \) is still in \( T \), still on its boundary, and still on a line with all of \( T \) on one side (\( x_1 + x_2 \le 2 \) on \( T \)). What fails is the one clause of @def-extreme-point: \( (1,1) = \frac12\bigl((2,0) + (0,2)\bigr) \) with \( (2,0) \ne (0,2) \).

::: {.warning}
**Extreme is not the same as "on the boundary".** The point \( (1, 1) \) just used lies on the boundary of the triangle \( T \), and every open disk around it contains points outside \( T \); yet it is not extreme. The other direction does hold, for every convex set: an extreme point is never an interior point, since an interior point \( \cvec{x} \) is the midpoint of \( \cvec{x} \pm \varepsilon\cvec{e}_1 \) for small \( \varepsilon > 0 \).
:::

::: {.check}
Let \( S = \{(0,0), (2,0), (0,2), (1,1), (1,0)\} \). Which points of \( S \) are extreme points of \( \conv S \)?
:::

::: {.solution}
Only \( (0,0) \), \( (2,0) \) and \( (0,2) \). The hull is the triangle \( T = \{x_1 \ge 0,\ x_2 \ge 0,\ x_1 + x_2 \le 2\} \) above, because \( (1,1) \) and \( (1,0) = \frac12\bigl((0,0) + (2,0)\bigr) \) already lie in \( T \). Each of those two points is the midpoint of two distinct points of \( T \), so neither is extreme. The corners are extreme. For \( (2, 0) \): if \( (2,0) = \frac12(\cvec{y} + \cvec{z}) \) with \( \cvec{y}, \cvec{z} \in T \), then \( y_1, z_1 \le 2 \) and \( \frac12(y_1 + z_1) = 2 \) force \( y_1 = z_1 = 2 \), and the only point of \( T \) with first coordinate \( 2 \) is \( (2,0) \), because \( x_2 \ge 0 \) and \( x_1 + x_2 \le 2 \). The other two corners are handled the same way, with \( x_2 \) and with \( -x_1 - x_2 \) in place of \( x_1 \).
:::

**Why this definition.** It does not ask \( \elem{x} \) to be far from the rest of \( C \), or on a corner; on the disk, extreme points have extreme neighbors arbitrarily close. It asks only that \( \elem{x} \) not be an average of other points of \( C \), which is what "cannot be manufactured from the others" means for a convex hull. Exercise C1 shows that \( \elem{x} \) is extreme exactly when \( C \setminus \{\elem{x}\} \) is still convex.

The first result makes the indispensability precise: if a convex set is the hull of \( S \), then \( S \) contains every extreme point.

::: {#prp-extreme-points-of-hull}
[Extreme Points of a Hull Come From the Generators]

Let \( S \subseteq V \) be any set. Then \( \operatorname{ext}(\conv S) \subseteq S \).
:::

::: {.idea}
Split off one generator from a convex combination: what remains is again a point of the hull, and \( \elem{x} \) lies strictly between the two.
:::

::: {.proof}
Let \( \elem{x} \) be an extreme point of \( \conv S \). By @thm-convex-hull-combinations, \( \elem{x} = \sum_{i=1}^{k} t_i\elem{s}_i \) with \( \elem{s}_i \in S \), every \( t_i > 0 \) (drop the zero terms) and \( \sum_i t_i = 1 \). If \( k = 1 \) then \( \elem{x} = \elem{s}_1 \in S \). If \( k \ge 2 \), then \( 0 < t_1 < 1 \), and
\[
\elem{x} = t_1\elem{s}_1 + (1 - t_1)\elem{r} , \qquad \elem{r} = \sum_{i=2}^{k} \frac{t_i}{1 - t_1}\,\elem{s}_i .
\]
The coefficients of \( \elem{r} \) are positive and add up to \( 1 \), so \( \elem{r} \in \conv S \) by @thm-convex-hull-combinations. Since \( \elem{x} \) is extreme, \( \elem{s}_1 = \elem{r} = \elem{x} \). In either case \( \elem{x} \in S \).
:::

In particular a **polytope**, the hull of finitely many points, has finitely many extreme points, all among the points one started from. Section 9 is built on this.

## Faces

A single extreme point is too small an object for an induction on dimension. The right object is a piece of the set that behaves like an extreme point as a whole.

::: {#def-face}
[Face]

Let \( C \subseteq V \) be convex. A **face** of \( C \) is a convex subset \( F \subseteq C \) such that, **whenever** \( t\elem{y} + (1 - t)\elem{z} \in F \) with \( \elem{y}, \elem{z} \in C \) and \( 0 < t < 1 \), both \( \elem{y} \) and \( \elem{z} \) lie in \( F \).
:::

So a face swallows every segment of \( C \) that passes through it at an inner point. The empty set and \( C \) itself are faces, and a one-point set \( \{\elem{x}\} \) is a face exactly when \( \elem{x} \) is an extreme point: that is @def-extreme-point word for word. The edges of a triangle are faces. The segment joining the midpoints of two edges is convex but is not a face: if the triangle has corners \( \elem{a}, \elem{b}, \elem{c} \) and the segment joins \( \frac12(\elem{a} + \elem{b}) \) to \( \frac12(\elem{a} + \elem{c}) \), its midpoint is \( \frac12\elem{a} + \frac12\cdot\frac12(\elem{b} + \elem{c}) \), an inner point of a segment of the triangle whose ends \( \elem{a} \) and \( \frac12(\elem{b} + \elem{c}) \) do not lie on it.

What makes faces useful for an induction is that they pass extremeness upwards.

::: {#lem-extreme-points-of-face}
[Extreme Points of a Face]

Let \( C \subseteq V \) be convex and \( F \) a face of \( C \). Then \( \operatorname{ext} F = F \cap \operatorname{ext} C \). In particular an extreme point of a face is an extreme point of \( C \).
:::

::: {.proof}
Let \( \elem{x} \in \operatorname{ext} F \), and let \( \elem{x} = t\elem{y} + (1 - t)\elem{z} \) with \( \elem{y}, \elem{z} \in C \) and \( 0 < t < 1 \). Since \( F \) is a face, \( \elem{y}, \elem{z} \in F \), and since \( \elem{x} \) is extreme in \( F \), \( \elem{y} = \elem{z} = \elem{x} \). So \( \elem{x} \in \operatorname{ext} C \). Conversely a point of \( F \) that is extreme in \( C \) is extreme in the smaller set \( F \), because the definition then quantifies over fewer pairs \( \elem{y}, \elem{z} \).
:::

The faces we can actually produce are the ones cut off by a hyperplane that has the whole set on one side. This is the situation of @thm-supporting-hyperplane.

::: {#prp-exposed-face}
[Supporting Slices Are Faces]

Let \( C \subseteq V \) be convex, let \( \elem{w} \in V \) and \( \alpha \in \nR \), and suppose \( \inner{\elem{w}}{\elem{x}} \le \alpha \) for every \( \elem{x} \in C \). Then:

::: {.enumerate options="label=(\alph*)"}
1. \( F = \{\elem{x} \in C : \inner{\elem{w}}{\elem{x}} = \alpha\} \) is a face of \( C \);
2. if \( F \) is a single point \( \{\elem{c}\} \), then \( \elem{c} \) is an extreme point of \( C \).
:::
:::

::: {.idea}
A weighted average of numbers that are all at most \( \alpha \) equals \( \alpha \) only if each of them does.
:::

::: {.proof}
(a) \( F \) is convex, since if \( \inner{\elem{w}}{\elem{y}} = \inner{\elem{w}}{\elem{z}} = \alpha \), the same holds for \( t\elem{y} + (1-t)\elem{z} \) by linearity of the inner product in its second slot. Let \( \elem{y}, \elem{z} \in C \), \( 0 < t < 1 \), and \( t\elem{y} + (1 - t)\elem{z} \in F \). Then
\[
\alpha = t\inner{\elem{w}}{\elem{y}} + (1 - t)\inner{\elem{w}}{\elem{z}} ,
\]
with \( \inner{\elem{w}}{\elem{y}} \le \alpha \) and \( \inner{\elem{w}}{\elem{z}} \le \alpha \). If either inequality were strict, the right side would be strictly less than \( t\alpha + (1-t)\alpha = \alpha \), because \( t \) and \( 1 - t \) are positive. So both are equalities, and \( \elem{y}, \elem{z} \in F \).

(b) By (a), \( \{\elem{c}\} \) is a face, and its only point is extreme in it. By @lem-extreme-points-of-face, \( \elem{c} \in \operatorname{ext} C \).
:::

A point \( \elem{c} \) as in (b), the **unique** maximizer over \( C \) of some linear function \( \elem{x} \mapsto \inner{\elem{w}}{\elem{x}} \), is called an **exposed point**. Part (b) says that exposed points are extreme; it is the most convenient test for extremeness.

## Minkowski's theorem

The main theorem is proved by induction on dimension. Recall from §01 that a non-empty convex set \( C \) has dimension \( \dim C = \dim \operatorname{aff} C \); by @prp-affine-hull-coset, \( \operatorname{aff} C = \elem{x}_0 + W_C \) with \( W_C = \Span\{\elem{y} - \elem{x}_0 : \elem{y} \in C\} \), independent of \( \elem{x}_0 \in C \). So \( \dim C = \dim W_C \) (@def-affine-hull (b)). A convex set has dimension \( 0 \) exactly when it is a single point, and for every \( \elem{y} \in C \) the difference set \( C - \elem{y} = \{\elem{x} - \elem{y} : \elem{x} \in C\} \) lies in \( W_C \).

::: {#thm-minkowski-extreme}
[Minkowski's Theorem]

Let \( V \) be a finite-dimensional real inner product space and let \( K \subseteq V \) be a compact convex set. Then
\[
K = \conv(\operatorname{ext} K) .
\]
In particular, a non-empty compact convex set has at least one extreme point.
:::

::: {.idea}
The inclusion \( \supseteq \) is free, since \( K \) is convex and contains its extreme points. For \( \subseteq \), induct on \( \dim K \). Take \( \elem{x} \in K \) and a line through \( \elem{x} \) in a direction of \( W_K \). Compactness cuts the line down to a segment \( [\elem{y}, \elem{z}] \) of \( K \) with \( \elem{x} \) on it. An end \( \elem{y} \) is not an interior point, and @thm-supporting-hyperplane, applied **inside** \( W_K \) to the translate \( K - \elem{y} \), gives a hyperplane through \( \elem{y} \) with \( K \) on one side. The slice of \( K \) on that hyperplane is a face of smaller dimension, so by induction \( \elem{y} \) is a convex combination of its extreme points, and those are extreme in \( K \) by @lem-extreme-points-of-face. The same goes for \( \elem{z} \), and \( \elem{x} \) lies between \( \elem{y} \) and \( \elem{z} \). The space matters: in all of \( V \), a hyperplane containing all of \( K \) would qualify, and would give nothing.
:::

::: {.proof}
\( (\supseteq) \) \( K \) is convex and contains \( \operatorname{ext} K \), so it contains \( \conv(\operatorname{ext} K) \), the smallest convex set containing \( \operatorname{ext} K \) (@def-convex-hull).

\( (\subseteq) \) If \( K = \emptyset \) there is nothing to prove. For non-empty \( K \) we prove, by induction on \( d \ge 0 \), the statement: *every non-empty compact convex set of dimension \( d \), in any finite-dimensional real inner product space, is contained in the convex hull of its extreme points.*

If \( d = 0 \), then \( K = \{\elem{x}_0\} \), and \( \elem{x}_0 \) is extreme, so \( K = \conv(\operatorname{ext} K) \).

Let \( d \ge 1 \), assume the statement for all dimensions less than \( d \), and let \( \dim K = d \) and \( \elem{x} \in K \). Write \( W = W_K \), and choose \( \elem{u} \in W \) with \( \elem{u} \ne \elem{0} \), which is possible because \( \dim W = d \ge 1 \).

**Step 1: a segment through \( \elem{x} \).** Let \( T = \{t \in \nR : \elem{x} + t\elem{u} \in K\} \), which contains \( 0 \). It is bounded: if \( \norm{\elem{k}} \le R \) for every \( \elem{k} \in K \), then for \( t \in T \), \( \lvert t \rvert\norm{\elem{u}} = \norm{(\elem{x} + t\elem{u}) - \elem{x}} \le 2R \). It is closed: if \( t_j \in T \) and \( t_j \to t \), then \( \elem{x} + t_j\elem{u} \to \elem{x} + t\elem{u} \), which lies in \( K \) because \( K \) is closed. So \( T \) is a non-empty closed bounded subset of \( \nR \), which is compact by fact (A3) of Chapter 16's introduction. The function \( t \mapsto t \) is continuous, so by fact (A4) (the extreme value theorem) it attains a minimum \( a \) and a maximum \( b \) on \( T \), and \( a \le 0 \le b \). Put \( \elem{y} = \elem{x} + a\elem{u} \) and \( \elem{z} = \elem{x} + b\elem{u} \), both in \( K \). If \( a < b \) then
\[
\elem{x} = \frac{b}{b - a}\,\elem{y} + \frac{-a}{b - a}\,\elem{z} ,
\]
a convex combination, since both coefficients are \( \ge 0 \) and they add up to \( 1 \); if \( a = b \) then \( a = b = 0 \) and \( \elem{x} = \elem{y} = \elem{z} \). Either way \( \elem{x} \in \conv\{\elem{y}, \elem{z}\} \).

**Step 2: a supporting hyperplane at \( \elem{y} \), inside \( W \).** With the inner product of \( V \) restricted to it, \( W \ne \{\elem{0}\} \) is a finite-dimensional real inner product space. The set \( K - \elem{y} \) lies in \( W \), is convex by @prp-convexity-operations (c), and contains \( \elem{0} \). But \( \elem{0} \) is not an interior point of \( K - \elem{y} \) in \( W \) (@def-interior-point): for every \( \varepsilon > 0 \), the vector \( -\varepsilon\elem{u} \in W \), of norm \( \varepsilon\norm{\elem{u}} \), is **not** in \( K - \elem{y} \), because \( \elem{y} - \varepsilon\elem{u} = \elem{x} + (a - \varepsilon)\elem{u} \notin K \) by the choice of \( a \). By @thm-supporting-hyperplane, applied in \( W \) to \( K - \elem{y} \) and \( \elem{0} \), there is a non-zero \( \elem{w} \in W \) with
\[
\inner{\elem{w}}{\elem{k} - \elem{y}} \le \inner{\elem{w}}{\elem{0}} = 0 \qquad \text{for every } \elem{k} \in K .
\]

**Step 3: the face through \( \elem{y} \) has smaller dimension.** So \( \inner{\elem{w}}{\elem{k}} \le \alpha \coloneqq \inner{\elem{w}}{\elem{y}} \) on \( K \), and by @prp-exposed-face (a), \( F = \{\elem{k} \in K : \inner{\elem{w}}{\elem{k}} = \alpha\} \) is a face of \( K \). It is non-empty, as \( \elem{y} \in F \), and convex. It is bounded, being inside \( K \), and closed: if \( \elem{k}_j \in F \) and \( \elem{k}_j \to \elem{k} \), then \( \elem{k} \in K \), and \( \lvert\inner{\elem{w}}{\elem{k}_j} - \inner{\elem{w}}{\elem{k}}\rvert \le \norm{\elem{w}}\norm{\elem{k}_j - \elem{k}} \to 0 \) by @thm-cauchy-schwarz, so \( \inner{\elem{w}}{\elem{k}} = \alpha \). So \( F \) is compact. Using \( \elem{y} \in F \) as base point, \( W_F \) is spanned by vectors \( \elem{k} - \elem{y} \) with \( \elem{k} \in F \), each of which lies in
\[
W' = \{\elem{v} \in W : \inner{\elem{w}}{\elem{v}} = 0\} ,
\]
the kernel of the linear functional \( \elem{v} \mapsto \inner{\elem{w}}{\elem{v}} \) on \( W \). That functional is non-zero, since it sends \( \elem{w} \) to \( \norm{\elem{w}}^2 > 0 \), so its image is \( \nR \) and @thm-rank-nullity gives \( \dim W' = d - 1 \). Hence \( \dim F = \dim W_F \le d - 1 \) by @thm-subspace-dimension.

**Step 4: induction.** By the induction hypothesis, \( \elem{y} \in \conv(\operatorname{ext} F) \), and \( \operatorname{ext} F \subseteq \operatorname{ext} K \) by @lem-extreme-points-of-face. So \( \elem{y} \in \conv(\operatorname{ext} K) \). Running Steps 2 to 4 with \( -\elem{u} \) in place of \( \elem{u} \), which exchanges the roles of \( a \) and \( b \), gives \( \elem{z} \in \conv(\operatorname{ext} K) \). Since \( \conv(\operatorname{ext} K) \) is convex and contains \( \elem{y} \) and \( \elem{z} \), Step 1 gives \( \elem{x} \in \conv(\operatorname{ext} K) \). As \( \elem{x} \in K \) was arbitrary, this proves the inclusion and the theorem. The last sentence of the statement follows, since \( \conv \emptyset = \emptyset \).
:::

::: {.warning}
**Compactness cannot be dropped.** The quarter-plane \( Q = \{x_1 \ge 0,\ x_2 \ge 0\} \) is closed and convex with exactly one extreme point, the origin, and \( \conv\{\cvec{0}\} = \{\cvec{0}\} \ne Q \). The open disk, bounded but not closed, has no extreme points at all, since each of its points \( \cvec{x} \) is the midpoint of \( \cvec{x} \pm \varepsilon\cvec{e}_1 \) for small \( \varepsilon > 0 \).
:::

Combined with Carathéodory's theorem (@thm-caratheodory), Minkowski's theorem says more: every point of a compact convex \( K \) of dimension \( d \) is a convex combination of at most \( d + 1 \) extreme points. To see this, pick \( \elem{x}_0 \in K \) and apply @thm-caratheodory to the translate \( \operatorname{ext} K - \elem{x}_0 \), which lies in the \( d \)-dimensional space \( W_K \); translating back preserves convex combinations, because their coefficients add up to \( 1 \).

The consequence used most often concerns linear functions. By the Riesz representation theorem (@thm-riesz-representation), every linear functional on \( V \) is \( \elem{x} \mapsto \inner{\elem{x}}{\elem{a}} \) for some \( \elem{a} \in V \), and it is continuous by @thm-cauchy-schwarz, since \( \lvert\inner{\elem{x}}{\elem{a}} - \inner{\elem{x}'}{\elem{a}}\rvert \le \norm{\elem{a}}\norm{\elem{x} - \elem{x}'} \).

::: {#cor-linear-max-at-extreme}
[Linear Functions Peak at Extreme Points]

Let \( K \subseteq V \) be a non-empty compact convex set and \( \elem{a} \in V \). Then the maximum of \( \elem{x} \mapsto \inner{\elem{x}}{\elem{a}} \) over \( K \) exists and is attained at an extreme point of \( K \). The same holds for the minimum.
:::

::: {.idea}
Minkowski's theorem writes a maximizer as an average of extreme points, and an average of values at most \( M \) equals \( M \) only if every value does.
:::

::: {.proof}
By fact (A4) of Chapter 16's introduction, the continuous function \( \elem{x} \mapsto \inner{\elem{x}}{\elem{a}} \) attains a maximum \( M \) on \( K \), at some \( \elem{x}^\ast \in K \). By @thm-minkowski-extreme and @thm-convex-hull-combinations, \( \elem{x}^\ast = \sum_{i=1}^{k} t_i\elem{v}_i \) with \( \elem{v}_i \in \operatorname{ext} K \), \( t_i > 0 \) and \( \sum_i t_i = 1 \). Then
\[
M = \inner{\elem{x}^\ast}{\elem{a}} = \sum_{i=1}^{k} t_i\inner{\elem{v}_i}{\elem{a}} ,
\]
while each \( \inner{\elem{v}_i}{\elem{a}} \le M \). If some \( \inner{\elem{v}_i}{\elem{a}} < M \), the weighted average would be strictly less than \( M \), because every \( t_i > 0 \). So \( \inner{\elem{v}_i}{\elem{a}} = M \) for every \( i \), and \( \elem{v}_1 \) is an extreme point at which the maximum is attained. For the minimum, apply this to \( -\elem{a} \).
:::

This is why linear programs are solved at corners: when one of Section 6's feasible regions is bounded and non-empty, the corollary puts an optimum at an extreme point, and Section 9 shows that there are finitely many. The same corollary gives a new view of Chapter 17's variational formulas, as we will see after the density matrices.

## Three unit balls

The unit balls of the three norms of Chapter 16 (@def-unit-ball, @exm-p-norms) are compact and convex. They are convex by the remark after @def-unit-ball. They are bounded, and closed, because \( \norm{\cvec{x}_k} \le 1 \) and \( \cvec{x}_k \to \cvec{x} \) give \( \norm{\cvec{x}} \le \norm{\cvec{x}_k} + \norm{\cvec{x} - \cvec{x}_k} \le 1 + \norm{\cvec{x} - \cvec{x}_k} \) for every \( k \), hence \( \norm{\cvec{x}} \le 1 \); so they are compact by @cor-closed-bounded-compact.

::: {#exm-extreme-points-unit-balls}
[The diamond, the cube and the sphere]

In \( \nR^n \) with \( n \ge 1 \), show that:

::: {.enumerate options="label=(\alph*)"}
1. \( \operatorname{ext} B_1 = \{\pm\cvec{e}_1, \dots, \pm\cvec{e}_n\} \), \( 2n \) points;
2. \( \operatorname{ext} B_\infty = \{\cvec{s} : \text{every } s_i = \pm 1\} \), the \( 2^n \) sign vectors;
3. \( \operatorname{ext} B_2 = \{\cvec{x} : \norm{\cvec{x}}_2 = 1\} \), the whole unit sphere.
:::
:::

::: {.solution}
In each case we show that the listed points are extreme and that no other point is. The second half uses the same device each time: a point \( \cvec{x} \) of the ball is not extreme as soon as we find \( \cvec{v} \ne \cvec{0} \) with \( \cvec{x} \pm \cvec{v} \) both in the ball, because \( \cvec{x} \) is their midpoint.

(a) *The points \( \pm\cvec{e}_i \) are extreme.* Let \( \cvec{e}_i = \frac12(\cvec{y} + \cvec{z}) \) with \( \norm{\cvec{y}}_1, \norm{\cvec{z}}_1 \le 1 \). Then
\[
1 = \tfrac12(y_i + z_i) \le \tfrac12(\lvert y_i\rvert + \lvert z_i\rvert) \le \tfrac12(\norm{\cvec{y}}_1 + \norm{\cvec{z}}_1) \le 1 ,
\]
so every inequality is an equality. The first forces \( y_i = \lvert y_i\rvert \) and \( z_i = \lvert z_i \rvert \). The second, since \( \lvert y_i\rvert \le \norm{\cvec{y}}_1 \) and \( \lvert z_i\rvert \le \norm{\cvec{z}}_1 \) separately, forces \( \lvert y_i\rvert = \norm{\cvec{y}}_1 \), so all other entries of \( \cvec{y} \) vanish, and the third forces \( \norm{\cvec{y}}_1 = 1 \). Hence \( \cvec{y} = \cvec{e}_i \), and likewise \( \cvec{z} = \cvec{e}_i \). By @lem-extreme-midpoint, \( \cvec{e}_i \) is extreme; for \( -\cvec{e}_i \) apply this to \( -\cvec{y}, -\cvec{z} \).

*No other point is extreme.* Let \( \cvec{x} \in B_1 \). If \( \norm{\cvec{x}}_1 < 1 \), put \( \varepsilon = 1 - \norm{\cvec{x}}_1 > 0 \) and \( \cvec{v} = \varepsilon\cvec{e}_1 \); then \( \norm{\cvec{x} \pm \cvec{v}}_1 \le \norm{\cvec{x}}_1 + \varepsilon = 1 \). If \( \norm{\cvec{x}}_1 = 1 \) and \( \cvec{x} \) is not some \( \pm\cvec{e}_i \), then \( \cvec{x} \) has two non-zero entries \( x_i, x_j \) with \( i \ne j \). Let \( \sigma_i, \sigma_j \in \{\pm 1\} \) be their signs, \( \varepsilon = \min(\lvert x_i\rvert, \lvert x_j\rvert) > 0 \), and \( \cvec{v} = \varepsilon(\sigma_i\cvec{e}_i - \sigma_j\cvec{e}_j) \). Adding \( \cvec{v} \) moves \( \lvert x_i \rvert \) up by \( \varepsilon \) and \( \lvert x_j \rvert \) down by \( \varepsilon \), and subtracting \( \cvec{v} \) does the opposite; neither entry changes sign, because \( \varepsilon \le \lvert x_i \rvert, \lvert x_j \rvert \). So \( \norm{\cvec{x} \pm \cvec{v}}_1 = \norm{\cvec{x}}_1 = 1 \).

(b) *Sign vectors are extreme.* Let \( \cvec{s} = \frac12(\cvec{y} + \cvec{z}) \) with \( \norm{\cvec{y}}_\infty, \norm{\cvec{z}}_\infty \le 1 \). For each \( i \), \( s_i = \pm 1 \) is the average of \( y_i \) and \( z_i \), both in \( [-1, 1] \). If \( s_i = 1 \), then \( y_i + z_i = 2 \) with \( y_i, z_i \le 1 \) forces \( y_i = z_i = 1 \); if \( s_i = -1 \), then \( y_i + z_i = -2 \) with \( y_i, z_i \ge -1 \) forces \( y_i = z_i = -1 \). So \( \cvec{y} = \cvec{z} = \cvec{s} \).

*No other point is extreme.* If \( \cvec{x} \in B_\infty \) is not a sign vector, some \( \lvert x_i \rvert < 1 \). Put \( \cvec{v} = (1 - \lvert x_i\rvert)\cvec{e}_i \ne \cvec{0} \). Then the \( i \)-th entries of \( \cvec{x} \pm \cvec{v} \) are \( x_i \pm (1 - \lvert x_i \rvert) \), both in \( [-1, 1] \), and the other entries are unchanged.

(c) *Unit vectors are extreme.* Let \( \norm{\cvec{x}}_2 = 1 \) and \( \cvec{x} = \frac12(\cvec{y} + \cvec{z}) \) with \( \norm{\cvec{y}}_2, \norm{\cvec{z}}_2 \le 1 \). The parallelogram law of Chapter 11 §01, which comes from expanding with @thm-norm-properties (c), gives
\[
\norm{\cvec{y} - \cvec{z}}_2^2 = 2\norm{\cvec{y}}_2^2 + 2\norm{\cvec{z}}_2^2 - \norm{\cvec{y} + \cvec{z}}_2^2 \le 2 + 2 - \norm{2\cvec{x}}_2^2 = 0 ,
\]
so \( \cvec{y} = \cvec{z} \).

*No other point is extreme.* If \( \norm{\cvec{x}}_2 < 1 \), put \( \cvec{v} = (1 - \norm{\cvec{x}}_2)\cvec{e}_1 \); then \( \norm{\cvec{x} \pm \cvec{v}}_2 \le \norm{\cvec{x}}_2 + (1 - \norm{\cvec{x}}_2) = 1 \).

In (a) and (b), Minkowski's theorem (@thm-minkowski-extreme) now makes \( B_1 \) the hull of the \( 2n \) points \( \pm\cvec{e}_i \), and \( B_\infty \) the hull of the \( 2^n \) sign vectors. In (c) it says only that the ball is the hull of the sphere, and the infinitely many extreme points are why \( B_2 \) is not a polytope.
:::

## Density matrices

Sums and non-negative multiples of positive semidefinite matrices are positive semidefinite, because \( \cvec{x}\tp(s\A + t\B)\cvec{x} = s\,\cvec{x}\tp\A\cvec{x} + t\,\cvec{x}\tp\B\cvec{x} \); Chapter 13 §01 recorded this in @exr-positive-definite-matrices-c2 (a). Cutting that cone with a single linear condition gives a compact convex set whose extreme points we can find exactly.

::: {#def-density-matrix}
[Density Matrix]

A **density matrix** of size \( n \) is a real symmetric matrix \( \X \in M_n(\nR) \) with \( \X \succeq \O \) and \( \tr\X = 1 \). We write \( \cD_n \) for the set of them.
:::

The name comes from quantum mechanics, which uses the complex Hermitian version; the proofs below carry over, with \( \cvec{x}^{*} \) for \( \cvec{x}\tp \), \( \lvert\cvec{x}^{*}\cvec{y}\rvert^2 \) for \( (\cvec{x}\tp\cvec{y})^2 \), and @cor-spectral-complex-matrix for @cor-spectral-real-matrix. The set \( \cD_n \) is convex: if \( \X, \Y \in \cD_n \) and \( 0 \le t \le 1 \), then \( t\X + (1-t)\Y \) is symmetric, \( \cvec{x}\tp(t\X + (1-t)\Y)\cvec{x} = t\,\cvec{x}\tp\X\cvec{x} + (1-t)\,\cvec{x}\tp\Y\cvec{x} \ge 0 \), and the trace is \( t + (1 - t) = 1 \). It is compact in \( M_n(\nR) \): the three conditions are preserved by entrywise limits, since symmetry and trace are linear and each inequality \( \cvec{x}\tp\X_j\cvec{x} \ge 0 \) survives the limit; and it is bounded, since by @cor-spectral-real-matrix
\[
\norm{\X}_F^2 = \tr(\X^2) = \sum_{i=1}^{n}\lambda_i(\X)^2 \le \Bigl(\sum_{i=1}^{n}\lambda_i(\X)\Bigr)^2 = 1 ,
\]
where the inequality uses \( \lambda_i(\X) \ge 0 \) (@thm-psd-characterizations).

For a unit vector \( \cvec{x} \in \nR^n \), the matrix \( \cvec{x}\cvec{x}\tp \) is in \( \cD_n \): it is symmetric, \( \cvec{y}\tp\cvec{x}\cvec{x}\tp\cvec{y} = (\cvec{x}\tp\cvec{y})^2 \ge 0 \), and \( \tr(\cvec{x}\cvec{x}\tp) = \cvec{x}\tp\cvec{x} = 1 \). It is the orthogonal projection onto the line \( \Span\{\cvec{x}\} \). One more fact about positive semidefinite matrices is needed: a zero value of the quadratic form pins down a null vector.

::: {#lem-psd-form-zero}
[A Zero of the Form Is a Null Vector]

Let \( \B \in M_n(\nR) \) be symmetric with \( \B \succeq \O \), and let \( \cvec{y} \in \nR^n \) satisfy \( \cvec{y}\tp\B\cvec{y} = 0 \). Then \( \B\cvec{y} = \cvec{0} \).
:::

::: {.proof}
By @cor-spectral-real-matrix, \( \B = \sum_{i=1}^{n} \mu_i\cvec{q}_i\cvec{q}_i\tp \) for an orthonormal basis \( (\cvec{q}_1, \dots, \cvec{q}_n) \) of eigenvectors, with eigenvalues \( \mu_i \ge 0 \) by @thm-psd-characterizations. Then \( 0 = \cvec{y}\tp\B\cvec{y} = \sum_i \mu_i(\cvec{q}_i\tp\cvec{y})^2 \), a sum of non-negative terms, so \( \mu_i(\cvec{q}_i\tp\cvec{y})^2 = 0 \) for every \( i \). Hence \( \mu_i(\cvec{q}_i\tp\cvec{y}) = 0 \) for every \( i \), and \( \B\cvec{y} = \sum_i \mu_i(\cvec{q}_i\tp\cvec{y})\cvec{q}_i = \cvec{0} \).
:::

::: {#thm-extreme-density-matrices}
[Extreme Points of the Density Matrices]

For \( n \ge 1 \),
\[
\operatorname{ext}\cD_n = \{\cvec{x}\cvec{x}\tp : \cvec{x} \in \nR^n,\ \norm{\cvec{x}} = 1\} ,
\]
the orthogonal projections of rank one. Every \( \X \in \cD_n \) is a convex combination of at most \( n \) of them.
:::

::: {.idea}
The spectral theorem writes \( \X \) as \( \sum_i \lambda_i\cvec{q}_i\cvec{q}_i\tp \), with weights \( \lambda_i \ge 0 \) adding up to \( \tr\X = 1 \). That is already a convex combination of rank-one projections, which gives the last sentence and shows at once that a matrix with two positive eigenvalues is not extreme. For the converse, suppose \( \cvec{x}\cvec{x}\tp \) is an average of two density matrices. On every vector orthogonal to \( \cvec{x} \), the form of \( \cvec{x}\cvec{x}\tp \) is zero, so the forms of both pieces are zero there too, and @lem-psd-form-zero turns that into "both pieces kill \( \cvec{x}^{\perp} \)". A symmetric matrix that kills \( \cvec{x}^\perp \) is a multiple of \( \cvec{x}\cvec{x}\tp \), and the trace fixes the multiple.
:::

::: {.proof}
Let \( \X \in \cD_n \). By @cor-spectral-real-matrix, \( \X = \sum_{i=1}^{n}\lambda_i\cvec{q}_i\cvec{q}_i\tp \) with \( (\cvec{q}_1, \dots, \cvec{q}_n) \) orthonormal and \( \lambda_i = \lambda_i(\X) \). Each \( \lambda_i \ge 0 \) by @thm-psd-characterizations, and \( \sum_i\lambda_i = \tr\X = 1 \), the trace being the sum of the eigenvalues. Dropping the zero terms, this writes \( \X \) as a convex combination of at most \( n \) matrices \( \cvec{q}_i\cvec{q}_i\tp \), which proves the last sentence.

**Only rank-one projections are extreme.** At least one eigenvalue of \( \X \) is positive, since the trace is \( 1 \). Suppose first that \( \X \) has at least two positive eigenvalues. As they are listed decreasingly, \( \lambda_1 \ge \lambda_2 > 0 \), and then \( 0 < \lambda_1 < 1 \), because the total is \( 1 \) and \( \lambda_2 \) is part of it. Put
\[
\Y = \frac{1}{1 - \lambda_1}\sum_{i=2}^{n}\lambda_i\cvec{q}_i\cvec{q}_i\tp .
\]
Its coefficients are non-negative and add up to \( 1 \), so \( \Y \in \cD_n \) by the convexity of \( \cD_n \), and \( \X = \lambda_1\cvec{q}_1\cvec{q}_1\tp + (1 - \lambda_1)\Y \). The two ends differ, since \( \cvec{q}_1\cvec{q}_1\tp\cvec{q}_1 = \cvec{q}_1 \) while \( \Y\cvec{q}_1 = \cvec{0} \) by orthonormality. So \( \X \) is not extreme. If instead \( \X \) has exactly one positive eigenvalue, that eigenvalue is the whole trace, \( 1 \), and \( \X = \cvec{q}_1\cvec{q}_1\tp \). So every extreme point has the form \( \cvec{x}\cvec{x}\tp \) with \( \norm{\cvec{x}} = 1 \).

**Every rank-one projection is extreme.** Let \( \norm{\cvec{x}} = 1 \) and \( \cvec{x}\cvec{x}\tp = \frac12(\B + \C) \) with \( \B, \C \in \cD_n \). For every \( \cvec{y} \) with \( \cvec{x}\tp\cvec{y} = 0 \),
\[
0 = (\cvec{x}\tp\cvec{y})^2 = \cvec{y}\tp\cvec{x}\cvec{x}\tp\cvec{y} = \tfrac12\,\cvec{y}\tp\B\cvec{y} + \tfrac12\,\cvec{y}\tp\C\cvec{y} ,
\]
a sum of two non-negative numbers, so \( \cvec{y}\tp\B\cvec{y} = 0 \), and \( \B\cvec{y} = \cvec{0} \) by @lem-psd-form-zero. Now let \( \cvec{v} \in \nR^n \) be arbitrary, and write \( \cvec{v} = (\cvec{x}\tp\cvec{v})\cvec{x} + \cvec{y} \) with \( \cvec{y} = \cvec{v} - (\cvec{x}\tp\cvec{v})\cvec{x} \), so that \( \cvec{x}\tp\cvec{y} = \cvec{x}\tp\cvec{v} - \cvec{x}\tp\cvec{v} = 0 \) because \( \cvec{x}\tp\cvec{x} = 1 \). Then \( \B\cvec{v} = (\cvec{x}\tp\cvec{v})\B\cvec{x} \) for every \( \cvec{v} \), that is, \( \B = (\B\cvec{x})\cvec{x}\tp \). Since \( \B \) is symmetric, also \( \B = \B\tp = \cvec{x}(\B\cvec{x})\tp \), and applying both expressions to \( \cvec{x} \) gives \( \B\cvec{x} = (\cvec{x}\tp\B\cvec{x})\,\cvec{x} \). Hence \( \B = c\,\cvec{x}\cvec{x}\tp \) with \( c = \cvec{x}\tp\B\cvec{x} \), and \( 1 = \tr\B = c\,\tr(\cvec{x}\cvec{x}\tp) = c \). So \( \B = \cvec{x}\cvec{x}\tp \), and by symmetry of the argument \( \C = \cvec{x}\cvec{x}\tp \). By @lem-extreme-midpoint, \( \cvec{x}\cvec{x}\tp \) is extreme. This proves the theorem.
:::

For instance, \( \X = \frac{1}{15}\begin{pmatrix} 9 & 2 \\ 2 & 6 \end{pmatrix} \) is symmetric with trace \( 1 \), and \( \X(2, 1) = \frac23(2, 1) \), \( \X(1, -2) = \frac13(1, -2) \). With \( \cvec{q}_1 = \frac{1}{\sqrt5}(2, 1) \) and \( \cvec{q}_2 = \frac{1}{\sqrt5}(1, -2) \), the proof's splitting is
\[
\begin{aligned}
\X &= \frac23\,\cvec{q}_1\cvec{q}_1\tp + \frac13\,\cvec{q}_2\cvec{q}_2\tp \\
&= \frac23\cdot\frac15\begin{pmatrix} 4 & 2 \\ 2 & 1 \end{pmatrix} + \frac13\cdot\frac15\begin{pmatrix} 1 & -2 \\ -2 & 4 \end{pmatrix} ,
\end{aligned}
\]
and the entries check: \( \frac{8 + 1}{15} = \frac{9}{15} \), \( \frac{4 - 2}{15} = \frac{2}{15} \), \( \frac{2 + 4}{15} = \frac{6}{15} \).

Here the spectral theorem handed us the decomposition promised by Minkowski's theorem, with at most \( n \) terms. Carathéodory's theorem, in the coset of symmetric matrices of trace \( 1 \), of dimension \( n(n+1)/2 - 1 \), would only have promised \( n(n+1)/2 \). Structure beats counting.

Now the promised instance of @cor-linear-max-at-extreme. For a real symmetric \( \A \), the function \( \X \mapsto \tr(\A\X) = \inner{\X}{\A} \) is linear on \( M_n(\nR) \), with \( \inner{\cdot}{\cdot} \) the Frobenius inner product.

::: {#exm-top-eigenvalue-over-density-matrices}
[The largest eigenvalue as a linear maximum]

Let \( \A \in M_n(\nR) \) be symmetric. Show that \( \lambda_1(\A) = \max\{\tr(\A\X) : \X \in \cD_n\} \), and find the maximum for \( \A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} \).
:::

::: {.solution}
The set \( \cD_n \) is non-empty, compact and convex, so by @cor-linear-max-at-extreme the maximum exists and is attained at an extreme point, which by @thm-extreme-density-matrices is \( \cvec{x}\cvec{x}\tp \) with \( \norm{\cvec{x}} = 1 \). There,
\[
\tr(\A\cvec{x}\cvec{x}\tp) = \tr(\cvec{x}\tp\A\cvec{x}) = \cvec{x}\tp\A\cvec{x} \le \lambda_1(\A)
\]
by the cyclic property of the trace and @lem-extreme-eigenvalues-quadratic-form. The bound is attained when \( \cvec{x} \) is a unit eigenvector for \( \lambda_1(\A) \), by the same lemma, so the maximum is \( \lambda_1(\A) \).

For the given \( \A \), \( \A(1, 1) = (3, 3) \) and \( \A(1, -1) = (1, -1) \), so \( \lambda_1(\A) = 3 \), and the maximizer is \( \cvec{x}\cvec{x}\tp \) with \( \cvec{x} = \frac{1}{\sqrt2}(1, 1) \):
\[
\X = \frac12\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, \qquad
\A\X = \frac12\begin{pmatrix} 3 & 3 \\ 3 & 3 \end{pmatrix}, \qquad \tr(\A\X) = 3 .
\]
:::

This is the case \( k = 1 \) of Ky Fan's maximum principle (@thm-ky-fan); for \( k > 1 \), \( \tr(\Q\tp\A\Q) = \tr(\A\Q\Q\tp) \) is again linear in the projection \( \Q\Q\tp \), but this section does not show that the rank-\( k \) projections are the extreme points of any convex set.

## Doubly stochastic matrices

Chapter 9 met **stochastic** matrices, whose entries are non-negative and whose columns add up to \( 1 \) (@def-stochastic-matrix). Asking the rows to add up to \( 1 \) as well gives a set with remarkable corners.

::: {#def-doubly-stochastic}
[Doubly Stochastic Matrix]

A matrix \( \M \in M_n(\nR) \) is **doubly stochastic** if all its entries are non-negative and **every** row and **every** column adds up to \( 1 \). We write \( \Omega_n \) for the set of doubly stochastic \( n \times n \) matrices.
:::

Every permutation matrix \( \P_\sigma \) is doubly stochastic, since it has exactly one \( 1 \) in each row and each column and zeros elsewhere (the remark after @def-permutation-matrix). So is \( \frac1n\J \), the matrix with every entry \( \frac1n \). The set \( \Omega_n \) is convex, since non-negativity and the \( 2n \) linear conditions on sums survive convex combinations. It is compact in \( M_n(\nR) \): its entries lie in \( [0, 1] \), so it is bounded, and each defining condition, being a non-strict inequality or a linear equation in the entries, survives limits. By Minkowski's theorem, \( \Omega_n \) is the hull of its extreme points, and the natural candidates are the permutation matrices.

::: {#prp-permutation-matrices-extreme}
[Permutation Matrices Are Extreme]

Every permutation matrix is an extreme point of \( \Omega_n \).
:::

::: {.idea}
Non-negative entries cannot cancel, so a zero of \( \P \) forces zeros in both pieces, and the row sums then leave no freedom.
:::

::: {.proof}
Let \( \P = \P_\sigma \) and \( \P = t\A + (1 - t)\B \) with \( \A, \B \in \Omega_n \) and \( 0 < t < 1 \). Wherever \( \P \) has a zero entry, \( 0 = t\,a_{ij} + (1 - t)\,b_{ij} \) with both terms non-negative, so \( a_{ij} = b_{ij} = 0 \). Each row of \( \A \) therefore has at most one non-zero entry, in the position where \( \P \) has its \( 1 \), and since the row adds up to \( 1 \), that entry is \( 1 \). So \( \A = \P \), and likewise \( \B = \P \).
:::

The proof never used the column sums. The converse is much deeper.

**Birkhoff's theorem.** *The extreme points of \( \Omega_n \) are exactly the \( n! \) permutation matrices. Equivalently, every doubly stochastic matrix is a convex combination of permutation matrices.*

The two forms are equivalent by what we have. If the permutation matrices are all the extreme points, Minkowski's theorem (@thm-minkowski-extreme) makes \( \Omega_n \) their hull. Conversely, if \( \Omega_n \) is the hull of the permutation matrices, @prp-extreme-points-of-hull puts every extreme point among them, and @prp-permutation-matrices-extreme shows that each of them is one. We do not prove Birkhoff's theorem here; Chapter 19 does. For \( n = 2 \) it can be checked by hand, as the next Quick check shows.

::: {.check}
Show that every \( \M \in \Omega_2 \) has the form \( \begin{pmatrix} t & 1 - t \\ 1 - t & t \end{pmatrix} \) with \( 0 \le t \le 1 \), and deduce Birkhoff's theorem for \( n = 2 \).
:::

::: {.solution}
Let \( t = m_{11} \). The first row sum gives \( m_{12} = 1 - t \), the first column sum gives \( m_{21} = 1 - t \), and the second row sum gives \( m_{22} = 1 - (1 - t) = t \). Non-negativity gives \( 0 \le t \le 1 \). So
\[
\M = t\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} + (1 - t)\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} ,
\]
a convex combination of the two \( 2 \times 2 \) permutation matrices. Hence \( \Omega_2 \) is the segment between them, and its extreme points are its two ends.
:::

Birkhoff's theorem would also give a second route to Schur's theorem, @thm-schur-majorization, which Chapter 17 §08 proved without it. If \( \A = \Q\D\Q\tp \) with \( \Q \) orthogonal and \( \D = \diag(\lambda_1(\A), \dots, \lambda_n(\A)) \) (@cor-spectral-real-matrix, after reordering), then \( \cvec{d}(\A) = \S\cvec{\lambda}(\A) \) with \( \S = (q_{ij}^2) \), doubly stochastic because the rows and columns of \( \Q \) are unit vectors, so \( \cvec{d}(\A) \) would be an average of rearrangements of \( \cvec{\lambda}(\A) \), each majorized by \( \cvec{\lambda}(\A) \), hence majorized by \( \cvec{\lambda}(\A) \) itself by @exm-majorization-set-convex.

## When the extreme points are not closed

In every example so far, the extreme points have formed a closed set: finitely many points, a sphere, or the rank-one projections. That is not always so.

::: {#exm-extreme-points-not-closed}
[A double cone over a circle]

In \( \nR^3 \), let \( \Gamma = \{(1, 0, 0) + (\cvec{u}, 0) : \cvec{u} \in \nR^2,\ \norm{\cvec{u}} = 1\} \) be the circle of radius \( 1 \) centered at \( (1, 0, 0) \) in the plane \( x_3 = 0 \), where \( (\cvec{u}, 0) = (u_1, u_2, 0) \); it passes through the origin, at \( \cvec{u} = (-1, 0) \). Let \( \cvec{p} = (0, 0, 1) \), \( \cvec{q} = (0, 0, -1) \), \( S = \Gamma \cup \{\cvec{p}, \cvec{q}\} \) and \( K = \conv S \). Show that \( K \) is compact and convex, that
\[
\operatorname{ext} K = (\Gamma \setminus \{\cvec{0}\}) \cup \{\cvec{p}, \cvec{q}\} ,
\]
and that this set is not closed.
:::

::: {.solution}
*Compact and convex.* \( K \) is convex as a convex hull. The set \( S \) is bounded and closed: a limit of points of \( \Gamma \) satisfies the closed conditions \( (x_1 - 1)^2 + x_2^2 = 1 \) and \( x_3 = 0 \), which describe \( \Gamma \), and adding two points keeps it closed. So \( S \) is compact, and \( K \) is compact by @cor-hull-of-compact-is-compact.

*The candidates.* By @prp-extreme-points-of-hull, \( \operatorname{ext} K \subseteq S \).

*The origin is not extreme.* \( \cvec{0} \in \Gamma \subseteq K \), and \( \cvec{0} = \frac12(\cvec{p} + \cvec{q}) \) with \( \cvec{p} \ne \cvec{q} \).

*The points \( \cvec{p} \) and \( \cvec{q} \) are extreme.* Let \( \varphi(\cvec{x}) = x_3 \). On \( S \), \( \varphi(\cvec{p}) = 1 \), \( \varphi(\cvec{q}) = -1 \) and \( \varphi = 0 \) on \( \Gamma \). A point \( \cvec{x} = \sum_i t_i\cvec{s}_i \) of \( K \), written as a convex combination with every \( t_i > 0 \) (@thm-convex-hull-combinations), has \( \varphi(\cvec{x}) = \sum_i t_i\varphi(\cvec{s}_i) \le 1 \), with equality only if every \( \cvec{s}_i = \cvec{p} \), that is, only if \( \cvec{x} = \cvec{p} \). So \( \varphi \le 1 \) on \( K \) with equality exactly at \( \cvec{p} \), and \( \cvec{p} \) is extreme by @prp-exposed-face (b). The same argument with \( -\varphi \) handles \( \cvec{q} \).

*The other points of \( \Gamma \) are extreme.* Fix \( \cvec{c} = (1, 0, 0) + (\cvec{u}, 0) \) with \( \cvec{c} \ne \cvec{0} \), that is, \( \cvec{u} \ne (-1, 0) \); then \( u_1 > -1 \), because a unit vector with \( u_1 = -1 \) is \( (-1, 0) \). Let \( \varphi(\cvec{x}) = \inner{\cvec{u}}{(x_1, x_2)} = u_1x_1 + u_2x_2 \), so that \( \varphi(\cvec{c}) = u_1 + \norm{\cvec{u}}^2 = u_1 + 1 \). For a point \( \cvec{s} = (1, 0, 0) + (\cvec{u}', 0) \) of \( \Gamma \),
\[
\varphi(\cvec{s}) = u_1 + \inner{\cvec{u}}{\cvec{u}'} \le u_1 + \norm{\cvec{u}}\norm{\cvec{u}'} = u_1 + 1
\]
by @thm-cauchy-schwarz. Equality forces \( (\cvec{u}, \cvec{u}') \) to be linearly dependent, so \( \cvec{u}' = \pm\cvec{u} \), and \( \cvec{u}' = -\cvec{u} \) would give \( \inner{\cvec{u}}{\cvec{u}'} = -1 \); so equality holds only at \( \cvec{u}' = \cvec{u} \), that is, at \( \cvec{s} = \cvec{c} \). Also \( \varphi(\cvec{p}) = \varphi(\cvec{q}) = 0 < 1 + u_1 = \varphi(\cvec{c}) \). So \( \varphi(\cvec{s}) < \varphi(\cvec{c}) \) for every \( \cvec{s} \in S \) other than \( \cvec{c} \). As before, a convex combination \( \cvec{x} = \sum_i t_i\cvec{s}_i \) with all \( t_i > 0 \) has \( \varphi(\cvec{x}) \le \varphi(\cvec{c}) \), with equality only if every \( \cvec{s}_i = \cvec{c} \). By @prp-exposed-face (b), \( \cvec{c} \) is extreme.

*Not closed.* For \( k \ge 1 \) let \( \cvec{c}_k = \bigl(1 - \sqrt{1 - 1/k^2},\ 1/k,\ 0\bigr) \). It is \( (1, 0, 0) + (\cvec{u}_k, 0) \) with \( \cvec{u}_k = \bigl(-\sqrt{1 - 1/k^2}, 1/k\bigr) \), a unit vector, so \( \cvec{c}_k \in \Gamma \); and \( \cvec{c}_k \ne \cvec{0} \), as its second entry is \( 1/k \). So every \( \cvec{c}_k \) is extreme. For \( 0 \le h \le 1 \) we have \( (1 - h)^2 \le 1 - h \), hence \( 1 - h \le \sqrt{1 - h} \le 1 \) and \( 0 \le 1 - \sqrt{1 - h} \le h \). With \( h = 1/k^2 \), the first entry of \( \cvec{c}_k \) lies in \( [0, 1/k^2] \), so \( \cvec{c}_k \to \cvec{0} \), which is not extreme. So \( \operatorname{ext} K \) contains a sequence converging to a point outside it, and it is not closed (@def-closed-set).
:::

Geometrically, \( K \) is a double cone over the disk bounded by \( \Gamma \), with apexes \( \cvec{p} \) and \( \cvec{q} \). The segment from \( \cvec{p} \) to \( \cvec{q} \) touches the rim of the disk at the origin, which robs the origin of its extremeness while leaving its neighbors on the circle intact. So the set of extreme points of a compact convex set need not be closed, and hence need not be compact.

## Exercises

### A. Check your understanding

:::: {#exr-extreme-points-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. State the definition of an extreme point of a convex set \( C \subseteq V \).
2. True or false: every boundary point of a compact convex set in \( \nR^2 \) is an extreme point. Justify your answer.
3. True or false: there is a non-empty closed convex subset of \( \nR^2 \) with no extreme points. Justify your answer.
4. State @thm-minkowski-extreme, and name the two facts from Chapter 16's introduction that its proof uses.
5. True or false: if \( K = \conv S \) with \( S \) finite, then every point of \( S \) is an extreme point of \( K \). Justify your answer.
:::
::::

::: {.solution}
(a) A point \( \elem{x} \in C \) is extreme if \( \elem{x} = t\elem{y} + (1 - t)\elem{z} \) with \( \elem{y}, \elem{z} \in C \) and \( 0 < t < 1 \) forces \( \elem{y} = \elem{z} = \elem{x} \).

(b) False. In the square \( [-1, 1]^2 \), the point \( (1, 0) \) is on the boundary, since \( (1 + \varepsilon, 0) \) lies outside for every \( \varepsilon > 0 \), but it is the midpoint of \( (1, 1) \) and \( (1, -1) \), both in the square.

(c) True. The closed half-plane \( \{x_2 \ge 0\} \) is one: each of its points \( \cvec{x} \) is the midpoint of \( \cvec{x} \pm \cvec{e}_1 \), which lie in it. A line is another.

(d) A compact convex subset \( K \) of a finite-dimensional real inner product space is the convex hull of its extreme points. The proof uses (A3), to see that the set of \( t \) with \( \elem{x} + t\elem{u} \in K \) is compact, and (A4), the extreme value theorem, to find its smallest and largest elements.

(e) False. Take \( S = \{0, 1, 2\} \subseteq \nR \). Then \( K = [0, 2] \), whose extreme points are \( 0 \) and \( 2 \); the point \( 1 = \frac12(0 + 2) \) of \( S \) is not extreme. What is true is the reverse inclusion \( \operatorname{ext} K \subseteq S \) (@prp-extreme-points-of-hull).
:::

### B. Practice

:::: {#exr-extreme-points-b1}
[B1: Finding extreme points]

Determine the extreme points of each of the following convex subsets of \( \nR^2 \). Justify your answer.

::: {.enumerate options="label=(\alph*)"}
1. \( \conv\{(0,0), (4,0), (0,2), (2,1), (1,1)\} \).
2. \( P = \{(x, y) : x^2 \le y \le 1\} \).
3. The strip \( \{(x, y) : 0 \le y \le 1\} \).
:::

*Hint: for (b), use @prp-exposed-face (b) with a tangent line.*
::::

::: {.solution}
(a) By @prp-extreme-points-of-hull, every extreme point is one of the five listed points. The point \( (2, 1) = \frac12\bigl((4,0) + (0,2)\bigr) \) is not extreme. Neither is \( (1, 1) = \frac12\bigl((2, 1) + (0, 1)\bigr) \), since \( (0, 1) = \frac12\bigl((0,0) + (0,2)\bigr) \) lies in the hull, and \( (2,1) \ne (0,1) \). The three corners are extreme: each is the unique maximizer over the five points of a linear function, namely \( -x - y \), \( x \) and \( y \) respectively, hence the unique maximizer over the hull by the convex-combination argument of @exm-extreme-points-not-closed, and @prp-exposed-face (b) applies. So the extreme points are \( (0,0) \), \( (4,0) \) and \( (0,2) \).

(b) *Points \( (a, a^2) \) with \( -1 \le a \le 1 \) are extreme.* Let \( \varphi(x, y) = 2ax - y \). For \( (x, y) \in P \),
\[
\varphi(x, y) \le 2ax - x^2 = a^2 - (x - a)^2 \le a^2 ,
\]
with equality only if \( x = a \) and \( y = x^2 = a^2 \). So \( (a, a^2) \) is the unique maximizer of \( \varphi \) over \( P \), and it lies in \( P \) because \( a^2 \le 1 \). By @prp-exposed-face (b) it is extreme.

*No other point is extreme.* Let \( (x, y) \in P \) with \( y \ne x^2 \), so \( x^2 < y \le 1 \). If \( y < 1 \), let \( \varepsilon = \min(y - x^2, 1 - y) > 0 \); then \( (x, y \pm \varepsilon) \in P \) and \( (x, y) \) is their midpoint. If \( y = 1 \), then \( \lvert x \rvert < 1 \); let \( \varepsilon = 1 - \lvert x \rvert > 0 \); then \( (x \pm \varepsilon)^2 \le (\lvert x\rvert + \varepsilon)^2 = 1 \), so \( (x \pm \varepsilon, 1) \in P \), and \( (x, 1) \) is their midpoint. So \( \operatorname{ext} P = \{(a, a^2) : -1 \le a \le 1\} \).

(c) None: every point \( \cvec{x} \) of the strip is the midpoint of \( \cvec{x} \pm \cvec{e}_1 \), which lie in the strip. The strip is closed and convex but not bounded, so Minkowski's theorem (@thm-minkowski-extreme) does not apply.
:::

:::: {#exr-extreme-points-b2}
[B2: A density matrix split into pure pieces]

Let
\[
\X = \begin{pmatrix} 1/2 & 1/4 \\ 1/4 & 1/2 \end{pmatrix}, \qquad
\Y = \frac12\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, \qquad
\Z = \begin{pmatrix} 1/2 & 1 \\ 1 & 1/2 \end{pmatrix} .
\]

::: {.enumerate options="label=(\alph*)"}
1. For each of the three matrices, decide whether it lies in \( \cD_2 \), and if so whether it is an extreme point.
2. Write \( \X \) as a convex combination of two extreme points of \( \cD_2 \).
:::
::::

::: {.solution}
(a) All three are symmetric with trace \( 1 \). For \( \X \): \( \X(1, 1) = \frac34(1, 1) \) and \( \X(1, -1) = \frac14(1, -1) \), so its eigenvalues are \( \frac34 \) and \( \frac14 \), both non-negative. Hence \( \X \in \cD_2 \) (@thm-psd-characterizations), and it has two positive eigenvalues, so it is **not** extreme by @thm-extreme-density-matrices. For \( \Y \): \( \Y = \cvec{x}\cvec{x}\tp \) with \( \cvec{x} = \frac{1}{\sqrt2}(1, 1) \), a unit vector, so \( \Y \in \cD_2 \) and it **is** extreme. For \( \Z \): \( \det\Z = \frac14 - 1 = -\frac34 < 0 \), so the product of its eigenvalues is negative and one of them is negative. Hence \( \Z \) is not positive semidefinite, and \( \Z \notin \cD_2 \).

(b) With the unit eigenvectors \( \cvec{q}_1 = \frac{1}{\sqrt2}(1, 1) \) and \( \cvec{q}_2 = \frac{1}{\sqrt2}(1, -1) \),
\[
\begin{aligned}
\X &= \frac34\,\cvec{q}_1\cvec{q}_1\tp + \frac14\,\cvec{q}_2\cvec{q}_2\tp \\
&= \frac34\cdot\frac12\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} + \frac14\cdot\frac12\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} .
\end{aligned}
\]
The entries check: the diagonal is \( \frac38 + \frac18 = \frac12 \) and the off-diagonal is \( \frac38 - \frac18 = \frac14 \). The weights \( \frac34, \frac14 \) are non-negative and add up to \( 1 \), and both matrices are extreme points by @thm-extreme-density-matrices.
:::

:::: {#exr-extreme-points-b3}
[B3: A doubly stochastic matrix from permutations]

Let
\[
\M = \frac16\begin{pmatrix} 3 & 2 & 1 \\ 1 & 3 & 2 \\ 2 & 1 & 3 \end{pmatrix} .
\]

::: {.enumerate options="label=(\alph*)"}
1. Check that \( \M \in \Omega_3 \).
2. Write \( \M \) as a convex combination of three permutation matrices. Hence explain why \( \M \) is not an extreme point of \( \Omega_3 \).
:::
::::

::: {.solution}
(a) The entries are non-negative. Each row of \( 6\M \) is a rearrangement of \( 3, 2, 1 \), and so is each column (the columns are \( (3,1,2) \), \( (2,3,1) \), \( (1,2,3) \)), so every row and column of \( \M \) adds up to \( 6/6 = 1 \).

(b) The entries equal to \( 3 \) sit on the diagonal, the entries equal to \( 2 \) in positions \( (1,2), (2,3), (3,1) \), and the entries equal to \( 1 \) in positions \( (1,3), (2,1), (3,2) \). Each of these three patterns has exactly one position in each row and each column, so each is a permutation matrix:
\[
\P = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix} , \qquad
\P^2 = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} ,
\]
and \( \I \). Hence
\[
\M = \frac12\,\I + \frac13\,\P + \frac16\,\P^2 ,
\]
with weights non-negative and adding up to \( 1 \). Since \( \M = \frac12\I + \frac12\bigl(\frac23\P + \frac13\P^2\bigr) \), with \( \frac23\P + \frac13\P^2 \in \Omega_3 \) by convexity and different from \( \I \) (its diagonal is zero), \( \M \) is the midpoint of two distinct points of \( \Omega_3 \) and is not extreme.
:::

### C. Going deeper

:::: {#exr-extreme-points-c1}
[C1: Deleting an extreme point]

Let \( C \subseteq V \) be convex and \( \elem{x} \in C \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( \elem{x} \) is an extreme point of \( C \) if and only if \( C \setminus \{\elem{x}\} \) is convex.
2. Deduce that \( \elem{x} \) is an extreme point of \( C \) if and only if \( \elem{x} \notin \conv(C \setminus \{\elem{x}\}) \).
:::
::::

::: {.solution}
(a) \( (\imp) \) Let \( \elem{y}, \elem{z} \in C \setminus \{\elem{x}\} \) and \( 0 \le t \le 1 \). The point \( \elem{w} = t\elem{y} + (1 - t)\elem{z} \) lies in \( C \) by convexity. If \( t = 0 \) or \( t = 1 \), \( \elem{w} \) is \( \elem{z} \) or \( \elem{y} \), which is not \( \elem{x} \). If \( 0 < t < 1 \) and \( \elem{w} = \elem{x} \), extremality would give \( \elem{y} = \elem{x} \), which is false. So \( \elem{w} \ne \elem{x} \), and \( \elem{w} \in C \setminus \{\elem{x}\} \).

\( (\impby) \) Suppose \( \elem{x} = t\elem{y} + (1 - t)\elem{z} \) with \( \elem{y}, \elem{z} \in C \), \( 0 < t < 1 \), and not both equal to \( \elem{x} \). If exactly one of them, say \( \elem{z} \), equals \( \elem{x} \), then \( \elem{x} = t\elem{y} + (1 - t)\elem{x} \), so \( t(\elem{y} - \elem{x}) = \elem{0} \) and \( \elem{y} = \elem{x} \), a contradiction. So neither equals \( \elem{x} \), both lie in \( C \setminus \{\elem{x}\} \), and their combination \( \elem{x} \) does not: \( C \setminus \{\elem{x}\} \) is not convex.

(b) If \( \elem{x} \) is extreme, \( C \setminus \{\elem{x}\} \) is convex by (a), so it is its own hull (@def-convex-hull), which does not contain \( \elem{x} \). If \( \elem{x} \) is not extreme, (a) gives \( \elem{y}, \elem{z} \in C \setminus \{\elem{x}\} \) and \( t \in [0, 1] \) with \( t\elem{y} + (1 - t)\elem{z} \notin C \setminus \{\elem{x}\} \); this point lies in \( C \), so it is \( \elem{x} \), and \( \elem{x} \in \conv(C \setminus \{\elem{x}\}) \).
:::

:::: {#exr-extreme-points-c2}
[C2: Every contraction is an average of orthogonal matrices]

Let \( \cB = \{\A \in M_n(\nR) : \norm{\A}_2 \le 1\} \), the unit ball of the operator \( 2 \)-norm (@def-operator-norm), so that \( \A \in \cB \) exactly when \( \norm{\A\cvec{x}} \le \norm{\cvec{x}} \) for every \( \cvec{x} \in \nR^n \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that every orthogonal matrix is an extreme point of \( \cB \).
2. Prove that every \( \A \in \cB \) that is not orthogonal is **not** an extreme point of \( \cB \).
3. Deduce that every \( \A \in \cB \) is a convex combination of orthogonal matrices.
:::

*Hint for (b): use the singular value decomposition (@thm-svd) and change only the smallest singular value.*
::::

::: {.solution}
(a) Let \( \Q \) be orthogonal and \( \Q = \frac12(\B + \C) \) with \( \B, \C \in \cB \). Let \( \cvec{x} \) be a unit vector. Then \( \Q\cvec{x} \) is a unit vector, \( \B\cvec{x} \) and \( \C\cvec{x} \) lie in the Euclidean unit ball \( B_2 \), and \( \Q\cvec{x} = \frac12(\B\cvec{x} + \C\cvec{x}) \). By @exm-extreme-points-unit-balls (c), \( \Q\cvec{x} \) is an extreme point of \( B_2 \), so \( \B\cvec{x} = \C\cvec{x} \) by @lem-extreme-midpoint. This holds for every unit \( \cvec{x} \), hence for every \( \cvec{x} \) by scaling, so \( \B = \C \). By @lem-extreme-midpoint again, \( \Q \) is extreme.

(b) By @thm-svd, \( \A = \U\vSigma\V\tp \) with \( \U, \V \) orthogonal and \( \vSigma = \diag(\sigma_1, \dots, \sigma_n) \), \( \sigma_1 \ge \dots \ge \sigma_n \ge 0 \), and \( \sigma_1 = \norm{\A}_2 \le 1 \) by @thm-operator-norm-formulas (c). If \( \sigma_n = 1 \), then every \( \sigma_i = 1 \) and \( \A = \U\V\tp \) is orthogonal. So \( \sigma_n < 1 \). Put \( \varepsilon = 1 - \sigma_n > 0 \), let \( \cvec{u}_n, \cvec{v}_n \) be the last columns of \( \U, \V \), and \( \A_{\pm} = \A \pm \varepsilon\,\cvec{u}_n\cvec{v}_n\tp = \U\D_{\pm}\V\tp \) with \( \D_{\pm} = \diag(\sigma_1, \dots, \sigma_{n-1}, \sigma_n \pm \varepsilon) \). The last diagonal entries are \( 1 \) and \( 2\sigma_n - 1 \in [-1, 1) \), so every diagonal entry \( d_i \) of \( \D_\pm \) has \( \lvert d_i\rvert \le 1 \). Since \( \U \) and \( \V\tp \) preserve Euclidean length,
\[
\norm{\A_{\pm}\cvec{x}} = \norm{\D_{\pm}\V\tp\cvec{x}} \le \norm{\V\tp\cvec{x}} = \norm{\cvec{x}} ,
\]
the inequality because \( \D_\pm \) multiplies each coordinate by a number of absolute value at most \( 1 \). So \( \A_{\pm} \in \cB \), \( \A = \frac12(\A_+ + \A_-) \), and \( \A_+ \ne \A_- \) because \( \cvec{u}_n\cvec{v}_n\tp \ne \O \). Hence \( \A \) is not extreme.

(c) \( \cB \) is convex, being the unit ball of a norm (the remark after @def-unit-ball). It is closed and bounded for \( \norm{\cdot}_2 \): if \( \norm{\A_j - \A}_2 \to 0 \) with \( \norm{\A_j}_2 \le 1 \), then \( \norm{\A}_2 \le \norm{\A_j}_2 + \norm{\A - \A_j}_2 \le 1 + \norm{\A - \A_j}_2 \) for every \( j \), and letting \( j \to \infty \) gives \( \norm{\A}_2 \le 1 \). By @cor-closed-bounded-compact it is compact for the Frobenius norm as well. By (a) and (b), \( \operatorname{ext}\cB \) is the set of orthogonal matrices, and @thm-minkowski-extreme gives \( \cB = \conv(\Orth(n)) \).
:::

:::: {#exr-extreme-points-c3}
[C3: The corners of the Loewner interval]

Let \( \cE = \{\X \in M_n(\nR) : \X\tp = \X,\ \O \preceq \X \preceq \I\} \), where \( \X \preceq \I \) means \( \I - \X \succeq \O \) (@def-loewner-order).

::: {.enumerate options="label=(\alph*)"}
1. Prove that every symmetric \( \P \) with \( \P^2 = \P \), that is, every orthogonal projection, is an extreme point of \( \cE \).
2. Prove that no other point of \( \cE \) is extreme.
3. Deduce that every \( \X \in \cE \) is a convex combination of orthogonal projections, and give such a combination for \( \X = \diag(\frac12, \frac14) \).
:::

*Hint for (a): use @lem-psd-form-zero twice, once on \( \ker\P \) and once on \( \im\P \).*
::::

::: {.solution}
(a) First, \( \P \in \cE \): its eigenvalues satisfy \( \lambda^2 = \lambda \), so each is \( 0 \) or \( 1 \), and \( \P \) and \( \I - \P \) have eigenvalues in \( \{0, 1\} \), hence are positive semidefinite (@thm-psd-characterizations). Let \( \P = \frac12(\A + \B) \) with \( \A, \B \in \cE \). If \( \P\cvec{x} = \cvec{0} \), then \( 0 = \cvec{x}\tp\P\cvec{x} = \frac12\cvec{x}\tp\A\cvec{x} + \frac12\cvec{x}\tp\B\cvec{x} \) with both terms \( \ge 0 \), so \( \cvec{x}\tp\A\cvec{x} = 0 \) and \( \A\cvec{x} = \cvec{0} \) by @lem-psd-form-zero. If \( \P\cvec{x} = \cvec{x} \), then \( 0 = \cvec{x}\tp(\I - \P)\cvec{x} = \frac12\cvec{x}\tp(\I - \A)\cvec{x} + \frac12\cvec{x}\tp(\I - \B)\cvec{x} \), so \( \cvec{x}\tp(\I - \A)\cvec{x} = 0 \) and, since \( \I - \A \succeq \O \), \( (\I - \A)\cvec{x} = \cvec{0} \), that is, \( \A\cvec{x} = \cvec{x} \). Every \( \cvec{v} \in \nR^n \) is \( (\cvec{v} - \P\cvec{v}) + \P\cvec{v} \), where \( \P(\cvec{v} - \P\cvec{v}) = \cvec{0} \) and \( \P(\P\cvec{v}) = \P\cvec{v} \). So \( \A\cvec{v} = \cvec{0} + \P\cvec{v} = \P\cvec{v} \) for every \( \cvec{v} \), and \( \A = \P \); then \( \B = 2\P - \A = \P \). By @lem-extreme-midpoint, \( \P \) is extreme.

(b) Let \( \X \in \cE \) not be idempotent. By @cor-spectral-real-matrix, \( \X = \sum_i\lambda_i\cvec{q}_i\cvec{q}_i\tp \) with \( \cvec{q}_i \) orthonormal, and every \( \lambda_i \in [0, 1] \) because \( \X \succeq \O \) and \( \I - \X \succeq \O \) have eigenvalues \( \lambda_i \) and \( 1 - \lambda_i \). If every \( \lambda_i \) were \( 0 \) or \( 1 \), \( \X^2 = \sum_i\lambda_i^2\cvec{q}_i\cvec{q}_i\tp = \X \); so some \( \lambda_1 \), say, lies strictly between \( 0 \) and \( 1 \). Put \( \varepsilon = \min(\lambda_1, 1 - \lambda_1) > 0 \) and \( \X_\pm = \X \pm \varepsilon\cvec{q}_1\cvec{q}_1\tp \). These have the same eigenvectors, with \( \lambda_1 \) replaced by \( \lambda_1 \pm \varepsilon \in [0, 1] \), so \( \X_\pm \in \cE \); they differ, and \( \X \) is their midpoint.

(c) \( \cE \) is convex (both conditions survive convex combinations, as for \( \cD_n \)), closed (each condition survives limits), and bounded (its eigenvalues lie in \( [0, 1] \), so \( \norm{\X}_F^2 = \sum_i\lambda_i^2 \le n \)). By (a), (b) and @thm-minkowski-extreme, \( \cE \) is the convex hull of the orthogonal projections. For \( \X = \diag(\frac12, \frac14) \), reading off the eigenvalues in layers,
\[
\X = \frac14\,\I + \frac14\diag(1, 0) + \frac12\,\O ,
\]
a convex combination of the projections \( \I \), \( \diag(1, 0) \) and \( \O \) with weights \( \frac14, \frac14, \frac12 \). The diagonal entries check: \( \frac14 + \frac14 = \frac12 \) and \( \frac14 \).
:::
