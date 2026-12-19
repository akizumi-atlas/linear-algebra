# Change of Basis and Similarity

The matrix \( \mtx{T}{\cB}{\cC} \) of a linear map depends on two choices of basis, and different choices can give very different matrices for the same map. This section answers two questions left open by that fact. How are two matrices of the same map related? And which properties of a matrix belong to the map itself, so that no choice of basis can change them? The answers are the change-of-basis formula, drawn as a commutative square, and the relation of similarity.

## Change-of-coordinates matrices

Recall the definition of the matrix of a map (@def-matrix-of-linear-map). If \( \cB = (\elem{v}_1, \dots, \elem{v}_n) \) is a basis of \( V \) and \( \cC \) is a basis of \( W \), then \( \mtx{T}{\cB}{\cC} \) is the matrix whose \( j \)-th column is \( \coord{T\elem{v}_j}{\cC} \), and it turns coordinates into coordinates: \( \coord{T\elem{v}}{\cC} = \mtx{T}{\cB}{\cC}\coord{\elem{v}}{\cB} \) (@thm-matrix-of-map-coordinates).

Recall the reflection from the previous section (@exm-matrix-of-reflection), which motivates this one. Let \( R \colon \nR^2 \to \nR^2 \) be the reflection across the line \( y = x \), so \( R(x, y) = (y, x) \). In the standard basis \( \cE = (\cvec{e}_1, \cvec{e}_2) \), we have \( R\cvec{e}_1 = \cvec{e}_2 \) and \( R\cvec{e}_2 = \cvec{e}_1 \), so
\[
\mtx{R}{\cE}{\cE} = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.
\]
Now use the basis \( \cB = ((1, 1), (1, -1)) \), one vector on the mirror line and one perpendicular to it. Then \( R(1, 1) = (1, 1) \) and \( R(1, -1) = (-1, 1) = -(1, -1) \), so
\[
\mtx{R}{\cB}{\cB} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}.
\]
The second matrix shows at a glance what \( R \) does: it keeps one direction and flips the other. The two matrices describe the same map, so there must be a rule converting one into the other. The first step is to convert the **coordinates** of a single vector.

Take \( \cvec{v} = (3, 1) \). Its standard coordinates are \( \coord{\cvec{v}}{\cE} = (3, 1) \). In the basis \( \cB \), we solve \( a(1, 1) + b(1, -1) = (3, 1) \), which gives \( a = 2 \), \( b = 1 \), so \( \coord{\cvec{v}}{\cB} = (2, 1) \). The same vector has two different coordinate columns, and we want a matrix that translates between them. Since the identity map \( \id_V \) sends every vector to itself, the matrix of \( \id_V \), with one basis on the input side and the other on the output side, should do exactly this job.

*A change-of-coordinates matrix is the matrix of "do nothing", read with one basis on the way in and another on the way out.*

::: {#def-change-of-coordinates-matrix}
[Change-of-coordinates matrix]

Let \( V \) be a finite-dimensional vector space over \( F \), and let \( \cB = (\elem{v}_1, \dots, \elem{v}_n) \) and \( \cC \) be **ordered** bases of \( V \). The **change-of-coordinates matrix from \( \cB \) to \( \cC \)** is the \( n \times n \) matrix
\[
\mtx{\id}{\cB}{\cC} \coloneqq \mtx{\id_V}{\cB}{\cC},
\]
the matrix of the identity map \( \id_V \colon V \to V \) with respect to the input basis \( \cB \) and the output basis \( \cC \). Its \( j \)-th column is \( \coord{\elem{v}_j}{\cC} \).
:::

In words: to build \( \mtx{\id}{\cB}{\cC} \), take the vectors of the **old** basis \( \cB \) one at a time, write each in the **new** basis \( \cC \), and put the coordinate columns side by side. The column description is @def-matrix-of-linear-map with \( T = \id_V \), since \( \id_V(\elem{v}_j) = \elem{v}_j \). Both bases must be bases of the **same** space \( V \), and both are ordered: reordering either one permutes the columns or the rows.

**Examples.**

- **Into the standard basis of \( F^n \).** If \( \cB = (\cvec{b}_1, \dots, \cvec{b}_n) \) is a basis of \( F^n \) and \( \cE \) is the standard basis, then \( \coord{\cvec{b}_j}{\cE} = \cvec{b}_j \). So \( \mtx{\id}{\cB}{\cE} \) is the matrix whose columns are the vectors of \( \cB \) themselves. For \( \cB = ((1, 1), (1, -1)) \) in \( \nR^2 \), \( \mtx{\id}{\cB}{\cE} = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \), and indeed \( \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} 2 \\ 1 \end{pmatrix} = \begin{pmatrix} 3 \\ 1 \end{pmatrix} \) turns \( \coord{\cvec{v}}{\cB} \) into \( \coord{\cvec{v}}{\cE} \) for \( \cvec{v} = (3, 1) \).
- **Out of the standard basis.** In the other direction, \( \mtx{\id}{\cE}{\cB} \) has columns \( \coord{\cvec{e}_1}{\cB} \) and \( \coord{\cvec{e}_2}{\cB} \). Solving \( a(1, 1) + b(1, -1) = (1, 0) \) gives \( a = b = \frac12 \), and solving for \( (0, 1) \) gives \( a = \frac12 \), \( b = -\frac12 \). So \( \mtx{\id}{\cE}{\cB} = \frac12 \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \). This is the inverse of the previous matrix, which the next theorem explains.
- **Polynomials.** In \( F[x]_{\le 2} \), let \( \cB = (1, x, x^2) \) and \( \cC = (1, x - 1, (x - 1)^2) \). Expanding \( (x - 1)^2 = 1 - 2x + x^2 \), the vectors of \( \cC \) have \( \cB \)-coordinates \( (1, 0, 0) \), \( (-1, 1, 0) \) and \( (1, -2, 1) \), so
  \[
  \mtx{\id}{\cC}{\cB} = \begin{pmatrix} 1 & -1 & 1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{pmatrix}.
  \]
- **Degenerate case.** If \( \cC = \cB \), then \( \coord{\elem{v}_j}{\cB} = \cvec{e}_j \), so \( \mtx{\id}{\cB}{\cB} = \I_n \). Changing nothing is recorded by the identity matrix, as it should be.

**Non-example by minimal change.** Replace the basis \( ((1, 1), (1, -1)) \) by the list \( \cL = ((1, 1), (2, 2)) \). We can still write the matrix with these vectors as columns, but \( \cL \) is not a basis, so "coordinates with respect to \( \cL \)" are not defined: \( (2, 2) = 2(1, 1) + 0(2, 2) = 0(1, 1) + 1(2, 2) \) has two coordinate columns, and \( (1, 0) \) has none. The clause that fails is "\( \cB \) is a basis", which @def-coordinates needs for coordinates to exist and be unique.

