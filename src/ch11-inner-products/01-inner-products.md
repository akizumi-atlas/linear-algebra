# Inner Products and Norms

Nine chapters, and we have not measured anything. We can say that a list is independent, that a subspace has dimension four, that an operator is diagonalizable. We cannot yet say that a vector has length \( 3 \), or that two vectors meet at a right angle. Geometry has appeared only in pictures, never in the theory. This section puts it into the theory, by abstracting the one operation in \( \nR^n \) that already computes lengths and angles: the dot product.

## The field for this chapter

**Throughout Chapter 11 the field \( F \) is \( \nR \) or \( \nC \).** This is not laziness; two features of these fields are used on every page, and no other field has both.

The first is **positivity**. The point of the whole construction is that \( \inner{\elem{v}}{\elem{v}} \) should be the square of a length, so it must be a number we can compare with \( 0 \). Over \( \nF_p \) there is no ordering compatible with the arithmetic at all: in \( \nF_5 \), adding \( 1 \) to itself five times returns to \( 0 \), so no non-zero element can be called "positive" in any useful sense. Over \( \nQ \) there is an ordering, but lengths would not exist, since \( \sqrt{2} \notin \nQ \). Over \( \nR \) every sum of squares is \( \ge 0 \) and every non-negative number has a square root, and that is exactly what we need.

The second is **conjugation**. Over \( \nC \) the naive sum of squares fails immediately: \( 1^2 + i^2 = 0 \), so "\( z_1^2 + z_2^2 \)" is not a length for \( (1, i) \ne \cvec{0} \). The repair is to use \( z\conj{z} = \lvert z \rvert^2 \) instead of \( z^2 \) (@thm-conjugate-properties (c)), and this needs the complex conjugate. We write \( \conj{a} \) for the conjugate of \( a \in F \), with the convention that \( \conj{a} = a \) when \( F = \nR \); every formula below then reads correctly over both fields at once.

## From the dot product to the axioms

In \( \nR^n \) the dot product is
\[
\cvec{x} \cdot \cvec{y} = x_1y_1 + \dots + x_ny_n .
\]
It computes lengths, because \( \cvec{x} \cdot \cvec{x} = x_1^2 + \dots + x_n^2 \) is the square of the Euclidean length by Pythagoras. It computes angles too. For non-zero \( \cvec{x}, \cvec{y} \in \nR^2 \) at an angle \( \theta \), the law of cosines applied to the triangle with sides \( \cvec{x} \), \( \cvec{y} \) and \( \cvec{x} - \cvec{y} \) says
\[
\lVert \cvec{x} - \cvec{y} \rVert^2 = \lVert \cvec{x} \rVert^2 + \lVert \cvec{y} \rVert^2 - 2\lVert \cvec{x} \rVert \lVert \cvec{y} \rVert \cos\theta ,
\]
while expanding the left side entry by entry gives \( \lVert \cvec{x} \rVert^2 + \lVert \cvec{y} \rVert^2 - 2(\cvec{x} \cdot \cvec{y}) \). Comparing the two, \( \cvec{x} \cdot \cvec{y} = \lVert \cvec{x} \rVert \lVert \cvec{y} \rVert \cos\theta \). So one bilinear expression carries both length and angle, and perpendicularity is the single equation \( \cvec{x} \cdot \cvec{y} = 0 \).

Which properties of the dot product did that argument use? Only three: it is linear in each slot separately, it is symmetric, and \( \cvec{x} \cdot \cvec{x} > 0 \) for \( \cvec{x} \ne \cvec{0} \). Those three we can demand of an abstract space. Over \( \nC \), as we saw, symmetry has to be weakened to conjugate symmetry, and the price is small: a conjugate bar in the second slot.

*An inner product is a way of multiplying two vectors into a scalar so that a vector paired with itself has positive "length squared".*

