# Projections and the Trace of an Operator

Chapter 1 ended its discussion of complements with a promise: a splitting \( V = U \oplus W \) should give a projection of \( V \) onto \( U \) along \( W \), and different complements should give different projections. This section keeps that promise. Projections are the operators that are simplest in a well-chosen basis, and computing their matrices there leads to a second topic: the trace of an operator, a number attached to \( T \in \Lin{V} \) that no choice of basis can change. We end with involutions, which split a space into two pieces in the same way.

## Projections

Suppose \( V = U \oplus W \). By @def-direct-sum, every \( \elem{v} \in V \) can be written as \( \elem{v} = \elem{u} + \elem{w} \) with \( \elem{u} \in U \) and \( \elem{w} \in W \) in **exactly one** way. So the rule "\( \elem{v} \mapsto \elem{u} \)", keep the \( U \)-piece and throw away the \( W \)-piece, is a well-defined function \( V \to V \). In \( \nR^3 = \{\text{the } xy\text{-plane}\} \oplus \{\text{the } z\text{-axis}\} \), it sends \( (a, b, c) \) to \( (a, b, 0) \): the shadow of a point on the floor when light falls straight down.

What property does such a map have that singles it out? Apply it twice. The output \( \elem{u} \) already lies in \( U \), and its splitting is \( \elem{u} = \elem{u} + \elem{0} \), so applying the rule again returns \( \elem{u} \). Doing it twice is the same as doing it once. We take this as the definition, because it can be checked without knowing \( U \) and \( W \) in advance.

*A projection is an operator that leaves alone everything it has already produced.*