::: {.warning}
**Watch the direction.** The columns of \( \mtx{\id}{\cB}{\cC} \) are the **\( \cB \)-vectors written in \( \cC \)**, and the matrix turns \( \cB \)-coordinates into \( \cC \)-coordinates. Using it the other way gives nonsense. With \( \cB = ((1, 1), (1, -1)) \), the matrix \( \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} = \mtx{\id}{\cB}{\cE} \) applied to \( \coord{\cvec{v}}{\cE} = (3, 1) \) gives \( (4, 2) \), which is **not** \( \coord{\cvec{v}}{\cB} = (2, 1) \). A reliable test: the first column must be the first **input** basis vector written in the **output** basis. Here \( (1, 1) = 1 \cdot \cvec{e}_1 + 1 \cdot \cvec{e}_2 \), so the column \( (1, 1) \) belongs to \( \mtx{\id}{\cB}{\cE} \), which accepts \( \cB \)-coordinates.
:::

The examples suggest three facts: the matrix converts coordinates, converting twice multiplies the matrices, and converting back inverts the matrix. All three follow from results about matrices of maps, applied to the identity.

::: {#thm-change-of-coordinates}
[Change of Coordinates]

Let \( V \) be a vector space of dimension \( n \), and let \( \cB \), \( \cC \), \( \cD \) be bases of \( V \).

::: {.enumerate options="label=(\alph*)"}
1. For every \( \elem{v} \in V \), \( \coord{\elem{v}}{\cC} = \mtx{\id}{\cB}{\cC}\coord{\elem{v}}{\cB} \). Moreover, \( \mtx{\id}{\cB}{\cC} \) is the **only** matrix \( M \in M_n(F) \) with \( \coord{\elem{v}}{\cC} = M\coord{\elem{v}}{\cB} \) for every \( \elem{v} \in V \).
2. \( \mtx{\id}{\cB}{\cD} = \mtx{\id}{\cC}{\cD}\mtx{\id}{\cB}{\cC} \).
3. \( \mtx{\id}{\cB}{\cC} \) is invertible, and \( \big(\mtx{\id}{\cB}{\cC}\big)^{-1} = \mtx{\id}{\cC}{\cB} \).
:::
:::

::: {.proof}
(a) Apply @thm-matrix-of-map-coordinates, including its uniqueness clause, to \( \id_V \) with input basis \( \cB \) and output basis \( \cC \): since \( \id_V(\elem{v}) = \elem{v} \), it says \( \coord{\elem{v}}{\cC} = \mtx{\id}{\cB}{\cC}\coord{\elem{v}}{\cB} \) for every \( \elem{v} \), and that no other matrix has this property.

(b) Since \( \id_V = \id_V \circ \id_V \), @thm-matrix-of-composition, with \( \cB \) on the input, \( \cC \) in the middle and \( \cD \) on the output, gives \( \mtx{\id}{\cB}{\cD} = \mtx{\id}{\cC}{\cD}\mtx{\id}{\cB}{\cC} \).

(c) Taking \( \cD = \cB \) in (b) gives \( \mtx{\id}{\cC}{\cB}\mtx{\id}{\cB}{\cC} = \mtx{\id}{\cB}{\cB} = \I_n \), where the last equality holds because, writing \( \cB = (\elem{v}_1, \dots, \elem{v}_n) \), the \( j \)-th column of \( \mtx{\id}{\cB}{\cB} \) is \( \coord{\elem{v}_j}{\cB} = \cvec{e}_j \). Swapping the roles of \( \cB \) and \( \cC \) gives \( \mtx{\id}{\cB}{\cC}\mtx{\id}{\cC}{\cB} = \I_n \). By @def-invertible-matrix, \( \mtx{\id}{\cB}{\cC} \) is invertible with inverse \( \mtx{\id}{\cC}{\cB} \).
:::

So every change-of-coordinates matrix is invertible. The converse is also true, and it will matter when we compare matrices: every invertible matrix is a change-of-coordinates matrix, for a suitable new basis.

::: {#prp-invertible-matrix-change-of-basis}
[Invertible matrices are changes of basis]

Let \( \cB = (\elem{v}_1, \dots, \elem{v}_n) \) be a basis of \( V \), and let \( \P = (p_{ij}) \in M_n(F) \) be invertible. Put
\[
\elem{v}_j' \coloneqq p_{1j}\elem{v}_1 + p_{2j}\elem{v}_2 + \dots + p_{nj}\elem{v}_n \qquad (j = 1, \dots, n).
\]
Then \( \cB' = (\elem{v}_1', \dots, \elem{v}_n') \) is a basis of \( V \), and \( \mtx{\id}{\cB'}{\cB} = \P \).
:::

::: {.proof}
By @def-coordinates, \( \coord{\elem{v}_j'}{\cB} \) is the \( j \)-th column \( \cvec{p}_j \) of \( \P \). Let \( c_1, \dots, c_n \in F \) satisfy \( c_1\elem{v}_1' + \dots + c_n\elem{v}_n' = \elem{0} \). Taking \( \cB \)-coordinates and using @thm-coordinates-linear,
\[
c_1\cvec{p}_1 + \dots + c_n\cvec{p}_n = \coord{\elem{0}}{\cB} = \cvec{0},
\]
that is, \( \P\cvec{c} = \cvec{0} \) with \( \cvec{c} = (c_1, \dots, c_n) \), by @thm-matrix-times-vector-columns. Since \( \P \) is invertible, @thm-invertible-tfae ((a) \( \imp \) (b)) gives \( \cvec{c} = \cvec{0} \). So \( \cB' \) is linearly independent. It has length \( n = \dim V \), hence it is a basis by @thm-right-size-basis (a). Finally, the \( j \)-th column of \( \mtx{\id}{\cB'}{\cB} \) is \( \coord{\elem{v}_j'}{\cB} = \cvec{p}_j \), so \( \mtx{\id}{\cB'}{\cB} = \P \).
:::

::: {#exm-change-of-coordinates-polynomials}
[Coordinates around the point \( 1 \)]

In \( \nR[x]_{\le 2} \), let \( \cB = (1, x, x^2) \) and \( \cC = (1, x - 1, (x - 1)^2) \). Find \( \mtx{\id}{\cB}{\cC} \), and use it to write \( p = 2 + 3x + x^2 \) in powers of \( x - 1 \).
:::

::: {.solution}
From the examples above, \( \mtx{\id}{\cC}{\cB} = \begin{pmatrix} 1 & -1 & 1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{pmatrix} \). By @thm-change-of-coordinates (c), \( \mtx{\id}{\cB}{\cC} \) is its inverse. We can also read it off directly: \( 1 = 1 \), \( x = 1 + (x - 1) \), and \( x^2 = (1 + (x - 1))^2 = 1 + 2(x - 1) + (x - 1)^2 \). So
\[
\mtx{\id}{\cB}{\cC} = \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 1 \end{pmatrix},
\]
and multiplying the two matrices gives \( \I_3 \), as the theorem predicts. By @thm-change-of-coordinates (a),
\[
\coord{p}{\cC} = \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} 2 \\ 3 \\ 1 \end{pmatrix} = \begin{pmatrix} 6 \\ 5 \\ 1 \end{pmatrix}.
\]
Hence \( 2 + 3x + x^2 = 6 + 5(x - 1) + (x - 1)^2 \). Check at \( x = 1 \): both sides equal \( 6 \). The \( \cC \)-coordinates are \( p(1) \), \( p'(1) \) and \( p''(1)/2 \), the Taylor coefficients at \( 1 \).
:::

## Change of basis for linear maps

Now return to a linear map \( T \colon V \to W \) between finite-dimensional spaces. Suppose we know its matrix \( \mtx{T}{\cB}{\cC} \) and want the matrix \( \mtx{T}{\cB'}{\cC'} \) for new bases \( \cB' \) of \( V \) and \( \cC' \) of \( W \). The trick is to write \( T \) in a slightly more elaborate way that does nothing:
\[
T = \id_W \circ T \circ \id_V .
\]
Each factor can now carry its own pair of bases, and the matrix of the composite is the product of the matrices. The picture keeps track of which basis sits where.

\begin{center}
\begin{tikzpicture}[
    sp/.style={inner sep=5pt, font=\normalsize},
    arr/.style={->, thick, shorten >=3pt, shorten <=3pt},
    lab/.style={font=\small, align=center}]
  \node[sp] (VB) at (0, 2.6) {$V$ with $\cB$};
  \node[sp] (WC) at (6.4, 2.6) {$W$ with $\cC$};
  \node[sp] (VB2) at (0, 0) {$V$ with $\cB'$};
  \node[sp] (WC2) at (6.4, 0) {$W$ with $\cC'$};
  \draw[arr] (VB) -- node[above, lab] {$T$\\[1pt] $\mtx{T}{\cB}{\cC}$} (WC);
  \draw[arr] (VB2) -- node[below, lab] {$T$\\[1pt] $\mtx{T}{\cB'}{\cC'}$ (wanted)} (WC2);
  \draw[arr] (VB2) -- node[left, lab] {$\id_V$\\[1pt] $\mtx{\id}{\cB'}{\cB}$} (VB);
  \draw[arr] (WC) -- node[right, lab] {$\id_W$\\[1pt] $\mtx{\id}{\cC}{\cC'}$} (WC2);
\end{tikzpicture}
\end{center}

Going along the bottom edge applies \( T \). Going up, across the top and down applies \( \id_W \circ T \circ \id_V \), which is the same map. So the two routes must have the same matrix. Reading the long route, the step done **first** (up the left side) is written on the **right**.

::: {#thm-change-of-basis-maps}
[Change of Basis for Linear Maps]

Let \( V \) and \( W \) be finite-dimensional vector spaces over \( F \), let \( \cB, \cB' \) be bases of \( V \) and \( \cC, \cC' \) bases of \( W \), and let \( T \colon V \to W \) be linear. Then
\[
\mtx{T}{\cB'}{\cC'} = \mtx{\id}{\cC}{\cC'}\,\mtx{T}{\cB}{\cC}\,\mtx{\id}{\cB'}{\cB}.
\]
In particular, for an operator \( T \in \Lin{V} \) and bases \( \cB, \cB' \) of \( V \), with \( \P = \mtx{\id}{\cB'}{\cB} \),
\[
\mtx{T}{\cB'}{\cB'} = \P^{-1}\,\mtx{T}{\cB}{\cB}\,\P .
\]
:::

::: {.idea}
Nothing is computed: the formula is the change-of-basis square read along its long route. ① Write \( T = \id_W \circ T \circ \id_V \). ② Give the middle factor the bases whose matrix we know. ③ Apply the composition rule twice. Do not memorize the formula; redraw the square and read it off, right to left.
:::

::: {.proof}
Since \( T = \id_W \circ (T \circ \id_V) \), @thm-matrix-of-composition with bases \( \cB' \), \( \cC \), \( \cC' \) gives \( \mtx{T}{\cB'}{\cC'} = \mtx{\id}{\cC}{\cC'}\,\mtx{T \circ \id_V}{\cB'}{\cC} \). Applying @thm-matrix-of-composition again, with bases \( \cB' \), \( \cB \), \( \cC \), gives \( \mtx{T \circ \id_V}{\cB'}{\cC} = \mtx{T}{\cB}{\cC}\,\mtx{\id}{\cB'}{\cB} \). Combining the two equations proves the first formula.

For an operator, take \( W = V \), \( \cC = \cB \) and \( \cC' = \cB' \). The first formula becomes \( \mtx{T}{\cB'}{\cB'} = \mtx{\id}{\cB}{\cB'}\,\mtx{T}{\cB}{\cB}\,\P \), and \( \mtx{\id}{\cB}{\cB'} = \P^{-1} \) by @thm-change-of-coordinates (c). This proves the theorem.
:::

We will call this move **the change-of-basis square**: whenever a question involves the same map in two bases, draw the square, label the arrows with bases, and read the formula off the long route. It also explains the word "coordinates": a matrix is a map seen through a choice of coordinates, and the side arrows re-express those coordinates.

::: {#exm-reflection-diagonal-basis}
[The reflection in a mirror-adapted basis]

Let \( R(x, y) = (y, x) \) on \( \nR^2 \), and \( \cB = ((1, 1), (1, -1)) \). Compute \( \mtx{R}{\cB}{\cB} \) from \( \mtx{R}{\cE}{\cE} \) using @thm-change-of-basis-maps, and compare with the direct computation at the start of the section.
:::

::: {.solution}
Here \( \P = \mtx{\id}{\cB}{\cE} = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \), with inverse \( \P^{-1} = \mtx{\id}{\cE}{\cB} = \frac12 \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \), found in the examples after @def-change-of-coordinates-matrix. Then
\[
\begin{aligned}
\P^{-1}\mtx{R}{\cE}{\cE}\P
&= \frac12 \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \\
&= \frac12 \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}
= \frac12 \begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix}
= \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix},
\end{aligned}
\]
which agrees with the direct computation. The direct route was shorter here, because we chose \( \cB \) so that \( R \) acts simply on it. The formula earns its keep when the new matrix is not visible by inspection, or when we want to go back from the simple matrix to the standard one: \( \mtx{R}{\cE}{\cE} = \P\,\mtx{R}{\cB}{\cB}\,\P^{-1} \).
:::

The next example changes basis in a polynomial space, where "standard" does not mean "best".

::: {#exm-differentiation-rescaled-basis}
[Differentiation with a rescaled basis]

Let \( D \colon \nR[x]_{\le 2} \to \nR[x]_{\le 2} \) be differentiation, \( \cB = (1, x, x^2) \) and \( \cB' = (1, x, \tfrac12 x^2) \). Find \( \mtx{D}{\cB'}{\cB'} \).
:::

::: {.solution}
In \( \cB \), \( D(1) = 0 \), \( D(x) = 1 \) and \( D(x^2) = 2x \), so \( \A = \mtx{D}{\cB}{\cB} = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{pmatrix} \). The vectors of \( \cB' \) have \( \cB \)-coordinates \( \cvec{e}_1 \), \( \cvec{e}_2 \), \( \frac12\cvec{e}_3 \), so \( \P = \mtx{\id}{\cB'}{\cB} = \diag(1, 1, \tfrac12) \) and \( \P^{-1} = \diag(1, 1, 2) \). Multiplying a matrix on the left by a diagonal matrix scales its rows, and on the right scales its columns, so
\[
\P^{-1}\A\P = \begin{pmatrix} 0 & 1 \cdot 1 \cdot 1 & 0 \\ 0 & 0 & 1 \cdot 2 \cdot \tfrac12 \\ 0 & 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{pmatrix}.
\]
Directly: \( D(1) = 0 \), \( D(x) = 1 \), \( D(\tfrac12 x^2) = x \), so \( D \) shifts each vector of \( \cB' \) to the previous one, and the matrix has \( 1 \)'s just above the diagonal. The factor \( 2 \) has disappeared into the basis.
:::

::: {.check}
Let \( T \colon V \to W \), and suppose we change only the basis of \( W \), from \( \cC \) to \( \cC' \), keeping \( \cB \). Which of the two side matrices in @thm-change-of-basis-maps becomes the identity, and what is the formula?
:::

::: {.solution}
With \( \cB' = \cB \), the left side of the square is \( \mtx{\id}{\cB}{\cB} = \I_n \). The formula becomes \( \mtx{T}{\cB}{\cC'} = \mtx{\id}{\cC}{\cC'}\,\mtx{T}{\cB}{\cC} \): only a multiplication on the left. Changing the output basis acts on the rows; changing the input basis acts on the columns.
:::

## Similar matrices

For an operator, the two bases on the two sides of the square are the same, and the formula takes the special shape \( \P^{-1}\A\P \). Recall from @exm-similarity that we already gave this shape a name in Chapter 0 and checked that it defines an equivalence relation. We now record it as a definition, because it is exactly the relation "same operator, different basis".

*Two square matrices are similar when one is obtained from the other by a change of basis applied on both sides at once.*

::: {#def-similar-matrices}
[Similar matrices]

Let \( \A, \B \in M_n(F) \). We say \( \A \) is **similar** to \( \B \), written \( \A \sim \B \), if there **exists** an **invertible** matrix \( \P \in M_n(F) \) such that
\[
\B = \P^{-1}\A\P .
\]
:::

In words: the **same** \( \P \) appears on both sides, once inverted. By @exm-similarity, \( \sim \) is an equivalence relation, so we may say "\( \A \) and \( \B \) are similar" without worrying about the order. The matrix \( \P \) is not unique: for instance \( \A = \P^{-1}\A\P \) holds for every invertible \( \P \) that commutes with \( \A \), such as any non-zero multiple of \( \I_n \). Writing \( \B = \Q\A\Q^{-1} \) defines the same relation, with \( \Q = \P^{-1} \).

**Examples.**

- **The reflection.** \( \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \sim \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \), by @exm-reflection-diagonal-basis.
- **A triangular matrix.** \( \begin{pmatrix} 1 & 2 \\ 0 & 3 \end{pmatrix} \sim \diag(1, 3) \), as computed in @exm-similarity with \( \P = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \).
- **Reordering a basis.** \( \diag(1, 2) \sim \diag(2, 1) \): with \( \P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} = \P^{-1} \), we get \( \P^{-1}\diag(1, 2)\P = \diag(2, 1) \). This is the operator with matrix \( \diag(1, 2) \) in \( (\elem{v}_1, \elem{v}_2) \), read in the reordered basis \( (\elem{v}_2, \elem{v}_1) \).
- **Degenerate case: scalar matrices.** For \( c \in F \), \( \P^{-1}(c\I_n)\P = c\P^{-1}\P = c\I_n \) for every invertible \( \P \). So \( c\I_n \) is similar only to itself. In particular \( \I_n \) and the zero matrix are alone in their classes: the identity operator looks like \( \I_n \) in **every** basis.

**Non-example by minimal change.** Allow two different invertible matrices, \( \B = \Q\A\P \). With \( \A = \I_2 \), \( \Q = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \) and \( \P = \I_2 \), we get \( \B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \ne \I_2 \). So \( \B = \Q\A\P \) holds, but \( \B \) is not similar to \( \I_2 \), which is similar only to itself. The clause that failed is "the **same** \( \P \) on both sides, once inverted". The relaxed relation is also useful; it is the subject of the next section.

The definition was designed to capture one idea, and the next theorem says it captures exactly that idea.

::: {#thm-similar-iff-same-operator}
[Similar Matrices Represent the Same Operator]

Let \( \A, \B \in M_n(F) \).

::: {.enumerate options="label=(\alph*)"}
1. If \( V \) is a vector space of dimension \( n \), \( T \in \Lin{V} \), and \( \cB, \cC \) are bases of \( V \), then \( \mtx{T}{\cB}{\cB} \sim \mtx{T}{\cC}{\cC} \).
2. Conversely, suppose \( \A \sim \B \). Let \( V \) be any vector space of dimension \( n \) with a basis \( \cB \), and let \( T \in \Lin{V} \) be an operator with \( \mtx{T}{\cB}{\cB} = \A \). Then there is a basis \( \cC \) of \( V \) with \( \mtx{T}{\cC}{\cC} = \B \).
3. Such an operator \( T \) in (b) always exists. In particular, \( \A \sim \B \) if and only if \( \A \) and \( \B \) are the matrices of the operator \( \cvec{x} \mapsto \A\cvec{x} \) on \( F^n \) in the standard basis and in some basis of \( F^n \), respectively.
:::
:::

::: {.proof}
(a) By @thm-change-of-basis-maps, \( \mtx{T}{\cC}{\cC} = \P^{-1}\mtx{T}{\cB}{\cB}\P \) with \( \P = \mtx{\id}{\cC}{\cB} \), which is invertible by @thm-change-of-coordinates (c).

(b) Suppose \( \B = \P^{-1}\A\P \) with \( \P \) invertible. By @prp-invertible-matrix-change-of-basis, there is a basis \( \cC \) of \( V \) with \( \mtx{\id}{\cC}{\cB} = \P \). By @thm-change-of-basis-maps, \( \mtx{T}{\cC}{\cC} = \P^{-1}\mtx{T}{\cB}{\cB}\P = \P^{-1}\A\P = \B \).

(c) Write \( \cB = (\elem{v}_1, \dots, \elem{v}_n) \). By @thm-linear-transform-basis, there is a linear map \( T \colon V \to V \) with \( T\elem{v}_j = a_{1j}\elem{v}_1 + \dots + a_{nj}\elem{v}_n \) for each \( j \). The \( j \)-th column of \( \mtx{T}{\cB}{\cB} \) is \( \coord{T\elem{v}_j}{\cB} \), which is the \( j \)-th column of \( \A \); so \( \mtx{T}{\cB}{\cB} = \A \). For \( V = F^n \) with the standard basis \( \cE \), the operator \( \cvec{x} \mapsto \A\cvec{x} \) works, since \( \A\cvec{e}_j \) is the \( j \)-th column of \( \A \) (@thm-matrix-times-vector-columns). The last statement now follows from (a) and (b).
:::

This is the promise of Chapter 0 kept: similar matrices describe the same operator in two coordinate systems. So a question of the form "are \( \A \) and \( \B \) similar?" is really the question "is there a basis in which the operator \( \cvec{x} \mapsto \A\cvec{x} \) has matrix \( \B \)?". Deciding it is one of the central problems of the book, and it will take until Chapter 10 to answer it in general.

## Similarity invariants

If a quantity computed from a matrix does not change under \( \A \mapsto \P^{-1}\A\P \), then it is really a property of the operator, and we call it a **similarity invariant**. Invariants are the cheap way to prove that two matrices are **not** similar: find one invariant on which they differ. The trace is the first example, and it is the reason the trace will make sense for operators in this chapter's last section.

::: {#thm-trace-similarity-invariant}
[Trace Is a Similarity Invariant]

If \( \A, \B \in M_n(F) \) are similar, then \( \tr \A = \tr \B \).
:::

::: {.proof}
Let \( \B = \P^{-1}\A\P \) with \( \P \) invertible. By @thm-trace-properties (3), applied to the matrices \( \P^{-1} \) and \( \A\P \),
\[
\tr \B = \tr\big(\P^{-1}(\A\P)\big) = \tr\big((\A\P)\P^{-1}\big) = \tr\big(\A(\P\P^{-1})\big) = \tr \A,
\]
where the third equality is associativity of matrix multiplication. This proves the theorem.
:::

The proof never used that \( \B \) is "similar" in any geometric sense, only that the trace ignores the order of two factors. Several other quantities survive a change of basis, for simpler reasons.

::: {#prp-similarity-invariants}
[More similarity invariants]

Let \( \A, \B \in M_n(F) \) with \( \B = \P^{-1}\A\P \) for an invertible \( \P \).

::: {.enumerate options="label=(\alph*)"}
1. \( \rank \A = \rank \B \).
2. \( \A \) is invertible if and only if \( \B \) is invertible.
3. For every polynomial \( p \in F[x] \), \( p(\B) = \P^{-1}p(\A)\P \). In particular, \( p(\A) = \O \) if and only if \( p(\B) = \O \); for example, \( \A^2 = \O \) if and only if \( \B^2 = \O \).
:::
:::

::: {.proof}
(a) By @thm-rank-product-inequality, multiplying by invertible matrices on either side does not change the rank, so \( \rank(\P^{-1}\A\P) = \rank(\A\P) = \rank \A \).

(b) If \( \A \) is invertible, then \( \B = \P^{-1}\A\P \) is a product of invertible matrices, hence invertible by @thm-inverse-matrix-properties (part 3). Since \( \A = \P\B\P^{-1} = (\P^{-1})^{-1}\B \P^{-1} \), the same argument with the roles swapped gives the converse.

(c) First, \( \B^k = \P^{-1}\A^k\P \) for every \( k \ge 0 \), by induction on \( k \): for \( k = 0 \) both sides are \( \I_n \), and if it holds for \( k \), then \( \B^{k+1} = \B^k\B = (\P^{-1}\A^k\P)(\P^{-1}\A\P) = \P^{-1}\A^k(\P\P^{-1})\A\P = \P^{-1}\A^{k+1}\P \). Now let \( p = c_0 + c_1x + \dots + c_dx^d \). By @def-polynomial-of-matrix and the distributive and scalar laws of @thm-matrix-multiplication-properties,
\[
p(\B) = \sum_{k=0}^{d} c_k\B^k = \sum_{k=0}^{d} c_k\P^{-1}\A^k\P = \P^{-1}\Big(\sum_{k=0}^{d} c_k\A^k\Big)\P = \P^{-1}p(\A)\P .
\]
If \( p(\A) = \O \), then \( p(\B) = \P^{-1}\O\P = \O \). Conversely, \( \A = \P\B\P^{-1} \) is of the same form with \( \P^{-1} \) in place of \( \P \), so \( p(\B) = \O \) implies \( p(\A) = \O \).
:::

For example, \( \begin{pmatrix} 1 & 2 \\ 0 & 3 \end{pmatrix} \) and \( \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix} \) are **not** similar, because their traces are \( 4 \) and \( 3 \). And \( \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \) is not similar to the zero matrix, because their ranks are \( 1 \) and \( 0 \) (or because the zero matrix is similar only to itself).

It is tempting to turn this around and decide similarity by comparing a list of invariants. That fails.

::: {.warning}
**Shared invariants do not imply similarity.** Let \( \J = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \). Then \( \I_2 \) and \( \J \) have the same trace \( 2 \), the same rank \( 2 \), both are invertible, and both satisfy \( (\X - \I_2)^2 = \O \). But they are **not** similar: for every invertible \( \P \), \( \P^{-1}\I_2\P = \I_2 \ne \J \). A sharper invariant does separate them: combining (a) and (c) of @prp-similarity-invariants, similar matrices \( \A \) and \( \B \) have \( \rank p(\A) = \rank p(\B) \) for every polynomial \( p \), and \( \rank(\I_2 - \I_2) = 0 \) while \( \rank(\J - \I_2) = 1 \). Which invariants suffice in general is the question Chapter 10 answers.
:::

::: {.check}
Are \( \diag(2, 5) \) and \( \diag(5, 2) \) similar? Are \( \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} \) and \( \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix} \) similar?
:::

::: {.solution}
The first pair is similar: with \( \P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \), which is its own inverse, \( \P^{-1}\diag(2, 5)\P = \diag(5, 2) \). The second pair is not: \( 2\I_2 \) is a scalar matrix, so it is similar only to itself, although both matrices have trace \( 4 \) and rank \( 2 \).
:::

## A basis adapted to the operator

The reflection became diagonal once we chose one basis vector the map keeps and one it flips. The same idea works whenever a map is simple on two complementary pieces of the space. For a map of rank \( 1 \) on \( \nR^2 \), the natural pieces are the image and the kernel, provided they are two different lines. (They need not be: for \( \cvec{x} \mapsto \N\cvec{x} \) with \( \N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \), both are \( \Span(\cvec{e}_1) \), and @exr-change-of-basis-c3 shows what to do instead.)

::: {#exm-projection-adapted-basis}
[Making a matrix diagonal with a well-chosen basis]

Let \( T \colon \nR^2 \to \nR^2 \), \( T(x, y) = (2x - y,\ 2x - y) \). Find a basis \( \cB \) of \( \nR^2 \) such that \( \mtx{T}{\cB}{\cB} \) is diagonal, and check the answer with @thm-change-of-basis-maps.
:::

::: {.solution}
In the standard basis \( \A = \mtx{T}{\cE}{\cE} = \begin{pmatrix} 2 & -1 \\ 2 & -1 \end{pmatrix} \).

Both entries of \( T(x, y) \) are equal, so \( \im T \subseteq \Span((1, 1)) \), and \( T(1, 1) = (1, 1) \) shows \( \im T = \Span((1, 1)) \). The kernel is \( \{ (x, y) : y = 2x \} = \Span((1, 2)) \). So \( T \) fixes \( (1, 1) \) and kills \( (1, 2) \). These two vectors are not multiples of each other, so \( \cB = ((1, 1), (1, 2)) \) is independent, and it is a basis of \( \nR^2 \) by @thm-right-size-basis. Since \( T(1, 1) = 1 \cdot (1, 1) + 0 \cdot (1, 2) \) and \( T(1, 2) = \cvec{0} \),
\[
\mtx{T}{\cB}{\cB} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}.
\]
Check: \( \P = \mtx{\id}{\cB}{\cE} = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} \) has \( ad - bc = 1 \), so \( \P^{-1} = \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix} \) by @thm-two-by-two-inverse. Then
\[
\P^{-1}\A\P = \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix} \begin{pmatrix} 2 & -1 \\ 2 & -1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} = \begin{pmatrix} 2 & -1 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}.
\]
As @thm-trace-similarity-invariant and @prp-similarity-invariants require, \( \tr \A = 1 \) and \( \rank \A = 1 \) match the diagonal matrix. Its form also explains a property of \( \A \) that is not obvious from its entries: \( \diag(1, 0)^2 = \diag(1, 0) \), so \( \A^2 = \A \) by @prp-similarity-invariants (c) applied to \( p = x^2 - x \).
:::

The basis in this example consisted of vectors that \( T \) sends to multiples of themselves. Chapter 9 turns this into a method: such vectors are called eigenvectors, and an operator has a diagonal matrix exactly when there is a basis of them. Operators with \( T^2 = T \), like this one, are the projections of the last section of this chapter.

## Exercises

### A. Check your understanding

::: {#exr-change-of-basis-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. Define the change-of-coordinates matrix \( \mtx{\id}{\cB}{\cC} \), and say what its columns are.
2. State the change-of-basis formula for an operator \( T \in \Lin{V} \) and bases \( \cB, \cB' \), saying exactly which matrix \( \P \) is.
3. True or false: \( \mtx{\id}{\cB}{\cC} = \mtx{\id}{\cC}{\cB} \) for all bases \( \cB, \cC \) of \( V \). Justify your answer.
4. True or false: if \( \A \sim \B \), then \( \tr \A = \tr \B \) and \( \rank \A = \rank \B \). Justify your answer.
5. True or false: if \( \tr \A = \tr \B \) and \( \rank \A = \rank \B \), then \( \A \sim \B \). Justify your answer.
6. Describe the method for recovering the change-of-basis formula without memorizing it.
:::
:::

::: {.solution}
(a) For bases \( \cB = (\elem{v}_1, \dots, \elem{v}_n) \) and \( \cC \) of \( V \), \( \mtx{\id}{\cB}{\cC} \) is the matrix of \( \id_V \) with input basis \( \cB \) and output basis \( \cC \) (@def-change-of-coordinates-matrix). Its \( j \)-th column is \( \coord{\elem{v}_j}{\cC} \).

(b) \( \mtx{T}{\cB'}{\cB'} = \P^{-1}\mtx{T}{\cB}{\cB}\P \) with \( \P = \mtx{\id}{\cB'}{\cB} \), whose columns are the \( \cB \)-coordinates of the vectors of \( \cB' \) (@thm-change-of-basis-maps).

(c) False. By @thm-change-of-coordinates (c) the two matrices are inverse to each other, and an invertible matrix usually differs from its inverse: for \( \cB = ((1, 1), (1, -1)) \) and the standard basis \( \cE \) of \( \nR^2 \), \( \mtx{\id}{\cB}{\cE} = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \) but \( \mtx{\id}{\cE}{\cB} = \frac12\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \).

(d) True, by @thm-trace-similarity-invariant and @prp-similarity-invariants (a).

(e) False. \( \I_2 \) and \( \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \) both have trace \( 2 \) and rank \( 2 \), but \( \I_2 \) is similar only to itself.

(f) Draw the change-of-basis square: \( T \) along the top and bottom with the old and new bases, identity maps up the left side and down the right side. Since \( T = \id_W \circ T \circ \id_V \), the matrix of the bottom arrow is the product of the matrices along the long route, with the first step on the right.
:::

### B. Practice

::: {#exr-change-of-basis-b1}
[B1: Change-of-coordinates matrices]

::: {.enumerate options="label=(\alph*)"}
1. In \( \nR^2 \), let \( \cB = ((1, 2), (3, 5)) \) and \( \cC = ((1, 1), (1, 2)) \). Find \( \mtx{\id}{\cB}{\cC} \). If \( \coord{\cvec{v}}{\cB} = (1, -1) \), find \( \coord{\cvec{v}}{\cC} \), and check your answer by computing \( \cvec{v} \) both ways.
2. In \( \nR[x]_{\le 2} \), let \( \cB = (1, x, x^2) \) and \( \cC = (1, 1 + x, 1 + x + x^2) \). Find \( \mtx{\id}{\cC}{\cB} \) and \( \mtx{\id}{\cB}{\cC} \). Hence find the \( \cC \)-coordinates of \( 3 - x + 2x^2 \).
:::
:::

::: {.solution}
(a) The columns are the \( \cC \)-coordinates of \( (1, 2) \) and \( (3, 5) \). Solving \( a(1, 1) + b(1, 2) = (1, 2) \) gives \( a + b = 1 \), \( a + 2b = 2 \), so \( b = 1 \), \( a = 0 \). Solving \( a(1, 1) + b(1, 2) = (3, 5) \) gives \( b = 2 \), \( a = 1 \). Hence
\[
\mtx{\id}{\cB}{\cC} = \begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix}, \qquad \coord{\cvec{v}}{\cC} = \begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix}\begin{pmatrix} 1 \\ -1 \end{pmatrix} = \begin{pmatrix} -1 \\ -1 \end{pmatrix}
\]
by @thm-change-of-coordinates (a). Check: from \( \cB \), \( \cvec{v} = (1, 2) - (3, 5) = (-2, -3) \); from \( \cC \), \( \cvec{v} = -(1, 1) - (1, 2) = (-2, -3) \).

(b) The vectors of \( \cC \) have \( \cB \)-coordinates \( (1, 0, 0) \), \( (1, 1, 0) \), \( (1, 1, 1) \), so \( \mtx{\id}{\cC}{\cB} = \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix} \). For the other direction, write the vectors of \( \cB \) in \( \cC \): \( 1 = 1 \), \( x = (1 + x) - 1 \), \( x^2 = (1 + x + x^2) - (1 + x) \). So
\[
\mtx{\id}{\cB}{\cC} = \begin{pmatrix} 1 & -1 & 0 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{pmatrix},
\]
and multiplying the two matrices gives \( \I_3 \), as @thm-change-of-coordinates (c) requires. Hence
\[
\coord{3 - x + 2x^2}{\cC} = \begin{pmatrix} 1 & -1 & 0 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{pmatrix}\begin{pmatrix} 3 \\ -1 \\ 2 \end{pmatrix} = \begin{pmatrix} 4 \\ -3 \\ 2 \end{pmatrix}.
\]
Check: \( 4 - 3(1 + x) + 2(1 + x + x^2) = 3 - x + 2x^2 \).
:::

::: {#exr-change-of-basis-b2}
[B2: A matrix in a new basis, two ways]

Let \( T \colon \nR^2 \to \nR^2 \), \( T(x, y) = (4x - 2y,\ x + y) \), and \( \cB = ((1, 1), (2, 1)) \).

::: {.enumerate options="label=(\alph*)"}
1. Compute \( \mtx{T}{\cB}{\cB} \) directly from @def-matrix-of-linear-map.
2. Compute it again with @thm-change-of-basis-maps, starting from the standard matrix.
:::
:::

::: {.solution}
(a) \( T(1, 1) = (2, 2) = 2(1, 1) + 0(2, 1) \) and \( T(2, 1) = (6, 3) = 0(1, 1) + 3(2, 1) \). Hence \( \mtx{T}{\cB}{\cB} = \diag(2, 3) \).

(b) \( \A = \mtx{T}{\cE}{\cE} = \begin{pmatrix} 4 & -2 \\ 1 & 1 \end{pmatrix} \) and \( \P = \mtx{\id}{\cB}{\cE} = \begin{pmatrix} 1 & 2 \\ 1 & 1 \end{pmatrix} \). Here \( ad - bc = -1 \), so by @thm-two-by-two-inverse \( \P^{-1} = \begin{pmatrix} -1 & 2 \\ 1 & -1 \end{pmatrix} \). Then
\[
\P^{-1}\A\P = \begin{pmatrix} -1 & 2 \\ 1 & -1 \end{pmatrix}\begin{pmatrix} 4 & -2 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 2 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} -2 & 4 \\ 3 & -3 \end{pmatrix}\begin{pmatrix} 1 & 2 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix},
\]
in agreement with (a).
:::

::: {#exr-change-of-basis-b3}
[B3: Similar or not?]

Determine which of the following pairs of real matrices are similar. Justify your answer, either with an invariant or with an explicit invertible \( \P \).

::: {.enumerate options="label=(\alph*)"}
1. \( \begin{pmatrix} 1 & 2 \\ 0 & 3 \end{pmatrix} \) and \( \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix} \).
2. \( \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \) and \( \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix} \).
3. \( \begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix} \) and \( \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix} \).
4. \( \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} \) and \( \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix} \).
5. \( \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} \) and \( \begin{pmatrix} 2 & 0 \\ 0 & 0 \end{pmatrix} \).
:::
:::

::: {.solution}
(a) Not similar: the traces are \( 4 \) and \( 3 \), contradicting @thm-trace-similarity-invariant.

(b) Not similar: the ranks are \( 1 \) and \( 0 \), contradicting @prp-similarity-invariants (a).

(c) Similar. Let \( \A \) be the first matrix. We look for a basis in which \( \cvec{x} \mapsto \A\cvec{x} \) is diagonal: \( \A\cvec{e}_1 = \cvec{e}_1 \), and \( \A(1, 1) = (2, 2) = 2(1, 1) \). With \( \P = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \), \( \P^{-1} = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} \) and
\[
\P^{-1}\A\P = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & -1 \\ 0 & 2 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}.
\]

