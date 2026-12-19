# Convex Functions

The chapter so far has studied convex **sets**. Convex **functions** have been in the book for longer, as the first subsection recalls, and every finite support function of §04 is one too. This section defines the notion, ties it to convex sets through the epigraph, and proves its basic theorems: Jensen's inequality, the convexity of a supremum of affine functions, which pays a promise of Chapter 17 §06, a second-derivative test, and continuity. §11 then spends them on three classical inequalities.

**Throughout, the field is \( \nR \).** \( V \) is a real vector space, and a set \( C \subseteq V \) called convex is convex in the sense of @def-convex-set. From the second-derivative test onward we work in \( \nR^n \), with the standard inner product and its norm \( \norm{\cdot} = \norm{\cdot}_2 \). A function \( g \) on an interval of \( \nR \) is **increasing** when \( s \le t \) implies \( g(s) \le g(t) \), as in Chapter 17 §11, and **strictly increasing** when \( s < t \) implies \( g(s) < g(t) \).

## Convex functions and their epigraphs

Look again at three inequalities the book has already proved. For a norm, (N2) and (N3) of @def-norm give \( \norm{t\elem{x} + (1-t)\elem{y}} \le t\norm{\elem{x}} + (1-t)\norm{\elem{y}} \) for \( 0 \le t \le 1 \). For the top partial sum \( s_k(\A) = \sum_{i \le k}\lambda_i(\A) \) of a Hermitian matrix, Chapter 17 §06 derived \( s_k(t\A + (1-t)\B) \le ts_k(\A) + (1-t)s_k(\B) \) from @cor-ky-fan-subadditive. And the case \( n = 1 \) of operator convexity in @def-operator-monotone (b) reads \( f(t a + (1-t)b) \le tf(a) + (1-t)f(b) \) for numbers \( a, b \). It is the same inequality three times, and it deserves a name.

*A function is convex when, on every segment of its domain, its graph lies on or below the chord.*