::: {#def-projection-operator}
[Projection]

Let \( V \) be a vector space over \( F \). An operator \( P \in \Lin{V} \) is a **projection** if
\[
P^2 = P,
\]
that is, \( P(P\elem{v}) = P\elem{v} \) **for every** \( \elem{v} \in V \).
:::

In words: \( P^2 \) is the composite \( PP \) (@def-polynomial-of-operator), so the condition says that \( P \) fixes each of its own outputs. Equivalently, \( P\elem{x} = \elem{x} \) **for every** \( \elem{x} \in \im P \): if \( \elem{x} = P\elem{v} \), then \( P\elem{x} = P^2(\elem{v}) = P\elem{v} = \elem{x} \), and conversely this for \( \elem{x} = P\elem{v} \) is \( P^2(\elem{v}) = P\elem{v} \). No inner product and no notion of angle is involved. The projections of this section are often called **oblique** projections, to distinguish them from the orthogonal projections met later, in the chapters on inner product spaces.

**Examples.**

- **Onto an axis.** \( P(x, y) = (x, 0) \) on \( F^2 \). Then \( P^2(x, y) = P(x, 0) = (x, 0) \), so \( P^2 = P \).
- **A rank-one projection.** \( T(x, y) = (2x - y,\ 2x - y) \) on \( \nR^2 \) from @exm-projection-adapted-basis. We saw there that its matrix \( \A \) satisfies \( \A^2 = \A \); directly, \( T(2x - y, 2x - y) = (4x - 2y - 2x + y, \dots) = (2x - y, 2x - y) \).
- **Constant term.** On \( F[x]_{\le n} \), \( P(p) = p(0) \), the constant polynomial with value \( p(0) \). The constant polynomial \( c \) has value \( c \) at \( 0 \), so \( P(P(p)) = P(p) \).
- **Degenerate cases.** The identity \( \id_V \) and the zero operator are projections, since \( \id_V^2 = \id_V \) and \( 0^2 = 0 \). They correspond to keeping everything and keeping nothing.

**Non-example by minimal change.** Change the first example to \( T(x, y) = (2x, 0) \) on \( \nR^2 \). Its image is still the \( x \)-axis and its kernel is still the \( y \)-axis. But \( T^2(x, y) = (4x, 0) \ne T(x, y) \) when \( x \ne 0 \): \( T \) does not fix the vectors of its own image, since \( T(1, 0) = (2, 0) \). So having "the right image and kernel" is not enough; the clause \( P^2 = P \) is what forces \( P \) to be the identity on its image. Likewise the reflection \( R(x, y) = (y, x) \) is not a projection: \( R^2 = \id \ne R \).

Here is the promised correspondence. It says that projections and direct sum decompositions are two descriptions of the same thing.

::: {#thm-projection-direct-sum}
[Projections and Direct Sums]

Let \( V \) be a vector space.

::: {.enumerate options="label=(\alph*)"}
1. If \( P \in \Lin{V} \) is a projection, then
   \[
   V = \im P \oplus \ker P,
   \]
   \( P \) is the identity on \( \im P \), and \( P \) is zero on \( \ker P \).
2. Conversely, suppose \( V = U \oplus W \). Then there is **exactly one** operator \( P \in \Lin{V} \) with \( P\elem{u} = \elem{u} \) for all \( \elem{u} \in U \) and \( P\elem{w} = \elem{0} \) for all \( \elem{w} \in W \), namely \( P(\elem{u} + \elem{w}) = \elem{u} \). It is a projection, with \( \im P = U \) and \( \ker P = W \). It is called the **projection onto \( U \) along \( W \)**.
:::
:::

::: {.idea}
For (a), every vector splits as "what \( P \) keeps" plus "what \( P \) removes": \( \elem{v} = P\elem{v} + (\elem{v} - P\elem{v}) \). The first piece is in the image by definition, and \( P^2 = P \) is exactly what puts the second piece in the kernel. For (b), uniqueness of the splitting makes the rule a function, and uniqueness again makes it linear.
:::

::: {.proof}
(a) Let \( \elem{v} \in V \). Then \( \elem{v} = P\elem{v} + (\elem{v} - P\elem{v}) \), where \( P\elem{v} \in \im P \) and \( P(\elem{v} - P\elem{v}) = P\elem{v} - P^2(\elem{v}) = \elem{0} \) because \( P^2 = P \). Hence \( V = \im P + \ker P \). If \( \elem{x} \in \im P \cap \ker P \), then \( \elem{x} = P\elem{x} \), as shown after @def-projection-operator, and \( P\elem{x} = \elem{0} \); so \( \elem{x} = \elem{0} \). By @thm-direct-sum-criteria, \( V = \im P \oplus \ker P \). We have also seen that \( P \) fixes \( \im P \), and \( P \) is zero on \( \ker P \) by definition.

(b) *Existence.* By @def-direct-sum, each \( \elem{v} \in V \) has exactly one splitting \( \elem{v} = \elem{u} + \elem{w} \), so \( P\elem{v} \coloneqq \elem{u} \) defines a function \( V \to V \). It is linear: if \( \elem{v} = \elem{u} + \elem{w} \) and \( \elem{v}' = \elem{u}' + \elem{w}' \), then \( \elem{v} + \elem{v}' = (\elem{u} + \elem{u}') + (\elem{w} + \elem{w}') \) and \( a\elem{v} = a\elem{u} + a\elem{w} \) are splittings, because \( U \) and \( W \) are subspaces, so by uniqueness \( P(\elem{v} + \elem{v}') = \elem{u} + \elem{u}' = P\elem{v} + P\elem{v}' \) and \( P(a\elem{v}) = a\elem{u} = aP\elem{v} \). For \( \elem{u} \in U \) the splitting is \( \elem{u} = \elem{u} + \elem{0} \), so \( P\elem{u} = \elem{u} \); for \( \elem{w} \in W \) it is \( \elem{w} = \elem{0} + \elem{w} \), so \( P\elem{w} = \elem{0} \).

*Properties.* Every value \( P\elem{v} \) lies in \( U \), and every \( \elem{u} \in U \) is \( P\elem{u} \); so \( \im P = U \). Then \( P(P\elem{v}) = P\elem{v} \) because \( P \) fixes \( U \); so \( P^2 = P \). Finally \( P(\elem{u} + \elem{w}) = \elem{u} \) is \( \elem{0} \) exactly when \( \elem{u} = \elem{0} \), that is, when \( \elem{v} = \elem{w} \in W \); so \( \ker P = W \).

*Uniqueness.* If \( P' \in \Lin{V} \) is identity on \( U \) and zero on \( W \), then \( P'(\elem{u} + \elem{w}) = P'\elem{u} + P'\elem{w} = \elem{u} \) by linearity, so \( P' = P \).
:::

So a projection **is** a direct sum decomposition \( V = U \oplus W \), recorded as an operator: \( U \) is its image and \( W \) its kernel. Given \( P \), the decomposition is \( \im P \oplus \ker P \); given the decomposition, \( P \) is the projection onto \( U \) along \( W \). The two constructions undo each other, by the "exactly one" in (b).

Now the promise from Chapter 1. There, the \( x \)-axis \( U \) in \( \nR^2 \) had many complements, for instance the \( y \)-axis \( W \) and the line \( W' \) spanned by \( (1, 1) \). Each gives a projection onto the same line \( U \).

\begin{center}
\begin{tikzpicture}[scale=1.25]
  \draw[->, gray] (-2.6, 0) -- (2.8, 0) node[right] {$x$};
  \draw[very thick] (-2.4, 0) -- (2.4, 0);
  \node[above] at (-2.2, 0) {$U$};
  \draw[thick, dashed, black!55] (0, -1.2) -- (0, 2.5) node[above, black] {$W$};
  \draw[thick, dash dot, black!55] (-1.2, -1.2) -- (2.4, 2.4) node[above right, black] {$W'$};
  \fill (1, 2) circle (1.8pt) node[above] {$\cvec{v} = (1, 2)$};
  \draw[->, thick, dashed] (1, 2) -- (1, 0.06);
  \draw[->, thick, dash dot] (1, 2) -- (-0.96, 0.04);
  \fill (1, 0) circle (1.8pt) node[below right] {$P\cvec{v} = (1, 0)$};
  \fill (-1, 0) circle (1.8pt) node[below left] {$P'\cvec{v} = (-1, 0)$};
\end{tikzpicture}
\end{center}

To project \( \cvec{v} \) onto \( U \) along a complement, slide \( \cvec{v} \) parallel to that complement until it hits \( U \). Along the \( y \)-axis, \( (1, 2) = (1, 0) + (0, 2) \) gives \( P\cvec{v} = (1, 0) \) (dashed arrow). Along \( W' \), \( (1, 2) = (-1, 0) + (2, 2) \) gives \( P'\cvec{v} = (-1, 0) \) (dash-dotted arrow). In general \( P(x, y) = (x, 0) \) and \( P'(x, y) = (x - y, 0) \), with standard matrices \( \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \) and \( \begin{pmatrix} 1 & -1 \\ 0 & 0 \end{pmatrix} \).

::: {.warning}
**"Projection onto \( U \)" is incomplete: the direction "along \( W \)" matters.** The two operators above are both projections, both have image \( U \), and they are different: \( P(1, 2) = (1, 0) \) but \( P'(1, 2) = (-1, 0) \). Since \( U \) has infinitely many complements in \( \nR^2 \), it is the image of infinitely many projections. A projection is determined by its image **and** its kernel together.
:::

In finite dimension, the direct sum \( V = \im P \oplus \ker P \) hands us a basis in which \( P \) is as simple as possible.

::: {#cor-projection-matrix}
[The matrix of a projection]

Let \( V \) be finite-dimensional and \( P \in \Lin{V} \) a projection with \( \rank P = r \). Let \( (\elem{u}_1, \dots, \elem{u}_r) \) be a basis of \( \im P \) and \( (\elem{w}_1, \dots, \elem{w}_s) \) a basis of \( \ker P \). Then \( \cB = (\elem{u}_1, \dots, \elem{u}_r, \elem{w}_1, \dots, \elem{w}_s) \) is a basis of \( V \), and
\[
\mtx{P}{\cB}{\cB} = \begin{pmatrix} \I_r & \O \\ \O & \O \end{pmatrix} = \diag(1, \dots, 1, 0, \dots, 0),
\]
with \( r \) ones.
:::

::: {.proof}
By @thm-projection-direct-sum (a), \( V = \im P \oplus \ker P \), so the concatenated list \( \cB \) is a basis of \( V \) by @thm-direct-sum-k-criteria ((a) \( \imp \) (d)). Since \( P\elem{u}_i = \elem{u}_i \) and \( P\elem{w}_j = \elem{0} \), the columns of \( \mtx{P}{\cB}{\cB} \) are \( \cvec{e}_1, \dots, \cvec{e}_r \) followed by \( s \) zero columns (@def-matrix-of-linear-map).
:::

Conversely, an operator whose matrix in some basis is \( \diag(1, \dots, 1, 0, \dots, 0) \) is a projection, since that matrix squares to itself. With the change-of-basis square, this gives a way to write down any projection in standard coordinates.

::: {#exm-projection-plane-along-line}
[Projecting onto a plane along a line]

In \( \nR^3 \), let \( U = \{ (x, y, z) : x + y + z = 0 \} \) and \( L = \Span((1, 1, 1)) \), so that \( \nR^3 = U \oplus L \) by @exm-plane-line-direct-sum. Find the standard matrix of the projection \( P \) onto \( U \) along \( L \), and check that it squares to itself.
:::

::: {.solution}
*Direct route.* By @exm-plane-line-direct-sum, \( (a, b, c) \) splits as \( \big(a - m, b - m, c - m\big) + m(1, 1, 1) \) with \( m = \frac{a + b + c}{3} \), and the first piece lies in \( U \). So
\[
P(a, b, c) = \Big(\tfrac{2a - b - c}{3},\ \tfrac{-a + 2b - c}{3},\ \tfrac{-a - b + 2c}{3}\Big), \qquad \mtx{P}{\cE}{\cE} = \frac13\begin{pmatrix} 2 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 2 \end{pmatrix}.
\]
*Adapted basis.* \( (1, -1, 0) \) and \( (0, -1, 1) \) lie in \( U \) and are independent (look at the first and third entries), so they form a basis of the \( 2 \)-dimensional plane \( U \). With \( \cB = ((1, -1, 0), (0, -1, 1), (1, 1, 1)) \), @cor-projection-matrix gives \( \mtx{P}{\cB}{\cB} = \diag(1, 1, 0) \), and by @thm-change-of-basis-maps \( \mtx{P}{\cE}{\cE} = M\,\diag(1, 1, 0)\,M^{-1} \) with \( M = \mtx{\id}{\cB}{\cE} \), whose columns are the vectors of \( \cB \). Multiplying out gives the same matrix as the direct route.

*Check.* Let \( \A \) be the matrix found. The first column of \( \A^2 \) is \( \A \) applied to \( \frac13(2, -1, -1) \), which is \( \frac19(4 + 1 + 1,\ -2 - 2 + 1,\ -2 + 1 - 2) = \frac13(2, -1, -1) \), the first column of \( \A \); the other columns work the same way by symmetry of the entries. Also \( \A(1, 1, 1) = \cvec{0} \) and \( \A(1, -1, 0) = (1, -1, 0) \), as a projection onto \( U \) along \( L \) must satisfy. The division by \( 3 \) needs \( 3 \ne 0 \) in the field, which holds over \( \nR \).
:::

::: {.check}
Is \( P = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix} \) (acting on \( \nR^2 \)) a projection? If so, onto which line, and along which line?
:::

::: {.solution}
\( P^2 = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix} = P \), so yes. Its image is spanned by its columns, \( \Span((1, 0)) \), the \( x \)-axis. Its kernel is \( \{ x + y = 0 \} = \Span((1, -1)) \). By @thm-projection-direct-sum, it is the projection onto the \( x \)-axis along the line \( y = -x \).
:::

## The trace of an operator

For a projection of rank \( r \), the diagonal matrix of @cor-projection-matrix has trace \( 1 + \dots + 1 = r \cdot 1 \). But traces are defined for matrices, and the same projection has many other matrices, such as the \( 3 \times 3 \) matrix of @exm-projection-plane-along-line, whose trace is \( \frac{2 + 2 + 2}{3} = 2 \). The agreement is no accident. In @thm-trace-similarity-invariant we proved that similar matrices have the same trace, and by @thm-similar-iff-same-operator all matrices of one operator are similar. So the trace belongs to the operator.

*The trace of an operator is the trace of its matrix in any basis; the basis does not matter.*

::: {#def-trace-operator}
[Trace of an operator]

Let \( V \) be a finite-dimensional vector space over \( F \) with \( \dim V \ge 1 \), and let \( T \in \Lin{V} \). The **trace** of \( T \) is
\[
\tr T \coloneqq \tr \mtx{T}{\cB}{\cB},
\]
where \( \cB \) is **any** basis of \( V \). (For \( V = \{\elem{0}\} \) we set \( \tr T = 0 \).)
:::

In words: to find \( \tr T \), choose a basis, write down the matrix of \( T \) with that **same** basis on input and output, and add the diagonal entries.

**Well-definedness.** The definition names a basis but claims the answer does not depend on it. Let \( \cB \) and \( \cC \) be bases of \( V \). By @thm-change-of-basis-maps, \( \mtx{T}{\cC}{\cC} = P^{-1}\mtx{T}{\cB}{\cB}P \) with \( P = \mtx{\id}{\cC}{\cB} \) invertible, so the two matrices are similar, and by @thm-trace-similarity-invariant they have the same trace. Hence \( \tr T \) depends only on \( T \).

**Examples.**

- **Identity.** In every basis, \( \mtx{\id_V}{\cB}{\cB} = \I_n \), so \( \tr \id_V = n \cdot 1 \), where \( n = \dim V \). Over \( \nR \) this is \( n \); over \( \nF_2 \) it is \( 0 \) when \( n \) is even.
- **Differentiation.** On \( F[x]_{\le n} \) with the basis \( (1, x, \dots, x^n) \), \( D(x^k) = kx^{k-1} \) has no \( x^k \)-component, so every diagonal entry of the matrix is \( 0 \) and \( \tr D = 0 \).
- **A shift of the variable.** On \( \nR[x]_{\le 2} \), let \( T(p) = p(x + 1) \). In \( (1, x, x^2) \), \( T(1) = 1 \), \( T(x) = 1 + x \), \( T(x^2) = 1 + 2x + x^2 \), so the matrix is \( \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 1 \end{pmatrix} \) and \( \tr T = 3 \).
- **The reflection.** \( R(x, y) = (y, x) \) has trace \( 0 \), whether computed from \( \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \) or from \( \diag(1, -1) \) (@exm-reflection-diagonal-basis).

::: {.warning}
**The trace needs the same basis on both sides.** For an operator \( T \in \Lin{V} \), the matrix \( \mtx{T}{\cB}{\cC} \) with \( \cB \ne \cC \) is square, but its trace depends on the bases. For \( \id \) on \( \nR^2 \), with \( \cE \) the standard basis and \( \cC = ((2, 0), (0, 1)) \), we get \( \mtx{\id}{\cE}{\cC} = \diag(\tfrac12, 1) \), of trace \( \tfrac32 \), while \( \tr \id = 2 \). Different bases on input and output give equivalent matrices, not similar ones, and equivalence does not preserve the trace. For the same reason there is no trace of a map \( V \to W \) between different spaces.
:::

The rules for the trace of a matrix carry over at once.

::: {#thm-trace-operator-properties}
[Properties of the Trace of an Operator]

Let \( V \) be finite-dimensional with \( n = \dim V \), let \( S, T \in \Lin{V} \) and \( c \in F \). Then
\[
\begin{aligned}
\tr(S + T) &= \tr S + \tr T, \\
\tr(cT) &= c\,\tr T, \\
\tr(ST) &= \tr(TS), \\
\tr \id_V &= n \cdot 1 .
\end{aligned}
\]
:::

::: {.proof}
For \( n = 0 \) all traces are \( 0 \). Otherwise fix a basis \( \cB \) of \( V \). The map \( T \mapsto \mtx{T}{\cB}{\cB} \) is linear by @thm-linear-maps-isomorphic-to-matrices, so \( \mtx{S + T}{\cB}{\cB} = \mtx{S}{\cB}{\cB} + \mtx{T}{\cB}{\cB} \) and \( \mtx{cT}{\cB}{\cB} = c\mtx{T}{\cB}{\cB} \); and \( \mtx{ST}{\cB}{\cB} = \mtx{S}{\cB}{\cB}\mtx{T}{\cB}{\cB} \) by @thm-matrix-of-composition, and likewise for \( TS \). The first three identities now follow from @thm-trace-properties, since \( \tr T \) may be computed in \( \cB \). The last was computed in the examples.
:::

A first consequence: on a finite-dimensional space \( V \) of dimension \( n \ge 1 \) over a field in which \( n \cdot 1 \ne 0 \), such as \( \nR \), there are no operators with \( ST - TS = \id_V \), since the left side has trace \( 0 \) and the right side has trace \( n \cdot 1 \).

Now the trace of a projection. Over \( \nR \) it is simply the rank, but the precise statement is an equation in the field, and reading it as an equation of integers needs a hypothesis.

::: {#thm-rank-equals-trace-projection}
[Trace of a Projection]

Let \( V \) be a finite-dimensional vector space over \( F \) and \( P \in \Lin{V} \) a projection. Then
\[
\tr P = (\rank P) \cdot 1 \quad \text{in } F .
\]
If \( F \) has characteristic \( 0 \), or characteristic \( p > \dim V \), then \( \rank P \) is determined by \( \tr P \): it is the unique integer \( r \) with \( 0 \le r \le \dim V \) and \( r \cdot 1 = \tr P \). In particular \( \rank P = \tr P \) for projections on real or complex spaces.
:::

::: {.proof}
Let \( r = \rank P \). If \( V = \{\elem{0}\} \), both sides are \( 0 \). Otherwise, by @cor-projection-matrix there is a basis \( \cB \) with \( \mtx{P}{\cB}{\cB} = \diag(1, \dots, 1, 0, \dots, 0) \) with \( r \) ones, so \( \tr P = r \cdot 1 \) by @def-trace-operator.

For the second statement, let \( n = \dim V \). Since \( 0 \le r \le n \) and \( r \cdot 1 = \tr P \), it remains to show uniqueness. Suppose \( k \cdot 1 = l \cdot 1 \) for integers \( 0 \le l \le k \le n \). By @lem-integer-multiples, \( (k - l) \cdot 1 + l \cdot 1 = k \cdot 1 = l \cdot 1 \), and adding \( -(l \cdot 1) \) to both sides gives \( (k - l) \cdot 1 = 0 \). If \( k - l > 0 \), then by @def-characteristic the characteristic of \( F \) is non-zero and at most \( k - l \le n \), which contradicts the hypothesis. Hence \( k = l \). In \( \nR \) and \( \nC \), \( r \cdot 1 \) is the number \( r \).
:::

The hypothesis cannot be dropped. Over \( \nF_2 \), the identity of \( \nF_2^2 \) is a projection of rank \( 2 \), and its trace is \( 1 + 1 = 0 \), the same as the trace of the zero projection, of rank \( 0 \). The equation \( \tr P = (\rank P) \cdot 1 \) still holds there; what fails is recovering the integer \( \rank P \) from the field element \( \tr P \).

## Involutions and reflections

A projection satisfies \( P^2 = P \). The other simple polynomial relation is \( T^2 = \id_V \): doing \( T \) twice changes nothing. Such an operator is called an **involution**. Examples are the reflection \( R(x, y) = (y, x) \), the transpose \( \A \mapsto \A\tp \) on \( M_n(F) \), and \( f(x) \mapsto f(-x) \) on functions \( \nR \to \nR \). In Chapter 1 the last two produced direct sums: symmetric plus skew-symmetric matrices (@exm-direct-sum-of-matrix), and even plus odd functions (@exm-even-odd-functions). The next theorem explains both at once. For an involution \( T \), write
\[
E_{+} \coloneqq \{ \elem{v} \in V : T\elem{v} = \elem{v} \}, \qquad E_{-} \coloneqq \{ \elem{v} \in V : T\elem{v} = -\elem{v} \}.
\]
These are subspaces, since \( E_{+} = \ker(T - \id_V) \) and \( E_{-} = \ker(T + \id_V) \) (@thm-prop-kernel).

::: {#thm-involution-decomposition}
[Involutions Split the Space]

Let \( F \) be a field of characteristic not \( 2 \), \( V \) a vector space over \( F \), and \( T \in \Lin{V} \) with \( T^2 = \id_V \). Then
\[
V = E_{+} \oplus E_{-},
\]
and the projection onto \( E_{+} \) along \( E_{-} \) is \( \frac12(\id_V + T) \).
:::

::: {.idea}
Copy the even/odd split: \( \elem{v} = \frac12(\elem{v} + T\elem{v}) + \frac12(\elem{v} - T\elem{v}) \). Applying \( T \) swaps \( \elem{v} \) and \( T\elem{v} \), so the first piece is fixed and the second changes sign. Both halves of the argument divide by \( 2 \), which is where the characteristic enters.
:::

::: {.proof}
Since the characteristic is not \( 2 \), \( 2 = 1 + 1 \ne 0 \) in \( F \) (@def-characteristic), so \( \frac12 \) exists. Let \( \elem{v} \in V \), and put \( \elem{v}_{+} = \frac12(\elem{v} + T\elem{v}) \) and \( \elem{v}_{-} = \frac12(\elem{v} - T\elem{v}) \). Then \( \elem{v} = \elem{v}_{+} + \elem{v}_{-} \), and by linearity and \( T^2 = \id_V \),
\[
T\elem{v}_{+} = \tfrac12(T\elem{v} + \elem{v}) = \elem{v}_{+}, \qquad T\elem{v}_{-} = \tfrac12(T\elem{v} - \elem{v}) = -\elem{v}_{-} .
\]
So \( \elem{v}_{+} \in E_{+} \), \( \elem{v}_{-} \in E_{-} \), and \( V = E_{+} + E_{-} \). If \( \elem{v} \in E_{+} \cap E_{-} \), then \( \elem{v} = T\elem{v} = -\elem{v} \), so \( 2\elem{v} = \elem{0} \) and \( \elem{v} = \frac12(2\elem{v}) = \elem{0} \). By @thm-direct-sum-criteria, \( V = E_{+} \oplus E_{-} \).

The operator \( \frac12(\id_V + T) \) is linear by @thm-linear-maps-vector-space, sends \( \elem{v} \) to \( \elem{v}_{+} \), fixes \( E_{+} \) (where \( T\elem{v} = \elem{v} \)) and kills \( E_{-} \) (where \( T\elem{v} = -\elem{v} \)). By the uniqueness in @thm-projection-direct-sum (b), it is the projection onto \( E_{+} \) along \( E_{-} \).
:::

For the transpose, \( E_{+} \) is the symmetric and \( E_{-} \) the skew-symmetric matrices; for \( f(x) \mapsto f(-x) \), they are the even and odd functions; for the reflection \( R(x, y) = (y, x) \), they are the mirror line \( y = x \) and the perpendicular line \( y = -x \), and the adapted basis \( ((1, 1), (1, -1)) \) is the one of @exm-reflection-diagonal-basis. In finite dimension, a basis of \( E_{+} \) followed by a basis of \( E_{-} \) gives \( \mtx{T}{\cB}{\cB} = \diag(1, \dots, 1, -1, \dots, -1) \), and so \( \tr T = (\dim E_{+}) \cdot 1 - (\dim E_{-}) \cdot 1 \). In Chapter 9 the non-zero vectors of \( E_{+} \) and \( E_{-} \) will be called eigenvectors with eigenvalues \( 1 \) and \( -1 \).

::: {.warning}
**In characteristic \( 2 \) an involution need not split the space.** Over \( \nF_2 \), let \( T\cvec{x} = \J\cvec{x} \) with \( \J = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \). Then \( \J^2 = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = \I_2 \), since \( 2 = 0 \). But \( -1 = 1 \), so \( E_{-} = E_{+} = \ker(\J - \I_2) = \Span(\cvec{e}_1) \), and \( E_{+} + E_{-} = \Span(\cvec{e}_1) \ne \nF_2^2 \).
:::

## Exercises

### A. Check your understanding

::: {#exr-projections-and-trace-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. Define a projection \( P \in \Lin{V} \), and state the correspondence between projections and direct sum decompositions.
2. True or false: a projection is determined by its image. Justify your answer.
3. True or false: an operator \( T \) on \( \nR^2 \) with \( \im T \) the \( x \)-axis and \( \ker T \) the \( y \)-axis is a projection. Justify your answer.
4. Explain why \( \tr T \) does not depend on the basis used to compute it.
5. True or false: for every field \( F \) and every projection \( P \) on a finite-dimensional space over \( F \), the integer \( \rank P \) can be recovered from \( \tr P \in F \). Justify your answer.
6. Where does the hypothesis "characteristic not \( 2 \)" enter the proof of @thm-involution-decomposition?
:::
:::

::: {.solution}
(a) \( P \) is a projection if \( P^2 = P \) (@def-projection-operator). By @thm-projection-direct-sum, a projection gives \( V = \im P \oplus \ker P \), and each decomposition \( V = U \oplus W \) gives exactly one projection with image \( U \) and kernel \( W \).

(b) False. On \( \nR^2 \), \( P(x, y) = (x, 0) \) and \( P'(x, y) = (x - y, 0) \) are different projections with the same image, the \( x \)-axis. A projection is determined by its image and its kernel together.

(c) False. \( T(x, y) = (2x, 0) \) has this image and kernel, but \( T^2 \ne T \).

(d) Matrices of \( T \) in two bases are similar by @thm-change-of-basis-maps, and similar matrices have equal traces by @thm-trace-similarity-invariant.

(e) False. Over \( \nF_2 \), \( \id \) on \( \nF_2^2 \) has rank \( 2 \) and the zero operator has rank \( 0 \), but both have trace \( 0 \). It is true when the characteristic is \( 0 \) or larger than \( \dim V \) (@thm-rank-equals-trace-projection).

(f) Twice: to define \( \elem{v}_{\pm} = \frac12(\elem{v} \pm T\elem{v}) \), and to pass from \( 2\elem{v} = \elem{0} \) to \( \elem{v} = \elem{0} \). Both need \( 2 \ne 0 \) in \( F \).
:::

### B. Practice

::: {#exr-projections-and-trace-b1}
[B1: A projection in \( \nR^3 \)]

Let \( U = \{ (x, y, z) \in \nR^3 : x + y - z = 0 \} \) and \( L = \Span((1, 1, 1)) \).

::: {.enumerate options="label=(\alph*)"}
1. Show that \( \nR^3 = U \oplus L \).
2. Find the standard matrix \( \A \) of the projection \( P \) onto \( U \) along \( L \).
3. Verify that \( \A^2 = \A \), and that \( \tr \A = \rank \A \).
:::
:::

::: {.solution}
(a) \( U \) is the kernel of \( (x, y, z) \mapsto x + y - z \), which is non-zero; its image is then a non-zero subspace of \( \nR \), hence all of \( \nR \) (@thm-dim-impl-eq), so \( \dim U = 3 - 1 = 2 \) by @thm-rank-nullity. If \( t(1, 1, 1) \in U \), then \( t + t - t = t = 0 \), so \( U \cap L = \{\cvec{0}\} \). By @thm-direct-sum-criteria, \( \dim(U + L) = 2 + 1 = 3 \), so \( U + L = \nR^3 \) by @thm-dim-impl-eq, and \( \nR^3 = U \oplus L \).

(b) Split \( (a, b, c) = \cvec{u} + t(1, 1, 1) \) with \( \cvec{u} = (a - t, b - t, c - t) \in U \): the condition \( (a - t) + (b - t) - (c - t) = 0 \) gives \( t = a + b - c \). So
\[
P(a, b, c) = (-b + c,\ -a + c,\ -a - b + 2c), \qquad \A = \begin{pmatrix} 0 & -1 & 1 \\ -1 & 0 & 1 \\ -1 & -1 & 2 \end{pmatrix}.
\]
Check: \( \A(1, 1, 1) = \cvec{0} \), and for the vectors \( (1, 0, 1), (0, 1, 1) \in U \), \( \A(1, 0, 1) = (1, 0, 1) \) and \( \A(0, 1, 1) = (0, 1, 1) \).

(c) Row by row,
\[
\A^2 = \begin{pmatrix} 0 + 1 - 1 & 0 + 0 - 1 & 0 - 1 + 2 \\ 0 + 0 - 1 & 1 + 0 - 1 & -1 + 0 + 2 \\ 0 + 1 - 2 & 1 + 0 - 2 & -1 - 1 + 4 \end{pmatrix} = \begin{pmatrix} 0 & -1 & 1 \\ -1 & 0 & 1 \\ -1 & -1 & 2 \end{pmatrix} = \A .
\]
\( \tr \A = 0 + 0 + 2 = 2 \), and \( \rank \A = \rank P = \dim U = 2 \) by @thm-projection-direct-sum (b), in agreement with @thm-rank-equals-trace-projection.
:::

::: {#exr-projections-and-trace-b2}
[B2: The complementary projection]

Let \( P \in \Lin{V} \) be a projection.

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( \id_V - P \) is a projection.
2. Prove that \( \im(\id_V - P) = \ker P \) and \( \ker(\id_V - P) = \im P \).
3. Deduce that if \( P \) is the projection onto \( U \) along \( W \), then \( \id_V - P \) is the projection onto \( W \) along \( U \).
:::
:::

::: {.solution}
(a) By @thm-composition-linear (composition distributes over sums of maps), \( (\id_V - P)^2 = \id_V - 2P + P^2 = \id_V - 2P + P = \id_V - P \).

(b) (\( \subseteq \)) \( P((\id_V - P)(\elem{v})) = P\elem{v} - P^2(\elem{v}) = \elem{0} \), so \( \im(\id_V - P) \subseteq \ker P \). (\( \supseteq \)) If \( P\elem{v} = \elem{0} \), then \( \elem{v} = (\id_V - P)(\elem{v}) \in \im(\id_V - P) \). For the kernel: \( (\id_V - P)(\elem{v}) = \elem{0} \) means \( \elem{v} = P\elem{v} \). Such \( \elem{v} \) lies in \( \im P \), and conversely every \( \elem{x} \in \im P \) satisfies \( P\elem{x} = \elem{x} \), as shown after @def-projection-operator. So \( \ker(\id_V - P) = \im P \).

(c) By @thm-projection-direct-sum (b), \( \im P = U \) and \( \ker P = W \). By (a) and (b), \( \id_V - P \) is a projection with image \( W \) and kernel \( U \). By the uniqueness in @thm-projection-direct-sum (b), applied to \( V = W \oplus U \), it is the projection onto \( W \) along \( U \).
:::

::: {#exr-projections-and-trace-b3}
[B3: Traces of operators on matrices]

::: {.enumerate options="label=(\alph*)"}
1. Let \( \tau \colon M_n(F) \to M_n(F) \), \( \tau(\A) = \A\tp \). Show that \( \tr \tau = n \cdot 1 \).
2. Fix \( \B \in M_2(F) \), and let \( L_\B \colon M_2(F) \to M_2(F) \), \( L_\B(\X) = \B\X \). Show that \( \tr L_\B = 2\tr \B \).
:::

*Hint: use the basis of matrix units \( \E_{ij} \).*
:::

::: {.solution}
(a) Order the basis \( (\E_{ij}) \) of \( M_n(F) \) in any way. Since \( \tau(\E_{ij}) = \E_{ji} \), the coordinate column of \( \tau(\E_{ij}) \) has a \( 1 \) in the position of \( \E_{ji} \) and \( 0 \) elsewhere. The diagonal entry of the matrix in the column of \( \E_{ij} \) is therefore \( 1 \) if \( \E_{ji} = \E_{ij} \), that is \( i = j \), and \( 0 \) otherwise. There are \( n \) basis vectors \( \E_{ii} \), so \( \tr \tau = n \cdot 1 \) by @def-trace-operator. (Consistently with @thm-involution-decomposition over \( \nR \): symmetric matrices have dimension \( \frac{n(n+1)}{2} \), skew-symmetric ones \( \frac{n(n-1)}{2} \), and the difference is \( n \).)

(b) Use the basis \( (\E_{11}, \E_{12}, \E_{21}, \E_{22}) \) and write \( \B = (b_{ij}) \). The product \( \B\E_{ij} \) has the \( i \)-th column of \( \B \) in column \( j \) and zeros elsewhere, so \( \B\E_{ij} = b_{1i}\E_{1j} + b_{2i}\E_{2j} \). The diagonal entry in the column of \( \E_{ij} \) is the coefficient of \( \E_{ij} \) itself, which is \( b_{ii} \). Adding over the four basis vectors, \( \tr L_\B = b_{11} + b_{11} + b_{22} + b_{22} = 2\tr \B \).
:::

### C. Going deeper

::: {#exr-projections-and-trace-c1}
[C1: When is a sum of projections a projection?]

Let \( F \) have characteristic not \( 2 \), and let \( P, Q \in \Lin{V} \) be projections.

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( P + Q \) is a projection if and only if \( PQ = QP = 0 \).
2. Show that (a) fails over \( \nF_2 \).
3. Suppose \( V \) is finite-dimensional over \( \nR \) and \( P + Q \) is a projection. Deduce that \( \rank(P + Q) = \rank P + \rank Q \).
:::

*Hint: for \( (\imp) \) in (a), use the relation \( PQ + QP = 0 \) together with \( P^2 = P \).*
:::

::: {.solution}
(a) By @thm-composition-linear, \( (P + Q)^2 = P^2 + PQ + QP + Q^2 = P + Q + PQ + QP \).

\( (\impby) \) If \( PQ = QP = 0 \), this is \( P + Q \).

\( (\imp) \) If \( (P + Q)^2 = P + Q \), then \( PQ + QP = 0 \). Multiplying on the left by \( P \) and using \( P^2 = P \) gives \( PQ + PQP = 0 \); multiplying on the right by \( P \) gives \( PQP + QP = 0 \). Subtracting, \( PQ - QP = 0 \), so \( PQ = QP \). Then \( 2PQ = PQ + QP = 0 \), and since \( 2 \ne 0 \) in \( F \), \( PQ = 0 \). Hence also \( QP = 0 \).

(b) Over \( \nF_2 \), let \( P = Q = \id_V \) with \( V \ne \{\elem{0}\} \). Then \( P + Q = 2\id_V = 0 \), which is a projection, but \( PQ = \id_V \ne 0 \). The step from \( 2PQ = 0 \) to \( PQ = 0 \) is the one that fails.

(c) By @thm-rank-equals-trace-projection over \( \nR \), and @thm-trace-operator-properties,
\[
\rank(P + Q) = \tr(P + Q) = \tr P + \tr Q = \rank P + \rank Q .
\]
:::

::: {#exr-projections-and-trace-c2}
[C2: The trace is the only trace-like functional]

Let \( n \ge 1 \), and let \( \varphi \colon M_n(F) \to F \) be linear with \( \varphi(\A\B) = \varphi(\B\A) \) for all \( \A, \B \in M_n(F) \).

::: {.enumerate options="label=(\alph*)"}
1. Using \( \E_{ij}\E_{jk} = \E_{ik} \) and \( \E_{jk}\E_{ij} = \O \) for \( k \ne i \), show that \( \varphi(\E_{ik}) = 0 \) whenever \( i \ne k \).
2. Show that \( \varphi(\E_{ii}) = \varphi(\E_{jj}) \) for all \( i, j \).
3. Deduce that \( \varphi = c\,\tr \) for some \( c \in F \), and conversely that every \( c\,\tr \) has the property.
:::
:::

::: {.solution}
Recall that \( \E_{ij}\E_{kl} \) is \( \E_{il} \) if \( j = k \) and \( 0 \) otherwise, by @def-matrix-multiplication.

(a) Let \( i \ne k \). Then \( \E_{ik} = \E_{ii}\E_{ik} \) and \( \E_{ik}\E_{ii} = \O \), because \( k \ne i \). By the hypothesis and linearity, \( \varphi(\E_{ik}) = \varphi(\E_{ii}\E_{ik}) = \varphi(\E_{ik}\E_{ii}) = \varphi(\O) = 0 \).

(b) \( \E_{ii} = \E_{ij}\E_{ji} \) and \( \E_{jj} = \E_{ji}\E_{ij} \). Hence \( \varphi(\E_{ii}) = \varphi(\E_{ij}\E_{ji}) = \varphi(\E_{ji}\E_{ij}) = \varphi(\E_{jj}) \).

(c) Let \( c = \varphi(\E_{11}) \). For \( \A = (a_{ij}) = \sum_{i,j} a_{ij}\E_{ij} \), linearity with (a) and (b) gives
\[
\varphi(\A) = \sum_{i,j} a_{ij}\varphi(\E_{ij}) = \sum_{i} a_{ii}\varphi(\E_{ii}) = c\sum_i a_{ii} = c\,\tr \A .
\]
Conversely, \( c\,\tr \) is linear and \( c\,\tr(\A\B) = c\,\tr(\B\A) \) by @thm-trace-properties. So the linear functionals with \( \varphi(\A\B) = \varphi(\B\A) \) are exactly the multiples of the trace.
:::