::: {#def-inner-product}
[Inner Product]

Let \( F \) be \( \nR \) or \( \nC \), and let \( V \) be a vector space **over \( F \)**. An **inner product** on \( V \) is a map
\[
\inner{\cdot}{\cdot} \colon V \times V \to F
\]
such that for all \( \elem{u}, \elem{v}, \elem{w} \in V \) and all \( a, b \in F \):

::: {.enumerate options="label=(IP\arabic*)"}
1. \( \inner{a\elem{u} + b\elem{v}}{\elem{w}} = a\inner{\elem{u}}{\elem{w}} + b\inner{\elem{v}}{\elem{w}} \)  (**linear in the first slot**);
2. \( \inner{\elem{v}}{\elem{u}} = \conj{\inner{\elem{u}}{\elem{v}}} \)  (**conjugate symmetry**);
3. \( \inner{\elem{v}}{\elem{v}} > 0 \) for **every non-zero** \( \elem{v} \in V \)  (**positive definiteness**).
:::

A vector space equipped with an inner product is an **inner product space**. When \( F = \nR \) it is a **real** inner product space, when \( F = \nC \) a **complex** one.
:::

In words, clause by clause. (IP1) says that if we freeze the second slot, what is left is a linear functional on \( V \): the inner product distributes over sums and lets scalars out of the **first** argument untouched. (IP2) says that swapping the two arguments conjugates the answer; over \( \nR \) it is plain symmetry, \( \inner{\elem{v}}{\elem{u}} = \inner{\elem{u}}{\elem{v}} \). (IP3) says that a non-zero vector pairs with itself to give a **strictly** positive number. For the inequality in (IP3) to mean anything, \( \inner{\elem{v}}{\elem{v}} \) must be a **real** number; it is, and the reason is (IP2), as the next result shows. Note also what (IP3) does **not** say: it says nothing about \( \inner{\elem{u}}{\elem{v}} \) for \( \elem{u} \ne \elem{v} \), which may be negative, or not even real.

The first consequences are small, and we will use all of them constantly.

::: {#thm-inner-product-basic-properties}
[First Properties of an Inner Product]

Let \( V \) be an inner product space over \( F \). For all \( \elem{u}, \elem{v}, \elem{w} \in V \) and \( a, b \in F \):

::: {.enumerate options="label=(\alph*)"}
1. \( \inner{\elem{v}}{\elem{v}} \) is a **real** number, and \( \inner{\elem{v}}{\elem{v}} \ge 0 \) with equality if and only if \( \elem{v} = \elem{0} \);
2. \( \inner{\elem{u}}{a\elem{v} + b\elem{w}} = \conj{a}\inner{\elem{u}}{\elem{v}} + \conj{b}\inner{\elem{u}}{\elem{w}} \)  (**conjugate-linear in the second slot**);
3. \( \inner{\elem{0}}{\elem{v}} = \inner{\elem{v}}{\elem{0}} = 0 \);
4. if \( \inner{\elem{u}}{\elem{w}} = \inner{\elem{v}}{\elem{w}} \) for **every** \( \elem{w} \in V \), then \( \elem{u} = \elem{v} \).
:::
:::

::: {.idea}
Each part is one application of an axiom. For (a), a number equal to its own conjugate is real. For (b), swap slots with (IP2), use (IP1), and swap back. For (d), the only vector orthogonal to everything is the zero vector, and we find that out by pairing the difference **with itself**: that is the move to remember.
:::

::: {.proof}
(a) By (IP2) with \( \elem{u} = \elem{v} \), \( \inner{\elem{v}}{\elem{v}} = \conj{\inner{\elem{v}}{\elem{v}}} \), and a complex number equal to its own conjugate has zero imaginary part, so \( \inner{\elem{v}}{\elem{v}} \in \nR \). If \( \elem{v} \ne \elem{0} \), then \( \inner{\elem{v}}{\elem{v}} > 0 \) by (IP3). If \( \elem{v} = \elem{0} \), then \( \inner{\elem{0}}{\elem{0}} = \inner{0 \cdot \elem{0}}{\elem{0}} = 0\inner{\elem{0}}{\elem{0}} = 0 \) by (IP1). Hence \( \inner{\elem{v}}{\elem{v}} \ge 0 \) always, with equality exactly when \( \elem{v} = \elem{0} \).

(b) Using (IP2), then (IP1), then (IP2) again,
\[
\begin{aligned}
\inner{\elem{u}}{a\elem{v} + b\elem{w}}
&= \conj{\inner{a\elem{v} + b\elem{w}}{\elem{u}}} \\
&= \conj{a\inner{\elem{v}}{\elem{u}} + b\inner{\elem{w}}{\elem{u}}} \\
&= \conj{a}\,\conj{\inner{\elem{v}}{\elem{u}}} + \conj{b}\,\conj{\inner{\elem{w}}{\elem{u}}} \\
&= \conj{a}\inner{\elem{u}}{\elem{v}} + \conj{b}\inner{\elem{u}}{\elem{w}},
\end{aligned}
\]
where the third equality uses @thm-conjugate-properties (a) and (b).

(c) \( \inner{\elem{0}}{\elem{v}} = \inner{0 \cdot \elem{0}}{\elem{v}} = 0\inner{\elem{0}}{\elem{v}} = 0 \) by (IP1), and \( \inner{\elem{v}}{\elem{0}} = \conj{\inner{\elem{0}}{\elem{v}}} = 0 \) by (IP2).

(d) Put \( \elem{z} = \elem{u} - \elem{v} \). For every \( \elem{w} \), (IP1) gives \( \inner{\elem{z}}{\elem{w}} = \inner{\elem{u}}{\elem{w}} - \inner{\elem{v}}{\elem{w}} = 0 \). Take \( \elem{w} = \elem{z} \): then \( \inner{\elem{z}}{\elem{z}} = 0 \), so \( \elem{z} = \elem{0} \) by (a), that is, \( \elem{u} = \elem{v} \).
:::

Part (d) is the first appearance of the move that runs through the whole chapter: **to show a vector is zero, pair it with itself.** There is exactly one vector of length zero, so an identity of the form \( \inner{\elem{z}}{\elem{z}} = 0 \) is a proof that \( \elem{z} = \elem{0} \).

Part (b) is where the conjugate becomes visible in practice. An inner product over \( \nC \) is **not** bilinear: scalars leave the second slot wearing a bar. A map with properties (IP1) and (b) is called **sesquilinear**, from the Latin for "one and a half times linear".

## Examples

**The dot product on \( \nR^n \).** Define \( \inner{\cvec{x}}{\cvec{y}} = x_1y_1 + \dots + x_ny_n \). (IP1) holds because each term is linear in \( x_i \); (IP2) is the commutativity of multiplication in \( \nR \), and conjugation is the identity; (IP3) holds because \( \inner{\cvec{x}}{\cvec{x}} = x_1^2 + \dots + x_n^2 \) is a sum of squares of real numbers, which is \( 0 \) only when every \( x_i = 0 \). This is the **standard** inner product on \( \nR^n \), and it is the model for everything else.

**The standard inner product on \( \nC^n \).** Define
\[
\inner{\cvec{x}}{\cvec{y}} = x_1\conj{y_1} + \dots + x_n\conj{y_n} .
\]
(IP1) is clear. For (IP2), \( \conj{\inner{\cvec{x}}{\cvec{y}}} = \sum \conj{x_i}y_i = \inner{\cvec{y}}{\cvec{x}} \) by @thm-conjugate-properties (a), (b). For (IP3), \( \inner{\cvec{x}}{\cvec{x}} = \sum x_i\conj{x_i} = \sum \lvert x_i \rvert^2 \) by @thm-conjugate-properties (c), a sum of non-negative **real** numbers, zero only when every \( x_i = 0 \). The conjugates are doing exactly one job: making the diagonal values real and non-negative.

**Weighted inner products.** Fix real numbers \( w_1, \dots, w_n > 0 \) and put \( \inner{\cvec{x}}{\cvec{y}} = \sum_i w_i x_i\conj{y_i} \) on \( F^n \). The same three checks go through, with \( \inner{\cvec{x}}{\cvec{x}} = \sum w_i\lvert x_i \rvert^2 \); the weights must be **strictly** positive, or (IP3) fails for a standard basis vector. In the degenerate case \( n = 1 \) and \( w_1 = 1 \), this is \( \inner{x}{y} = x\conj{y} \) on \( F \) itself, the smallest non-zero inner product space there is. It matters because it is where the axioms are just the arithmetic of \( \lvert \cdot \rvert \).

**Continuous functions.** Let \( V = C[0, 1] \) be the space of continuous functions \( f \colon [0, 1] \to F \), and set
\[
\inner{f}{g} = \int_0^1 f(t)\conj{g(t)}\,\dd t .
\]
(IP1) is linearity of the integral, and (IP2) follows because conjugation commutes with integration. For (IP3), \( \inner{f}{f} = \int_0^1 \lvert f(t) \rvert^2 \,\dd t \ge 0 \), and we must rule out equality for \( f \ne 0 \). Here is the one fact from analysis we assume: if \( f \) is continuous and \( f(c) \ne 0 \) for some \( c \), then \( \lvert f \rvert \ge \lvert f(c) \rvert / 2 \) on some interval of positive length \( \delta \) around \( c \), so \( \int_0^1 \lvert f \rvert^2 \ge \delta \lvert f(c) \rvert^2 / 4 > 0 \). Continuity is not decoration; the non-example below shows what happens without it.

**Matrices: the Frobenius inner product.** First a piece of notation we will need all chapter.

::: {#def-conjugate-transpose}
[Conjugate Transpose]

For \( \A \in M_{m \times n}(F) \), the **conjugate transpose** \( \A^{*} \in M_{n \times m}(F) \) is the matrix with entries \( (\A^{*})_{ij} = \conj{a_{ji}} \). A square matrix with \( \A^{*} = \A \) is **Hermitian**.
:::

Over \( \nR \), \( \A^{*} = \A\tp \) and Hermitian means symmetric (@def-symmetric-matrix). Now on \( V = M_{m \times n}(F) \) define
\[
\inner{\A}{\B} = \tr(\B^{*}\A) .
\]
Writing out the trace, \( \tr(\B^{*}\A) = \sum_{j}\sum_{i} \conj{b_{ij}}a_{ij} \), so this is the standard inner product of \( F^{mn} \) after listing the entries in a column. In particular (IP1)–(IP3) hold, with \( \inner{\A}{\A} = \sum_{i,j}\lvert a_{ij} \rvert^2 \). This is the **Frobenius inner product**; for \( n = 1 \) it is the standard inner product on \( F^m \).

**Polynomials sampled at nodes.** Fix \( n + 1 \) **distinct** scalars \( c_0, \dots, c_n \in F \) and define, on \( V = F[x]_{\le n} \),
\[
\inner{p}{q} = \sum_{i=0}^{n} p(c_i)\conj{q(c_i)} .
\]
(IP1) and (IP2) hold because evaluation at \( c_i \) is linear (@thm-evaluation-respects-operations) and the standard inner product on \( F^{n+1} \) has them; indeed \( \inner{p}{q} \) is the standard inner product of the sample vectors \( (p(c_0), \dots, p(c_n)) \) and \( (q(c_0), \dots, q(c_n)) \). Positivity is the interesting clause. If \( \inner{p}{p} = \sum \lvert p(c_i) \rvert^2 = 0 \), then \( p \) vanishes at all \( n + 1 \) distinct nodes. A non-zero polynomial of degree at most \( n \) has at most \( n \) distinct roots (@cor-root-bound-general), so \( p = 0 \). The **number** of nodes is what makes this work, and the non-example below removes one.

## Non-examples, by minimal change

**Change a sign: the hyperbolic form on \( \nR^2 \).** Let \( \beta(\cvec{x}, \cvec{y}) = x_1y_1 - x_2y_2 \). Bilinearity survives, since each term is still linear in each slot, and so does symmetry. What fails is (IP3), and the witness is \( \cvec{e}_2 \): \( \beta(\cvec{e}_2, \cvec{e}_2) = -1 < 0 \). The vector \( (1, 1) \) is worse still: it is non-zero, yet \( \beta((1,1),(1,1)) = 0 \), so it would be a non-zero vector of length \( 0 \). Forms like \( \beta \) are useful (they are the subject of the chapter on bilinear forms), but they are not inner products.

**Drop the conjugate on \( \nC^2 \).** Let \( \inner{\cvec{u}}{\cvec{v}} = \cvec{u}\tp\cvec{v} = u_1v_1 + u_2v_2 \) on \( \nC^2 \). This map is linear in **both** slots and symmetric, so it satisfies (IP1) and looks tidier than the standard product. Take \( \cvec{u} = (1, i) \). Then
\[
\inner{\cvec{u}}{\cvec{u}} = 1^2 + i^2 = 1 - 1 = 0,
\]
with \( \cvec{u} \ne \cvec{0} \). Clause (IP3) fails. This one example is the whole reason for the conjugate: over \( \nC \), sums of squares vanish on non-zero vectors, sums of squared **moduli** do not.

**Enlarge the space: drop continuity.** Keep the formula \( \inner{f}{g} = \int_0^1 fg \), but let \( V \) be all Riemann-integrable functions \( [0, 1] \to \nR \). Linearity and symmetry are untouched. Let \( f \) be \( 1 \) at \( t = \tfrac12 \) and \( 0 \) elsewhere. It is integrable, non-zero as a function, and \( \int_0^1 f^2 = 0 \). Positivity fails, so \( \inner{\cdot}{\cdot} \) is only **positive semidefinite** here. There are two standard repairs: restrict to continuous functions, as above, or regard two functions as equal when they differ on a negligible set. We take the first, and every function space in this chapter will be a space of continuous functions.

**Remove a node.** On \( \nR[x]_{\le 2} \), put \( \inner{p}{q} = p(0)q(0) + p(1)q(1) \): the node example with one node too few. Bilinearity and symmetry hold. But \( p = x^2 - x \) is a non-zero polynomial of degree \( 2 \) with \( p(0) = p(1) = 0 \), so \( \inner{p}{p} = 0 \). The clause that fails is (IP3), and it fails because two nodes cannot pin down a quadratic.

**Why this definition.** Each clause earns its place. Without (IP3) there can be non-zero vectors \( \elem{v} \) with \( \inner{\elem{v}}{\elem{v}} = 0 \), and the proof of @thm-inner-product-basic-properties (d) breaks down, because pairing a vector with itself no longer detects zero. (The form \( x_1y_1 - x_2y_2 \) below shows that the conclusion of (d) may survive anyway; what is lost is the argument for it, and with it every later proof that runs through \( \inner{\elem{v}}{\elem{v}} = 0 \imp \elem{v} = \elem{0} \).) Without (IP2) the diagonal values need not be real, and "\( \inner{\elem{v}}{\elem{v}} > 0 \)" is meaningless. Linearity in the first slot rather than the second is a convention, but once chosen it must be kept: with (IP2) in place, linearity in one slot forces conjugate-linearity in the other, so a map cannot be linear in both unless \( F = \nR \).

::: {.warning}
**The conjugate goes in the second slot here, and books differ.** With our convention, \( \inner{a\elem{u}}{\elem{v}} = a\inner{\elem{u}}{\elem{v}} \) and \( \inner{\elem{u}}{a\elem{v}} = \conj{a}\inner{\elem{u}}{\elem{v}} \). Many books, especially in physics, put the conjugate in the first slot, so that their \( \inner{\elem{u}}{\elem{v}} \) is our \( \inner{\elem{v}}{\elem{u}} \). Every formula involving a lone conjugate then flips. When you read a formula elsewhere, check the convention first; when you write one, say which you use.
:::

::: {.check}
Is \( \inner{\cvec{x}}{\cvec{y}} = x_1y_1 + x_2y_2 + x_1y_2 \) an inner product on \( \nR^2 \)? If not, name the clause that fails and give a witness.
:::

::: {.solution}
No. It is bilinear, and \( \inner{\cvec{x}}{\cvec{x}} = x_1^2 + x_2^2 + x_1x_2 = (x_1 + \tfrac12 x_2)^2 + \tfrac34 x_2^2 > 0 \) for \( \cvec{x} \ne \cvec{0} \), so (IP1) and (IP3) both hold. The clause that fails is (IP2): with \( \cvec{u} = \cvec{e}_1 \) and \( \cvec{v} = \cvec{e}_2 \) we get \( \inner{\cvec{u}}{\cvec{v}} = 1 \) but \( \inner{\cvec{v}}{\cvec{u}} = 0 \). Symmetrizing the cross term, to \( x_1y_1 + x_2y_2 + \tfrac12(x_1y_2 + x_2y_1) \), repairs it.
:::

## Norms

By @thm-inner-product-basic-properties (a), the number \( \inner{\elem{v}}{\elem{v}} \) is real and \( \ge 0 \), so it has a unique non-negative real square root. That square root is the length we were after.

::: {#def-induced-norm}
[Induced Norm]

Let \( V \) be an inner product space. The **norm** of \( \elem{v} \in V \) is
\[
\norm{\elem{v}} \coloneqq \sqrt{\inner{\elem{v}}{\elem{v}}} ,
\]
the **non-negative** real square root. A vector with \( \norm{\elem{v}} = 1 \) is a **unit vector**, and replacing a non-zero \( \elem{v} \) by \( \elem{v} / \norm{\elem{v}} \) is called **normalizing** it.
:::

On \( \nR^n \) with the dot product this is the Euclidean length \( \sqrt{x_1^2 + \dots + x_n^2} \), and on \( \nC^n \) it is \( \sqrt{\sum \lvert x_i \rvert^2} \). On \( C[0,1] \) it is \( \big(\int_0^1 \lvert f \rvert^2\big)^{1/2} \), and on matrices it is the **Frobenius norm** \( \big(\sum \lvert a_{ij} \rvert^2\big)^{1/2} \). By definition \( \norm{\elem{v}}^2 = \inner{\elem{v}}{\elem{v}} \) always, and this identity, read from right to left, is the most-used step in the chapter: **work with the norm squared, then expand.**

::: {#thm-norm-properties}
[Properties of the Induced Norm]

Let \( V \) be an inner product space over \( F \), \( \elem{u}, \elem{v} \in V \) and \( c \in F \). Then:

::: {.enumerate options="label=(\alph*)"}
1. \( \norm{\elem{v}} \ge 0 \), with \( \norm{\elem{v}} = 0 \) if and only if \( \elem{v} = \elem{0} \);
2. \( \norm{c\elem{v}} = \lvert c \rvert \norm{\elem{v}} \);
3. \( \norm{\elem{u} + \elem{v}}^2 = \norm{\elem{u}}^2 + 2\operatorname{Re}\inner{\elem{u}}{\elem{v}} + \norm{\elem{v}}^2 \).
:::
:::

::: {.proof}
(a) Immediate from @thm-inner-product-basic-properties (a) and the fact that a non-negative real number has square root \( 0 \) only when it is \( 0 \).

(b) By (IP1) and @thm-inner-product-basic-properties (b), \( \inner{c\elem{v}}{c\elem{v}} = c\conj{c}\inner{\elem{v}}{\elem{v}} = \lvert c \rvert^2\norm{\elem{v}}^2 \) using @thm-conjugate-properties (c). Taking non-negative square roots gives \( \norm{c\elem{v}} = \lvert c \rvert\norm{\elem{v}} \), since \( \lvert c \rvert \ge 0 \).

(c) Expand one slot at a time, by (IP1) and then @thm-inner-product-basic-properties (b):
\[
\begin{aligned}
\norm{\elem{u} + \elem{v}}^2
&= \inner{\elem{u} + \elem{v}}{\elem{u} + \elem{v}} \\
&= \inner{\elem{u}}{\elem{u}} + \inner{\elem{u}}{\elem{v}} + \inner{\elem{v}}{\elem{u}} + \inner{\elem{v}}{\elem{v}} .
\end{aligned}
\]
By (IP2), \( \inner{\elem{v}}{\elem{u}} = \conj{\inner{\elem{u}}{\elem{v}}} \), and \( z + \conj{z} = 2\operatorname{Re}z \) by @thm-conjugate-properties (c). This gives the stated identity.
:::

Part (c) is the workhorse. Over \( \nR \) the middle term is just \( 2\inner{\elem{u}}{\elem{v}} \), and the identity is the familiar \( (a + b)^2 = a^2 + 2ab + b^2 \) for vectors. Replacing \( \elem{v} \) by \( -\elem{v} \) gives \( \norm{\elem{u} - \elem{v}}^2 = \norm{\elem{u}}^2 - 2\operatorname{Re}\inner{\elem{u}}{\elem{v}} + \norm{\elem{v}}^2 \), and adding the two versions gives the **parallelogram law**
\[
\norm{\elem{u} + \elem{v}}^2 + \norm{\elem{u} - \elem{v}}^2 = 2\norm{\elem{u}}^2 + 2\norm{\elem{v}}^2 .
\tag{$\ast$}
\]
We return to \( (\ast) \) in the last warning of this section.

::: {.warning}
**A squared norm is real and non-negative, never complex.** If a computation in a complex space produces \( \norm{\elem{v}}^2 = 2i \), or a negative number, something has gone wrong — most often a missing conjugate. For \( \cvec{v} = (1, i) \in \nC^2 \), the correct value is \( \norm{\cvec{v}}^2 = \lvert 1 \rvert^2 + \lvert i \rvert^2 = 2 \), while the conjugate-free expression \( \cvec{v}\tp\cvec{v} \) gives \( 0 \). Use the answer as a check on the work.
:::

## Orthogonality and Pythagoras

With a norm in hand, the special relation \( \inner{\elem{u}}{\elem{v}} = 0 \) deserves its name.

::: {#def-orthogonal}
[Orthogonal Vectors]

Let \( V \) be an inner product space. Vectors \( \elem{u}, \elem{v} \in V \) are **orthogonal**, written \( \elem{u} \perp \elem{v} \), if \( \inner{\elem{u}}{\elem{v}} = 0 \). A list \( (\elem{v}_1, \dots, \elem{v}_k) \) is **orthogonal** if \( \elem{v}_i \perp \elem{v}_j \) whenever \( i \ne j \).
:::

The relation is symmetric: \( \inner{\elem{u}}{\elem{v}} = 0 \) if and only if \( \inner{\elem{v}}{\elem{u}} = \conj{\inner{\elem{u}}{\elem{v}}} = 0 \), so "\( \elem{u} \perp \elem{v} \)" needs no order. The zero vector is orthogonal to everything (@thm-inner-product-basic-properties (c)), and by part (a) of the same result it is the **only** vector orthogonal to itself. In \( \nR^n \) this is perpendicularity in the usual sense, by the law of cosines computation above: \( \cos\theta = 0 \) exactly when \( \cvec{x} \cdot \cvec{y} = 0 \). In \( \nC^2 \), the vectors \( (1, i) \) and \( (1, -i) \) are orthogonal, since \( 1\cdot\conj{1} + i\cdot\conj{(-i)} = 1 + i \cdot i = 0 \).

::: {#thm-pythagoras}
[Pythagorean Theorem]

Let \( (\elem{v}_1, \dots, \elem{v}_k) \) be an orthogonal list in an inner product space. Then
\[
\norm{\elem{v}_1 + \dots + \elem{v}_k}^2 = \norm{\elem{v}_1}^2 + \dots + \norm{\elem{v}_k}^2 .
\]
:::

::: {.proof}
Expand the left side by (IP1) and @thm-inner-product-basic-properties (b):
\[
\Big\langle \sum_{i} \elem{v}_i,\ \sum_{j} \elem{v}_j \Big\rangle = \sum_{i}\sum_{j} \inner{\elem{v}_i}{\elem{v}_j} .
\]
Every term with \( i \ne j \) is \( 0 \), because the list is orthogonal. What survives is \( \sum_i \inner{\elem{v}_i}{\elem{v}_i} = \sum_i \norm{\elem{v}_i}^2 \), as claimed.
:::

So orthogonality is exactly the condition under which squared lengths add. This is why the relation is worth naming, and why the rest of the chapter works so hard to produce orthogonal vectors.

::: {.warning}
**Over \( \nC \), the converse of Pythagoras fails.** By @thm-norm-properties (c), \( \norm{\elem{u} + \elem{v}}^2 = \norm{\elem{u}}^2 + \norm{\elem{v}}^2 \) says only that \( \operatorname{Re}\inner{\elem{u}}{\elem{v}} = 0 \), not that \( \inner{\elem{u}}{\elem{v}} = 0 \). In \( \nC \) with \( \inner{z}{w} = z\conj{w} \), take \( \cvec{u} = 1 \) and \( \cvec{v} = i \): then \( \inner{\cvec{u}}{\cvec{v}} = \conj{i} = -i \ne 0 \), yet \( \norm{1 + i}^2 = 2 = \norm{1}^2 + \norm{i}^2 \). Over \( \nR \) the converse does hold, since there \( \operatorname{Re} \) does nothing.
:::

::: {#thm-orthogonal-independent}
[Orthogonal Non-zero Vectors Are Independent]

Let \( (\elem{v}_1, \dots, \elem{v}_k) \) be an orthogonal list of **non-zero** vectors in an inner product space. Then the list is linearly independent.
:::

::: {.idea}
Start a dependence relation in the standard way, and then do the one thing an inner product allows: pair the relation with a single \( \elem{v}_j \). Orthogonality kills every term except the \( j \)-th, and what is left is \( a_j\norm{\elem{v}_j}^2 = 0 \) with \( \norm{\elem{v}_j} \ne 0 \).
:::

::: {.proof}
Let \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = \elem{0} \) with \( a_1, \dots, a_k \in F \). Fix \( j \) and take the inner product of both sides with \( \elem{v}_j \). By (IP1) and @thm-inner-product-basic-properties (c),
\[
0 = \Big\langle \sum_{i} a_i\elem{v}_i,\ \elem{v}_j \Big\rangle = \sum_{i} a_i\inner{\elem{v}_i}{\elem{v}_j} = a_j\norm{\elem{v}_j}^2 ,
\]
where the last equality holds because \( \inner{\elem{v}_i}{\elem{v}_j} = 0 \) for \( i \ne j \). Since \( \elem{v}_j \ne \elem{0} \), @thm-inner-product-basic-properties (a) gives \( \norm{\elem{v}_j}^2 > 0 \), so \( a_j = 0 \). As \( j \) was arbitrary, all the coefficients vanish, and the list is linearly independent by @def-linear-independence.
:::

The hypothesis "non-zero" cannot be dropped: the list \( (\cvec{e}_1, \cvec{0}) \) is orthogonal and dependent. With it, the result is a free supply of independent lists, and this is what makes the next section possible.

## The Cauchy–Schwarz inequality

Angles came from the formula \( \cos\theta = (\cvec{x} \cdot \cvec{y})/(\norm{\cvec{x}}\norm{\cvec{y}}) \). To define an angle by that formula in an abstract space, we must know that the right-hand side lies in \( [-1, 1] \). That is exactly the following inequality, the most used inequality in the subject.

::: {#thm-cauchy-schwarz}
[Cauchy–Schwarz Inequality]

Let \( V \) be an inner product space and \( \elem{u}, \elem{v} \in V \). Then
\[
\lvert \inner{\elem{u}}{\elem{v}} \rvert \le \norm{\elem{u}}\,\norm{\elem{v}} ,
\]
with equality if and only if the list \( (\elem{u}, \elem{v}) \) is linearly dependent.
:::

::: {.idea}
Picture \( \elem{u} \) and \( \elem{v} \) in \( \nR^2 \). Drop a perpendicular from the tip of \( \elem{u} \) onto the line through \( \elem{v} \). The foot of the perpendicular is a multiple \( c\elem{v} \), and the two legs \( c\elem{v} \) and \( \elem{u} - c\elem{v} \) of the resulting right triangle have squared lengths adding to \( \norm{\elem{u}}^2 \). Since one leg has squared length \( \lvert\inner{\elem{u}}{\elem{v}}\rvert^2 / \norm{\elem{v}}^2 \), the inequality is just "a leg is no longer than the hypotenuse", and equality means the other leg is \( \elem{0} \). The picture proves nothing in an abstract space, so we check algebraically that \( \elem{u} - c\elem{v} \perp \elem{v} \) for the right \( c \), and then let Pythagoras do the work.
:::

::: {.proof}
If \( \elem{v} = \elem{0} \), both sides are \( 0 \) by @thm-inner-product-basic-properties (c), and \( (\elem{u}, \elem{0}) \) is dependent, so the statement holds. Suppose \( \elem{v} \ne \elem{0} \), so \( \norm{\elem{v}} > 0 \), and put
\[
c = \frac{\inner{\elem{u}}{\elem{v}}}{\norm{\elem{v}}^2}, \qquad \elem{z} = \elem{u} - c\elem{v} .
\]
Then \( \elem{z} \perp \elem{v} \), since by (IP1)
\[
\inner{\elem{z}}{\elem{v}} = \inner{\elem{u}}{\elem{v}} - c\inner{\elem{v}}{\elem{v}} = \inner{\elem{u}}{\elem{v}} - \inner{\elem{u}}{\elem{v}} = 0 ,
\]
and hence also \( \elem{z} \perp c\elem{v} \). Now \( \elem{u} = \elem{z} + c\elem{v} \) is a sum of two orthogonal vectors, so @thm-pythagoras and @thm-norm-properties (b) give
\[
\norm{\elem{u}}^2 = \norm{\elem{z}}^2 + \lvert c \rvert^2\norm{\elem{v}}^2
= \norm{\elem{z}}^2 + \frac{\lvert \inner{\elem{u}}{\elem{v}} \rvert^2}{\norm{\elem{v}}^2} .
\tag{$\dagger$}
\]
Since \( \norm{\elem{z}}^2 \ge 0 \), dropping it gives \( \norm{\elem{u}}^2\norm{\elem{v}}^2 \ge \lvert \inner{\elem{u}}{\elem{v}} \rvert^2 \), and taking non-negative square roots proves the inequality.

Equality holds in \( (\dagger) \) exactly when \( \norm{\elem{z}} = 0 \), that is (@thm-norm-properties (a)) exactly when \( \elem{u} = c\elem{v} \). If \( \elem{u} = c\elem{v} \), the list \( (\elem{u}, \elem{v}) \) is dependent. Conversely, suppose \( (\elem{u}, \elem{v}) \) is dependent, say \( a\elem{u} + b\elem{v} = \elem{0} \) with \( a, b \) not both \( 0 \). Here \( a \ne 0 \), since \( a = 0 \) would give \( b\elem{v} = \elem{0} \) with \( b \ne 0 \) and hence \( \elem{v} = \elem{0} \), which we have excluded. So \( \elem{u} = d\elem{v} \) with \( d = -b/a \), and then \( c = d\inner{\elem{v}}{\elem{v}}/\norm{\elem{v}}^2 = d \), so \( \elem{z} = \elem{0} \). This proves the equality case.
:::

The proof is worth rereading for its shape: the vector \( \elem{z} \) was **found** from a picture and then **checked** from the axioms. That is the standard way to work in an abstract inner product space.

::: {#cor-triangle-inequality}
[Triangle Inequality]

Let \( V \) be an inner product space and \( \elem{u}, \elem{v} \in V \). Then
\[
\norm{\elem{u} + \elem{v}} \le \norm{\elem{u}} + \norm{\elem{v}} .
\]
:::

::: {.proof}
For any complex number \( z \) we have \( \operatorname{Re}z \le \lvert z \rvert \), as in the proof of @thm-complex-triangle-inequality. Hence, by @thm-norm-properties (c) and then @thm-cauchy-schwarz,
\[
\begin{aligned}
\norm{\elem{u} + \elem{v}}^2
&= \norm{\elem{u}}^2 + 2\operatorname{Re}\inner{\elem{u}}{\elem{v}} + \norm{\elem{v}}^2 \\
&\le \norm{\elem{u}}^2 + 2\lvert\inner{\elem{u}}{\elem{v}}\rvert + \norm{\elem{v}}^2 \\
&\le \norm{\elem{u}}^2 + 2\norm{\elem{u}}\norm{\elem{v}} + \norm{\elem{v}}^2 \\
&= \big(\norm{\elem{u}} + \norm{\elem{v}}\big)^2 .
\end{aligned}
\]
Both \( \norm{\elem{u} + \elem{v}} \) and \( \norm{\elem{u}} + \norm{\elem{v}} \) are \( \ge 0 \), so taking square roots preserves the inequality.
:::

Together, @thm-norm-properties (a), (b) and @cor-triangle-inequality say that \( \norm{\cdot} \) is a **norm** in the general sense studied in Chapter 16. Chapter 16 also shows that not every norm arises from an inner product; the last warning of this section explains how to tell.

::: {#def-angle}
[Angle Between Vectors]

Let \( V \) be a **real** inner product space and let \( \elem{u}, \elem{v} \in V \) be **non-zero**. The **angle** between \( \elem{u} \) and \( \elem{v} \) is the unique \( \theta \in [0, \pi] \) with
\[
\cos\theta = \frac{\inner{\elem{u}}{\elem{v}}}{\norm{\elem{u}}\,\norm{\elem{v}}} .
\]
:::

The definition needs @thm-cauchy-schwarz twice over. Cauchy–Schwarz says the quotient has absolute value at most \( 1 \), so it lies in \( [-1, 1] \); and \( \cos \) is a strictly decreasing bijection from \( [0, \pi] \) onto \( [-1, 1] \), so exactly one \( \theta \) qualifies. Without the inequality the formula could ask for the angle whose cosine is \( 7 \). Note also that \( \theta = \pi/2 \) if and only if \( \inner{\elem{u}}{\elem{v}} = 0 \), so the definition is consistent with @def-orthogonal.

Over \( \nC \) there is no angle, because \( \inner{\elem{u}}{\elem{v}} \) is not real. The quantity \( \lvert\inner{\elem{u}}{\elem{v}}\rvert / (\norm{\elem{u}}\norm{\elem{v}}) \in [0, 1] \) still makes sense, and it still measures how far the two vectors are from being orthogonal.

::: {#exm-angle-computations}
[Three Angles]

Compute the angle between \( \cvec{u} = (1, 1, 0) \) and \( \cvec{v} = (1, 0, 1) \) in \( \nR^3 \) with the dot product; between \( p = 1 \) and \( q = x \) in \( \nR[x]_{\le 1} \) with \( \inner{p}{q} = \int_0^1 pq \); and between \( \A = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} \) and \( \B = \begin{pmatrix} 1 & -1 \\ 1 & -1 \end{pmatrix} \) in \( M_2(\nR) \) with the Frobenius inner product.
:::

::: {.solution}
In \( \nR^3 \): \( \inner{\cvec{u}}{\cvec{v}} = 1 \), \( \norm{\cvec{u}} = \norm{\cvec{v}} = \sqrt2 \), so \( \cos\theta = 1/2 \) and \( \theta = \pi/3 \).

In \( \nR[x]_{\le 1} \): \( \inner{1}{x} = \int_0^1 t\,\dd t = \tfrac12 \), \( \norm{1}^2 = \int_0^1 1 = 1 \) and \( \norm{x}^2 = \int_0^1 t^2\,\dd t = \tfrac13 \). Hence
\[
\cos\theta = \frac{1/2}{1 \cdot 1/\sqrt3} = \frac{\sqrt3}{2},
\]
so \( \theta = \pi/6 \). The constant \( 1 \) and the function \( x \) are far from orthogonal on \( [0, 1] \), which is believable: both are positive there.

In \( M_2(\nR) \): \( \inner{\A}{\B} = 1 - 1 + 1 - 1 = 0 \), so \( \theta = \pi/2 \). The two matrices are orthogonal, with \( \norm{\A} = \norm{\B} = 2 \). As a check on Pythagoras, \( \A + \B = \begin{pmatrix} 2 & 0 \\ 2 & 0 \end{pmatrix} \) has \( \norm{\A + \B}^2 = 8 = 4 + 4 \).
:::

::: {.check}
In \( \nC^2 \) with the standard inner product, compute \( \inner{(1, i)}{(1, 1)} \) and \( \inner{(1, 1)}{(1, i)} \). Check the answers against (IP2), and against Cauchy–Schwarz.
:::

::: {.solution}
\( \inner{(1,i)}{(1,1)} = 1\cdot\conj1 + i\cdot\conj1 = 1 + i \), and \( \inner{(1,1)}{(1,i)} = 1\cdot\conj1 + 1\cdot\conj{i} = 1 - i \). They are conjugates, as (IP2) requires. For Cauchy–Schwarz, \( \lvert 1 + i \rvert = \sqrt2 \), while \( \norm{(1,i)} = \sqrt2 \) and \( \norm{(1,1)} = \sqrt2 \), so the inequality reads \( \sqrt2 \le 2 \). It is strict, which is right: \( (1, i) \) and \( (1, 1) \) are independent.
:::

::: {.warning}
**Not every norm comes from an inner product.** A function \( \norm{\cdot} \) can satisfy positivity, homogeneity and the inequality of @cor-triangle-inequality without being \( \sqrt{\inner{\elem{v}}{\elem{v}}} \) for any inner product. The test is the parallelogram law \( (\ast) \): every induced norm satisfies it, as we derived from @thm-norm-properties (c), so a norm that violates it is induced by nothing. Take \( \norm{\cvec{x}}_\infty = \max(\lvert x_1 \rvert, \lvert x_2 \rvert) \) on \( \nR^2 \) with \( \cvec{u} = \cvec{e}_1 \), \( \cvec{v} = \cvec{e}_2 \). Then \( \norm{\cvec{u} + \cvec{v}}_\infty = \norm{\cvec{u} - \cvec{v}}_\infty = 1 \), so the left side of \( (\ast) \) is \( 2 \), while the right side is \( 4 \). Remarkably, the law is not only necessary but sufficient; @exr-inner-products-c1 proves the substance of that in \( \nR^2 \), and Chapter 16 takes up general norms.
:::

## Exercises

### A. Check your understanding

:::: {#exr-inner-products-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. State the three axioms of an inner product on a vector space over \( F = \nR \) or \( \nC \), and say in which slot the map is linear.
2. Why must the field be \( \nR \) or \( \nC \)? Name the two features used.
3. Explain why \( \inner{\elem{v}}{\elem{v}} \) is always a real number.
4. True or false: an inner product on a complex space is linear in the second slot. Justify your answer.
5. State the Cauchy–Schwarz inequality, its equality case, and one place where the equality case is used.
6. True or false: if \( \norm{\elem{u} + \elem{v}}^2 = \norm{\elem{u}}^2 + \norm{\elem{v}}^2 \) in a complex inner product space, then \( \elem{u} \perp \elem{v} \). Justify your answer.
:::
::::

::: {.solution}
(a) (IP1) \( \inner{a\elem{u} + b\elem{v}}{\elem{w}} = a\inner{\elem{u}}{\elem{w}} + b\inner{\elem{v}}{\elem{w}} \); (IP2) \( \inner{\elem{v}}{\elem{u}} = \conj{\inner{\elem{u}}{\elem{v}}} \); (IP3) \( \inner{\elem{v}}{\elem{v}} > 0 \) for \( \elem{v} \ne \elem{0} \) (@def-inner-product). It is linear in the **first** slot.

(b) Positivity, so that \( \inner{\elem{v}}{\elem{v}} > 0 \) has meaning and square roots exist, and conjugation, so that \( \inner{\elem{v}}{\elem{v}} \) is real and non-negative over \( \nC \).

(c) By (IP2) with \( \elem{u} = \elem{v} \), the number equals its own conjugate, so its imaginary part is \( 0 \) (@thm-inner-product-basic-properties (a)).

(d) False. It is **conjugate**-linear in the second slot: \( \inner{\elem{u}}{a\elem{v}} = \conj{a}\inner{\elem{u}}{\elem{v}} \) (@thm-inner-product-basic-properties (b)). For example, in \( \nC \) with \( \inner{z}{w} = z\conj{w} \), \( \inner{1}{i} = -i \) while \( i\inner{1}{1} = i \).

(e) \( \lvert\inner{\elem{u}}{\elem{v}}\rvert \le \norm{\elem{u}}\norm{\elem{v}} \), with equality if and only if \( (\elem{u}, \elem{v}) \) is dependent (@thm-cauchy-schwarz). The inequality is what makes @def-angle well posed: it puts the quotient \( \inner{\elem{u}}{\elem{v}}/(\norm{\elem{u}}\norm{\elem{v}}) \) inside \( [-1, 1] \), where \( \arccos \) is defined. The equality case then says which vectors sit at the ends of that interval: \( \cos\theta = \pm 1 \) exactly for dependent pairs, that is, \( \theta = 0 \) or \( \theta = \pi \).

(f) False. It says only \( \operatorname{Re}\inner{\elem{u}}{\elem{v}} = 0 \). In \( \nC \) with \( \inner{z}{w} = z\conj{w} \), take \( \cvec{u} = 1 \), \( \cvec{v} = i \): then \( \inner{\cvec{u}}{\cvec{v}} = -i \ne 0 \) but \( \norm{1 + i}^2 = 2 = 1 + 1 \).
:::

### B. Practice

:::: {#exr-inner-products-b1}
[B1: Determine which are inner products]

Determine which of the following are inner products on the stated space. For those that are, verify the axioms; for those that are not, name the clause that fails and give an explicit witness.

::: {.enumerate options="label=(\alph*)"}
1. On \( \nR^2 \): \( \inner{\cvec{x}}{\cvec{y}} = x_1y_1 + 3x_2y_2 \).
2. On \( \nR^2 \): \( \inner{\cvec{x}}{\cvec{y}} = x_1y_1 + x_1y_2 + x_2y_1 + 2x_2y_2 \).
3. On \( \nC^2 \): \( \inner{\cvec{x}}{\cvec{y}} = x_1\conj{y_1} + x_2y_2 \).
4. On \( M_2(\nR) \): \( \inner{\A}{\B} = \tr(\A\B) \).
5. On \( \nR[x]_{\le 2} \): \( \inner{p}{q} = p(0)q(0) + p(1)q(1) + p(2)q(2) \).
:::
::::

::: {.solution}
(a) An inner product: it is the weighted product with weights \( 1, 3 > 0 \). Bilinearity and symmetry are clear, and \( \inner{\cvec{x}}{\cvec{x}} = x_1^2 + 3x_2^2 = 0 \) forces \( x_1 = x_2 = 0 \).

(b) An inner product. It is bilinear term by term, and symmetric because the two cross terms are interchanged by swapping \( \cvec{x} \) and \( \cvec{y} \). For positivity, complete the square:
\[
\inner{\cvec{x}}{\cvec{x}} = x_1^2 + 2x_1x_2 + 2x_2^2 = (x_1 + x_2)^2 + x_2^2 ,
\]
which is \( 0 \) only if \( x_2 = 0 \) and \( x_1 + x_2 = 0 \), that is \( \cvec{x} = \cvec{0} \).

(c) Not an inner product. (IP2) fails: with \( \cvec{x} = (0, 1) \) and \( \cvec{y} = (0, i) \) we get \( \inner{\cvec{x}}{\cvec{y}} = i \) and \( \inner{\cvec{y}}{\cvec{x}} = i \), while (IP2) would require \( \inner{\cvec{y}}{\cvec{x}} = \conj{i} = -i \). Positivity fails too, at \( \cvec{x} = (0, i) \): \( \inner{\cvec{x}}{\cvec{x}} = i^2 = -1 \).

(d) Not an inner product. It is bilinear, and symmetric by @thm-trace-properties (3). But (IP3) fails for \( \N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \ne \O \), since \( \N^2 = \O \) and so \( \inner{\N}{\N} = \tr(\N^2) = 0 \). Replacing \( \tr(\A\B) \) by \( \tr(\B\tp\A) \) repairs it: that is the Frobenius inner product.

(e) An inner product: the node example with the three distinct nodes \( 0, 1, 2 \) on \( \nR[x]_{\le 2} \). Bilinearity and symmetry come from linearity of evaluation. If \( \inner{p}{p} = p(0)^2 + p(1)^2 + p(2)^2 = 0 \), then \( p \) has three distinct roots and degree at most \( 2 \), so \( p = 0 \) by @cor-root-bound-general.
:::

:::: {#exr-inner-products-b2}
[B2: Norms and angles]

::: {.enumerate options="label=(\alph*)"}
1. In \( \nR^3 \) with the dot product, find \( \norm{\cvec{u}} \), \( \norm{\cvec{v}} \) and the cosine of the angle between \( \cvec{u} = (1, 2, 2) \) and \( \cvec{v} = (2, -1, 2) \).
2. In \( \nR[x]_{\le 2} \) with \( \inner{p}{q} = \int_{-1}^{1} pq \), compute \( \norm{1} \), \( \norm{x} \) and \( \inner{1}{x} \). What is the angle between \( 1 \) and \( x \)?
3. In \( M_2(\nC) \) with the Frobenius inner product, compute \( \norm{\A} \) for \( \A = \begin{pmatrix} 1 & i \\ 0 & 1 + i \end{pmatrix} \).
:::
::::

::: {.solution}
(a) \( \norm{\cvec{u}} = \sqrt{1 + 4 + 4} = 3 \) and \( \norm{\cvec{v}} = \sqrt{4 + 1 + 4} = 3 \). Also \( \inner{\cvec{u}}{\cvec{v}} = 2 - 2 + 4 = 4 \), so \( \cos\theta = 4/9 \). Cauchy–Schwarz reads \( 4 \le 9 \), and it is strict, as it must be for an independent pair.

(b) \( \norm{1}^2 = \int_{-1}^1 1\,\dd t = 2 \), so \( \norm{1} = \sqrt2 \); \( \norm{x}^2 = \int_{-1}^1 t^2\,\dd t = \tfrac23 \), so \( \norm{x} = \sqrt{2/3} \); and \( \inner{1}{x} = \int_{-1}^1 t\,\dd t = 0 \). The angle is \( \pi/2 \): on a symmetric interval, the constants are orthogonal to the odd functions. Compare this with @exm-angle-computations, where the interval \( [0, 1] \) gave the angle \( \pi/6 \) instead. **The geometry depends on the inner product, not only on the vectors.**

(c) \( \norm{\A}^2 = \lvert 1 \rvert^2 + \lvert i \rvert^2 + 0 + \lvert 1 + i \rvert^2 = 1 + 1 + 2 = 4 \), so \( \norm{\A} = 2 \).
:::

:::: {#exr-inner-products-b3}
[B3: Cauchy–Schwarz, concretely]

::: {.enumerate options="label=(\alph*)"}
1. Verify @thm-cauchy-schwarz for \( \cvec{a} = (1, 2, 3) \) and \( \cvec{b} = (3, 2, 1) \) in \( \nR^3 \) with the dot product, and say whether the inequality is strict.
2. Deduce from @thm-cauchy-schwarz the classical inequality
\[
\Big(\sum_{i=1}^{n} a_ib_i\Big)^2 \le \Big(\sum_{i=1}^{n} a_i^2\Big)\Big(\sum_{i=1}^{n} b_i^2\Big)
\]
for all real \( a_i, b_i \).
3. Hence show that \( (a_1 + \dots + a_n)^2 \le n(a_1^2 + \dots + a_n^2) \) for all real \( a_i \).
:::
::::

::: {.solution}
(a) \( \inner{\cvec{a}}{\cvec{b}} = 3 + 4 + 3 = 10 \), so \( \lvert\inner{\cvec{a}}{\cvec{b}}\rvert^2 = 100 \), while \( \norm{\cvec{a}}^2\norm{\cvec{b}}^2 = 14 \cdot 14 = 196 \). So \( 10 \le 14 \), strictly. It must be strict, since \( \cvec{a} \) and \( \cvec{b} \) are not multiples of each other.

(b) Apply @thm-cauchy-schwarz on \( \nR^n \) with the dot product to \( \cvec{a} = (a_1, \dots, a_n) \) and \( \cvec{b} = (b_1, \dots, b_n) \). Then \( \inner{\cvec{a}}{\cvec{b}} = \sum a_ib_i \), \( \norm{\cvec{a}}^2 = \sum a_i^2 \) and \( \norm{\cvec{b}}^2 = \sum b_i^2 \), and squaring the inequality \( \lvert\inner{\cvec{a}}{\cvec{b}}\rvert \le \norm{\cvec{a}}\norm{\cvec{b}} \) gives the claim.

(c) Take \( b_i = 1 \) for all \( i \) in (b). Then \( \sum a_ib_i = \sum a_i \) and \( \sum b_i^2 = n \), so \( (\sum a_i)^2 \le n\sum a_i^2 \). Equality holds exactly when \( \cvec{a} \) is a multiple of \( (1, \dots, 1) \), that is, when all the \( a_i \) are equal.
:::

:::: {#exr-inner-products-b4}
[B4: A lower bound for a difference of norms]

Let \( V \) be an inner product space and \( \elem{u}, \elem{v} \in V \). Prove that
\[
\big\lvert \norm{\elem{u}} - \norm{\elem{v}} \big\rvert \le \norm{\elem{u} - \elem{v}} .
\]
::::

::: {.solution}
Write \( \elem{u} = (\elem{u} - \elem{v}) + \elem{v} \). By @cor-triangle-inequality,
\[
\norm{\elem{u}} \le \norm{\elem{u} - \elem{v}} + \norm{\elem{v}},
\]
so \( \norm{\elem{u}} - \norm{\elem{v}} \le \norm{\elem{u} - \elem{v}} \). Swapping the roles of \( \elem{u} \) and \( \elem{v} \) gives \( \norm{\elem{v}} - \norm{\elem{u}} \le \norm{\elem{v} - \elem{u}} \), and \( \norm{\elem{v} - \elem{u}} = \lvert -1 \rvert\norm{\elem{u} - \elem{v}} = \norm{\elem{u} - \elem{v}} \) by @thm-norm-properties (b). The quantity \( \lvert \norm{\elem{u}} - \norm{\elem{v}} \rvert \) is one of the two numbers just bounded, so it is at most \( \norm{\elem{u} - \elem{v}} \). This proves the inequality.
:::

### C. Going deeper

:::: {#exr-inner-products-c1}
[C1: The parallelogram law characterizes inner-product norms]

Let \( \norm{\cdot} \) be a norm on \( \nR^2 \), that is, a function \( \nR^2 \to \nR \) satisfying the three properties of @thm-norm-properties (a), (b) and @cor-triangle-inequality. Suppose it satisfies the parallelogram law
\[
\norm{\cvec{u} + \cvec{v}}^2 + \norm{\cvec{u} - \cvec{v}}^2 = 2\norm{\cvec{u}}^2 + 2\norm{\cvec{v}}^2
\]
for all \( \cvec{u}, \cvec{v} \), and define \( \beta(\cvec{u}, \cvec{v}) = \tfrac14\big(\norm{\cvec{u} + \cvec{v}}^2 - \norm{\cvec{u} - \cvec{v}}^2\big) \).

::: {.enumerate options="label=(\alph*)"}
1. Show that \( \beta(\cvec{u}, \cvec{u}) = \norm{\cvec{u}}^2 \), that \( \beta(\cvec{u}, \cvec{v}) = \beta(\cvec{v}, \cvec{u}) \), and that \( \beta(\cvec{u}, \cvec{0}) = 0 \).
2. Prove that \( \beta(\cvec{u}, \cvec{v}) + \beta(\cvec{u}, \cvec{w}) = 2\beta\big(\cvec{u}, \tfrac12(\cvec{v} + \cvec{w})\big) \) for all \( \cvec{u}, \cvec{v}, \cvec{w} \).
3. Deduce that \( \beta(\cvec{u}, \cvec{v}) + \beta(\cvec{u}, \cvec{w}) = \beta(\cvec{u}, \cvec{v} + \cvec{w}) \).
4. Granting that \( \beta(\cvec{u}, t\cvec{v}) = t\beta(\cvec{u}, \cvec{v}) \) for all \( t \in \nR \), conclude that \( \beta \) is an inner product on \( \nR^2 \) whose induced norm is \( \norm{\cdot} \).
:::

*Hint: for (b), apply the parallelogram law to the pair \( \cvec{u} + \tfrac12(\cvec{v} + \cvec{w}) \), \( \tfrac12(\cvec{v} - \cvec{w}) \), and then to the pair \( \cvec{u} - \tfrac12(\cvec{v} + \cvec{w}) \), \( \tfrac12(\cvec{w} - \cvec{v}) \).*
::::

::: {.solution}
(a) \( \beta(\cvec{u}, \cvec{u}) = \tfrac14(\norm{2\cvec{u}}^2 - \norm{\cvec{0}}^2) = \tfrac14 \cdot 4\norm{\cvec{u}}^2 = \norm{\cvec{u}}^2 \), using homogeneity. Symmetry holds because \( \norm{\cvec{v} - \cvec{u}} = \norm{\cvec{u} - \cvec{v}} \), again by homogeneity with \( c = -1 \). Finally \( \beta(\cvec{u}, \cvec{0}) = \tfrac14(\norm{\cvec{u}}^2 - \norm{\cvec{u}}^2) = 0 \).

(b) Put \( \cvec{m} = \tfrac12(\cvec{v} + \cvec{w}) \) and \( \cvec{d} = \tfrac12(\cvec{v} - \cvec{w}) \), so that \( \cvec{v} = \cvec{m} + \cvec{d} \) and \( \cvec{w} = \cvec{m} - \cvec{d} \). Apply the parallelogram law to \( \cvec{u} + \cvec{m} \) and \( \cvec{d} \): since \( (\cvec{u} + \cvec{m}) + \cvec{d} = \cvec{u} + \cvec{v} \) and \( (\cvec{u} + \cvec{m}) - \cvec{d} = \cvec{u} + \cvec{w} \),
\[
\norm{\cvec{u} + \cvec{v}}^2 + \norm{\cvec{u} + \cvec{w}}^2 = 2\norm{\cvec{u} + \cvec{m}}^2 + 2\norm{\cvec{d}}^2 .
\]
Apply it to \( \cvec{u} - \cvec{m} \) and \( \cvec{d} \): since \( (\cvec{u} - \cvec{m}) - \cvec{d} = \cvec{u} - \cvec{v} \) and \( (\cvec{u} - \cvec{m}) + \cvec{d} = \cvec{u} - \cvec{w} \),
\[
\norm{\cvec{u} - \cvec{v}}^2 + \norm{\cvec{u} - \cvec{w}}^2 = 2\norm{\cvec{u} - \cvec{m}}^2 + 2\norm{\cvec{d}}^2 .
\]
Subtracting the second from the first, the terms \( 2\norm{\cvec{d}}^2 \) cancel, and dividing by \( 4 \) gives \( \beta(\cvec{u}, \cvec{v}) + \beta(\cvec{u}, \cvec{w}) = 2\beta(\cvec{u}, \cvec{m}) \), which is the claim.

(c) Take \( \cvec{w} = \cvec{0} \) in (b). By (a), \( \beta(\cvec{u}, \cvec{0}) = 0 \), so \( \beta(\cvec{u}, \cvec{v}) = 2\beta(\cvec{u}, \tfrac12\cvec{v}) \) for all \( \cvec{v} \). Applying this with \( \cvec{v} + \cvec{w} \) in place of \( \cvec{v} \), we get \( 2\beta(\cvec{u}, \tfrac12(\cvec{v} + \cvec{w})) = \beta(\cvec{u}, \cvec{v} + \cvec{w}) \), and the left side is \( \beta(\cvec{u}, \cvec{v}) + \beta(\cvec{u}, \cvec{w}) \) by (b).

(d) By (c) and the granted homogeneity, \( \beta \) is linear in its second slot, and by the symmetry in (a) it is then linear in the first as well, so (IP1) and (IP2) hold (conjugation is trivial over \( \nR \)). For (IP3), \( \beta(\cvec{u}, \cvec{u}) = \norm{\cvec{u}}^2 > 0 \) for \( \cvec{u} \ne \cvec{0} \), since a norm vanishes only at \( \cvec{0} \). So \( \beta \) is an inner product, and its induced norm is \( \sqrt{\beta(\cvec{u},\cvec{u})} = \norm{\cvec{u}} \).

*Remark.* The granted step in (d) is where analysis enters: additivity from (c) gives \( \beta(\cvec{u}, t\cvec{v}) = t\beta(\cvec{u}, \cvec{v}) \) for every **rational** \( t \) by induction, and the extension to real \( t \) uses that \( t \mapsto \beta(\cvec{u}, t\cvec{v}) \) is continuous, which follows from continuity of the norm. Nothing else in the argument needs anything beyond the three norm properties.
:::

:::: {#exr-inner-products-c2}
[C2: Recovering the inner product from the norm]

Let \( V \) be an inner product space over \( F \).

::: {.enumerate options="label=(\alph*)"}
1. For \( F = \nR \), prove the polarization identity \( \inner{\elem{u}}{\elem{v}} = \tfrac14\big(\norm{\elem{u} + \elem{v}}^2 - \norm{\elem{u} - \elem{v}}^2\big) \).
2. For \( F = \nC \), prove that
\[
\inner{\elem{u}}{\elem{v}} = \frac14\sum_{k=0}^{3} i^{k}\,\norm{\elem{u} + i^{k}\elem{v}}^2 .
\]
3. Deduce that two inner products on \( V \) with the same induced norm are equal.
:::
::::

::: {.solution}
(a) By @thm-norm-properties (c) and its version with \( -\elem{v} \), and since \( \operatorname{Re} \) is the identity on \( \nR \),
\[
\norm{\elem{u} + \elem{v}}^2 - \norm{\elem{u} - \elem{v}}^2 = 4\inner{\elem{u}}{\elem{v}}.
\]
Dividing by \( 4 \) gives the identity.

(b) Write \( z = \inner{\elem{u}}{\elem{v}} \). By @thm-norm-properties (c) and @thm-inner-product-basic-properties (b),
\[
\norm{\elem{u} + i^k\elem{v}}^2 = \norm{\elem{u}}^2 + \norm{\elem{v}}^2 + 2\operatorname{Re}\big(\conj{i^{k}}z\big),
\]
where we used \( \norm{i^k\elem{v}} = \lvert i^k \rvert \norm{\elem{v}} = \norm{\elem{v}} \). Now \( \sum_{k=0}^3 i^k = 1 + i - 1 - i = 0 \), so the terms \( \norm{\elem{u}}^2 + \norm{\elem{v}}^2 \) contribute nothing. Writing \( z = a + bi \) with \( a, b \in \nR \), the four remaining terms \( 2 i^k \operatorname{Re}(\conj{i^k}z) \) are, for \( k = 0, 1, 2, 3 \),
\[
2a, \quad 2ib, \quad 2a, \quad 2ib,
\]
since \( \operatorname{Re}(z) = a \), \( \operatorname{Re}(-iz) = b \), \( \operatorname{Re}(-z) = -a \) and \( \operatorname{Re}(iz) = -b \). Their sum is \( 4a + 4bi = 4z \), and dividing by \( 4 \) gives the identity.

(c) Both (a) and (b) express \( \inner{\elem{u}}{\elem{v}} \) using only the norm. So if two inner products induce the same norm, the right-hand sides agree for all \( \elem{u}, \elem{v} \), hence so do the left-hand sides.
:::

:::: {#exr-inner-products-c3}
[C3: The equality cases]

Let \( V \) be an inner product space.

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( \norm{\elem{u} + \elem{v}} = \norm{\elem{u}} + \norm{\elem{v}} \) if and only if one of \( \elem{u}, \elem{v} \) is a **non-negative real** multiple of the other.
2. Deduce the equality condition in the classical inequality of @exr-inner-products-b3 (b): for real \( a_i, b_i \), equality holds if and only if one of the vectors \( (a_1, \dots, a_n) \), \( (b_1, \dots, b_n) \) is a multiple of the other.
3. Give real numbers \( a_i, b_i \), not all zero, with \( \sum a_ib_i < 0 \) and equality in the classical inequality, and explain why this does **not** contradict (a).
:::
::::

::: {.solution}
(a) \( (\impby) \) If \( \elem{v} = \elem{0} \) both sides are \( \norm{\elem{u}} \). If \( \elem{u} = t\elem{v} \) with \( t \ge 0 \), then \( \norm{\elem{u} + \elem{v}} = (t + 1)\norm{\elem{v}} = t\norm{\elem{v}} + \norm{\elem{v}} = \norm{\elem{u}} + \norm{\elem{v}} \) by @thm-norm-properties (b).

\( (\imp) \) Suppose \( \norm{\elem{u} + \elem{v}} = \norm{\elem{u}} + \norm{\elem{v}} \). Squaring and using @thm-norm-properties (c),
\[
2\operatorname{Re}\inner{\elem{u}}{\elem{v}} = 2\norm{\elem{u}}\norm{\elem{v}} .
\]
The chain in the proof of @cor-triangle-inequality is therefore an equality throughout, so \( \operatorname{Re}\inner{\elem{u}}{\elem{v}} = \lvert\inner{\elem{u}}{\elem{v}}\rvert = \norm{\elem{u}}\norm{\elem{v}} \). The second equality and @thm-cauchy-schwarz make \( (\elem{u}, \elem{v}) \) dependent. Assume \( \elem{v} \ne \elem{0} \) (otherwise \( \elem{v} = 0\elem{u} \) and we are done) and write \( \elem{u} = c\elem{v} \). Then \( \inner{\elem{u}}{\elem{v}} = c\norm{\elem{v}}^2 \), and the first equality says \( \operatorname{Re}(c)\norm{\elem{v}}^2 = \lvert c \rvert \norm{\elem{v}}^2 \), so \( \operatorname{Re}c = \lvert c \rvert \), which forces \( c \) to be real and \( \ge 0 \).

(b) Apply @thm-cauchy-schwarz on \( \nR^n \) as in @exr-inner-products-b3 (b). Squaring removes the sign, so equality in the squared inequality is equality in \( \lvert\inner{\cvec{a}}{\cvec{b}}\rvert = \norm{\cvec{a}}\norm{\cvec{b}} \), which by @thm-cauchy-schwarz holds exactly when \( (\cvec{a}, \cvec{b}) \) is dependent, that is, when one of the two vectors is a multiple of the other.

(c) Take \( n = 1 \), \( a_1 = 1 \), \( b_1 = -1 \): then \( \sum a_ib_i = -1 \) and both sides of the classical inequality equal \( 1 \). There is no contradiction with (a), because (a) is about equality in @cor-triangle-inequality, which needs a non-negative multiple, while the classical inequality is the **squared** Cauchy–Schwarz inequality, which is blind to the sign. Here \( \norm{\cvec{a} + \cvec{b}} = 0 \ne 2 = \norm{\cvec{a}} + \norm{\cvec{b}} \).
:::