::: {#def-convex-function}
[Convex Function]

Let \( C \) be a **non-empty convex** subset of a real vector space \( V \), and let \( f \colon C \to \nR \). Then \( f \) is **convex** if
\[
f\bigl(t\elem{x} + (1-t)\elem{y}\bigr) \ \le\ tf(\elem{x}) + (1-t)f(\elem{y})
\]
for **all** \( \elem{x}, \elem{y} \in C \) and **all** real \( t \) with \( 0 \le t \le 1 \). It is **strictly convex** if the inequality is **strict** whenever \( \elem{x} \ne \elem{y} \) and \( 0 < t < 1 \). It is **concave**, or **strictly concave**, if \( -f \) is convex, or strictly convex.

The **epigraph** of \( f \) is the subset of the real vector space \( V \times \nR \), with componentwise operations,
\[
\operatorname{epi} f = \{ (\elem{x}, s) \in V \times \nR : \elem{x} \in C,\ s \ge f(\elem{x}) \} .
\]
:::

In words: take any two points \( \elem{x} \) and \( \elem{y} \) of the domain and any point \( t\elem{x} + (1-t)\elem{y} \) between them. The left side is the value of \( f \) there. The right side is the value, at the same place, of the straight line through \( (\elem{x}, f(\elem{x})) \) and \( (\elem{y}, f(\elem{y})) \). So the condition says the chord is never below the graph. Strict convexity forbids the graph to touch the chord anywhere strictly between two distinct points. The epigraph is everything on or above the graph.

**The domain must be convex, and this is the only thing to check.** The point \( t\elem{x} + (1-t)\elem{y} \) must lie in \( C \), or \( f \) is not defined there. That is exactly what @def-convex-set guarantees.

\begin{center}
\begin{tikzpicture}[scale=0.95]
  \fill[gray!20] (-2.2,3.2) -- plot[smooth] coordinates
    {(-2.2,1.694) (-1.7,1.0115) (-1.2,0.504) (-0.7,0.1715) (-0.2,0.014)
     (0.3,0.0315) (0.8,0.224) (1.3,0.5915) (1.8,1.134) (2.3,1.8515) (2.8,2.744)}
    -- (2.8,3.2) -- cycle;
  \draw[->] (-2.6,0) -- (3.3,0);
  \draw[very thick] plot[smooth] coordinates
    {(-2.2,1.694) (-1.7,1.0115) (-1.2,0.504) (-0.7,0.1715) (-0.2,0.014)
     (0.3,0.0315) (0.8,0.224) (1.3,0.5915) (1.8,1.134) (2.3,1.8515) (2.8,2.744)};
  \draw[thick, dashed] (-1.5,0.7875) -- (2.5,2.1875);
  \node[circle, fill, inner sep=1.3pt] at (-1.5,0.7875) {};
  \node[circle, fill, inner sep=1.3pt] at (2.5,2.1875) {};
  \node[left] at (-1.55,0.95) {$(x, f(x))$};
  \node[right] at (2.55,2.1) {$(y, f(y))$};
  \node at (0.2,2.6) {$\operatorname{epi} f$};
\end{tikzpicture}
\end{center}

The picture shows \( f(x) = 0.35x^2 \) on \( \nR \): the dashed chord lies above the graph between its endpoints, and the shaded region is the epigraph.

::: {#exm-first-convex-functions}
[First convex functions]

Check each against @def-convex-function.

::: {.enumerate options="label=(\alph*)"}
1. An **affine function** \( a(\elem{x}) = \varphi(\elem{x}) + c \), with \( \varphi \) a linear functional on \( V \) (@def-linear-functional) and \( c \in \nR \).
2. A norm \( \norm{\cdot} \) on \( \nR^n \).
3. \( f(x) = x^2 \) on \( \nR \), and more generally \( q(\cvec{x}) = \cvec{x}\tp\A\cvec{x} \) on \( \nR^n \) for a symmetric \( \A \succeq \O \).
:::
:::

::: {.solution}
(a) Since \( \varphi \) is linear and \( c = tc + (1-t)c \),
\[
a\bigl(t\elem{x} + (1-t)\elem{y}\bigr) = t\varphi(\elem{x}) + (1-t)\varphi(\elem{y}) + tc + (1-t)c = ta(\elem{x}) + (1-t)a(\elem{y}) .
\]
Equality holds, so \( a \) is convex, and so is \( -a \): an affine function is both convex and concave, and neither strictly. The constant functions are the degenerate case \( \varphi = 0 \). They matter because they show that convexity by itself forces no growth at all.

(b) By (N3) and then (N2) of @def-norm, with \( \lvert t \rvert = t \) and \( \lvert 1 - t\rvert = 1 - t \) for \( 0 \le t \le 1 \),
\[
\norm{t\cvec{x} + (1-t)\cvec{y}} \le \norm{t\cvec{x}} + \norm{(1-t)\cvec{y}} = t\norm{\cvec{x}} + (1-t)\norm{\cvec{y}} .
\]
A norm is not strictly convex: on the ray through a non-zero \( \cvec{x} \), \( \norm{s\cvec{x}} = s\norm{\cvec{x}} \) is linear in \( s \ge 0 \), so the chord between \( \cvec{x} \) and \( 2\cvec{x} \) lies on the graph.

(c) Expanding and collecting terms,
\[
tx^2 + (1-t)y^2 - \bigl(tx + (1-t)y\bigr)^2 = t(1-t)(x - y)^2 \ \ge\ 0 ,
\]
and the right side is strictly positive when \( x \ne y \) and \( 0 < t < 1 \). So \( x^2 \) is strictly convex. The same expansion with \( \A \) symmetric gives
\[
tq(\cvec{x}) + (1-t)q(\cvec{y}) - q\bigl(t\cvec{x} + (1-t)\cvec{y}\bigr) = t(1-t)\,q(\cvec{x} - \cvec{y}) ,
\]
and \( q(\cvec{x} - \cvec{y}) = \inner{\A(\cvec{x} - \cvec{y})}{\cvec{x} - \cvec{y}} \ge 0 \) by (P2) of @def-positive-semidefinite. So \( q \) is convex. The case \( n = 1 \), \( \A = (1) \), is \( x^2 \).
:::

**A non-example by minimal change.** Replace \( x^2 \) by \( x^3 \) on \( \nR \). With \( x = -2 \), \( y = 0 \) and \( t = \tfrac12 \), the left side is \( (-1)^3 = -1 \) and the right side is \( \tfrac12(-8) + \tfrac12 \cdot 0 = -4 \), and \( -1 \le -4 \) is false. What fails is the inequality for this pair, on the negative half-line, where the graph bends downward. On the convex domain \( (0, \infty) \) the same function is convex, as the one-variable test below shows. So convexity depends on the domain.

**Why this definition.** The inequality is non-strict so that affine functions and norms, the most important examples, qualify. Requiring it for every \( t \in [0, 1] \), not just \( t = \tfrac12 \), is what makes Jensen's inequality below immediate. The name comes from the epigraph: a function is convex exactly when the set above its graph is convex.

::: {#prp-epigraph-convex}
[Convex Function, Convex Epigraph]

Let \( C \subseteq V \) be non-empty and convex, and let \( f \colon C \to \nR \). Then \( f \) is convex if and only if \( \operatorname{epi} f \) is a convex subset of \( V \times \nR \).
:::

::: {.idea}
A point \( (\elem{x}, s) \) lies in the epigraph exactly when \( s \ge f(\elem{x}) \). So the chord inequality for \( f \) and the statement that segments between points of the epigraph stay in it are one inequality, read in two directions.
:::

::: {.proof}
\( (\imp) \) Let \( (\elem{x}, s), (\elem{y}, u) \in \operatorname{epi} f \) and \( 0 \le t \le 1 \). The point \( t\elem{x} + (1-t)\elem{y} \) lies in \( C \), since \( C \) is convex, and
\[
f\bigl(t\elem{x} + (1-t)\elem{y}\bigr) \le tf(\elem{x}) + (1-t)f(\elem{y}) \le ts + (1-t)u ,
\]
the second step because \( f(\elem{x}) \le s \), \( f(\elem{y}) \le u \) and \( t, 1-t \ge 0 \). So \( t(\elem{x}, s) + (1-t)(\elem{y}, u) \in \operatorname{epi} f \).

\( (\impby) \) Let \( \elem{x}, \elem{y} \in C \) and \( 0 \le t \le 1 \). The points \( (\elem{x}, f(\elem{x})) \) and \( (\elem{y}, f(\elem{y})) \) lie in \( \operatorname{epi} f \), so by convexity so does \( \bigl(t\elem{x} + (1-t)\elem{y},\ tf(\elem{x}) + (1-t)f(\elem{y})\bigr) \). By the definition of the epigraph this says \( f(t\elem{x} + (1-t)\elem{y}) \le tf(\elem{x}) + (1-t)f(\elem{y}) \). This proves the proposition.
:::

The same one-line argument shows that every **sublevel set** \( \{\elem{x} \in C : f(\elem{x}) \le c\} \) of a convex \( f \) is convex: if \( f(\elem{x}) \le c \) and \( f(\elem{y}) \le c \), then \( f(t\elem{x} + (1-t)\elem{y}) \le tc + (1-t)c = c \).

::: {.check}
Every sublevel set of a convex function is convex. Is the converse true? Is a function \( f \colon \nR \to \nR \) whose sublevel sets are all convex necessarily convex?
:::

::: {.solution}
No. Take \( f(x) = x^3 \). It is increasing: if \( a < b \) then \( b^3 - a^3 = (b - a)(a^2 + ab + b^2) > 0 \), since \( a^2 + ab + b^2 = (a + \tfrac{b}{2})^2 + \tfrac34b^2 \) vanishes only at \( a = b = 0 \). So if \( x \le z \le y \) and \( x^3, y^3 \le c \), then \( z^3 \le y^3 \le c \). Each sublevel set is therefore an interval, which is convex. But \( x^3 \) is not convex on \( \nR \), by the non-example above.
:::

::: {.warning}
**A convex function need not be differentiable.** The function \( \lvert x \rvert \) is a norm on \( \nR \), hence convex, and it has a corner at \( 0 \): its difference quotients \( \lvert h\rvert/h \) are \( 1 \) for \( h > 0 \) and \( -1 \) for \( h < 0 \), so they have no limit. The same corner appears in linear algebra. The map \( \A \mapsto \lambda_1(\A) \) on Hermitian matrices is convex, as the next two subsections prove, and on the diagonal matrices \( \diag(t, -t) \) it equals \( \lvert t \rvert \). The corner sits at \( t = 0 \), where the top eigenvalue is repeated.
:::

## Jensen's inequality

The definition speaks of two points. Induction extends it to any finite convex combination (@def-convex-combination), and that extension is the form in which convexity is most often used.

::: {#thm-jensen}
[Jensen's Inequality]

Let \( C \subseteq V \) be non-empty and convex, and let \( f \colon C \to \nR \) be convex. Let \( \elem{x}_1, \dots, \elem{x}_m \in C \), and let \( w_1, \dots, w_m \ge 0 \) with \( w_1 + \dots + w_m = 1 \). Then \( \sum_i w_i\elem{x}_i \in C \) and
\[
f\Bigl(\sum_{i=1}^{m} w_i\elem{x}_i\Bigr) \ \le\ \sum_{i=1}^{m} w_if(\elem{x}_i) .
\]
If \( f \) is **strictly** convex and every \( w_i > 0 \), equality holds only when \( \elem{x}_1 = \elem{x}_2 = \dots = \elem{x}_m \).
:::

::: {.idea}
Split off the last point. The remaining weights add up to \( s = 1 - w_m \), and after dividing by \( s \) they are the weights of a convex combination \( \elem{y} \) of \( m - 1 \) points, to which induction applies. The whole combination is then \( s\elem{y} + w_m\elem{x}_m \), a combination of **two** points, which is where the definition applies.
:::

::: {.proof}
We prove both statements by induction on \( m \ge 1 \). For \( m = 1 \) the weight is \( w_1 = 1 \), both sides equal \( f(\elem{x}_1) \), and the equality clause is empty.

Let \( m \ge 2 \) and assume both statements for \( m - 1 \) points. If \( w_m = 1 \), every other weight is \( 0 \), both sides equal \( f(\elem{x}_m) \), and the equality clause does not apply since \( w_1 = 0 \). Otherwise \( s = 1 - w_m = w_1 + \dots + w_{m-1} > 0 \). The numbers \( w_i/s \) for \( i < m \) are non-negative with sum \( 1 \), so by the inductive hypothesis \( \elem{y} = \sum_{i<m}(w_i/s)\elem{x}_i \) lies in \( C \) and
\[
f(\elem{y}) \le \sum_{i<m}\frac{w_i}{s}f(\elem{x}_i) .
\tag{1}
\]
Now \( \sum_{i=1}^m w_i\elem{x}_i = s\elem{y} + w_m\elem{x}_m \) with \( s + w_m = 1 \), so this point lies in \( C \) because \( C \) is convex, and @def-convex-function gives
\[
\begin{aligned}
f(s\elem{y} + w_m\elem{x}_m) &\le sf(\elem{y}) + w_mf(\elem{x}_m) \\
&\le \sum_{i<m}w_if(\elem{x}_i) + w_mf(\elem{x}_m) ,
\end{aligned}
\tag{2}
\]
where the second step multiplies (1) by \( s > 0 \). This proves the inequality.

For the equality clause, let \( f \) be strictly convex and every \( w_i > 0 \), so that \( 0 < w_m < 1 \) and \( 0 < s < 1 \). If equality holds in the theorem, both inequalities in (2) are equalities. The second is \( s \) times (1), so (1) is an equality, and the inductive hypothesis gives \( \elem{x}_1 = \dots = \elem{x}_{m-1} \); then \( \elem{y} \) equals this common point. The first is the two-point inequality with weights strictly between \( 0 \) and \( 1 \), so strict convexity forces \( \elem{y} = \elem{x}_m \). Hence all \( m \) points are equal, as claimed.
:::

In the language of §01, the points \( (\elem{x}_i, f(\elem{x}_i)) \) lie in the convex set \( \operatorname{epi} f \), and Jensen's inequality says that their convex combinations stay there. That is @thm-convex-hull-combinations read inside the epigraph.

## Suprema of affine functions

Chapter 17 §06 showed that \( s_k(\A) = \sum_{i\le k}\lambda_i(\A) \) is the largest of the linear functions \( \A \mapsto \tr(\Q^{*}\A\Q) \), deduced its convexity, and ended with a promise: "Chapter 18 studies convex functions in general, and the observation that a pointwise supremum of linear functions is convex is one of its basic facts." Here is that fact, stated for affine functions, which include the linear ones.

::: {#prp-sup-of-affine-convex}
[A Supremum of Affine Functions Is Convex]

Let \( C \subseteq V \) be non-empty and convex, and let \( (a_i)_{i \in I} \) be a non-empty family of affine functions on \( V \). Suppose that for every \( \elem{x} \in C \) the set \( \{a_i(\elem{x}) : i \in I\} \) is bounded above, and put
\[
g(\elem{x}) = \sup_{i \in I} a_i(\elem{x}) \qquad (\elem{x} \in C) .
\]
Then \( g \colon C \to \nR \) is convex.
:::

::: {.idea}
Each \( a_i \) meets its own chord inequality with equality, and each lies below \( g \). So at a point between \( \elem{x} \) and \( \elem{y} \), every \( a_i \) is at most the chord of \( g \), and therefore so is their supremum.
:::

::: {.proof}
The supremum exists for each \( \elem{x} \in C \) by completeness, fact (A1) of Chapter 16's introduction. Let \( \elem{x}, \elem{y} \in C \) and \( 0 \le t \le 1 \). For each \( i \in I \), by @exm-first-convex-functions (a) and then \( a_i \le g \) at \( \elem{x} \) and at \( \elem{y} \),
\[
a_i\bigl(t\elem{x} + (1-t)\elem{y}\bigr) = ta_i(\elem{x}) + (1-t)a_i(\elem{y}) \le tg(\elem{x}) + (1-t)g(\elem{y}) ,
\]
where the inequality uses \( t \ge 0 \) and \( 1 - t \ge 0 \). So the right side is an upper bound for the set \( \{a_i(t\elem{x} + (1-t)\elem{y}) : i \in I\} \), and it is therefore at least that set's least upper bound, \( g(t\elem{x} + (1-t)\elem{y}) \). This proves the proposition.
:::

The proof never used that the \( a_i \) are affine beyond the fact that each is convex. So the same argument shows that **a pointwise supremum of convex functions is convex**, whenever it is finite. In particular the maximum of two convex functions is convex. The minimum need not be: \( \min(x, -x) = -\lvert x\rvert \) is concave and not convex.

**Instances.** Many convex functions of this chapter are suprema of linear functions, and this proposition proves their convexity at a stroke.

- \( \lvert x\rvert = \max(x, -x) \); \( \norm{\cvec{x}}_\infty = \max_i\max(x_i, -x_i) \); and \( \norm{\cvec{x}}_1 = \max\{\inner{\cvec{\epsilon}}{\cvec{x}} : \cvec{\epsilon} \in \{\pm1\}^n\} \), the maximum being attained at the vector of signs of \( \cvec{x} \).
- The support function \( h_K(\cvec{y}) \) of @def-support-function is the supremum over \( \cvec{x} \in K \) of the linear functions \( \cvec{y} \mapsto \inner{\cvec{x}}{\cvec{y}} \). So it is convex wherever it is finite, and in particular the dual norm of @def-dual-norm is convex.
- Every norm is the maximum of \( \cvec{x} \mapsto \inner{\cvec{x}}{\cvec{y}} \) over \( \norm{\cvec{y}}_* \le 1 \) (@cor-norm-as-max). This describes the norm; it is not a new proof of its convexity, since §04 derived the corollary from the triangle inequality.
- The largest eigenvalue: by @lem-extreme-eigenvalues-quadratic-form, \( \lambda_1(\A) = \max_{\norm{\cvec{x}} = 1}\inner{\A\cvec{x}}{\cvec{x}} \), and each \( \A \mapsto \inner{\A\cvec{x}}{\cvec{x}} \) is linear.
- The Ky Fan sums \( s_k \), the case that prompted the promise. They are the subject of the next subsection.

## Convex functions of a Hermitian matrix

Let \( F = \nR \) or \( F = \nC \). The Hermitian \( n \times n \) matrices over \( F \) form a **real** vector space: if \( \A^{*} = \A \), \( \B^{*} = \B \) and \( s, t \in \nR \), then \( (s\A + t\B)^{*} = s\A + t\B \). They do not form a complex one, since \( (i\I)^{*} = -i\I \). This is the space on which Chapter 17 §06 called \( s_k \) convex, and it is the setting here. When \( F = \nC \) it is an instance of the chapter's convention that a complex space is treated as a real one.

::: {#cor-eigenvalue-sums-convex}
[The Top Eigenvalue Sums Are Convex]

Let \( 1 \le k \le n \). On the real vector space of Hermitian \( n \times n \) matrices over \( F \), the function
\[
s_k(\A) = \lambda_1(\A) + \dots + \lambda_k(\A)
\]
is convex. In particular \( \A \mapsto \lambda_1(\A) \) is convex, and \( \A \mapsto \lambda_n(\A) \) is concave.
:::

::: {.idea}
Ky Fan's theorem writes \( s_k \) as a maximum of the functions \( \A \mapsto \tr(\Q^{*}\A\Q) \), each linear on the real space of Hermitian matrices, so @prp-sup-of-affine-convex applies. For \( \lambda_n \), change the sign of \( \A \).
:::

::: {.proof}
By @thm-ky-fan, \( s_k(\A) = \max\{\tr(\Q^{*}\A\Q) : \Q \in M_{n\times k}(F),\ \Q^{*}\Q = \I_k\} \). Fix such a \( \Q \). The matrix \( \Q^{*}\A\Q \) is Hermitian, so its diagonal entries, and hence its trace, are real. By @thm-trace-properties (1), \( \A \mapsto \tr(\Q^{*}\A\Q) \) respects sums and real multiples. So it is a linear functional on the real space of Hermitian matrices, and \( s_k \) is the maximum of this family. By @prp-sup-of-affine-convex, \( s_k \) is convex, and \( k = 1 \) gives \( \lambda_1 \).

For \( \lambda_n \), the eigenvalues of \( -\A \) are the negatives of those of \( \A \), so \( \lambda_n(\A) = -\lambda_1(-\A) \), as in the proof of @cor-trace-min. The map \( \A \mapsto \lambda_1(-\A) \) is convex, because it is the convex \( \lambda_1 \) composed with the linear map \( \A \mapsto -\A \), and a convex function composed with a linear map is convex, by substituting into @def-convex-function. So \( \lambda_n \) is the negative of a convex function, that is, concave.
:::

This is the fact Chapter 17 §06 anticipated, and its promise is now paid. Chapter 17 reached convexity by a different path: @cor-ky-fan-subadditive gives \( s_k(\A + \B) \le s_k(\A) + s_k(\B) \), and positive homogeneity \( s_k(t\A) = ts_k(\A) \), \( t \ge 0 \), turns subadditivity into convexity. Exercise C1 shows that the two paths are the same, and the warning at the end of Chapter 17 §06 still stands: a single \( \lambda_k \) with \( 1 < k < n \), the difference \( s_k - s_{k-1} \) of two convex functions, is neither convex nor concave.

**What is not proved here.** For a convex \( f \) on an interval, \( \A \mapsto \tr f(\A) = \sum_i f(\lambda_i(\A)) \) is convex on the Hermitian matrices with spectrum in that interval, a statement about sums over the spectrum and far weaker than the operator convexity of Chapter 17 §11. It is proved in Chapter 21, and nothing in this chapter uses it.

## A second-derivative test

For a function on an interval, convexity says the slope never decreases. The mean value theorem turns an increasing derivative into a chord inequality.

::: {#lem-convex-one-variable}
[Increasing Derivative Gives Convexity]

Let \( I \subseteq \nR \) be an open interval and let \( g \colon I \to \nR \) be differentiable. If \( g' \) is increasing on \( I \), then \( g \) is convex; if \( g' \) is strictly increasing, then \( g \) is strictly convex. In particular, if \( g \) is twice differentiable with \( g'' \ge 0 \) on \( I \), then \( g \) is convex, and if \( g'' > 0 \) on \( I \), then \( g \) is strictly convex.
:::

::: {.idea}
Split the chord at the intermediate point \( z \) into two sub-chords, over \( [x, z] \) and over \( [z, y] \). By the mean value theorem, each slope is a value of \( g' \) inside its interval, so an increasing \( g' \) makes the left slope at most the right one. A graph whose chord slopes increase in this way lies below the long chord.
:::

::: {.proof}
Let \( x, y \in I \) and \( 0 < t < 1 \); the cases \( t = 0 \), \( t = 1 \) and \( x = y \) are equalities. Exchanging \( x \) with \( y \) and \( t \) with \( 1 - t \) if necessary, we may assume \( x < y \). Put \( z = tx + (1-t)y \), so that \( x < z < y \), with
\[
z - x = (1-t)(y - x), \qquad y - z = t(y - x) .
\]
By the mean value theorem, fact (A6) of Chapter 16's introduction, applied on \( [x, z] \) and on \( [z, y] \), there are \( c_1 \in (x, z) \) and \( c_2 \in (z, y) \) with
\[
g(z) - g(x) = (1-t)(y-x)\,g'(c_1), \qquad g(y) - g(z) = t(y-x)\,g'(c_2) .
\]
Since \( c_1 < c_2 \) and \( g' \) is increasing, \( g'(c_1) \le g'(c_2) \). Multiplying by \( t(1-t)(y - x) > 0 \),
\[
\begin{aligned}
t\bigl(g(z) - g(x)\bigr) &= t(1-t)(y-x)\,g'(c_1) \\
&\le t(1-t)(y-x)\,g'(c_2) = (1-t)\bigl(g(y) - g(z)\bigr) .
\end{aligned}
\]
Rearranged, this is \( g(z) \le tg(x) + (1-t)g(y) \). If \( g' \) is strictly increasing, then \( g'(c_1) < g'(c_2) \), and every inequality is strict.

For the last sentence, let \( a < b \) in \( I \). Fact (A6) applied to \( g' \) gives \( g'(b) - g'(a) = g''(c)(b - a) \) for some \( c \in (a, b) \). This is \( \ge 0 \) when \( g'' \ge 0 \), and \( > 0 \) when \( g'' > 0 \). So \( g' \) is increasing, or strictly increasing, and the first part applies.
:::

Derivatives of polynomials, here and below, come from Chapter 10 §09: a polynomial is a power series with finitely many non-zero coefficients, so it converges for every real argument and that section's fact (A2) differentiates it term by term, while its fact (A3), the linearity of differentiation, handles sums and constant multiples; a partial derivative is such a derivative with the other variables fixed. For instance, \( g(x) = x^4 \) has \( g'(x) = 4x^3 \), which is strictly increasing (the Quick check after @prp-epigraph-convex), so \( x^4 \) is strictly convex on \( \nR \). Likewise \( x^3 \), with \( g'' = 6x \ge 0 \) on \( (0, \infty) \), is convex there, which is the claim made after the non-example.

In several variables the second derivative is the Hessian \( \H_f(\cvec{a}) \) of @def-hessian, and "\( g'' \ge 0 \)" becomes "positive semidefinite". Chapter 14 §06 read the Hessian at a single critical point, where its definiteness decides a local extremum (@thm-second-derivative-test). Here the Hessian is asked to be positive semidefinite at **every** point, and what it decides is global. Restricting \( f \) to lines would need a chain rule the book has not imported, so the proof below uses only Chapter 14 §06's (A1), that \( \H_f(\cvec{a}) \) is symmetric, and its (A2), Taylor's theorem with a remainder \( r(\cvec{h}) \) satisfying \( r(\cvec{h})/\norm{\cvec{h}}^2 \to 0 \). It works with **second differences**, which (A2) controls directly.

::: {#thm-convex-second-derivative}
[Convexity from the Hessian]

Let \( U \subseteq \nR^n \) be a non-empty open convex set, and let \( f \colon U \to \nR \) be twice continuously differentiable.

::: {.enumerate options="label=(\alph*)"}
1. \( f \) is convex on \( U \) if and only if \( \H_f(\cvec{a}) \succeq \O \) for every \( \cvec{a} \in U \).
2. If \( \H_f(\cvec{a}) \succ \O \) for every \( \cvec{a} \in U \), then \( f \) is strictly convex on \( U \).
:::
:::

::: {.idea}
Taylor's theorem at \( \cvec{z} \), applied at \( \cvec{z} + s\cvec{v} \) and at \( \cvec{z} - s\cvec{v} \) and added, kills the gradient term:
\[
\frac{f(\cvec{z} + s\cvec{v}) + f(\cvec{z} - s\cvec{v}) - 2f(\cvec{z})}{s^2} \ \longrightarrow\ \cvec{v}\tp\H_f(\cvec{z})\cvec{v} .
\]
For \( (\imp) \), convexity makes the left side \( \ge 0 \), so the limit is too. For the other direction, restrict \( f \) to a segment and subtract the chord. If the difference were positive somewhere, it would have an interior maximum, and at a maximum every second difference is \( \le 0 \). That contradicts a **strictly** positive limit. So the argument handles \( \H_f \succ \O \) first, and reaches \( \H_f \succeq \O \) by adding \( \varepsilon\norm{\cvec{x}}^2 \) and letting \( \varepsilon \to 0 \).
:::

::: {.proof}
Write \( \H(\cvec{z}) = \H_f(\cvec{z}) \). For \( \cvec{z} \in U \), \( \cvec{v} \in \nR^n \) and real \( s \ne 0 \) small enough that \( \cvec{z} \pm s\cvec{v} \in U \), put
\[
\Delta(\cvec{z}, \cvec{v}, s) = f(\cvec{z} + s\cvec{v}) + f(\cvec{z} - s\cvec{v}) - 2f(\cvec{z}) .
\]

**Step 1: the second difference.** We claim \( \Delta(\cvec{z}, \cvec{v}, s)/s^2 \to \cvec{v}\tp\H(\cvec{z})\cvec{v} \) as \( s \to 0 \). If \( \cvec{v} = \cvec{0} \) both sides are \( 0 \). Otherwise Chapter 14 §06's (A2) at \( \cvec{z} \), with \( \cvec{h} = s\cvec{v} \) and with \( \cvec{h} = -s\cvec{v} \), gives
\[
f(\cvec{z} \pm s\cvec{v}) = f(\cvec{z}) \pm s\,\nabla f(\cvec{z})\cdot\cvec{v} + \tfrac12 s^2\,\cvec{v}\tp\H(\cvec{z})\cvec{v} + r(\pm s\cvec{v}) .
\]
Adding the two and subtracting \( 2f(\cvec{z}) \),
\[
\begin{aligned}
\frac{\Delta(\cvec{z}, \cvec{v}, s)}{s^2}
&= \cvec{v}\tp\H(\cvec{z})\cvec{v} \\
&\qquad + \norm{\cvec{v}}^2\Bigl(\frac{r(s\cvec{v})}{\norm{s\cvec{v}}^2} + \frac{r(-s\cvec{v})}{\norm{s\cvec{v}}^2}\Bigr) ,
\end{aligned}
\]
and the bracket tends to \( 0 \) because \( \norm{\pm s\cvec{v}} \to 0 \). The same expansion shows that \( f \) is continuous: \( f(\cvec{z} + \cvec{h}) - f(\cvec{z}) = \nabla f(\cvec{z})\cdot\cvec{h} + \tfrac12\cvec{h}\tp\H(\cvec{z})\cvec{h} + \norm{\cvec{h}}^2\cdot r(\cvec{h})/\norm{\cvec{h}}^2 \), and each term tends to \( 0 \) as \( \cvec{h} \to \cvec{0} \).

**Step 2: (a), \( (\imp) \).** Let \( f \) be convex, \( \cvec{a} \in U \) and \( \cvec{v} \in \nR^n \). For small \( s \ne 0 \), \( \cvec{a} = \tfrac12(\cvec{a} + s\cvec{v}) + \tfrac12(\cvec{a} - s\cvec{v}) \), so \( f(\cvec{a}) \le \tfrac12 f(\cvec{a} + s\cvec{v}) + \tfrac12 f(\cvec{a} - s\cvec{v}) \), that is, \( \Delta(\cvec{a}, \cvec{v}, s) \ge 0 \). Dividing by \( s^2 > 0 \) and letting \( s \to 0 \), Step 1 gives \( \cvec{v}\tp\H(\cvec{a})\cvec{v} \ge 0 \), since a non-strict inequality survives a limit. The matrix \( \H(\cvec{a}) \) is symmetric by Chapter 14 §06's (A1), so \( \H(\cvec{a}) \succeq \O \) by @def-positive-semidefinite.

**Step 3: a maximum principle.** Let \( \cvec{x} \ne \cvec{y} \) in \( U \), put \( \cvec{v} = \cvec{y} - \cvec{x} \), and let \( \phi \colon U \to \nR \) be continuous with the following property: for every point \( \cvec{z} = \cvec{x} + t\cvec{v} \) with \( 0 < t < 1 \), the limit \( L(\cvec{z}) = \lim_{s\to0}\bigl(\phi(\cvec{z} + s\cvec{v}) + \phi(\cvec{z} - s\cvec{v}) - 2\phi(\cvec{z})\bigr)/s^2 \) exists and is **strictly positive**. We claim
\[
\phi\bigl(\cvec{x} + t\cvec{v}\bigr) < (1-t)\phi(\cvec{x}) + t\phi(\cvec{y}) \qquad (0 < t < 1) .
\]
Define \( h(t) = \phi(\cvec{x} + t\cvec{v}) - (1-t)\phi(\cvec{x}) - t\phi(\cvec{y}) \) on \( [0, 1] \). Every point of the segment lies in \( U \), since \( U \) is convex. So \( h \) is continuous, and \( h(0) = h(1) = 0 \). The subtracted part is affine in \( t \), so its second differences vanish, and \( h(t+s) + h(t-s) - 2h(t) = \phi(\cvec{z} + s\cvec{v}) + \phi(\cvec{z} - s\cvec{v}) - 2\phi(\cvec{z}) \) with \( \cvec{z} = \cvec{x} + t\cvec{v} \).

Suppose \( h(t_1) \ge 0 \) for some \( t_1 \in (0, 1) \). The interval \( [0, 1] \) is closed and bounded, hence compact by fact (A3) of Chapter 16's introduction, so by the extreme value theorem, fact (A4), \( h \) attains a maximum value \( M \) at some point. Then \( M \ge h(t_1) \ge 0 \). If the maximum is attained only at \( 0 \) or \( 1 \), then \( M = 0 \le h(t_1) \), so \( t_1 \) attains it too. Either way, \( M = h(t^{*}) \) for some \( t^{*} \in (0, 1) \). For \( 0 < s < \min(t^{*}, 1 - t^{*}) \), both \( h(t^{*} \pm s) \le h(t^{*}) \), so the second difference of \( h \) at \( t^{*} \) is \( \le 0 \), and so is its limit \( L(\cvec{x} + t^{*}\cvec{v}) \). This contradicts \( L > 0 \). Hence \( h < 0 \) on \( (0, 1) \), which is the claim.

**Step 4: (b).** Let \( \H(\cvec{z}) \succ \O \) for every \( \cvec{z} \in U \). By Step 1, \( \phi = f \) has \( L(\cvec{z}) = \cvec{v}\tp\H(\cvec{z})\cvec{v} > 0 \) whenever \( \cvec{v} \ne \cvec{0} \), and it is continuous. So Step 3 gives \( f((1-t)\cvec{x} + t\cvec{y}) < (1-t)f(\cvec{x}) + tf(\cvec{y}) \) for all \( \cvec{x} \ne \cvec{y} \) in \( U \) and \( 0 < t < 1 \). Renaming \( t \) as \( 1 - t \), this is strict convexity.

**Step 5: (a), \( (\impby) \).** Let \( \H(\cvec{z}) \succeq \O \) for every \( \cvec{z} \in U \). Let \( \cvec{x} \ne \cvec{y} \) in \( U \), \( \cvec{v} = \cvec{y} - \cvec{x} \), \( 0 < t < 1 \), and \( \varepsilon > 0 \). Put \( \phi(\cvec{z}) = f(\cvec{z}) + \varepsilon\norm{\cvec{z}}^2 \), which is continuous. Expanding the norms,
\[
\norm{\cvec{z} + s\cvec{v}}^2 + \norm{\cvec{z} - s\cvec{v}}^2 - 2\norm{\cvec{z}}^2 = 2s^2\norm{\cvec{v}}^2 ,
\]
so by Step 1 the limit for \( \phi \) is \( L(\cvec{z}) = \cvec{v}\tp\H(\cvec{z})\cvec{v} + 2\varepsilon\norm{\cvec{v}}^2 \ge 2\varepsilon\norm{\cvec{v}}^2 > 0 \). Step 3 applies. With \( \cvec{w} = (1-t)\cvec{x} + t\cvec{y} \), it gives
\[
\begin{aligned}
f(\cvec{w}) + \varepsilon\norm{\cvec{w}}^2
&< (1-t)\bigl(f(\cvec{x}) + \varepsilon\norm{\cvec{x}}^2\bigr) \\
&\qquad + t\bigl(f(\cvec{y}) + \varepsilon\norm{\cvec{y}}^2\bigr) .
\end{aligned}
\]
Let \( \varepsilon \to 0 \) through \( \varepsilon = 1/k \). The inequality survives as a non-strict one, and gives \( f(\cvec{w}) \le (1-t)f(\cvec{x}) + tf(\cvec{y}) \). The cases \( \cvec{x} = \cvec{y} \), \( t = 0 \) and \( t = 1 \) are equalities. So \( f \) is convex. This proves the theorem.
:::

For \( n = 1 \), part (a) says that a twice continuously differentiable \( g \) on an open interval is convex exactly when \( g'' \ge 0 \), and its "if" half is @lem-convex-one-variable again.

::: {.check}
The function \( f(x) = x^4 \) is strictly convex on \( \nR \). Is its Hessian, the \( 1 \times 1 \) matrix \( (f''(x)) \), positive definite at every point? What does this say about part (b)?
:::

::: {.solution}
No. \( f''(x) = 12x^2 \) vanishes at \( x = 0 \), so the \( 1 \times 1 \) matrix \( (0) \) is positive semidefinite but not positive definite. Yet \( f \) is strictly convex, as shown after @lem-convex-one-variable. So the converse of part (b) fails: strict convexity does not force a positive definite Hessian.
:::

Convexity is tested segment by segment, so \( f \) is convex exactly when its restriction \( t \mapsto f(\cvec{x} + t\cvec{v}) \) to every line is convex. The phrase *every line* matters.

::: {.warning}
**Convex along every line through one point is not enough.** Let \( f(x, y) = x^2y^2 \) on \( \nR^2 \). On each line through the origin, \( f(t\cvec{v}) = t^4\,v_1^2v_2^2 \), a non-negative multiple of the convex \( t^4 \), so each such restriction is convex. But \( f \) is not convex. On the segment from \( (1, 0) \) to \( (0, 1) \), a line that misses the origin, \( f(1 - t, t) = t^2(1-t)^2 \) is \( 0 \) at both ends and \( \tfrac1{16} \) at the midpoint. So the value at the midpoint exceeds the average \( 0 \) of the end values.
:::

The Hessian test sees the same failure without guessing the segment. Here
\[
\H_f(x, y) = \begin{pmatrix} 2y^2 & 4xy \\ 4xy & 2x^2 \end{pmatrix}, \qquad \det\H_f(x, y) = -12x^2y^2 ,
\]
so at \( (1, 1) \) the determinant is \( -12 < 0 \). The two eigenvalues of this symmetric matrix have product \( -12 \), so one is negative, and \( \H_f(1, 1) \not\succeq \O \). Part (a) confirms that \( f \) is not convex.

## Continuity

The warning about \( \lvert x \rvert \) shows that convexity does not buy differentiability. It does buy continuity on an open set, and in finite dimension the proof is short: a bound from above near a point is enough, and Jensen's inequality supplies one.

::: {#thm-convex-continuous}
[Convex Functions Are Continuous]

Let \( U \subseteq \nR^n \) be a non-empty open convex set and let \( f \colon U \to \nR \) be convex. Then \( f \) is continuous on \( U \). More precisely, for every \( \cvec{a} \in U \) there are \( \delta > 0 \) and \( L \ge 0 \) with
\[
\lvert f(\cvec{a} + \cvec{h}) - f(\cvec{a})\rvert \le L\norm{\cvec{h}} \qquad \text{whenever } \norm{\cvec{h}} \le \delta .
\]
:::

::: {.idea}
① Bound \( f \) above on a small ball around \( \cvec{a} \). The ball sits inside the "diamond" spanned by the \( 2n \) points \( \cvec{a} \pm \rho\cvec{e}_i \), and Jensen bounds \( f \) on the diamond by its largest value at those points. ② Turn an upper bound into a two-sided linear bound. Walk from \( \cvec{a} \) toward \( \cvec{a} + \cvec{h} \) and on to the edge of the ball: convexity makes the rise over the short step at most a fraction of the rise over the whole way. Then walk the other way for the lower bound.
:::

::: {.proof}
Fix \( \cvec{a} \in U \). Since \( U \) is open, @prp-closed-open-basics (a) gives \( r > 0 \) such that every point within distance \( r \) of \( \cvec{a} \) lies in \( U \). Put \( \rho = r/2 \). The \( 2n + 1 \) points \( \cvec{a} \) and \( \cvec{a} \pm \rho\cvec{e}_i \) lie in \( U \), so let \( M \) be the largest value of \( f \) at them.

**Step 1: an upper bound.** Let \( \cvec{h} = \sum_i h_i\cvec{e}_i \) with \( \norm{\cvec{h}}_1 \le \rho \), and let \( \sigma_i = 1 \) if \( h_i \ge 0 \) and \( \sigma_i = -1 \) otherwise, so that \( \lvert h_i\rvert\sigma_i = h_i \). Then
\[
\cvec{a} + \cvec{h} = \sum_{i=1}^{n}\frac{\lvert h_i\rvert}{\rho}\,(\cvec{a} + \rho\sigma_i\cvec{e}_i) + \Bigl(1 - \frac{\norm{\cvec{h}}_1}{\rho}\Bigr)\cvec{a} ,
\]
a convex combination: the weights are non-negative and add up to \( 1 \). By @thm-jensen, \( f(\cvec{a} + \cvec{h}) \le M \). Put \( \delta = \rho/\sqrt n \). If \( \norm{\cvec{h}} \le \delta \), then \( \norm{\cvec{h}}_1 \le \sqrt n\norm{\cvec{h}} \le \rho \) by @prp-p-norm-inequalities, so \( f(\cvec{a} + \cvec{h}) \le M \).

**Step 2: the linear bound.** Put \( L = (M - f(\cvec{a}))/\delta \), which is \( \ge 0 \) because \( \cvec{a} \) is one of the points defining \( M \). Let \( 0 < \norm{\cvec{h}} \le \delta \); for \( \cvec{h} = \cvec{0} \) there is nothing to prove. Put \( s = \norm{\cvec{h}}/\delta \in (0, 1] \) and \( \cvec{u} = \cvec{h}/s \), so that \( \norm{\cvec{u}} = \delta \) and \( s\cvec{u} = \cvec{h} \). First,
\[
\cvec{a} + \cvec{h} = (1 - s)\cvec{a} + s(\cvec{a} + \cvec{u}) ,
\]
so convexity gives \( f(\cvec{a} + \cvec{h}) \le (1-s)f(\cvec{a}) + sf(\cvec{a} + \cvec{u}) \), that is,
\[
f(\cvec{a} + \cvec{h}) - f(\cvec{a}) \le s\bigl(f(\cvec{a} + \cvec{u}) - f(\cvec{a})\bigr) \le s\bigl(M - f(\cvec{a})\bigr) ,
\]
using Step 1 at \( \cvec{u} \). Second,
\[
\cvec{a} = \frac{1}{1+s}(\cvec{a} + \cvec{h}) + \frac{s}{1+s}(\cvec{a} - \cvec{u}) ,
\]
as one checks by multiplying out and using \( s\cvec{u} = \cvec{h} \). Here \( \cvec{a} - \cvec{u} \) lies in \( U \), and convexity gives \( (1+s)f(\cvec{a}) \le f(\cvec{a} + \cvec{h}) + sf(\cvec{a} - \cvec{u}) \), that is,
\[
f(\cvec{a}) - f(\cvec{a} + \cvec{h}) \le s\bigl(f(\cvec{a} - \cvec{u}) - f(\cvec{a})\bigr) \le s\bigl(M - f(\cvec{a})\bigr) ,
\]
using Step 1 at \( -\cvec{u} \). Together, \( \lvert f(\cvec{a} + \cvec{h}) - f(\cvec{a})\rvert \le s(M - f(\cvec{a})) = L\norm{\cvec{h}} \).

**Step 3: continuity.** If \( \cvec{x}_k \to \cvec{a} \), then \( \norm{\cvec{x}_k - \cvec{a}} \le \delta \) for all large \( k \), and for those \( k \) Step 2 gives \( \lvert f(\cvec{x}_k) - f(\cvec{a})\rvert \le L\norm{\cvec{x}_k - \cvec{a}} \to 0 \). So \( f \) is continuous at \( \cvec{a} \), in the sequential sense of Chapter 16's introduction. As \( \cvec{a} \) was arbitrary, this proves the theorem.
:::

By @thm-norm-equivalence the choice of the Euclidean norm is immaterial: every norm on \( \nR^n \) gives the same continuous functions. Both hypotheses of the theorem are needed.

::: {.warning}
**The domain must be open.** On the closed interval \( [0, 1] \), let \( f = 0 \) on \( [0, 1) \) and \( f(1) = 1 \). It is convex: the right side \( tf(x) + (1-t)f(y) \) is never negative, and the left side is \( 0 \) unless \( tx + (1-t)y = 1 \), which for \( 0 < t < 1 \) forces \( x = y = 1 \), where both sides equal \( 1 \). But \( f(1 - 1/k) = 0 \not\to 1 = f(1) \). A convex function can jump at a boundary point of its domain.
:::

::: {.remark}
**Finite dimension is needed too.** On the polynomials in \( C[0,1] \), with the sup norm \( \norm{p}_\infty = \max_{t\in[0,1]}\lvert p(t)\rvert \) of Chapter 16 §01 restricted to them, the functional \( \varphi(p) = p'(1) \) is linear, hence convex, on the whole space. The polynomials \( p_k = x^{k^2}/k \) have \( \norm{p_k}_\infty = 1/k \to 0 \) and \( \varphi(p_k) = k \to \infty \), so \( \varphi \) is not continuous at \( 0 \). Step 1 is what fails: there is no finite set of points whose convex hull contains a ball.
:::

The basic theory is now in place. A convex function is one with a convex epigraph; Jensen's inequality extends its defining inequality to every finite average; every supremum of affine functions is one, which accounts for the Ky Fan sums; the Hessian tests for it; and on an open set it is continuous. What it has not yet done is prove an inequality the book did not already know. §11 does that: with a logarithm constructed from the exponential, Jensen's inequality for \( -\log \) gives the weighted arithmetic–geometric mean inequality, and from it come Young's and Hölder's inequalities, the triangle inequality for every \( p \)-norm, and the dual norms that §04 left open.

## Exercises

### A. Check your understanding

:::: {#exr-convex-functions-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. Define "\( f \) is convex on \( C \)", and explain why \( C \) is required to be convex.
2. Decide whether the following is correct, and justify your answer: if \( f \) and \( g \) are convex on \( C \), then so are \( f + g \) and \( \max(f, g) \).
3. Decide whether the following is correct, and justify your answer: if \( f \) and \( g \) are convex on \( \nR \), then so is their product \( fg \).
4. Decide whether the following is correct, and justify your answer: a convex function on \( \nR \) is differentiable.
5. Decide whether the following is correct, and justify your answer: if \( f \colon \nR^2 \to \nR \) is convex along every line through the origin, then \( f \) is convex.
6. Name the facts of analysis that the proof of @thm-convex-second-derivative uses.
:::
::::

::: {.solution}
(a) Let \( C \) be a non-empty convex subset of a real vector space. Then \( f \colon C \to \nR \) is convex if \( f(t\elem{x} + (1-t)\elem{y}) \le tf(\elem{x}) + (1-t)f(\elem{y}) \) for all \( \elem{x}, \elem{y} \in C \) and all \( t \in [0, 1] \) (@def-convex-function). The left side evaluates \( f \) at \( t\elem{x} + (1-t)\elem{y} \), and this point is in the domain for every choice exactly when \( C \) is convex.

(b) Correct. Adding the inequalities for \( f \) and for \( g \) gives the inequality for \( f + g \). For the maximum, the remark after @prp-sup-of-affine-convex applies: its proof works for any family of convex functions, and here the family is \( \{f, g\} \).

(c) Incorrect. \( f(x) = x \) is affine and \( g(x) = x^2 \) is convex (@exm-first-convex-functions), but \( fg = x^3 \) is not convex on \( \nR \): at \( -2 \), \( 0 \) and their midpoint \( -1 \) the non-example after @exm-first-convex-functions gives \( -1 > -4 \).

(d) Incorrect. \( \lvert x \rvert \) is convex and not differentiable at \( 0 \), as the first warning of the section shows.

(e) Incorrect. \( f(x, y) = x^2y^2 \) is convex along every line through the origin but not convex, since \( f(\tfrac12, \tfrac12) = \tfrac1{16} > 0 = \tfrac12 f(1, 0) + \tfrac12 f(0, 1) \).

(f) Chapter 14 §06's assumptions (A1), the symmetry of the Hessian, and (A2), Taylor's theorem with a second-order remainder; facts (A3) and (A4) of Chapter 16's introduction, compactness of \( [0, 1] \) and the extreme value theorem, in the maximum principle; and the algebra of limits, in the form "a non-strict inequality survives a limit".
:::

### B. Practice

:::: {#exr-convex-functions-b1}
[B1: Which are convex?]

Determine which of the following functions are convex on the given domain. Justify your answer.

::: {.enumerate options="label=(\alph*)"}
1. \( f(x, y) = 2x^2 - 2xy + y^2 \) on \( \nR^2 \).
2. \( f(x, y) = x^2 + 4xy + y^2 \) on \( \nR^2 \).
3. \( f(x) = \max(2x + 1,\ -x,\ 3) \) on \( \nR \).
4. \( g(x) = 1/x \) on \( (0, \infty) \).
5. \( g(x) = 1/x \) on \( \{x \in \nR : x \ne 0\} \).
:::
::::

::: {.solution}
(a) Convex, indeed strictly convex. \( f \) is a polynomial, so twice continuously differentiable, with constant Hessian \( \H = \begin{psmallmatrix} 4 & -2 \\ -2 & 2 \end{psmallmatrix} \), which is symmetric. For \( \cvec{v} = (v_1, v_2) \),
\[
\cvec{v}\tp\H\cvec{v} = 4v_1^2 - 4v_1v_2 + 2v_2^2 = 2\bigl(v_1^2 + (v_1 - v_2)^2\bigr) ,
\]
which is positive unless \( v_1 = 0 \) and \( v_1 = v_2 \), that is, unless \( \cvec{v} = \cvec{0} \). So \( \H \succ \O \) at every point, and @thm-convex-second-derivative (b) applies.

(b) Not convex. Take \( \cvec{x} = (1, -1) \) and \( \cvec{y} = (-1, 1) \), with midpoint \( \cvec{0} \). Then \( f(\cvec{x}) = 1 - 4 + 1 = -2 = f(\cvec{y}) \), while \( f(\cvec{0}) = 0 > \tfrac12(-2) + \tfrac12(-2) = -2 \). The inequality of @def-convex-function fails with \( t = \tfrac12 \).

(c) Convex. The three functions \( 2x + 1 \), \( -x \) and the constant \( 3 \) are affine, and \( f \) is their maximum, so @prp-sup-of-affine-convex applies.

(d) Strictly convex. For \( x > 0 \) and small \( h \ne 0 \),
\[
\frac{1}{h}\Bigl(\frac{1}{x+h} - \frac1x\Bigr) = -\frac{1}{x(x+h)} \ \longrightarrow\ -\frac{1}{x^2} ,
\]
so \( g'(x) = -1/x^2 \). If \( 0 < a < b \) then \( 1/a^2 > 1/b^2 \), so \( -1/a^2 < -1/b^2 \): \( g' \) is strictly increasing on \( (0, \infty) \), and @lem-convex-one-variable gives strict convexity.

(e) The question has no answer: @def-convex-function requires a convex domain, and this one is not. It contains \( -1 \) and \( 1 \) but not their midpoint \( 0 \), so the defining inequality is undefined for \( x = -1 \), \( y = 1 \), \( t = \tfrac12 \).
:::

### C. Going deeper

:::: {#exr-convex-functions-c1}
[C1: Subadditive and homogeneous]

Let \( g \colon V \to \nR \) be **positively homogeneous**: \( g(t\elem{x}) = tg(\elem{x}) \) for every \( \elem{x} \in V \) and every real \( t \ge 0 \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( g \) is convex if and only if \( g(\elem{x} + \elem{y}) \le g(\elem{x}) + g(\elem{y}) \) for all \( \elem{x}, \elem{y} \in V \).
2. Deduce that every norm on \( \nR^n \) is convex, and that @cor-ky-fan-subadditive and @cor-eigenvalue-sums-convex are equivalent statements about \( s_k \).
:::
::::

::: {.solution}
(a) \( (\imp) \) Let \( g \) be convex. By homogeneity with \( t = 2 \) and then convexity with \( t = \tfrac12 \),
\[
g(\elem{x} + \elem{y}) = 2g\bigl(\tfrac12\elem{x} + \tfrac12\elem{y}\bigr) \le 2\bigl(\tfrac12g(\elem{x}) + \tfrac12g(\elem{y})\bigr) = g(\elem{x}) + g(\elem{y}) .
\]
\( (\impby) \) Let \( g \) be subadditive, and let \( 0 \le t \le 1 \). By subadditivity and then homogeneity with the non-negative numbers \( t \) and \( 1 - t \),
\[
g\bigl(t\elem{x} + (1-t)\elem{y}\bigr) \le g(t\elem{x}) + g\bigl((1-t)\elem{y}\bigr) = tg(\elem{x}) + (1-t)g(\elem{y}) .
\]

(b) A norm is positively homogeneous by (N2) of @def-norm, since \( \lvert t \rvert = t \) for \( t \ge 0 \), and subadditive by (N3); so it is convex by (a). This is a second proof of @exm-first-convex-functions (b). The function \( s_k \) is positively homogeneous on the Hermitian matrices, since multiplying by \( t \ge 0 \) multiplies each eigenvalue by \( t \) and keeps their order. So by (a), subadditivity of \( s_k \), which is @cor-ky-fan-subadditive, holds exactly when \( s_k \) is convex, which is @cor-eigenvalue-sums-convex.
:::

:::: {#exr-convex-functions-c2}
[C2: Tangent lines]

Let \( I \subseteq \nR \) be an open interval and let \( g \colon I \to \nR \) be differentiable and convex.

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( g(y) \ge g(x) + g'(x)(y - x) \) for all \( x, y \in I \).
2. Deduce that \( g(y) = \max_{x \in I}\bigl(g(x) + g'(x)(y - x)\bigr) \) for every \( y \in I \): a differentiable convex function is the maximum of its tangent lines.
:::

*Hint: in (a), apply the definition to the points \( x \) and \( y \) with weight \( s \) on \( y \), and let \( s \to 0 \).*
::::

::: {.solution}
(a) If \( y = x \) both sides are equal. Let \( y \ne x \) and \( 0 < s \le 1 \). Convexity with weight \( s \) on \( y \) gives \( g(x + s(y - x)) \le (1 - s)g(x) + sg(y) \), that is,
\[
(y - x)\cdot\frac{g\bigl(x + s(y - x)\bigr) - g(x)}{s(y - x)} \ \le\ g(y) - g(x) .
\]
The fraction is a difference quotient of \( g \) at \( x \) with step \( s(y - x) \ne 0 \). Take \( s = 1/k \); the step tends to \( 0 \), so the fraction tends to \( g'(x) \). A non-strict inequality survives the limit, so \( (y - x)g'(x) \le g(y) - g(x) \), as claimed.

(b) For fixed \( y \), each \( \ell_x(y) = g(x) + g'(x)(y - x) \) is at most \( g(y) \) by (a), and \( \ell_y(y) = g(y) \). So the maximum over \( x \) exists, is attained at \( x = y \), and equals \( g(y) \). Each \( \ell_x \) is an affine function of \( y \), so this is the converse of @prp-sup-of-affine-convex, for differentiable functions.
:::

:::: {#exr-convex-functions-c3}
[C3: Where a convex function is largest]

::: {.enumerate options="label=(\alph*)"}
1. Let \( f \colon \nR^n \to \nR \) be convex, and let \( P \) be the convex hull \( \conv\{\cvec{x}_1, \dots, \cvec{x}_m\} \). Prove that \( \max_{\cvec{x} \in P}f(\cvec{x}) = \max_i f(\cvec{x}_i) \).
2. Let \( f(x, y) = x^2 - xy + y^2 \) and let \( P \) be the triangle \( \conv\{(2, 0), (0, 2), (-2, -2)\} \). Find the maximum and the minimum of \( f \) on \( P \), and say where each is attained.
:::
::::

::: {.solution}
(a) Each \( \cvec{x}_i \) lies in \( P \), so the maximum over \( P \), if it exists, is at least \( \max_if(\cvec{x}_i) \). Conversely, let \( \cvec{x} \in P \). By @thm-convex-hull-combinations, \( \cvec{x} = \sum_iw_i\cvec{x}_i \) for some weights \( w_i \ge 0 \) with sum \( 1 \), and @thm-jensen gives \( f(\cvec{x}) \le \sum_iw_if(\cvec{x}_i) \le \max_if(\cvec{x}_i) \). So \( \max_if(\cvec{x}_i) \) is an upper bound for \( f \) on \( P \) that is attained, hence the maximum. Compare @cor-linear-max-at-extreme, which says the same for a linear function on any compact convex set, with extreme points in place of the \( \cvec{x}_i \).

(b) The Hessian is the constant symmetric matrix \( \begin{psmallmatrix} 2 & -1 \\ -1 & 2 \end{psmallmatrix} \), and \( 2v_1^2 - 2v_1v_2 + 2v_2^2 = v_1^2 + v_2^2 + (v_1 - v_2)^2 \ge 0 \), so it is positive semidefinite and \( f \) is convex by @thm-convex-second-derivative (a). By (a) the maximum is the largest vertex value: \( f(2, 0) = 4 \), \( f(0, 2) = 4 \) and \( f(-2, -2) = 4 - 4 + 4 = 4 \). So the maximum is \( 4 \), attained at all three vertices. For the minimum, \( f(x, y) = \tfrac12\bigl(x^2 + y^2 + (x - y)^2\bigr) \ge 0 \), with equality only at \( (0, 0) \). And \( (0, 0) = \tfrac13(2, 0) + \tfrac13(0, 2) + \tfrac13(-2, -2) \) lies in \( P \). So the minimum is \( 0 \), attained only at the interior point \( (0, 0) \). The maximum of a convex function sits at vertices; its minimum need not.
:::
