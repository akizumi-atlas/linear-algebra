# Cones and Farkas's Lemma

Chapter 3 answered one question about a linear system completely: \( \A\cvec{x} = \cvec{b} \) has a solution exactly when \( \cvec{b} \) lies in the column space of \( \A \) (@thm-consistent-iff-column-span). Its applications section then hit a wall. Traffic flows cannot be negative, and once the unknowns are required to satisfy \( \cvec{x} \ge \cvec{0} \), the column space is the wrong set to look in. This section finds the right set, which is a **cone**, and answers the new question with the separation theorems of §03: either \( \A\cvec{x} = \cvec{b} \) has a non-negative solution, or a single vector \( \cvec{y} \) certifies that it has none. That is Farkas's lemma, and the next two sections run on it.

One step is harder than it looks. Separation needs a **closed** set, and nothing proved so far says that the relevant cone is closed. Most of the work goes into that step, and the last part of the section shows, with an explicit cone, that it can really fail.

**Throughout, the field is \( \nR \).** Vectors in \( \nR^n \) are columns, \( \inner{\cvec{x}}{\cvec{y}} = \cvec{y}\tp\cvec{x} \) is the standard inner product, and \( \norm{\cdot} \) is the Euclidean norm it induces, the norm that @thm-nearest-point uses. Convergence \( \cvec{y}_k \to \cvec{y} \) means \( \norm{\cvec{y}_k - \cvec{y}} \to 0 \), and "closed" is meant in the sequential sense of @def-closed-set: a set \( S \) is closed when every limit of a convergent sequence of points of \( S \) again lies in \( S \). Convergence in this norm is entrywise convergence, by the elementary bound
\[
\lvert y_i\rvert \ \le\ \norm{\cvec{y}} \ \le\ \lvert y_1\rvert + \dots + \lvert y_n\rvert \qquad \text{for } \cvec{y} \in \nR^n \text{ and } 1 \le i \le n .
\]{#eq-euclidean-entry-bound}
The left inequality holds because \( y_i^2 \le y_1^2 + \dots + y_n^2 \), and the right one is the triangle inequality for \( \cvec{y} = y_1\cvec{e}_1 + \dots + y_n\cvec{e}_n \). Applied to \( \cvec{y}_k - \cvec{y} \), with the algebra of limits of Chapter 16's introduction on the right, it shows that \( \norm{\cvec{y}_k - \cvec{y}} \to 0 \) exactly when every entry of \( \cvec{y}_k - \cvec{y} \) tends to \( 0 \).

## Convex cones

For a vector with real entries we write \( \cvec{x} \ge \cvec{0} \) when **every entry** of \( \cvec{x} \) is \( \ge 0 \), and \( \cvec{x} > \cvec{0} \) when every entry is \( > 0 \). The set
\[
\nR^m_{\ge 0} = \{ \cvec{x} \in \nR^m : \cvec{x} \ge \cvec{0} \}
\]
is the **non-negative orthant**. The relation \( \cvec{x} \ge \cvec{0} \) is an entrywise statement about a vector, and it has nothing to do with the Loewner order \( \A \succeq \O \) of Chapter 13, which is a statement about a matrix.

Here is the question. Let \( \A \in M_{m \times n}(\nR) \) have columns \( \cvec{a}_1, \dots, \cvec{a}_n \). By @thm-matrix-times-vector-columns, \( \A\cvec{x} = x_1\cvec{a}_1 + \dots + x_n\cvec{a}_n \), so
\[
\{ \cvec{b} \in \nR^m : \A\cvec{x} = \cvec{b} \text{ for some } \cvec{x} \ge \cvec{0} \}
= \{ x_1\cvec{a}_1 + \dots + x_n\cvec{a}_n : \text{every } x_j \ge 0 \} .
\]
Without the sign condition this set would be the span of the columns, a subspace. With it, the set is closed under addition and under multiplication by **non-negative** scalars, but not under multiplication by \( -1 \). Such sets turn up whenever quantities cannot be negative, so they get a name.

*A cone is a set you may stretch and add in, but never reflect.*

::: {#def-convex-cone}
[Convex Cone]

Let \( V \) be a vector space over \( \nR \). A subset \( K \subseteq V \) is a **convex cone** if \( K \) is **non-empty** and
\[
a\elem{u} + b\elem{v} \in K \qquad \text{for all } \elem{u}, \elem{v} \in K \text{ and all real } a, b \ge 0 .
\]
:::

In words: a convex cone contains every **non-negative** combination of two of its members, and hence, by induction on the number of terms, every non-negative combination of finitely many of its members. Three special cases unpack the single condition. Taking \( a = b = 0 \) shows \( \elem{0} \in K \), so every convex cone contains the origin. Taking \( b = 0 \) shows that \( K \) is closed under multiplication by non-negative scalars. Taking \( a = b = 1 \) shows that it is closed under addition, and conversely a non-empty set with these two closure properties is a convex cone.

A convex cone is a convex set in the sense of @def-convex-set: take \( a = 1 - t \) and \( b = t \) with \( 0 \le t \le 1 \). The converse fails, and the next examples show how.

**Examples.** Each is checked against the one condition of the definition.

- **The orthant.** If \( \cvec{u}, \cvec{v} \ge \cvec{0} \) and \( a, b \ge 0 \), then every entry of \( a\cvec{u} + b\cvec{v} \) is a sum of products of non-negative numbers, so \( a\cvec{u} + b\cvec{v} \ge \cvec{0} \). Hence \( \nR^m_{\ge 0} \) is a convex cone.
- **A half-space through the origin.** Fix \( \cvec{a} \in \nR^n \) and let \( H = \{ \cvec{x} : \inner{\cvec{x}}{\cvec{a}} \ge 0 \} \). If \( \cvec{u}, \cvec{v} \in H \) and \( a, b \ge 0 \), then \( \inner{a\cvec{u} + b\cvec{v}}{\cvec{a}} = a\inner{\cvec{u}}{\cvec{a}} + b\inner{\cvec{v}}{\cvec{a}} \ge 0 \). So \( H \) is a convex cone. When \( \cvec{a} \ne \cvec{0} \) it is one of the two closed half-spaces bounded by the hyperplane \( \cvec{a}^{\perp} \).
- **The ice-cream cone.** In \( \nR^{n+1} \), write vectors as \( (\cvec{x}, t) \) with \( \cvec{x} \in \nR^n \) and \( t \in \nR \), and let \( L = \{ (\cvec{x}, t) : \norm{\cvec{x}}_2 \le t \} \). If \( (\cvec{x}, t), (\cvec{y}, s) \in L \) and \( a, b \ge 0 \), the triangle inequality and homogeneity of the norm (@def-norm) give \( \norm{a\cvec{x} + b\cvec{y}}_2 \le a\norm{\cvec{x}}_2 + b\norm{\cvec{y}}_2 \le at + bs \). So \( L \) is a convex cone. In \( \nR^3 \) it is the round solid cone that gives the family its name.
- **Positive semidefinite matrices.** In the real vector space of real symmetric \( n \times n \) matrices, the set of \( \A \succeq \O \) is a convex cone. This is part (a) of @exr-positive-definite-matrices-c2. Chapter 13 used the phrase there, and this is the definition it was using.
- **Degenerate cases.** \( \{\elem{0}\} \) and \( V \) are convex cones. More generally, **every subspace is a convex cone**, since it is closed under all linear combinations and in particular the non-negative ones. A subspace is the extreme case of a cone that happens to be closed under reflection as well.

**Non-examples by minimal change.** In \( \nR^2 \), take the union of two opposite quadrants, \( Q = \{ \cvec{x} : x_1x_2 \ge 0 \} \). It is closed under non-negative scaling, since \( (ax_1)(ax_2) = a^2x_1x_2 \). The clause that fails is addition: \( (1, 0) \) and \( (0, -1) \) lie in \( Q \), but their sum \( (1, -1) \) does not. Or keep convexity and lose the scaling: the closed unit disc is convex, but \( 2\cvec{e}_1 \) is not in it. Or translate the orthant to \( \cvec{1} + \nR^2_{\ge 0} \): it is convex and closed under addition, but it does not contain \( \cvec{0} \).

**Why this definition.** The scalars must be non-negative. With all real scalars allowed, the definition becomes the definition of a subspace, and the sign information that started this section would be lost. The requirement \( \cvec{0} \in K \) is a convention that some authors drop: they call \( \{ \cvec{x} : \cvec{x} > \cvec{0} \} \) a cone as well. Including the origin costs nothing here and keeps the statements below free of exceptions.

::: {.warning}
**A convex cone need not be closed.** In \( \nR^2 \) let
\[
C = \{ (x, y) : x > 0 \} \cup \{ (0, 0) \} .
\]
It is a convex cone. Let \( \cvec{u}, \cvec{v} \in C \) and \( a, b \ge 0 \). The first entry of \( a\cvec{u} + b\cvec{v} \) is \( au_1 + bv_1 \ge 0 \). If it is positive, the vector lies in \( C \). If it is zero, then \( au_1 = 0 \) and \( bv_1 = 0 \); since the only member of \( C \) with first entry \( 0 \) is \( \cvec{0} \), this forces \( a\cvec{u} = \cvec{0} \) and \( b\cvec{v} = \cvec{0} \), and the sum is \( \cvec{0} \in C \). But \( (1/k, 1) \in C \) for every \( k \ge 1 \), while the limit \( (0, 1) \) is not in \( C \). Separating a point from a cone needs the cone to be closed, so closedness must be proved. This particular cone comes back at the end of the section as the image of a closed cone.
:::

The cones in the question at the start of this section are the simplest kind.

::: {#def-finitely-generated-cone}
[Finitely Generated Cone]

Let \( \elem{a}_1, \dots, \elem{a}_m \) be vectors in a real vector space \( V \). The **cone generated by** them is
\[
\operatorname{cone}(\elem{a}_1, \dots, \elem{a}_m) = \Bigl\{ \textstyle\sum_{i=1}^{m} x_i\elem{a}_i : x_1, \dots, x_m \ge 0 \Bigr\} .
\]
A cone of this form is **finitely generated**. For the empty list we set \( \operatorname{cone}() = \{\elem{0}\} \), the value of the empty sum. When \( V = \nR^n \) and \( \A \) is the matrix with columns \( \cvec{a}_1, \dots, \cvec{a}_m \), this is \( \{ \A\cvec{x} : \cvec{x} \in \nR^m_{\ge 0} \} \), and we also write it \( \operatorname{cone}(\A) \).
:::

It is a convex cone: a non-negative combination of two non-negative combinations of the \( \elem{a}_i \) is again one, with coefficients \( ax_i + bx'_i \ge 0 \). It is also the **smallest** convex cone containing \( \elem{a}_1, \dots, \elem{a}_m \), since any convex cone containing the \( \elem{a}_i \) contains all their non-negative combinations, by the remark after @def-convex-cone. The orthant is \( \operatorname{cone}(\cvec{e}_1, \dots, \cvec{e}_m) \). A subspace with basis \( \elem{v}_1, \dots, \elem{v}_k \) is \( \operatorname{cone}(\elem{v}_1, -\elem{v}_1, \dots, \elem{v}_k, -\elem{v}_k) \), since \( c\elem{v}_i \) is \( c\elem{v}_i \) or \( \lvert c\rvert(-\elem{v}_i) \) according to the sign of \( c \). The ice-cream cone is **not** finitely generated, a fact we shall neither need nor prove.

::: {.check}
Is \( \operatorname{cone}\bigl((1, 0), (1, 1), (0, 1)\bigr) \) in \( \nR^2 \) the same as \( \operatorname{cone}\bigl((1, 0), (0, 1)\bigr) \)? Is \( \operatorname{cone}\bigl((1, 0), (-1, 0)\bigr) \) a line or a half-line?
:::

::: {.solution}
Both cones are the quadrant \( \nR^2_{\ge 0} \). The second list's cone is the quadrant because \( x_1\cvec{e}_1 + x_2\cvec{e}_2 = (x_1, x_2) \). The first contains the second, and every generator of the first lies in the quadrant, which is a convex cone, so the first is contained in the quadrant too. A redundant generator changes nothing. The cone of \( (1, 0) \) and \( (-1, 0) \) is the whole \( x \)-axis \( \{ (t, 0) : t \in \nR \} \), a line: for \( t \ge 0 \) use \( t(1, 0) \), and for \( t < 0 \) use \( \lvert t\rvert(-1, 0) \).
:::

## The dual cone

A certificate that \( \A\cvec{x} = \cvec{b} \) has no non-negative solution will be a vector \( \cvec{y} \) that makes a non-negative inner product with every column of \( \A \) but a negative one with \( \cvec{b} \). Every non-negative combination of the columns then also has a non-negative inner product with \( \cvec{y} \), so \( \cvec{b} \) cannot be such a combination. The set of vectors \( \cvec{y} \) that pass the first test deserves a name.

*The dual cone of \( K \) is the set of directions that make an angle of at most \( 90^\circ \) with everything in \( K \).*

::: {#def-dual-cone}
[Dual Cone]

Let \( V \) be a finite-dimensional real inner product space and let \( S \subseteq V \) be **any** subset. The **dual cone** of \( S \) is
\[
S^{*} = \{ \elem{y} \in V : \inner{\elem{x}}{\elem{y}} \ge 0 \text{ for every } \elem{x} \in S \} .
\]
We write \( S^{**} \) for \( (S^{*})^{*} \).
:::

In words: \( \elem{y} \in S^{*} \) when the linear functional \( \inner{\cdot}{\elem{y}} \) is non-negative on the whole of \( S \), that is, when \( S \) lies in the closed half-space \( \{ \elem{x} : \inner{\elem{x}}{\elem{y}} \ge 0 \} \). The inner product is what places \( S^{*} \) inside \( V \) rather than in the dual space of Chapter 5 (@thm-functionals-on-fn is the case \( V = \nR^n \)).

::: {.warning}
**\( S^{*} \) is not the dual space.** The star here produces a subset of \( V \) itself, not a space of functionals, and it is defined for any subset, not only for a subspace. For a subspace \( U \) the dual cone is the orthogonal complement: if \( \inner{\elem{u}}{\elem{y}} \ge 0 \) for every \( \elem{u} \in U \), then applying this to \( -\elem{u} \in U \) gives \( \inner{\elem{u}}{\elem{y}} \le 0 \) as well, so \( \inner{\elem{u}}{\elem{y}} = 0 \), and the converse is immediate. So for a subspace we always write \( U^{\perp} \), never \( U^{*} \).
:::

The basic properties take one line each, and they explain why every dual cone is a good set to separate from.

::: {#prp-dual-cone-basic}
[Basic Properties of the Dual Cone]

Let \( V \) be a finite-dimensional real inner product space and let \( S, T \subseteq V \).

::: {.enumerate options="label=(\alph*)"}
1. \( S^{*} \) is a closed convex cone.
2. If \( S \subseteq T \), then \( T^{*} \subseteq S^{*} \).
3. \( S \subseteq S^{**} \).
4. \( \operatorname{cone}(\elem{a}_1, \dots, \elem{a}_m)^{*} = \{ \elem{y} : \inner{\elem{a}_i}{\elem{y}} \ge 0 \text{ for } i = 1, \dots, m \} \). In \( \nR^n \), with \( \A \) the matrix of columns \( \cvec{a}_i \), this is \( \{ \cvec{y} : \A\tp\cvec{y} \ge \cvec{0} \} \).
:::
:::

::: {.idea}
\( S^{*} \) is the intersection of the sets \( \{ \elem{y} : \inner{\elem{x}}{\elem{y}} \ge 0 \} \), one for each \( \elem{x} \in S \). Parts (a), (b) and (d) read off this description (more members of \( S \) mean more conditions, and for a cone the generators suffice), and (c) is the symmetry of the inner product.
:::

::: {.proof}
(a) \( \elem{0} \in S^{*} \), so \( S^{*} \) is non-empty. If \( \elem{y}, \elem{z} \in S^{*} \) and \( a, b \ge 0 \), then \( \inner{\elem{x}}{a\elem{y} + b\elem{z}} = a\inner{\elem{x}}{\elem{y}} + b\inner{\elem{x}}{\elem{z}} \ge 0 \) for every \( \elem{x} \in S \), using linearity in the second slot, which holds because the field is \( \nR \). Finally \( S^{*} = \bigcap_{\elem{x} \in S}\{ \elem{y} : \inner{\elem{x}}{\elem{y}} \ge 0 \} \) is an intersection of closed half-spaces (all of \( V \) when \( \elem{x} = \elem{0} \)), closed by @prp-closed-open-basics (c) and (b), since \( \inner{\elem{x}}{\cdot} \) is a linear functional; if \( S = \emptyset \), then \( S^{*} = V \), which is closed.

(b) A vector that is non-negative against every member of \( T \) is in particular non-negative against every member of \( S \).

(c) If \( \elem{x} \in S \), then \( \inner{\elem{x}}{\elem{y}} \ge 0 \) for every \( \elem{y} \in S^{*} \), by the definition of \( S^{*} \). Since the inner product is symmetric over \( \nR \), this says \( \inner{\elem{y}}{\elem{x}} \ge 0 \) for every \( \elem{y} \in S^{*} \), which is \( \elem{x} \in S^{**} \).

(d) The generators lie in the cone, so (b) gives \( \subseteq \). Conversely, if \( \inner{\elem{a}_i}{\elem{y}} \ge 0 \) for every \( i \), then \( \inner{\sum x_i\elem{a}_i}{\elem{y}} = \sum x_i\inner{\elem{a}_i}{\elem{y}} \ge 0 \) whenever every \( x_i \ge 0 \). The matrix form follows because the \( i \)-th entry of \( \A\tp\cvec{y} \) is \( \cvec{a}_i\tp\cvec{y} = \inner{\cvec{a}_i}{\cvec{y}} \).
:::

Part (a) holds for **every** set \( S \), including one that is neither convex nor closed. Part (c) is only an inclusion, and the question of when it is an equality is really the question of this section.

**Examples.**

- **The orthant is its own dual.** By (d), \( (\nR^m_{\ge 0})^{*} = \operatorname{cone}(\cvec{e}_1, \dots, \cvec{e}_m)^{*} = \{ \cvec{y} : \inner{\cvec{e}_i}{\cvec{y}} = y_i \ge 0 \text{ for all } i \} = \nR^m_{\ge 0} \).
- **A single generator.** \( \operatorname{cone}(\elem{a})^{*} = \{ \elem{y} : \inner{\elem{a}}{\elem{y}} \ge 0 \} \), a closed half-space when \( \elem{a} \ne \elem{0} \). A thin cone has a fat dual.
- **The degenerate cases.** The dual cone of \( \{\elem{0}\} \) is all of \( V \), and the dual cone of \( V \) is \( \{\elem{0}\} \), because a \( \elem{y} \) in it must satisfy \( \inner{-\elem{y}}{\elem{y}} \ge 0 \), that is \( \norm{\elem{y}}^2 \le 0 \). As subspaces, by the warning, we write these as \( \{\elem{0}\}^{\perp} = V \) and \( V^{\perp} = \{\elem{0}\} \).
- **A wedge in the plane.** For \( K = \operatorname{cone}\bigl((1, 0), (1, 1)\bigr) \), part (d) gives \( K^{*} = \{ \cvec{y} : y_1 \ge 0,\ y_1 + y_2 \ge 0 \} \). This is the wedge between the directions \( (0, 1) \) and \( (1, -1) \), each of which is perpendicular to one edge of \( K \). @exr-cones-and-farkas-b3 finishes this computation.

## Finitely generated cones are closed

Now the key step. We want to separate a point \( \cvec{b} \) from \( \operatorname{cone}(\A) \), and §03 separates points only from **closed** convex sets. So we must show that \( \operatorname{cone}(\A) \) is closed.

Here is why that is not obvious. Suppose \( \A\cvec{x}_k \to \cvec{b} \) with every \( \cvec{x}_k \ge \cvec{0} \). The obvious move is to take a limit of the \( \cvec{x}_k \), but they need not converge, or even be bounded. If the columns of \( \A \) are dependent, then \( \A\cvec{x}_k \) can stay put while \( \cvec{x}_k \) runs off along the null space. The cure has two parts. First, throw away the dependence, generator by generator, which is the "count, then drop a point" move of @thm-caratheodory adapted to cones. Second, once the columns are independent, prove that \( \cvec{x}_k \) is recovered from \( \A\cvec{x}_k \) by a fixed linear map, so that the \( \cvec{x}_k \) cannot escape.

::: {#thm-conic-caratheodory}
[Carathéodory's Theorem for Cones]

Let \( V \) be a real vector space and let \( \elem{a}_1, \dots, \elem{a}_m \in V \). Every \( \elem{b} \in \operatorname{cone}(\elem{a}_1, \dots, \elem{a}_m) \) lies in \( \operatorname{cone}(\elem{a}_i : i \in S) \) for some set of indices \( S \subseteq \{1, \dots, m\} \) such that the list \( (\elem{a}_i)_{i \in S} \) is **linearly independent**. In particular, if \( \dim V = n \), then \( \elem{b} \) is a non-negative combination of at most \( n \) of the \( \elem{a}_i \).
:::

::: {.idea}
Take a representation of \( \elem{b} \) that uses as few generators as possible. If those generators were dependent, a dependence relation could be added to the representation, with a scalar multiple chosen so that one coefficient reaches zero and none goes negative. That removes a generator, which contradicts minimality. It is the move of @thm-caratheodory with a *linear* dependence in place of an affine one, and that difference is why the bound is \( n \) rather than \( n + 1 \).
:::

::: {.proof}
By @def-finitely-generated-cone, \( \elem{b} = \sum_{i=1}^{m} x_i\elem{a}_i \) with every \( x_i \ge 0 \). Discarding the terms with \( x_i = 0 \), we can write \( \elem{b} = \sum_{i \in S} x_i\elem{a}_i \) with \( x_i > 0 \) for every \( i \in S \), for some \( S \subseteq \{1, \dots, m\} \). The empty set is allowed, when \( \elem{b} = \elem{0} \). Among all such representations choose one with \( \lvert S\rvert \) as small as possible. We claim that \( (\elem{a}_i)_{i \in S} \) is linearly independent.

Suppose not. Then there are reals \( c_i \), for \( i \in S \), not all zero, with \( \sum_{i \in S} c_i\elem{a}_i = \elem{0} \). Replacing every \( c_i \) by \( -c_i \) if necessary, we may assume that \( c_i > 0 \) for at least one \( i \). Put
\[
t = \min\Bigl\{ \frac{x_i}{c_i} : i \in S,\ c_i > 0 \Bigr\} ,
\]
a minimum over a non-empty finite set, so it exists. It is \( > 0 \), and it is attained at some \( i_0 \in S \). Then
\[
\elem{b} = \sum_{i \in S} x_i\elem{a}_i - t\sum_{i \in S} c_i\elem{a}_i = \sum_{i \in S} (x_i - tc_i)\,\elem{a}_i .
\]
Every new coefficient is \( \ge 0 \). If \( c_i \le 0 \), then \( x_i - tc_i \ge x_i > 0 \). If \( c_i > 0 \), then \( t \le x_i/c_i \), so \( x_i - tc_i \ge 0 \). Also \( x_{i_0} - tc_{i_0} = 0 \). Discarding the zero coefficients leaves a representation of \( \elem{b} \) with positive coefficients on a subset of \( S \setminus \{i_0\} \), which contradicts the minimality of \( \lvert S \rvert \). Hence \( (\elem{a}_i)_{i \in S} \) is linearly independent, and \( \elem{b} \in \operatorname{cone}(\elem{a}_i : i \in S) \).

If \( \dim V = n \), a linearly independent list in \( V \) has length at most \( n \) by @thm-size-bounds (a), so \( \lvert S\rvert \le n \). This proves the theorem.
:::

The second part is a statement about one cone with independent generators.

::: {#lem-orthant-image-closed}
[Injective Images of the Orthant Are Closed]

Let \( \B \in M_{n \times k}(\nR) \) have **linearly independent columns**. Then \( \operatorname{cone}(\B) = \{ \B\cvec{x} : \cvec{x} \in \nR^k_{\ge 0} \} \) is a closed subset of \( \nR^n \).
:::

::: {.idea}
Independent columns make \( \cvec{x} \mapsto \B\cvec{x} \) injective, and an injective matrix has a left inverse \( \L \) with \( \L\B = \I_k \). So if \( \B\cvec{x}_j \) converges, then \( \cvec{x}_j = \L(\B\cvec{x}_j) \) converges too, because \( \L \) is a fixed matrix. The limit is still \( \ge \cvec{0} \), and it maps to the limit of the \( \B\cvec{x}_j \). The left inverse is what keeps the \( \cvec{x}_j \) from running away, and injectivity is exactly what provides it.
:::

::: {.proof}
If \( k = 0 \), the cone is \( \{\cvec{0}\} \), which is closed. Let \( k \ge 1 \). Since the columns of \( \B \) are linearly independent, @cor-least-squares-unique ((b) \( \imp \) (c), with \( F = \nR \), where \( \B^{*} = \B\tp \)) shows that \( \B\tp\B \in M_k(\nR) \) is invertible. Put \( \L = (\B\tp\B)^{-1}\B\tp \in M_{k \times n}(\nR) \), so that \( \L\B = \I_k \).

Let \( \cvec{y}_j \in \operatorname{cone}(\B) \) with \( \cvec{y}_j \to \cvec{y} \). Write \( \cvec{y}_j = \B\cvec{x}_j \) with \( \cvec{x}_j \ge \cvec{0} \). Then \( \cvec{x}_j = \L\B\cvec{x}_j = \L\cvec{y}_j \). By @eq-euclidean-entry-bound, \( \cvec{y}_j \to \cvec{y} \) entrywise. Each entry of \( \L\cvec{y}_j \) is a fixed linear combination of the entries of \( \cvec{y}_j \), so by the algebra of limits \( \cvec{x}_j = \L\cvec{y}_j \to \L\cvec{y} \) entrywise. Put \( \cvec{x} = \L\cvec{y} \).

Each entry of \( \cvec{x}_j \) is \( \ge 0 \), and a non-strict inequality survives a limit, so \( \cvec{x} \ge \cvec{0} \). By the same reasoning with the fixed matrix \( \B \), we have \( \cvec{y}_j = \B\cvec{x}_j \to \B\cvec{x} \) entrywise. A convergent sequence of real numbers has only one limit, so \( \B\cvec{x} = \cvec{y} \). Hence \( \cvec{y} = \B\cvec{x} \) with \( \cvec{x} \ge \cvec{0} \), that is, \( \cvec{y} \in \operatorname{cone}(\B) \). This proves that the cone is closed.
:::

The two pieces now fit together.

::: {#thm-finitely-generated-cone-closed}
[Finitely Generated Cones Are Closed]

Let \( \cvec{a}_1, \dots, \cvec{a}_m \in \nR^n \). Then \( \operatorname{cone}(\cvec{a}_1, \dots, \cvec{a}_m) \) is a closed convex cone.
:::

::: {.idea}
By @thm-conic-caratheodory the cone is the union of the cones of its independent sublists. There are finitely many of them, and each is closed by @lem-orthant-image-closed. A finite union of closed sets is closed, by @prp-closed-open-basics (b).
:::

::: {.proof}
Write \( K = \operatorname{cone}(\cvec{a}_1, \dots, \cvec{a}_m) \), a convex cone by the remark after @def-finitely-generated-cone. Let \( \cS \) be the set of those \( S \subseteq \{1, \dots, m\} \) for which \( (\cvec{a}_i)_{i \in S} \) is linearly independent, and for \( S \in \cS \) put \( K_S = \operatorname{cone}(\cvec{a}_i : i \in S) \). The empty set is in \( \cS \), and \( \cS \) is finite, with at most \( 2^m \) members.

First, \( K = \bigcup_{S \in \cS} K_S \). Each \( K_S \subseteq K \), because a non-negative combination of some of the \( \cvec{a}_i \) is a non-negative combination of all of them with the remaining coefficients zero. And \( K \subseteq \bigcup_{S} K_S \) is @thm-conic-caratheodory.

Next, each \( K_S \) is closed. If \( S = \emptyset \), then \( K_S = \{\cvec{0}\} \). Otherwise \( K_S = \operatorname{cone}(\B_S) \), where \( \B_S \) is the matrix whose columns are the \( \cvec{a}_i \) with \( i \in S \). Those columns are linearly independent, so @lem-orthant-image-closed applies.

Hence \( K \) is a finite union of closed sets, closed by @prp-closed-open-basics (b).
:::

The proof uses no analysis beyond the algebra of limits of Chapter 16's introduction, through @eq-euclidean-entry-bound and the subsequence argument of @prp-closed-open-basics (b). In particular it never uses compactness, fact (A3) (the only compactness in the background would be the equivalence of norms, which fixing the Euclidean norm avoids); a finitely generated cone other than \( \{\cvec{0}\} \) is unbounded, so compactness had nothing to offer anyway. What the proof uses is **finite generation**, twice: for finitely many pieces, and for writing each piece as the image of an orthant under a matrix with a left inverse. The last part of the section shows that without it the conclusion can fail. In Farkas's lemma below, compactness enters only through the existence half of @thm-nearest-point.

## Farkas's lemma

We can now separate. @thm-separation-point would give some hyperplane between \( \cvec{b} \) and the cone, but for a cone we want one **through the origin**, with a normal vector whose sign on the cone we control. Both come most cleanly from the nearest point of @thm-nearest-point.

::: {#lem-cone-separation}
[Separating a Point from a Closed Cone]

Let \( V \) be a finite-dimensional real inner product space, let \( K \subseteq V \) be a **closed** convex cone, and let \( \elem{b} \in V \) with \( \elem{b} \notin K \). Then there is \( \elem{y} \in K^{*} \) with \( \inner{\elem{b}}{\elem{y}} < 0 \).
:::

::: {.idea}
Let \( \elem{p} \) be the point of \( K \) nearest to \( \elem{b} \), and use \( \elem{y} = \elem{p} - \elem{b} \), the vector from \( \elem{b} \) back to the cone. The inequality of @thm-nearest-point says that every point of \( K \) is seen from \( \elem{p} \) at an angle of at least \( 90^\circ \) from \( \elem{b} \). Because \( K \) is a cone, we may test it against \( \elem{0} \) and \( 2\elem{p} \), which shows that the separating hyperplane passes through the origin.
:::

::: {.proof}
\( K \) is non-empty, closed and convex, so by @thm-nearest-point (a) there is a point \( \elem{p} \in K \) nearest to \( \elem{b} \), and by part (b) of the same theorem
\[
\inner{\elem{b} - \elem{p}}{\elem{z} - \elem{p}} \le 0 \qquad \text{for every } \elem{z} \in K .
\]{#eq-cone-variational}
Put \( \elem{y} = \elem{p} - \elem{b} \), which is non-zero since \( \elem{p} \in K \) and \( \elem{b} \notin K \). The points \( \elem{z} = \elem{0} \) and \( \elem{z} = 2\elem{p} \) lie in \( K \), since \( K \) is a cone. Substituting them into @eq-cone-variational gives \( \inner{\elem{b} - \elem{p}}{\elem{p}} \ge 0 \) and \( \inner{\elem{b} - \elem{p}}{\elem{p}} \le 0 \), so \( \inner{\elem{y}}{\elem{p}} = 0 \). Now @eq-cone-variational reads \( \inner{\elem{b} - \elem{p}}{\elem{z}} \le 0 \), that is \( \inner{\elem{z}}{\elem{y}} \ge 0 \), for every \( \elem{z} \in K \). So \( \elem{y} \in K^{*} \). Finally,
\[
\inner{\elem{b}}{\elem{y}} = \inner{\elem{p} - \elem{y}}{\elem{y}} = \inner{\elem{p}}{\elem{y}} - \inner{\elem{y}}{\elem{y}} = -\norm{\elem{y}}^2 < 0 ,
\]
since \( \elem{y} \ne \elem{0} \). This proves the lemma.
:::

With \( K = \operatorname{cone}(\A) \), the lemma becomes the theorem this section is named after. It is stated for a matrix, since that is how it will be used.

::: {#thm-farkas}
[Farkas's Lemma]

Let \( \A \in M_{m \times n}(\nR) \) and \( \cvec{b} \in \nR^m \). **Exactly one** of the following has a solution:

::: {.enumerate options="label=(F\arabic*)"}
1. \( \A\cvec{x} = \cvec{b} \) with \( \cvec{x} \in \nR^n \), \( \cvec{x} \ge \cvec{0} \);
2. \( \A\tp\cvec{y} \ge \cvec{0} \) and \( \cvec{b}\tp\cvec{y} < 0 \), with \( \cvec{y} \in \nR^m \).
:::
:::

::: {.idea}
The two systems cannot both be solvable, which is one line of algebra: pair \( \A\cvec{x} = \cvec{b} \) with \( \cvec{y} \). That at least one is solvable is geometry. If (F1) fails, then \( \cvec{b} \) lies outside the cone of the columns, the cone is closed by @thm-finitely-generated-cone-closed, and @lem-cone-separation produces \( \cvec{y} \).
:::

::: {.proof}
*Not both.* Suppose \( \A\cvec{x} = \cvec{b} \) with \( \cvec{x} \ge \cvec{0} \), and \( \A\tp\cvec{y} \ge \cvec{0} \). Then
\[
\cvec{b}\tp\cvec{y} = (\A\cvec{x})\tp\cvec{y} = \cvec{x}\tp(\A\tp\cvec{y}) \ge 0 ,
\]
since it is a sum of products of the non-negative entries of \( \cvec{x} \) and \( \A\tp\cvec{y} \). So \( \cvec{b}\tp\cvec{y} < 0 \) is impossible.

*At least one.* Suppose (F1) has no solution. Let \( K = \operatorname{cone}(\A) \). By @def-finitely-generated-cone, (F1) says exactly that \( \cvec{b} \in K \), so \( \cvec{b} \notin K \). By @thm-finitely-generated-cone-closed, \( K \) is a closed convex cone, so @lem-cone-separation gives \( \cvec{y} \in K^{*} \) with \( \inner{\cvec{b}}{\cvec{y}} = \cvec{b}\tp\cvec{y} < 0 \). By @prp-dual-cone-basic (d), \( \cvec{y} \in K^{*} \) means \( \A\tp\cvec{y} \ge \cvec{0} \). So \( \cvec{y} \) solves (F2). This proves the theorem.
:::

**The geometric reading.** Either \( \cvec{b} \) lies in the cone spanned by the columns of \( \A \), or there is a hyperplane through the origin, \( \{ \cvec{z} : \inner{\cvec{z}}{\cvec{y}} = 0 \} \), with every column on one side (\( \inner{\cvec{a}_j}{\cvec{y}} \ge 0 \)) and \( \cvec{b} \) strictly on the other (\( \inner{\cvec{b}}{\cvec{y}} < 0 \)). The vector \( \cvec{y} \) is a **certificate of infeasibility**: anyone can check (F2) by multiplying out, and the "not both" computation then proves that (F1) has no solution.

\begin{center}
\begin{tikzpicture}[scale=1.25, lab/.style={font=\small}]
  \fill[black!10] (0,0) -- (3.2,0.64) -- (1.33,3.0) -- cycle;
  \draw[->, gray] (-1.9,0) -- (3.4,0);
  \draw[->, gray] (0,-0.9) -- (0,3.2);
  \draw[->, very thick] (0,0) -- (2,0.4) node[below right, lab] {$\cvec{a}_1$};
  \draw[->, very thick] (0,0) -- (0.8,1.8) node[right, lab] {$\cvec{a}_2$};
  \draw[thick, dashed] (-0.4,-0.9) -- (1.42,3.2);
  \fill (-1,1.5) circle (0.05) node[left, lab] {$\cvec{b}$};
  \fill (0.39,0.88) circle (0.04) node[right, lab] {$\cvec{p}$};
  \draw[dotted, thick] (-1,1.5) -- (0.39,0.88);
  \draw[->, thick] (0,0) -- (0.9,-0.4) node[below, lab] {$\cvec{y}$};
  \node[lab] at (2.1,1.5) {$K$};
  \node[lab, align=center] at (0.8,-1.8)
    {$\cvec{b}$ lies outside $K = \operatorname{cone}(\cvec{a}_1, \cvec{a}_2)$, and $\cvec{p}$ is the point\\
     of $K$ nearest to it. The vector $\cvec{y}$ points along $\cvec{p} - \cvec{b}$. The dashed\\
     line $\langle \cvec{z}, \cvec{y}\rangle = 0$ passes through $\cvec{0}$, with $K$ on the side\\
     $\langle \cvec{z}, \cvec{y} \rangle \ge 0$ and $\cvec{b}$ strictly on the other};
\end{tikzpicture}
\end{center}

::: {#exm-farkas-certificate}
[Deciding a system both ways]

Let
\[
\A = \begin{pmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \end{pmatrix} ,
\qquad
\cvec{b} = \begin{pmatrix} 3 \\ 2 \end{pmatrix},
\qquad
\cvec{b}' = \begin{pmatrix} -1 \\ 1 \end{pmatrix} .
\]
Decide, for \( \cvec{b} \) and for \( \cvec{b}' \), which alternative of @thm-farkas holds, and exhibit the solution.
:::

::: {.solution}
The columns are \( \cvec{a}_1 = \cvec{e}_1 \), \( \cvec{a}_2 = (2, 1) \) and \( \cvec{a}_3 = \cvec{e}_2 \), all in the closed first quadrant. So \( \operatorname{cone}(\A) \subseteq \nR^2_{\ge 0} \), and in fact the two are equal, since \( \cvec{e}_1 \) and \( \cvec{e}_2 \) are among the generators.

For \( \cvec{b} = (3, 2) \) we expect (F1). The system \( x_1 + 2x_2 = 3 \), \( x_2 + x_3 = 2 \) has, for example, the solution \( \cvec{x} = (3, 0, 2) \ge \cvec{0} \), and also \( \cvec{x} = (1, 1, 1) \). Non-negative solutions need not be unique.

For \( \cvec{b}' = (-1, 1) \) we expect (F2), since \( \cvec{b}' \) has a negative first entry. Try \( \cvec{y} = \cvec{e}_1 \): then \( \A\tp\cvec{y} = (1, 2, 0) \ge \cvec{0} \) and \( \cvec{b}'^{\top}\cvec{y} = -1 < 0 \). So \( \cvec{y} = \cvec{e}_1 \) is a certificate, and by the "not both" half of @thm-farkas the system \( \A\cvec{x} = \cvec{b}' \), \( \cvec{x} \ge \cvec{0} \) has no solution. The certificate encodes a one-line argument: the first equation reads \( x_1 + 2x_2 = -1 \), and its left side is \( \ge 0 \) whenever \( \cvec{x} \ge \cvec{0} \).
:::

Linear programming, in the next section, meets systems of **inequalities**, \( \A\cvec{x} \le \cvec{b} \) with \( \cvec{x} \ge \cvec{0} \). Farkas's lemma handles them after one standard move: add a **slack** variable to turn each inequality into an equation.

::: {#cor-farkas-inequality}
[Farkas's Lemma for Inequalities]

Let \( \M \in M_{m \times n}(\nR) \) and \( \cvec{d} \in \nR^m \). Exactly one of the following has a solution:

::: {.enumerate options="label=(\roman*)"}
1. \( \M\cvec{z} \le \cvec{d} \) with \( \cvec{z} \in \nR^n \), \( \cvec{z} \ge \cvec{0} \);
2. \( \cvec{w} \ge \cvec{0} \), \( \M\tp\cvec{w} \ge \cvec{0} \) and \( \cvec{d}\tp\cvec{w} < 0 \), with \( \cvec{w} \in \nR^m \).
:::
:::

::: {.idea}
A slack vector \( \cvec{s} = \cvec{d} - \M\cvec{z} \ge \cvec{0} \) turns the inequalities into equations with matrix \( \begin{pmatrix} \M & \I_m \end{pmatrix} \), and in @thm-farkas the identity block becomes the extra condition \( \cvec{w} \ge \cvec{0} \).
:::

::: {.proof}
Here \( \M\cvec{z} \le \cvec{d} \) means \( \cvec{d} - \M\cvec{z} \ge \cvec{0} \). So (i) has a solution if and only if there are \( \cvec{z} \ge \cvec{0} \) and \( \cvec{s} \ge \cvec{0} \) in \( \nR^m \) with \( \M\cvec{z} + \cvec{s} = \cvec{d} \): given \( \cvec{z} \), take \( \cvec{s} = \cvec{d} - \M\cvec{z} \), and given \( \cvec{z} \) and \( \cvec{s} \), drop \( \cvec{s} \). In block form this reads
\[
\begin{pmatrix} \M & \I_m \end{pmatrix}\begin{pmatrix} \cvec{z} \\ \cvec{s} \end{pmatrix} = \cvec{d} ,
\qquad
\begin{pmatrix} \cvec{z} \\ \cvec{s} \end{pmatrix} \ge \cvec{0} .
\]
Apply @thm-farkas to the \( m \times (n+m) \) matrix \( \begin{pmatrix} \M & \I_m \end{pmatrix} \) and to \( \cvec{d} \). Exactly one of the system above and the following is solvable: \( \begin{pmatrix} \M & \I_m\end{pmatrix}\tp\cvec{w} \ge \cvec{0} \) and \( \cvec{d}\tp\cvec{w} < 0 \). The transpose has the blocks \( \M\tp \) and \( \I_m \) stacked, so the first condition says \( \M\tp\cvec{w} \ge \cvec{0} \) and \( \cvec{w} \ge \cvec{0} \). That is (ii).
:::

## The dual of the dual

Farkas's lemma has a coordinate-free form, which says that nothing is lost by passing to the dual cone twice, provided the cone is closed.

::: {#thm-dual-cone-of-dual-cone}
[The Bidual of a Closed Cone]

Let \( V \) be a finite-dimensional real inner product space and let \( K \subseteq V \) be a **closed** convex cone. Then \( K^{**} = K \).
:::

::: {.proof}
\( K \subseteq K^{**} \) is @prp-dual-cone-basic (c). Conversely, let \( \elem{b} \notin K \). By @lem-cone-separation there is \( \elem{y} \in K^{*} \) with \( \inner{\elem{b}}{\elem{y}} < 0 \). That single \( \elem{y} \) shows \( \elem{b} \notin K^{**} \). Hence \( K^{**} \subseteq K \), and the two are equal.
:::

For \( K = \operatorname{cone}(\A) \), which is closed by @thm-finitely-generated-cone-closed, the theorem **is** Farkas's lemma. By @prp-dual-cone-basic (d), \( K^{*} = \{ \cvec{y} : \A\tp\cvec{y} \ge \cvec{0} \} \), so "\( \cvec{b} \in K^{**} \)" says that every \( \cvec{y} \) with \( \A\tp\cvec{y} \ge \cvec{0} \) has \( \cvec{b}\tp\cvec{y} \ge 0 \), that is, (F2) has no solution. And "\( \cvec{b} \in K \)" is (F1). This is the "dualize" move in its purest form: a question about a cone (is \( \cvec{b} \) in it?) is traded for one about its dual (does every member of the dual approve of \( \cvec{b} \)?), and the trade is exact when the cone is closed.

::: {.remark}
For the wedge \( K = \operatorname{cone}\bigl((1, 0), (1, 1)\bigr) \), whose dual is \( \operatorname{cone}\bigl((0, 1), (1, -1)\bigr) \) by @exr-cones-and-farkas-b3, the theorem and @prp-dual-cone-basic (d) say that \( K = \{ \cvec{x} : \inner{\cvec{x}}{(0, 1)} \ge 0,\ \inner{\cvec{x}}{(1, -1)} \ge 0 \} \), one inequality for each generator of \( K^{*} \). In general the theorem describes a closed convex cone from outside, as an intersection of half-spaces through the origin; for a finitely generated cone finitely many suffice, which is one half of the Minkowski–Weyl theorem of Section 9.
:::

## When the cone is not finitely generated

The system "\( \A\cvec{x} = \cvec{b} \), \( \cvec{x} \ge \cvec{0} \)" asks whether \( \cvec{b} \) lies in the image of the orthant under \( \cvec{x} \mapsto \A\cvec{x} \). Replace the orthant by a closed convex cone \( K \subseteq \nR^k \) and \( \A \) by a matrix \( \P \in M_{m \times k}(\nR) \), and ask whether \( \cvec{b} \in \P(K) \). The "not both" half of the proof of @thm-farkas survives unchanged. The "at least one" half needs \( \P(K) \) to be closed, and the next example shows that this can fail.

::: {#exm-image-of-closed-cone-not-closed}
[A closed cone with a non-closed shadow]

In \( \nR^3 \), with coordinates \( (x, y, z) \), let
\[
K = \{ (x, y, z) : x s^2 + 2y\,st + z t^2 \ge 0 \text{ for all } s, t \in \nR \} ,
\]
the set of triples for which the symmetric matrix \( \begin{psmallmatrix} x & y \\ y & z \end{psmallmatrix} \) is positive semidefinite (@def-positive-semidefinite). Let \( \P = \begin{psmallmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \end{psmallmatrix} \), so that \( \P(x, y, z) = (x, y) \) is the projection onto the first two coordinates, and write \( \P(K) = \{ \P\cvec{k} : \cvec{k} \in K \} \). Show that \( K \) is a closed convex cone, but that
\[
\P(K) = \{ (x, y) : x > 0 \} \cup \{ (0, 0) \} ,
\]
the cone of the earlier warning, which is not closed. Then show that for \( \cvec{b} = (0, 1) \) **neither** of the two alternatives holds:

::: {.enumerate options="label=(\roman*)"}
1. \( \P\cvec{k} = \cvec{b} \) for some \( \cvec{k} \in K \);
2. \( \inner{\P\cvec{k}}{\cvec{y}} \ge 0 \) for every \( \cvec{k} \in K \), and \( \inner{\cvec{b}}{\cvec{y}} < 0 \), for some \( \cvec{y} \in \nR^2 \).
:::
:::

::: {.solution}
*\( K \) is a closed convex cone.* Write \( q_{\cvec{k}}(s, t) = xs^2 + 2yst + zt^2 \) for \( \cvec{k} = (x, y, z) \). It is linear in \( \cvec{k} \): \( q_{a\cvec{k} + b\cvec{k}'} = aq_{\cvec{k}} + bq_{\cvec{k}'} \). So if \( \cvec{k}, \cvec{k}' \in K \) and \( a, b \ge 0 \), then \( q_{a\cvec{k} + b\cvec{k}'}(s, t) \ge 0 \) for all \( s, t \), and \( K \) is a convex cone that contains \( \cvec{0} \). If \( \cvec{k}_j \to \cvec{k} \) with \( \cvec{k}_j \in K \), then for fixed \( s, t \) the number \( q_{\cvec{k}_j}(s, t) \) is a fixed linear combination of the entries of \( \cvec{k}_j \). So it converges to \( q_{\cvec{k}}(s, t) \), and \( q_{\cvec{k}}(s, t) \ge 0 \) because a non-strict inequality survives a limit. Hence \( K \) is closed.

*Membership.* By @thm-psd-characterizations (a) \( \eqv \) (e), \( (x, y, z) \in K \) exactly when the principal minors \( x \), \( z \) and \( xz - y^2 \) are all \( \ge 0 \).

*The image.* \( (0, 0) = \P(\cvec{0}) \in \P(K) \). If \( x > 0 \) and \( y \) is arbitrary, put \( z = y^2/x \). Then \( x \ge 0 \), \( z \ge 0 \) and \( xz - y^2 = 0 \), so \( (x, y, z) \in K \) and \( (x, y) \in \P(K) \). Conversely, if \( (x, y, z) \in K \), then \( x \ge 0 \), and if \( x = 0 \) then \( 0 = xz \ge y^2 \) forces \( y = 0 \). So \( \P(K) \) is exactly the displayed set. It is not closed: \( (1/k, 1) \in \P(K) \) converges to \( (0, 1) \notin \P(K) \).

*Neither alternative holds for \( \cvec{b} = (0, 1) \).* Alternative (i) fails because \( \cvec{b} \notin \P(K) \). For (ii), suppose \( \cvec{y} = (y_1, y_2) \) has \( \inner{\P\cvec{k}}{\cvec{y}} \ge 0 \) for every \( \cvec{k} \in K \). Since \( (1, t) \in \P(K) \) for every real \( t \), we get \( y_1 + ty_2 \ge 0 \) for all \( t \). A non-constant affine function of \( t \) takes negative values, so \( y_2 = 0 \). But then \( \inner{\cvec{b}}{\cvec{y}} = y_2 = 0 \), which is not \( < 0 \). So (ii) fails too.
:::

It is worth seeing exactly where the proof of @thm-farkas breaks. The vectors \( \cvec{k}_j = (1/j, 1, j) \) lie in \( K \), their images \( (1/j, 1) \) converge to \( \cvec{b} \), and the \( \cvec{k}_j \) themselves run off to infinity in the third coordinate. This is the escape that the left inverse in @lem-orthant-image-closed prevented. There is no nearest point of \( \P(K) \) to \( \cvec{b} \): the distance is \( 0 \), but \( \cvec{b} \) is not in the set, so @lem-cone-separation has nothing to start from. What fails is **closedness**, which is why the finitely generated case needed its own theorem.

The dual cone cannot see the difference either: \( \P(K)^{**} \) is the closed half-plane \( \{ x \ge 0 \} \), strictly larger than \( \P(K) \), as @exr-cones-and-farkas-c3 shows.

## Exercises

### A. Check your understanding

:::: {#exr-cones-and-farkas-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. Define a convex cone and the dual cone of a subset \( S \) of \( \nR^n \).
2. State Farkas's lemma, and say in one sentence what the vector \( \cvec{y} \) in the second alternative certifies.
3. Determine whether the following is correct, and justify your answer: every convex cone in \( \nR^2 \) is closed.
4. Determine whether the following is correct, and justify your answer: the union of two convex cones in \( \nR^2 \) is a convex cone.
5. In @thm-conic-caratheodory the bound is \( n \) generators, while @thm-caratheodory allows \( n + 1 \) points. Which feature of the proof accounts for the difference?
:::
::::

::: {.solution}
(a) A convex cone is a non-empty \( K \subseteq \nR^n \) with \( a\cvec{u} + b\cvec{v} \in K \) for all \( \cvec{u}, \cvec{v} \in K \) and all real \( a, b \ge 0 \). The dual cone of \( S \) is \( S^{*} = \{ \cvec{y} : \inner{\cvec{x}}{\cvec{y}} \ge 0 \text{ for every } \cvec{x} \in S \} \).

(b) For \( \A \in M_{m \times n}(\nR) \) and \( \cvec{b} \in \nR^m \), exactly one of the following is solvable: \( \A\cvec{x} = \cvec{b} \) with \( \cvec{x} \ge \cvec{0} \), or \( \A\tp\cvec{y} \ge \cvec{0} \) with \( \cvec{b}\tp\cvec{y} < 0 \). Such a \( \cvec{y} \) certifies that the first system has no solution, since any solution \( \cvec{x} \) would give \( 0 > \cvec{b}\tp\cvec{y} = \cvec{x}\tp\A\tp\cvec{y} \ge 0 \).

(c) Incorrect. The cone \( \{ (x, y) : x > 0 \} \cup \{\cvec{0}\} \) of the warning in this section is a convex cone, but \( (1/k, 1) \to (0, 1) \) leaves it.

(d) Incorrect. The two quadrants \( \nR^2_{\ge 0} \) and \( -\nR^2_{\ge 0} \) are convex cones, and their union contains \( (1, 0) \) and \( (0, -1) \) but not their sum \( (1, -1) \).

(e) For cones the dependence to be removed is a **linear** dependence \( \sum c_i\cvec{a}_i = \cvec{0} \), and a linearly independent list in an \( n \)-dimensional space has at most \( n \) members. For convex hulls it is an **affine** dependence (coefficients also summing to \( 0 \)), and an affinely independent list can have \( n + 1 \) members.
:::

### B. Practice

:::: {#exr-cones-and-farkas-b1}
[B1: Recognizing cones]

Determine which of the following subsets of \( \nR^2 \) or \( \nR^3 \) are convex cones. Justify your answers.

::: {.enumerate options="label=(\alph*)"}
1. \( \{ \cvec{x} \in \nR^2 : x_1 \ge \lvert x_2\rvert \} \).
2. \( \{ \cvec{x} \in \nR^3 : x_1 + x_2 + x_3 = 0 \} \).
3. \( \{ \cvec{x} \in \nR^2 : x_1 \ge 1 \} \).
4. \( \{ \cvec{x} \in \nR^2 : x_2 \ge x_1^2 \} \).
5. \( \{ \cvec{x} \in \nR^3 : x_1 \ge 0,\ x_2 \ge 0,\ x_3 \le x_1 + x_2 \} \).
:::
::::

::: {.solution}
(a) A convex cone. It is non-empty, containing \( \cvec{0} \). If \( x_1 \ge \lvert x_2\rvert \), \( y_1 \ge \lvert y_2\rvert \) and \( a, b \ge 0 \), then by the triangle inequality for real numbers (@thm-complex-triangle-inequality)
\[
\lvert ax_2 + by_2\rvert \le a\lvert x_2\rvert + b\lvert y_2\rvert \le ax_1 + by_1 .
\]
It is \( \operatorname{cone}\bigl((1, 1), (1, -1)\bigr) \), a quarter-plane turned by \( 45^\circ \).

(b) A convex cone. It is a subspace, being the null space of \( \begin{pmatrix} 1 & 1 & 1\end{pmatrix} \), and every subspace is a convex cone.

(c) Not a convex cone: it does not contain \( \cvec{0} \), which taking \( a = b = 0 \) in the definition would force into it. It is convex and closed under addition; what fails is scaling by \( 0 \le a < 1 \), for instance \( \tfrac12(1, 0) = (\tfrac12, 0) \) is not in it.

(d) Not a convex cone. It is convex, but it is not closed under non-negative scaling: \( (1, 1) \) is in it, and \( 2(1, 1) = (2, 2) \) is not, since \( 2 < 4 \).

(e) A convex cone. Each of the three conditions is a homogeneous linear inequality \( \inner{\cvec{x}}{\cvec{a}} \ge 0 \), with \( \cvec{a} = \cvec{e}_1 \), \( \cvec{e}_2 \) and \( (1, 1, -1) \), so the set is an intersection of three half-spaces through the origin. Each is a convex cone by the examples of this section, and an intersection of convex cones is a convex cone: it contains \( \cvec{0} \), and each member cone contains every non-negative combination of points of the intersection.
:::

:::: {#exr-cones-and-farkas-b2}
[B2: A certificate either way]

Let \( \A = \begin{pmatrix} 1 & 1 & -1 \\ 0 & 1 & 2 \end{pmatrix} \). For each of \( \cvec{b} = (0, 3) \) and \( \cvec{b} = (-1, 1) \), decide which alternative of @thm-farkas holds, and exhibit a solution of that alternative.
::::

::: {.solution}
The columns are \( \cvec{a}_1 = (1, 0) \), \( \cvec{a}_2 = (1, 1) \) and \( \cvec{a}_3 = (-1, 2) \).

For \( \cvec{b} = (0, 3) \), try \( \cvec{x} = (0, x_2, x_3) \): the equations \( x_2 - x_3 = 0 \) and \( x_2 + 2x_3 = 3 \) give \( x_2 = x_3 = 1 \). So \( \cvec{x} = (0, 1, 1) \ge \cvec{0} \) solves \( \A\cvec{x} = \cvec{b} \), and (F1) holds.

For \( \cvec{b} = (-1, 1) \), look for \( \cvec{y} \) perpendicular to the "outermost" generator \( \cvec{a}_3 \) and non-negative on the others. The vector \( \cvec{y} = (2, 1) \) gives \( \A\tp\cvec{y} = (2, 3, 0) \ge \cvec{0} \) and \( \cvec{b}\tp\cvec{y} = -2 + 1 = -1 < 0 \). So (F2) holds, and by @thm-farkas the system \( \A\cvec{x} = (-1, 1) \), \( \cvec{x} \ge \cvec{0} \) has no solution. As a direct check, adding twice the first equation to the second gives \( 2x_1 + 3x_2 = -1 \), whose left side is \( \ge 0 \) for \( \cvec{x} \ge \cvec{0} \).
:::

:::: {#exr-cones-and-farkas-b3}
[B3: A dual cone and its dual]

Let \( K = \operatorname{cone}\bigl((1, 0), (1, 1)\bigr) \subseteq \nR^2 \).

::: {.enumerate options="label=(\alph*)"}
1. Show that \( K^{*} = \operatorname{cone}\bigl((0, 1), (1, -1)\bigr) \).
2. Compute \( K^{**} \) and check that it equals \( K \), as @thm-dual-cone-of-dual-cone predicts.
:::
::::

::: {.solution}
(a) By @prp-dual-cone-basic (d), \( K^{*} = \{ \cvec{y} : y_1 \ge 0,\ y_1 + y_2 \ge 0 \} \). Given such a \( \cvec{y} \), write \( \cvec{y} = (y_1 + y_2)(0, 1) + y_1(1, -1) \): indeed the right side is \( (y_1, y_1 + y_2 - y_1) = (y_1, y_2) \), and both coefficients are \( \ge 0 \). So \( \cvec{y} \in \operatorname{cone}\bigl((0,1),(1,-1)\bigr) \). Conversely, both generators satisfy the two inequalities, and the set defined by the inequalities is a convex cone, so it contains the cone they generate.

(b) Applying @prp-dual-cone-basic (d) to the generators found in (a), \( K^{**} = \{ \cvec{x} : x_2 \ge 0,\ x_1 - x_2 \ge 0 \} \). The same decomposition argument, now with \( \cvec{x} = (x_1 - x_2)(1, 0) + x_2(1, 1) \), shows this set is \( \operatorname{cone}\bigl((1, 0), (1, 1)\bigr) = K \).
:::

### C. Going deeper

:::: {#exr-cones-and-farkas-c1}
[C1: Gordan's alternative]

Let \( \A \in M_{m \times n}(\nR) \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that exactly one of the following has a solution: \( \A\cvec{x} = \cvec{0} \) with \( \cvec{x} \ge \cvec{0} \) and \( \cvec{x} \ne \cvec{0} \); or \( \A\tp\cvec{y} > \cvec{0} \) with \( \cvec{y} \in \nR^m \).
2. Deduce that if the columns of \( \A \) are \( (1, 0) \), \( (0, 1) \) and \( (-1, -1) \), then some non-trivial non-negative combination of them is \( \cvec{0} \), and find one.
:::

*Hint for (a): scale \( \cvec{x} \) so that its entries sum to \( 1 \), and apply @thm-farkas to \( \A \) with an extra row of ones.*
::::

::: {.solution}
(a) *Not both.* If \( \A\cvec{x} = \cvec{0} \) with \( \cvec{x} \ge \cvec{0} \), \( \cvec{x} \ne \cvec{0} \), and \( \A\tp\cvec{y} > \cvec{0} \), then \( 0 = \cvec{y}\tp\A\cvec{x} = \sum_j x_j(\A\tp\cvec{y})_j \). Every term is \( \ge 0 \), and the term for an index with \( x_j > 0 \) is \( > 0 \). That is a contradiction.

*At least one.* Suppose the first system has no solution. If \( \A\cvec{x} = \cvec{0} \), \( \cvec{x} \ge \cvec{0} \) and \( \cvec{1}\tp\cvec{x} = 1 \), then \( \cvec{x} \ne \cvec{0} \) would solve it. So the system
\[
\begin{pmatrix} \A \\ \cvec{1}\tp \end{pmatrix}\cvec{x} = \begin{pmatrix} \cvec{0} \\ 1 \end{pmatrix} ,
\qquad \cvec{x} \ge \cvec{0} ,
\]
has no solution. By @thm-farkas there is \( (\cvec{y}, s) \in \nR^m \times \nR \) with \( \A\tp\cvec{y} + s\cvec{1} \ge \cvec{0} \) and \( \cvec{0}\tp\cvec{y} + 1\cdot s < 0 \), that is, \( s < 0 \). Then \( \A\tp\cvec{y} \ge -s\cvec{1} > \cvec{0} \), so \( \cvec{y} \) solves the second system.

(b) Here \( \A = \begin{psmallmatrix} 1 & 0 & -1 \\ 0 & 1 & -1\end{psmallmatrix} \). The second system is impossible: \( \A\tp\cvec{y} = (y_1, y_2, -y_1 - y_2) \), and its entries sum to \( 0 \), so they cannot all be positive. By (a) the first system is solvable. Indeed \( \cvec{x} = (1, 1, 1) \) gives \( \A\cvec{x} = (1 - 1, 1 - 1) = \cvec{0} \).
:::

:::: {#exr-cones-and-farkas-c2}
[C2: The ice-cream cone is its own dual]

Let \( L = \{ (\cvec{x}, t) \in \nR^{n} \times \nR : \norm{\cvec{x}}_2 \le t \} \), with the inner product \( \inner{(\cvec{x}, t)}{(\cvec{y}, s)} = \cvec{y}\tp\cvec{x} + ts \) on \( \nR^{n+1} \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( L \subseteq L^{*} \).
2. Prove that \( L^{*} \subseteq L \).
3. Deduce that \( L \) is closed.
:::

*Hint for (b): test \( (\cvec{y}, s) \in L^{*} \) against the member \( (-\cvec{y}, \norm{\cvec{y}}_2) \) of \( L \).*
::::

::: {.solution}
(a) Let \( (\cvec{x}, t), (\cvec{y}, s) \in L \). By @thm-cauchy-schwarz, \( \lvert\cvec{y}\tp\cvec{x}\rvert \le \norm{\cvec{x}}_2\norm{\cvec{y}}_2 \le ts \), where the last step multiplies the inequalities \( 0 \le \norm{\cvec{x}}_2 \le t \) and \( 0 \le \norm{\cvec{y}}_2 \le s \). Hence \( \cvec{y}\tp\cvec{x} + ts \ge ts - \lvert\cvec{y}\tp\cvec{x}\rvert \ge 0 \). Fix \( (\cvec{y}, s) \in L \): we have shown that its inner product with every \( (\cvec{x}, t) \in L \) is \( \ge 0 \), so \( (\cvec{y}, s) \in L^{*} \). Hence \( L \subseteq L^{*} \).

(b) Let \( (\cvec{y}, s) \in L^{*} \). The point \( (-\cvec{y}, \norm{\cvec{y}}_2) \) lies in \( L \), so
\[
0 \le \inner{(-\cvec{y}, \norm{\cvec{y}}_2)}{(\cvec{y}, s)} = -\norm{\cvec{y}}_2^2 + s\norm{\cvec{y}}_2 = \norm{\cvec{y}}_2\bigl(s - \norm{\cvec{y}}_2\bigr) .
\]
If \( \cvec{y} \ne \cvec{0} \), dividing by \( \norm{\cvec{y}}_2 > 0 \) gives \( s \ge \norm{\cvec{y}}_2 \). If \( \cvec{y} = \cvec{0} \), test against \( (\cvec{0}, 1) \in L \) instead: \( s \ge 0 = \norm{\cvec{y}}_2 \). Either way \( (\cvec{y}, s) \in L \).

(c) By (a) and (b), \( L = L^{*} \), and every dual cone is closed by @prp-dual-cone-basic (a).
:::

:::: {#exr-cones-and-farkas-c3}
[C3: The bidual sees only the closure]

Let \( C = \{ (x, y) : x > 0 \} \cup \{(0, 0)\} \subseteq \nR^2 \), the image cone of @exm-image-of-closed-cone-not-closed.

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( C^{*} = \{ (y_1, 0) : y_1 \ge 0 \} \).
2. Prove that \( C^{**} = \{ (x, y) : x \ge 0 \} \).
3. Explain why this does not contradict @thm-dual-cone-of-dual-cone, and show that \( C^{**} \) is the set of all limits of convergent sequences of points of \( C \).
:::
::::

::: {.solution}
(a) If \( (y_1, y_2) \in C^{*} \), then testing against \( (1, t) \in C \) gives \( y_1 + ty_2 \ge 0 \) for every real \( t \). This forces \( y_2 = 0 \), as in the example, and then \( t = 0 \) gives \( y_1 \ge 0 \). Conversely, if \( y_2 = 0 \) and \( y_1 \ge 0 \), then \( \inner{(x, y)}{(y_1, 0)} = xy_1 \ge 0 \) for every \( (x, y) \in C \), since \( x \ge 0 \) on \( C \).

(b) By (a), \( C^{*} = \operatorname{cone}\bigl((1, 0)\bigr) \), so by @prp-dual-cone-basic (d),
\[
C^{**} = \{ (x, y) : \inner{(x, y)}{(1, 0)} \ge 0 \} = \{ (x, y) : x \ge 0 \} .
\]

(c) @thm-dual-cone-of-dual-cone assumes the cone is closed, and \( C \) is not. Every point of \( C^{**} \) is such a limit: if \( x > 0 \) or \( (x, y) = \cvec{0} \), use the constant sequence; if \( x = 0 \), use \( (1/k, y) \in C \), which tends to \( (0, y) \). Conversely, a limit of points of \( C \subseteq C^{**} \) lies in \( C^{**} \), because \( C^{**} \) is closed by @prp-dual-cone-basic (a). So \( C^{**} \) is exactly the set of limits of sequences in \( C \).
:::