(d) Not similar: \( 2\I_2 \) is a scalar matrix, so \( \P^{-1}(2\I_2)\P = 2\I_2 \) for every invertible \( \P \), and the second matrix is not \( 2\I_2 \). The traces and ranks agree, so invariants alone would not have decided this.

(e) Similar. Let \( \A \) be the first matrix. \( \A(1, 1) = (2, 2) \) and \( \A(1, -1) = (0, 0) \). With \( \P = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \) and \( \P^{-1} = \frac12\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \),
\[
\P^{-1}\A\P = \frac12\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}\begin{pmatrix} 2 & 0 \\ 2 & 0 \end{pmatrix} = \frac12\begin{pmatrix} 4 & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 2 & 0 \\ 0 & 0 \end{pmatrix},
\]
where \( \A\P = \begin{pmatrix} 2 & 0 \\ 2 & 0 \end{pmatrix} \) has columns \( \A(1, 1) \) and \( \A(1, -1) \).
:::

### C. Going deeper

::: {#exr-change-of-basis-c1}
[C1: Matrices similar only to themselves]

Let \( n \ge 1 \) and \( \A \in M_n(F) \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( \A \) is similar only to itself if and only if \( \A = c\I_n \) for some \( c \in F \).
2. Show that \( \N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \) and \( \N\tp = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} \) are similar, and explain the answer in terms of the operator \( \cvec{x} \mapsto \N\cvec{x} \) and a reordered basis.
:::

*Hint: for (a), use the invertible matrices \( \I_n + \E_{ij} \) with \( i \ne j \).*
:::

::: {.solution}
(a) \( (\impby) \) If \( \A = c\I_n \), then \( \P^{-1}\A\P = c\P^{-1}\P = c\I_n = \A \) for every invertible \( \P \), so the only matrix similar to \( \A \) is \( \A \).

\( (\imp) \) Suppose \( \P^{-1}\A\P = \A \) for every invertible \( \P \), that is, \( \A\P = \P\A \). If \( n = 1 \), \( \A = (a_{11}) = a_{11}\I_1 \). Let \( n \ge 2 \), and fix \( i \ne j \). The matrix \( \I_n + \E_{ij} \) is invertible, with inverse \( \I_n - \E_{ij} \), since \( \E_{ij}\E_{ij} = \O \) for \( i \ne j \). So \( \A(\I_n + \E_{ij}) = (\I_n + \E_{ij})\A \), which gives \( \A\E_{ij} = \E_{ij}\A \). Compare the entries in position \( (k, l) \): by @def-matrix-multiplication,
\[
(\A\E_{ij})_{kl} = \begin{cases} a_{ki} & l = j \\ 0 & l \ne j \end{cases}, \qquad (\E_{ij}\A)_{kl} = \begin{cases} a_{jl} & k = i \\ 0 & k \ne i. \end{cases}
\]
Taking \( l = j \) and \( k \ne i \) gives \( a_{ki} = 0 \). Taking \( k = i \) and \( l = j \) gives \( a_{ii} = a_{jj} \). Since \( i \ne j \) were arbitrary (and every index \( i \) has some \( j \ne i \) because \( n \ge 2 \)), all off-diagonal entries of \( \A \) vanish and all diagonal entries are equal to \( c = a_{11} \). Hence \( \A = c\I_n \).

(b) Let \( \P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \), so \( \P^{-1} = \P \). Then \( \N\P = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \) and \( \P^{-1}\N\P = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} = \N\tp \). In terms of operators: \( T\cvec{x} = \N\cvec{x} \) has \( T\cvec{e}_1 = \cvec{0} \) and \( T\cvec{e}_2 = \cvec{e}_1 \). In the reordered basis \( \cB = (\cvec{e}_2, \cvec{e}_1) \), the first basis vector goes to the second and the second goes to \( \cvec{0} \), so \( \mtx{T}{\cB}{\cB} = \N\tp \). The same operator has both matrices, as @thm-similar-iff-same-operator predicts.
:::

::: {#exr-change-of-basis-c2}
[C2: \( \A\B \) and \( \B\A \)]

Let \( \A, \B \in M_n(F) \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that if \( \A \) is invertible, then \( \A\B \sim \B\A \).
2. Show that (a) fails without the invertibility hypothesis, even though \( \tr(\A\B) = \tr(\B\A) \) always holds.
:::
:::

::: {.solution}
(a) Since \( \A \) is invertible, \( \A^{-1}(\A\B)\A = (\A^{-1}\A)(\B\A) = \B\A \) by associativity. With \( \P = \A \) this is \( \B\A = \P^{-1}(\A\B)\P \), so \( \A\B \sim \B\A \).

(b) Take \( \A = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \) and \( \B = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \). Then \( \A\B = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \), of rank \( 1 \), and \( \B\A = \O \), of rank \( 0 \). By @prp-similarity-invariants (a), \( \A\B \not\sim \B\A \). Both traces are \( 0 \), in agreement with @thm-trace-properties; the trace simply cannot detect the difference.
:::

::: {#exr-change-of-basis-c3}
[C3: Every non-zero \( 2 \times 2 \) matrix with square zero]

Let \( \N \in M_2(F) \) with \( \N \ne \O \) and \( \N^2 = \O \), and let \( T \colon F^2 \to F^2 \), \( T\cvec{x} = \N\cvec{x} \).

::: {.enumerate options="label=(\alph*)"}
1. Explain why there is \( \cvec{v} \in F^2 \) with \( \N\cvec{v} \ne \cvec{0} \), and show that \( \cB = (\N\cvec{v}, \cvec{v}) \) is a basis of \( F^2 \).
2. Compute \( \mtx{T}{\cB}{\cB} \), and deduce that \( \N \sim \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \).
3. Hence show that \( \begin{pmatrix} 2 & -4 \\ 1 & -2 \end{pmatrix} \sim \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \) in \( M_2(\nR) \), with an explicit \( \P \).
:::
:::

::: {.solution}
(a) Since \( \N \ne \O \), some column \( \N\cvec{e}_j \) is non-zero (@thm-matrix-times-vector-columns); take \( \cvec{v} = \cvec{e}_j \). Let \( a\N\cvec{v} + b\cvec{v} = \cvec{0} \). Multiplying by \( \N \) and using \( \N^2 = \O \) gives \( b\N\cvec{v} = \cvec{0} \), so \( b = 0 \) because \( \N\cvec{v} \ne \cvec{0} \) (@thm-zero-product). Then \( a\N\cvec{v} = \cvec{0} \) forces \( a = 0 \) for the same reason. So \( \cB \) is linearly independent of length \( 2 = \dim F^2 \), hence a basis by @thm-right-size-basis.

(b) \( T(\N\cvec{v}) = \N^2\cvec{v} = \cvec{0} \) and \( T\cvec{v} = \N\cvec{v} = 1 \cdot \N\cvec{v} + 0 \cdot \cvec{v} \). The columns of \( \mtx{T}{\cB}{\cB} \) are therefore \( (0, 0) \) and \( (1, 0) \), so \( \mtx{T}{\cB}{\cB} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \). Also \( \mtx{T}{\cE}{\cE} = \N \). By @thm-similar-iff-same-operator (a), \( \N \sim \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \).

(c) Let \( \N = \begin{pmatrix} 2 & -4 \\ 1 & -2 \end{pmatrix} \). Then \( \N^2 = \begin{pmatrix} 4 - 4 & -8 + 8 \\ 2 - 2 & -4 + 4 \end{pmatrix} = \O \) and \( \N \ne \O \). Take \( \cvec{v} = \cvec{e}_1 \), so \( \N\cvec{v} = (2, 1) \), and \( \cB = ((2, 1), (1, 0)) \). By @thm-change-of-basis-maps, \( \P = \mtx{\id}{\cB}{\cE} = \begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix} \) satisfies \( \P^{-1}\N\P = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \). Check: \( \P^{-1} = \begin{pmatrix} 0 & 1 \\ 1 & -2 \end{pmatrix} \) by @thm-two-by-two-inverse (here \( ad - bc = -1 \)), \( \N\P = \begin{pmatrix} 0 & 2 \\ 0 & 1 \end{pmatrix} \), and \( \P^{-1}\N\P = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \).
:::
