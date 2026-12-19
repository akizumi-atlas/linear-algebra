# Gauges, Support Functions and Dual Norms

Chapter 16 §01 observed that the closed unit ball of every norm is convex and symmetric, and left the converse alone: does every convex, symmetric set arise as the unit ball of some norm? This section answers yes, by reading a norm off a convex set from the inside, the **gauge**. It then reads a function off a convex set from the outside, the **support function**, which turns §03's description of a closed convex set by half-spaces into a formula. Applied to a unit ball, the support function is the **dual norm**, the measurement Chapter 16 never gave to a linear functional, and the last part of the section proves that taking the dual twice returns the norm we started with.

**Throughout, the field is \( \nR \), and we work in \( \nR^n \), \( n \ge 1 \), with the dot product** \( \inner{\cvec{x}}{\cvec{y}} = \cvec{x}\tp\cvec{y} \) and its norm \( \norm{\cdot}_2 \). So everything proved in §03 is available, with \( V = \nR^n \). A symbol \( \norm{\cdot} \) without a subscript is an **arbitrary** norm on \( \nR^n \) in the sense of @def-norm, and \( B \) is its closed unit ball (@def-unit-ball). Interior points are meant in the sense of @def-interior-point, which does not depend on the norm. For a set \( K \) and a real \( t \), we write \( tK = \{t\cvec{x} : \cvec{x} \in K\} \).

## Gauges

Every norm can be read off its unit ball. By (N2), for \( t > 0 \) we have \( \norm{\cvec{x}} \le t \) exactly when \( \norm{\cvec{x}/t} \le 1 \), that is, when \( \cvec{x} \in tB \). Hence
\[
\norm{\cvec{x}} = \inf\{t > 0 : \cvec{x} \in tB\} ,
\]
the inflation factor by which \( B \) has to be blown up before it reaches \( \cvec{x} \). The right-hand side makes sense for sets that are not unit balls, and this is the formula to study.

*The gauge of a convex set measures a vector by how far the set must be inflated to reach it.*

::: {#def-gauge}
[Gauge]

Let \( K \subseteq \nR^n \) be convex, with \( \cvec{0} \) an **interior point** of \( K \). The **gauge** (or **Minkowski functional**) of \( K \) is the function \( p_K \colon \nR^n \to \nR \) given by
\[
p_K(\cvec{x}) = \inf\{t > 0 : \cvec{x} \in tK\} .
\]
:::

The infimum exists. Choose \( r > 0 \) with every \( \cvec{y} \) satisfying \( \norm{\cvec{y}}_2 < r \) in \( K \). If \( t > \norm{\cvec{x}}_2/r \), then \( \norm{\cvec{x}/t}_2 < r \), so \( \cvec{x}/t \in K \) and \( \cvec{x} \in tK \). So the set of admissible \( t \) is non-empty, and it is bounded below by \( 0 \); by **the completeness of \( \nR \), fact (A1) of Chapter 16's introduction**, it has a greatest lower bound, and
\[
0 \le p_K(\cvec{x}) \le \norm{\cvec{x}}_2/r \qquad \text{for every } \cvec{x} \in \nR^n .
\]
The interior point is what makes \( p_K \) finite. For the segment \( [-\cvec{e}_1, \cvec{e}_1] \subseteq \nR^2 \), which has no interior points, the vector \( \cvec{e}_2 \) lies in no multiple \( tK \), and the formula would give the infimum of the empty set.

::: {#prp-gauge-properties}
[Properties of the Gauge]

Let \( K \subseteq \nR^n \) be convex with \( \cvec{0} \) an interior point, and let \( \cvec{x} \in \nR^n \).

::: {.enumerate options="label=(\alph*)"}
1. \( \cvec{x} \in tK \) for **every** \( t > p_K(\cvec{x}) \).
2. \( p_K \) is sublinear (@def-sublinear-functional).
3. \( \{\cvec{x} : p_K(\cvec{x}) < 1\} \subseteq K \subseteq \{\cvec{x} : p_K(\cvec{x}) \le 1\} \).
4. If \( K \) is closed, then \( K = \{\cvec{x} : p_K(\cvec{x}) \le 1\} \).
:::
:::

::: {.idea}
Everything comes from one observation, (a): since \( \cvec{0} \in K \) and \( K \) is convex, shrinking a point of \( K \) towards \( \cvec{0} \) keeps it in \( K \), so the admissible \( t \) form a whole half-line. Subadditivity is then convexity applied to \( \cvec{x}/s \) and \( \cvec{y}/t \) with weights proportional to \( s \) and \( t \).
:::

::: {.proof}
(a) Let \( t > p_K(\cvec{x}) \). By the definition of an infimum there is \( s \) with \( p_K(\cvec{x}) \le s < t \) and \( \cvec{x} \in sK \), so \( \cvec{x}/s \in K \). Since \( \cvec{0} \in K \) and \( K \) is convex,
\[
\frac{\cvec{x}}{t} = \frac{s}{t}\cdot\frac{\cvec{x}}{s} + \Bigl(1 - \frac{s}{t}\Bigr)\cvec{0} \in K ,
\]
that is, \( \cvec{x} \in tK \).

(b) Let \( \lambda > 0 \). Since \( \lambda\cvec{x} \in tK \) exactly when \( \cvec{x} \in (t/\lambda)K \), the admissible \( t \) for \( \lambda\cvec{x} \) are \( \lambda \) times those for \( \cvec{x} \), and \( p_K(\lambda\cvec{x}) = \lambda p_K(\cvec{x}) \). For \( \lambda = 0 \), \( \cvec{0} \in tK \) for every \( t > 0 \), so \( p_K(\cvec{0}) = 0 \). For subadditivity, let \( \varepsilon > 0 \), \( s = p_K(\cvec{x}) + \varepsilon \) and \( t = p_K(\cvec{y}) + \varepsilon \). By (a), \( \cvec{x}/s \) and \( \cvec{y}/t \) lie in \( K \), so by convexity
\[
\frac{\cvec{x} + \cvec{y}}{s + t} = \frac{s}{s + t}\cdot\frac{\cvec{x}}{s} + \frac{t}{s + t}\cdot\frac{\cvec{y}}{t} \in K .
\]
Hence \( p_K(\cvec{x} + \cvec{y}) \le s + t = p_K(\cvec{x}) + p_K(\cvec{y}) + 2\varepsilon \), for every \( \varepsilon > 0 \), and so \( p_K(\cvec{x} + \cvec{y}) \le p_K(\cvec{x}) + p_K(\cvec{y}) \).

(c) If \( p_K(\cvec{x}) < 1 \), then \( \cvec{x} \in 1\cdot K \) by (a). If \( \cvec{x} \in K \), then \( t = 1 \) is admissible, so \( p_K(\cvec{x}) \le 1 \).

(d) Let \( p_K(\cvec{x}) \le 1 \). By (a), \( \cvec{x} \in (1 + 1/k)K \) for every \( k \ge 1 \), so the points \( \cvec{x}/(1 + 1/k) \) lie in \( K \). They converge to \( \cvec{x} \), and \( K \) is closed, so \( \cvec{x} \in K \). With (c) this gives \( K = \{p_K \le 1\} \).
:::

The gauge of a unit ball is its norm, by the computation that opened this section. A second example: for the rectangle \( K = [-2, 2] \times [-1, 1] \subseteq \nR^2 \), a vector lies in \( tK \) exactly when \( \lvert x_1\rvert \le 2t \) and \( \lvert x_2\rvert \le t \), so
\[
p_K(\cvec{x}) = \max\bigl(\tfrac12\lvert x_1\rvert,\ \lvert x_2\rvert\bigr) ,
\]
a weighted \( \infty \)-norm of the kind in @exm-induced-and-weighted-norms (b). At the degenerate extreme, \( K = \nR^n \) lies in every \( tK \), and \( p_K \) is identically \( 0 \): sublinear, but no norm.

The next theorem says exactly when a gauge is a norm. Its part (b) records the facts about unit balls that make the match perfect.

::: {#thm-gauge-is-norm}
[Convex Bodies and Norms]

::: {.enumerate options="label=(\alph*)"}
1. Let \( K \subseteq \nR^n \) be **closed, bounded, convex** and **symmetric** (\( -K = K \)), with \( \cvec{0} \) an interior point. Then \( p_K \) is a norm on \( \nR^n \), and its closed unit ball is \( K \).
2. Conversely, the closed unit ball \( B \) of any norm \( \norm{\cdot} \) on \( \nR^n \) is closed, bounded, convex and symmetric, with \( \cvec{0} \) an interior point, and \( p_B = \norm{\cdot} \).
:::

So the norms on \( \nR^n \) correspond one to one with the sets described in (a).
:::

::: {.idea}
Sublinearity is two thirds of a norm, and @prp-gauge-properties already has it. The missing third is absolute homogeneity for a scalar \( c < 0 \), which is what symmetry buys, and positive definiteness, which is what boundedness buys: a non-zero vector cannot fit inside every shrunken copy \( tK \) of a bounded set. Closedness makes the unit ball of \( p_K \) equal to \( K \) rather than squeezed between the two sets of @prp-gauge-properties (c).
:::

::: {.proof}
(a) By @prp-gauge-properties (b), \( p_K \) is sublinear, which gives (N3) and (N2) for \( c \ge 0 \). For \( c < 0 \), symmetry gives \( \cvec{x} \in tK \) if and only if \( -\cvec{x} \in t(-K) = tK \), so \( p_K(-\cvec{x}) = p_K(\cvec{x}) \) and \( p_K(c\cvec{x}) = \lvert c\rvert p_K(-\cvec{x}) = \lvert c\rvert p_K(\cvec{x}) \). For (N1), \( p_K \ge 0 \) by definition. Let \( R \) be such that \( \norm{\cvec{y}}_2 \le R \) for all \( \cvec{y} \in K \). If \( p_K(\cvec{x}) = 0 \), then \( \cvec{x} \in tK \) for every \( t > 0 \) by @prp-gauge-properties (a), so \( \norm{\cvec{x}}_2 \le tR \) for every \( t > 0 \), and \( \cvec{x} = \cvec{0} \). So \( p_K \) is a norm, and its closed unit ball \( \{p_K \le 1\} \) is \( K \) by @prp-gauge-properties (d).

(b) Chapter 16 §01 showed, right after @def-unit-ball, that \( B \) is convex and symmetric. By @thm-norm-equivalence there are constants \( 0 < m \le M \) with \( m\norm{\cvec{x}}_2 \le \norm{\cvec{x}} \le M\norm{\cvec{x}}_2 \). If \( \norm{\cvec{x}} \le 1 \), then \( \norm{\cvec{x}}_2 \le 1/m \), so \( B \) is bounded. If \( \norm{\cvec{x}}_2 < 1/M \), then \( \norm{\cvec{x}} < 1 \), so \( \cvec{0} \) is an interior point. If \( \cvec{x}_k \in B \) and \( \cvec{x}_k \to \cvec{x} \), then \( \lvert\norm{\cvec{x}_k} - \norm{\cvec{x}}\rvert \le \norm{\cvec{x}_k - \cvec{x}} \le M\norm{\cvec{x}_k - \cvec{x}}_2 \to 0 \) by @lem-reverse-triangle-norm, and \( \norm{\cvec{x}} \le 1 \) because a non-strict inequality survives the limit; so \( B \) is closed. Finally, \( \cvec{x} \in tB \) exactly when \( t \ge \norm{\cvec{x}} \), for \( t > 0 \), so \( p_B(\cvec{x}) = \norm{\cvec{x}} \) (for \( \cvec{x} = \cvec{0} \), the infimum of all \( t > 0 \) is \( 0 \)). This proves the theorem.
:::

**This is the converse of Chapter 16's "every unit ball is convex".** There, a norm produced a convex symmetric set, the ball of @def-unit-ball, and convexity was what the triangle inequality bought. Here a convex symmetric set produces a norm, and the triangle inequality is what convexity buys: the subadditivity step in @prp-gauge-properties (b) is the convexity of \( K \), used once. Norms and closed bounded symmetric convex sets with \( \cvec{0} \) inside are the same objects seen two ways, one analytic, one geometric.

Each hypothesis in (a) carries one clause of @def-norm, and dropping one breaks exactly that clause.

- **Drop symmetry.** The triangle \( T = \{\cvec{x} : x_1 \ge -1,\ x_2 \ge -1,\ x_1 + x_2 \le 1\} \), with vertices \( (-1,-1) \), \( (2,-1) \), \( (-1,2) \), is closed, bounded and convex, and contains the disc of radius \( \tfrac12 \) about \( \cvec{0} \). A vector lies in \( tT \) exactly when \( -x_1 \le t \), \( -x_2 \le t \) and \( x_1 + x_2 \le t \), so
\[
p_T(\cvec{x}) = \max\bigl(-x_1,\ -x_2,\ x_1 + x_2\bigr) ,
\]
which is never negative, since the three numbers add up to \( 0 \). This is sublinear and satisfies (N1), but \( p_T\bigl((1,1)\bigr) = 2 \) while \( p_T\bigl((-1,-1)\bigr) = 1 \), so (N2) fails at \( c = -1 \).
- **Drop boundedness.** The strip \( S = \{\cvec{x} \in \nR^2 : \lvert x_2\rvert \le 1\} \) is closed, convex and symmetric, and \( p_S(\cvec{x}) = \lvert x_2\rvert \). Now (N2) and (N3) hold but (N1) fails: \( p_S(\cvec{e}_1) = 0 \). This is the seminorm of @exm-norm-non-example (b).

::: {.check}
Let \( K \) be the open unit disc \( \{\cvec{x} \in \nR^2 : \norm{\cvec{x}}_2 < 1\} \), which is bounded, symmetric and convex (if \( \norm{\cvec{x}}_2, \norm{\cvec{y}}_2 < 1 \) and \( 0 \le t \le 1 \), then \( \norm{(1 - t)\cvec{x} + t\cvec{y}}_2 \le (1 - t)\norm{\cvec{x}}_2 + t\norm{\cvec{y}}_2 < 1 \)) but not closed. What is \( p_K \), and what is its closed unit ball?
:::

::: {.solution}
For \( t > 0 \), \( \cvec{x} \in tK \) exactly when \( \norm{\cvec{x}}_2 < t \), so the admissible \( t \) form the interval \( (\norm{\cvec{x}}_2, \infty) \) and \( p_K(\cvec{x}) = \norm{\cvec{x}}_2 \). So \( p_K \) is a norm after all, but its closed unit ball is the closed disc, not \( K \). Closedness is used only for the last claim of @thm-gauge-is-norm (a), through @prp-gauge-properties (d).
:::

## Support functions

§03 described a closed convex set from the outside: by @cor-closed-convex-halfspaces it is the intersection of the closed half-spaces containing it. For a fixed normal vector \( \cvec{y} \), the half-spaces \( \{\cvec{x} : \inner{\cvec{x}}{\cvec{y}} \le c\} \) containing \( K \) are those with \( c \ge \inner{\cvec{x}}{\cvec{y}} \) for every \( \cvec{x} \in K \), and the tightest of them has \( c = \sup_{\cvec{x} \in K}\inner{\cvec{x}}{\cvec{y}} \). That number, as a function of the direction \( \cvec{y} \), deserves a name.

*The support function of a set records, for each direction, how far the set reaches in that direction.*

::: {#def-support-function}
[Support Function]

Let \( K \subseteq \nR^n \) be **non-empty**. The **support function** of \( K \) is
\[
h_K(\cvec{y}) = \sup_{\cvec{x} \in K}\inner{\cvec{x}}{\cvec{y}} , \qquad \cvec{y} \in \nR^n ,
\]
with the value \( +\infty \) when the numbers \( \inner{\cvec{x}}{\cvec{y}} \), \( \cvec{x} \in K \), are unbounded above.
:::

When the numbers are bounded above, the supremum exists by (A1). If \( K \) is **bounded**, say \( \norm{\cvec{x}}_2 \le R \) on \( K \), then \( \inner{\cvec{x}}{\cvec{y}} \le R\norm{\cvec{y}}_2 \) by @thm-cauchy-schwarz, so \( h_K \) is real-valued. If \( K \) is **compact**, the supremum is a maximum by **the extreme value theorem, fact (A4) of Chapter 16's introduction**, since \( \cvec{x} \mapsto \inner{\cvec{x}}{\cvec{y}} \) is continuous: \( \lvert\inner{\cvec{x}}{\cvec{y}} - \inner{\cvec{x}'}{\cvec{y}}\rvert \le \norm{\cvec{x} - \cvec{x}'}_2\norm{\cvec{y}}_2 \). For a unit vector \( \cvec{y} \), the hyperplane \( \{\inner{\cdot}{\cvec{y}} = h_K(\cvec{y})\} \) is the one with normal \( \cvec{y} \) that touches \( K \) from outside, and \( h_K(\cvec{y}) \) is its signed distance from \( \cvec{0} \).

Some examples, each computed from the definition.

- **A point.** \( h_{\{\cvec{x}_0\}}(\cvec{y}) = \inner{\cvec{x}_0}{\cvec{y}} \), a linear function.
- **The Euclidean ball.** \( h_{B_2}(\cvec{y}) = \norm{\cvec{y}}_2 \): at most that by @thm-cauchy-schwarz, and attained at \( \cvec{x} = \cvec{y}/\norm{\cvec{y}}_2 \) when \( \cvec{y} \ne \cvec{0} \).
- **The standard simplex** \( \conv\{\cvec{e}_1, \dots, \cvec{e}_n\} \). By @thm-convex-hull-combinations its points are \( \sum_i t_i\cvec{e}_i \) with \( t_i \ge 0 \) and \( \sum_i t_i = 1 \), and \( \sum_i t_iy_i \le \max_i y_i \), with equality at a vertex \( \cvec{e}_k \) where \( y_k \) is largest. So \( h(\cvec{y}) = \max_i y_i \).
- **A segment.** \( h_{[-\cvec{e}_1, \cvec{e}_1]}(\cvec{y}) = \lvert y_1\rvert \) in \( \nR^2 \).
- **An unbounded set.** For the half-line \( \{t\cvec{e}_1 : t \ge 0\} \), \( h(\cvec{y}) = 0 \) if \( y_1 \le 0 \) and \( h(\cvec{y}) = +\infty \) if \( y_1 > 0 \).

::: {#prp-support-function-properties}
[Properties of the Support Function]

Let \( K, L \subseteq \nR^n \) be non-empty and bounded.

::: {.enumerate options="label=(\alph*)"}
1. \( h_K \) is sublinear.
2. If \( K \subseteq L \), then \( h_K \le h_L \).
3. \( h_{\conv K} = h_K \).
:::
:::

::: {.idea}
A supremum of linear functions of \( \cvec{y} \) inherits whatever inequalities each of them satisfies, which gives (a) and (b). For (c), a linear function takes on a convex combination a weighted average of its values, and an average never exceeds the largest value.
:::

::: {.proof}
(a) For \( \cvec{x} \in K \), \( \inner{\cvec{x}}{\cvec{y} + \cvec{z}} = \inner{\cvec{x}}{\cvec{y}} + \inner{\cvec{x}}{\cvec{z}} \le h_K(\cvec{y}) + h_K(\cvec{z}) \), and taking the supremum over \( \cvec{x} \) gives \( h_K(\cvec{y} + \cvec{z}) \le h_K(\cvec{y}) + h_K(\cvec{z}) \). For \( t > 0 \), \( \inner{\cvec{x}}{t\cvec{y}} = t\inner{\cvec{x}}{\cvec{y}} \), and a positive factor comes out of a supremum; for \( t = 0 \) both sides are \( 0 \), as \( K \ne \emptyset \).

(b) A supremum over a larger set is at least as large.

(c) Since \( K \subseteq \conv K \), (b) gives \( h_K \le h_{\conv K} \), once we know \( \conv K \) is bounded: it lies in the ball \( \{\norm{\cvec{x}}_2 \le R\} \), which is convex and contains \( K \) (@def-convex-hull). Conversely, by @thm-convex-hull-combinations a point of \( \conv K \) is \( \cvec{x} = \sum_i t_i\cvec{x}_i \) with \( \cvec{x}_i \in K \), \( t_i \ge 0 \), \( \sum_i t_i = 1 \), and then
\[
\inner{\cvec{x}}{\cvec{y}} = \sum_i t_i\inner{\cvec{x}_i}{\cvec{y}} \le \sum_i t_i\,h_K(\cvec{y}) = h_K(\cvec{y}) .
\]
So \( h_{\conv K} \le h_K \).
:::

::: {.warning}
**A support function cannot see gaps.** The two-point set \( \{\cvec{e}_1, -\cvec{e}_1\} \) and the segment \( [-\cvec{e}_1, \cvec{e}_1] \) in \( \nR^2 \) have the same support function \( \lvert y_1\rvert \), by @prp-support-function-properties (c). So \( h_K \) does not determine \( K \) in general; it determines only the convex hull, and the next theorem shows that among closed convex sets it determines the set.
:::

Here is the promised formula. It is @cor-closed-convex-halfspaces with the family of half-spaces indexed by their normals.

::: {#thm-support-function-determines}
[The Support Function Determines a Closed Convex Set]

Let \( K, L \subseteq \nR^n \) be non-empty, closed and convex. Then

::: {.enumerate options="label=(\alph*)"}
1. \( K = \{\cvec{x} \in \nR^n : \inner{\cvec{x}}{\cvec{y}} \le h_K(\cvec{y}) \text{ for every } \cvec{y} \in \nR^n\} \);
2. \( K \subseteq L \) if and only if \( h_K(\cvec{y}) \le h_L(\cvec{y}) \) for every \( \cvec{y} \); in particular \( K = L \) if and only if \( h_K = h_L \).
:::

Here \( h_K \) and \( h_L \) may take the value \( +\infty \), with \( a \le +\infty \) for every \( a \).
:::

::: {.idea}
Part (a) is @cor-closed-convex-halfspaces, with the half-space for the normal \( \cvec{y} \) chosen as tight as possible, at level \( h_K(\cvec{y}) \). Part (b) then compares the two families of half-spaces normal by normal.
:::

::: {.proof}
(a) Every \( \cvec{x} \in K \) satisfies \( \inner{\cvec{x}}{\cvec{y}} \le h_K(\cvec{y}) \) by definition. Conversely let \( \cvec{x} \notin K \). By @thm-separation-point there is \( \cvec{a} \ne \cvec{0} \) with \( \inner{\cvec{a}}{\cvec{z}} \le \inner{\cvec{a}}{\cvec{x}} - \norm{\cvec{a}}_2^2 \) for all \( \cvec{z} \in K \). Hence \( h_K(\cvec{a}) \le \inner{\cvec{a}}{\cvec{x}} - \norm{\cvec{a}}_2^2 < \inner{\cvec{x}}{\cvec{a}} \), and \( \cvec{x} \) violates the condition at \( \cvec{y} = \cvec{a} \).

(b) If \( K \subseteq L \), then \( h_K \le h_L \) because a supremum over a larger set is at least as large. Conversely, suppose \( h_K \le h_L \) and let \( \cvec{x} \in K \). For every \( \cvec{y} \), \( \inner{\cvec{x}}{\cvec{y}} \le h_K(\cvec{y}) \le h_L(\cvec{y}) \), so \( \cvec{x} \in L \) by (a) applied to \( L \). The last statement follows by applying this in both directions.
:::

## Polar sets

The condition \( h_K(\cvec{y}) \le 1 \) cuts out a set of directions, and that set turns out to be a mirror image of \( K \).

::: {#def-polar-set}
[Polar Set]

The **polar** of a set \( K \subseteq \nR^n \) is
\[
K^{\circ} = \{\cvec{y} \in \nR^n : \inner{\cvec{x}}{\cvec{y}} \le 1 \text{ for every } \cvec{x} \in K\} .
\]
:::

For non-empty \( K \), \( K^{\circ} = \{\cvec{y} : h_K(\cvec{y}) \le 1\} \). The polar is always closed, convex and contains \( \cvec{0} \), being an intersection of closed half-spaces \( \{\cvec{y} : \inner{\cvec{x}}{\cvec{y}} \le 1\} \), one for each \( \cvec{x} \in K \). Two examples:

- \( (B_2)^{\circ} = B_2 \), because \( h_{B_2}(\cvec{y}) = \norm{\cvec{y}}_2 \).
- For the single point \( K = \{\cvec{e}_1\} \) in \( \nR^2 \), \( K^{\circ} = \{\cvec{y} : y_1 \le 1\} \), a half-plane. Its polar consists of the \( \cvec{x} \) with \( x_1y_1 + x_2y_2 \le 1 \) whenever \( y_1 \le 1 \). Letting \( y_2 \) run over \( \nR \) forces \( x_2 = 0 \), letting \( y_1 \to -\infty \) forces \( x_1 \ge 0 \), and \( y_1 = 1 \) forces \( x_1 \le 1 \). So \( K^{\circ\circ} \) is the segment \( [\cvec{0}, \cvec{e}_1] \), which is not \( K \).

The second example shows what the theorem must assume.

::: {#thm-bipolar}
[Bipolar Theorem]

Let \( K \subseteq \nR^n \) be closed and convex with \( \cvec{0} \in K \). Then \( K^{\circ\circ} = K \).
:::

::: {.idea}
One inclusion is the definition read twice. For the other, cut a point \( \cvec{x} \notin K \) off with @thm-separation-point, and rescale the normal so that \( K \) lies in \( \{\inner{\cdot}{\cvec{b}} \le 1\} \) while \( \cvec{x} \) does not. That rescaled normal lies in \( K^{\circ} \) and witnesses \( \cvec{x} \notin K^{\circ\circ} \); the rescaling needs \( \cvec{0} \in K \).
:::

::: {.proof}
\( (\supseteq) \) Let \( \cvec{x} \in K \). For every \( \cvec{y} \in K^{\circ} \), \( \inner{\cvec{x}}{\cvec{y}} \le 1 \) by the definition of \( K^{\circ} \). Hence \( \cvec{x} \in K^{\circ\circ} \).

\( (\subseteq) \) Let \( \cvec{x} \notin K \). By @thm-separation-point there is \( \cvec{a} \ne \cvec{0} \) with \( \inner{\cvec{a}}{\cvec{z}} \le \inner{\cvec{a}}{\cvec{x}} - \norm{\cvec{a}}_2^2 \) for all \( \cvec{z} \in K \). Put \( s = \sup_{\cvec{z} \in K}\inner{\cvec{a}}{\cvec{z}} \), which exists by (A1); since \( \cvec{0} \in K \), \( s \ge 0 \), and \( s < \inner{\cvec{a}}{\cvec{x}} \). If \( s > 0 \), let \( \cvec{b} = \cvec{a}/s \). Then \( \inner{\cvec{z}}{\cvec{b}} \le 1 \) for all \( \cvec{z} \in K \), so \( \cvec{b} \in K^{\circ} \), while \( \inner{\cvec{x}}{\cvec{b}} > 1 \). If \( s = 0 \), then \( \inner{\cvec{a}}{\cvec{x}} > 0 \); let \( \cvec{b} = 2\cvec{a}/\inner{\cvec{a}}{\cvec{x}} \). Then \( \inner{\cvec{z}}{\cvec{b}} \le 0 \le 1 \) on \( K \), so \( \cvec{b} \in K^{\circ} \), while \( \inner{\cvec{x}}{\cvec{b}} = 2 > 1 \). In both cases \( \cvec{x} \notin K^{\circ\circ} \).
:::

The hypothesis \( \cvec{0} \in K \) was used to make \( s \ge 0 \), so that dividing by \( s \) keeps the direction of the inequality; the counterexample \( \{\cvec{e}_1\} \) above is exactly a closed convex set without it.

## Dual norms

Chapter 16 measured vectors (@def-norm) and matrices (@def-operator-norm). A third kind of object sits between them and was never measured: a linear functional on \( \nR^n \), which by @thm-functionals-on-fn is \( \cvec{x} \mapsto \cvec{y}\tp\cvec{x} = \inner{\cvec{x}}{\cvec{y}} \) for exactly one \( \cvec{y} \). How big is it?

When \( \cvec{x} \) is measured by \( \norm{\cdot}_2 \), @thm-cauchy-schwarz answers: \( \lvert\inner{\cvec{x}}{\cvec{y}}\rvert \le \norm{\cvec{x}}_2\norm{\cvec{y}}_2 \), and the constant \( \norm{\cvec{y}}_2 \) is the best possible. When \( \cvec{x} \) is measured by another norm, the question is the same — what is the smallest \( c \) with \( \lvert\inner{\cvec{x}}{\cvec{y}}\rvert \le c\norm{\cvec{x}} \) for every \( \cvec{x} \)? — and the answer is the largest value of \( \inner{\cvec{x}}{\cvec{y}} \) over the unit ball. That is the support function of \( B \), and it is also the operator norm of the \( 1 \times n \) matrix \( \cvec{y}\tp \). An expression that turns up three ways deserves a name.

*The dual norm of \( \cvec{y} \) is the most that the functional \( \inner{\cdot}{\cvec{y}} \) can extract from a vector of norm at most one.*

::: {#def-dual-norm}
[Dual Norm]

Let \( \norm{\cdot} \) be a norm on \( \nR^n \), with closed unit ball \( B \). The **dual norm** of \( \norm{\cdot} \) is the function \( \norm{\cdot}_{*} \colon \nR^n \to \nR \) given by
\[
\norm{\cvec{y}}_{*} = \max\{\inner{\cvec{x}}{\cvec{y}} : \cvec{x} \in \nR^n,\ \norm{\cvec{x}} \le 1\} = h_B(\cvec{y}) .
\]
:::

The maximum exists. By @thm-gauge-is-norm (b), \( B \) is non-empty, closed and bounded, hence compact by @cor-closed-bounded-compact, which rests on **fact (A3) of Chapter 16's introduction**; and \( \cvec{x} \mapsto \inner{\cvec{x}}{\cvec{y}} \) is continuous, so by **the extreme value theorem, fact (A4)**, it attains its maximum on \( B \).

In words: fix \( \cvec{y} \), let \( \cvec{x} \) range over the vectors that the **given** norm calls short, and record the largest value of \( \inner{\cvec{x}}{\cvec{y}} \). The inner product is part of the definition, and so is the norm; changing either changes \( \norm{\cdot}_{*} \). No absolute value is needed in the maximum: \( B \) is symmetric, so replacing \( \cvec{x} \) by \( -\cvec{x} \) shows that the largest value of \( \inner{\cvec{x}}{\cvec{y}} \) on \( B \) is also the largest value of \( \lvert\inner{\cvec{x}}{\cvec{y}}\rvert \).

::: {#prp-dual-norm-properties}
[Properties of the Dual Norm]

Let \( \norm{\cdot} \) be a norm on \( \nR^n \), with closed unit ball \( B \).

::: {.enumerate options="label=(\alph*)"}
1. \( \norm{\cdot}_{*} \) is a norm on \( \nR^n \).
2. \( \lvert\inner{\cvec{x}}{\cvec{y}}\rvert \le \norm{\cvec{x}}\,\norm{\cvec{y}}_{*} \) for all \( \cvec{x}, \cvec{y} \), and \( \norm{\cvec{y}}_{*} \) is the smallest constant \( c \) with \( \lvert\inner{\cvec{x}}{\cvec{y}}\rvert \le c\norm{\cvec{x}} \) for every \( \cvec{x} \).
3. \( \norm{\cvec{y}}_{*} \) is the operator norm (@def-operator-norm) of the \( 1 \times n \) matrix \( \cvec{y}\tp \), with \( \norm{\cdot} \) on \( \nR^n \) and \( \lvert\cdot\rvert \) on \( \nR \).
4. The closed unit ball of \( \norm{\cdot}_{*} \) is the polar \( B^{\circ} \).
:::
:::

::: {.idea}
Each norm axiom for \( \norm{\cdot}_{*} \) is checked one \( \cvec{x} \in B \) at a time and then survives the maximum; (N1) needs a good test vector, \( \cvec{y} \) itself rescaled into \( B \). For (b), rescale any \( \cvec{x} \ne \cvec{0} \) into \( B \). Parts (c) and (d) only compare definitions.
:::

::: {.proof}
(a) (N1): \( \cvec{x} = \cvec{0} \in B \) gives \( \norm{\cvec{y}}_{*} \ge 0 \). If \( \cvec{y} \ne \cvec{0} \), then \( \cvec{x} = \cvec{y}/\norm{\cvec{y}} \in B \) gives \( \norm{\cvec{y}}_{*} \ge \norm{\cvec{y}}_2^2/\norm{\cvec{y}} > 0 \). (N2): for \( c \ge 0 \), \( \max_B\inner{\cvec{x}}{c\cvec{y}} = c\max_B\inner{\cvec{x}}{\cvec{y}} \); for \( c < 0 \), \( \inner{\cvec{x}}{c\cvec{y}} = \lvert c\rvert\inner{-\cvec{x}}{\cvec{y}} \), and \( -\cvec{x} \) runs over \( B \) as \( \cvec{x} \) does, by (N2) for \( \norm{\cdot} \). (N3): for \( \cvec{x} \in B \), \( \inner{\cvec{x}}{\cvec{y} + \cvec{z}} = \inner{\cvec{x}}{\cvec{y}} + \inner{\cvec{x}}{\cvec{z}} \le \norm{\cvec{y}}_{*} + \norm{\cvec{z}}_{*} \); take the maximum over \( \cvec{x} \).

(b) For \( \cvec{x} = \cvec{0} \) there is nothing to prove. For \( \cvec{x} \ne \cvec{0} \), \( \cvec{x}/\norm{\cvec{x}} \in B \), so \( \pm\inner{\cvec{x}}{\cvec{y}}/\norm{\cvec{x}} = \inner{\pm\cvec{x}/\norm{\cvec{x}}}{\cvec{y}} \le \norm{\cvec{y}}_{*} \), using that \( B \) is symmetric. If \( c \) is any constant with \( \lvert\inner{\cvec{x}}{\cvec{y}}\rvert \le c\norm{\cvec{x}} \) for all \( \cvec{x} \), then \( \inner{\cvec{x}}{\cvec{y}} \le c \) on \( B \), so \( \norm{\cvec{y}}_{*} \le c \).

(c) By @def-operator-norm and the equivalent descriptions that follow it in Chapter 16 §03, the operator norm of \( \cvec{y}\tp \) is \( \max\{\lvert\cvec{y}\tp\cvec{x}\rvert : \norm{\cvec{x}} \le 1\} \), which is \( \norm{\cvec{y}}_{*} \) by the remark after @def-dual-norm.

(d) \( \norm{\cvec{y}}_{*} \le 1 \) exactly when \( \inner{\cvec{x}}{\cvec{y}} \le 1 \) for every \( \cvec{x} \in B \), which is the definition of \( \cvec{y} \in B^{\circ} \) (@def-polar-set).
:::

Part (b) is Cauchy–Schwarz for an arbitrary norm, with the price that the two factors are measured differently. Now the three norms of Chapter 16.

::: {#prp-dual-of-one-two-infinity}
[Duals of the 1-, 2- and Infinity-Norms]

On \( \nR^n \) with the dot product,

::: {.enumerate options="label=(\alph*)"}
1. the dual of \( \norm{\cdot}_1 \) is \( \norm{\cdot}_\infty \);
2. the dual of \( \norm{\cdot}_\infty \) is \( \norm{\cdot}_1 \);
3. the dual of \( \norm{\cdot}_2 \) is \( \norm{\cdot}_2 \).
:::
:::

::: {.idea}
Each part is an upper bound and a witness, the same pattern as @thm-operator-norm-formulas. For the \( 1 \)-norm, all of the budget \( \norm{\cvec{x}}_1 \le 1 \) goes on the coordinate where \( \lvert y_k\rvert \) is largest. For the \( \infty \)-norm, every coordinate can be spent at once, each with the sign of \( y_i \), so nothing cancels. For the \( 2 \)-norm, the witness is \( \cvec{y} \) itself, rescaled.
:::

::: {.proof}
(a) For \( \norm{\cvec{x}}_1 \le 1 \), \( \inner{\cvec{x}}{\cvec{y}} \le \sum_i\lvert x_i\rvert\lvert y_i\rvert \le \norm{\cvec{y}}_\infty\sum_i\lvert x_i\rvert \le \norm{\cvec{y}}_\infty \). Choose \( k \) with \( \lvert y_k\rvert = \norm{\cvec{y}}_\infty \), and let \( \cvec{x} = \pm\cvec{e}_k \) with the sign of \( y_k \) (either sign if \( y_k = 0 \)). Then \( \norm{\cvec{x}}_1 = 1 \) and \( \inner{\cvec{x}}{\cvec{y}} = \lvert y_k\rvert = \norm{\cvec{y}}_\infty \).

(b) For \( \norm{\cvec{x}}_\infty \le 1 \), \( \inner{\cvec{x}}{\cvec{y}} \le \sum_i\lvert x_i\rvert\lvert y_i\rvert \le \sum_i\lvert y_i\rvert = \norm{\cvec{y}}_1 \). Let \( x_i = 1 \) if \( y_i \ge 0 \) and \( x_i = -1 \) if \( y_i < 0 \). Then \( \norm{\cvec{x}}_\infty = 1 \) and \( \inner{\cvec{x}}{\cvec{y}} = \sum_i\lvert y_i\rvert = \norm{\cvec{y}}_1 \).

(c) For \( \norm{\cvec{x}}_2 \le 1 \), \( \inner{\cvec{x}}{\cvec{y}} \le \norm{\cvec{x}}_2\norm{\cvec{y}}_2 \le \norm{\cvec{y}}_2 \) by @thm-cauchy-schwarz. For \( \cvec{y} \ne \cvec{0} \), \( \cvec{x} = \cvec{y}/\norm{\cvec{y}}_2 \) gives equality; for \( \cvec{y} = \cvec{0} \) both sides are \( 0 \).
:::

So the \( 1 \)- and \( \infty \)-norms are each other's duals, and the Euclidean norm is its own. In the language of polars, (a) and (b) say \( (B_1)^{\circ} = B_\infty \) and \( (B_\infty)^{\circ} = B_1 \): the diamond and the square of Chapter 16's picture are polar to each other, and the disc is polar to itself. Part (b) of @prp-dual-norm-properties now reads \( \lvert\inner{\cvec{x}}{\cvec{y}}\rvert \le \norm{\cvec{x}}_1\norm{\cvec{y}}_\infty \), the simplest of a family of inequalities. The general member pairs \( \norm{\cdot}_p \) with \( \norm{\cdot}_q \), \( \tfrac1p + \tfrac1q = 1 \); it is **Hölder's inequality**, and §11 of this chapter proves it and deduces that the dual of \( \norm{\cdot}_p \) is \( \norm{\cdot}_q \) for every \( 1 < p < \infty \). The degenerate case \( n = 1 \) is worth one line: every norm on \( \nR \) is \( \norm{x} = a\lvert x\rvert \) with \( a > 0 \), its ball is \( [-1/a, 1/a] \), and \( \norm{y}_{*} = \lvert y\rvert/a \).

**A non-example by minimal change.** Keep the formula \( \max_K\inner{\cvec{x}}{\cvec{y}} \), and replace the symmetric ball by the triangle \( K = \conv\{(-1,-1), (2,-1), (-1,2)\} \), which is compact and convex and has \( \cvec{0} \) inside. By @prp-support-function-properties (c), \( h_K(\cvec{y}) \) is the largest of \( -y_1 - y_2 \), \( 2y_1 - y_2 \) and \( -y_1 + 2y_2 \). It is sublinear by @prp-support-function-properties (a), and positive at every \( \cvec{y} \ne \cvec{0} \), since the three numbers add up to \( 0 \) and are not all zero. But \( h_K(\cvec{e}_1) = 2 \) and \( h_K(-\cvec{e}_1) = 1 \), so (N2) fails at \( c = -1 \). Symmetry of the ball is exactly what makes a dual norm a norm.

Why this definition, and not another? The measurement of a functional must be compatible with the measurement of its inputs, in the sense that \( \lvert\inner{\cvec{x}}{\cvec{y}}\rvert \le c\norm{\cvec{x}} \) for every \( \cvec{x} \), and @prp-dual-norm-properties (b) says that \( \norm{\cvec{y}}_{*} \) is the **smallest** compatible \( c \). Any larger choice would be a bound, not a measurement. Abstractly, the dual norm lives on the dual space: for \( \varphi \in (\nR^n)^{*} \) one would put \( \norm{\varphi} = \max_{\norm{\cvec{x}} \le 1}\varphi(\cvec{x}) \), and the dot product is used only to name \( \varphi \) by a vector, through @thm-functionals-on-fn. That is why a different inner product on \( \nR^n \) gives a different formula for "the same" dual norm. The name is standard: the dual space carries the dual norm.

::: {.warning}
**A larger norm has a smaller dual.** If \( \norm{\cvec{x}}_a \le \norm{\cvec{x}}_b \) for all \( \cvec{x} \), then the ball of \( \norm{\cdot}_b \) lies inside the ball of \( \norm{\cdot}_a \), and a maximum over a smaller set is smaller: \( \norm{\cvec{y}}_{b*} \le \norm{\cvec{y}}_{a*} \). For instance \( N(\cvec{x}) = 2\norm{\cvec{x}}_2 \) has ball of radius \( \tfrac12 \) and dual \( N_{*}(\cvec{y}) = \tfrac12\norm{\cvec{y}}_2 \), not \( 2\norm{\cvec{y}}_2 \). Scaling a norm up scales its dual down.
:::

Chapter 16 measured vectors and matrices but never a linear functional; @def-dual-norm fills that gap, and @prp-dual-norm-properties (c) shows it is exactly an operator norm of Chapter 16, the one for \( 1 \times n \) matrices. The one question it leaves open is whether the construction loses information.

## The dual of the dual

Apply the construction twice. Since \( \norm{\cdot}_{*} \) is a norm, it has a dual \( \norm{\cdot}_{**} \), and the natural guess is that we are back where we started. For the three norms of @prp-dual-of-one-two-infinity this is visible: \( 1 \to \infty \to 1 \) and \( 2 \to 2 \to 2 \). In general it is a theorem, and its proof is a supporting hyperplane.

::: {#thm-dual-dual-norm}
[The Dual of the Dual Norm]

For every norm \( \norm{\cdot} \) on \( \nR^n \), \( \norm{\cdot}_{**} = \norm{\cdot} \).
:::

::: {.idea}
One inequality is Cauchy–Schwarz for dual norms. For the other, take \( \cvec{x} \) on the unit sphere of \( \norm{\cdot} \). It is on the edge of the ball \( B \), so §03 provides a supporting hyperplane of \( B \) at \( \cvec{x} \). Its normal \( \cvec{a} \) is a direction in which \( B \) reaches no further than \( \cvec{x} \) does, so the maximum defining \( \norm{\cvec{a}}_{*} \) is attained **at** \( \cvec{x} \); rescaling \( \cvec{a} \) produces a functional of dual norm \( 1 \) that takes the value \( 1 \) at \( \cvec{x} \).
:::

::: {.proof}
Let \( \cvec{x} \in \nR^n \). For every \( \cvec{y} \) with \( \norm{\cvec{y}}_{*} \le 1 \), @prp-dual-norm-properties (b) gives \( \inner{\cvec{x}}{\cvec{y}} \le \norm{\cvec{x}}\norm{\cvec{y}}_{*} \le \norm{\cvec{x}} \). By @def-dual-norm applied to \( \norm{\cdot}_{*} \), whose unit ball is \( \{\cvec{y} : \norm{\cvec{y}}_{*} \le 1\} \), this says \( \norm{\cvec{x}}_{**} \le \norm{\cvec{x}} \).

For the reverse inequality, both sides vanish at \( \cvec{x} = \cvec{0} \), and both are absolutely homogeneous, so it suffices to take \( \norm{\cvec{x}} = 1 \). Then \( \cvec{x} \in B \), but \( \cvec{x} \) is not an interior point of \( B \): the vectors \( (1 + 1/k)\cvec{x} \) have norm \( 1 + 1/k > 1 \) and \( \norm{(1 + 1/k)\cvec{x} - \cvec{x}}_2 = \norm{\cvec{x}}_2/k \to 0 \). By @thm-supporting-hyperplane, applied to the convex set \( B \) and the point \( \cvec{x} \), there is \( \cvec{a} \ne \cvec{0} \) with \( \inner{\cvec{z}}{\cvec{a}} \le \inner{\cvec{x}}{\cvec{a}} \) for every \( \cvec{z} \in B \). Since \( \cvec{x} \in B \), the maximum in @def-dual-norm is attained at \( \cvec{x} \):
\[
\norm{\cvec{a}}_{*} = \max_{\cvec{z} \in B}\inner{\cvec{z}}{\cvec{a}} = \inner{\cvec{x}}{\cvec{a}} .
\]
By @prp-dual-norm-properties (a), \( \norm{\cvec{a}}_{*} > 0 \). Let \( \cvec{y} = \cvec{a}/\norm{\cvec{a}}_{*} \). Then \( \norm{\cvec{y}}_{*} = 1 \) and \( \inner{\cvec{x}}{\cvec{y}} = 1 \). Hence \( \norm{\cvec{x}}_{**} \ge 1 = \norm{\cvec{x}} \). This proves the theorem.
:::

Alternatively, the vector \( \cvec{y} \) can be obtained from Hahn–Banach. @cor-hahn-banach-norm, applied to \( U = \Span(\cvec{x}) \) and \( f(t\cvec{x}) = t\norm{\cvec{x}} \), gives a functional \( F \) with \( F(\cvec{x}) = \norm{\cvec{x}} \) and \( \lvert F\rvert \le \norm{\cdot} \); writing \( F = \inner{\cdot}{\cvec{y}} \) by @thm-functionals-on-fn, the second property says \( \norm{\cvec{y}}_{*} \le 1 \) by @prp-dual-norm-properties (b), so \( \norm{\cvec{x}}_{**} \ge \inner{\cvec{x}}{\cvec{y}} = \norm{\cvec{x}} \). So the analytic and the geometric forms of §03 each prove the theorem, which is one more sign that they are the same fact.

Read with the definition of \( \norm{\cdot}_{**} \) unwound, the theorem is a formula for the original norm.

::: {#cor-norm-as-max}
[A Norm Is a Maximum of Linear Functions]

For every norm \( \norm{\cdot} \) on \( \nR^n \) and every \( \cvec{x} \in \nR^n \),
\[
\norm{\cvec{x}} = \max\{\inner{\cvec{x}}{\cvec{y}} : \norm{\cvec{y}}_{*} \le 1\} ,
\]
and when \( \cvec{x} \ne \cvec{0} \) the maximum is attained at some \( \cvec{y} \) with \( \norm{\cvec{y}}_{*} = 1 \).
:::

::: {.proof}
The right-hand side is \( \norm{\cvec{x}}_{**} \) by @def-dual-norm applied to \( \norm{\cdot}_{*} \), and it equals \( \norm{\cvec{x}} \) by @thm-dual-dual-norm. For \( \cvec{x} \ne \cvec{0} \), the proof of @thm-dual-dual-norm, applied to \( \cvec{x}/\norm{\cvec{x}} \), produced \( \cvec{y} \) with \( \norm{\cvec{y}}_{*} = 1 \) and \( \inner{\cvec{x}/\norm{\cvec{x}}}{\cvec{y}} = 1 \), so \( \inner{\cvec{x}}{\cvec{y}} = \norm{\cvec{x}} \).
:::

So every norm is the support function of the unit ball of its dual, \( \norm{\cdot} = h_{\{\cvec{y} : \norm{\cvec{y}}_{*} \le 1\}} \): a maximum of the linear functions \( \cvec{x} \mapsto \inner{\cvec{x}}{\cvec{y}} \), one for each \( \cvec{y} \) in a compact set. §10 of this chapter shows that a pointwise maximum of linear functions is always convex, and norms (their convexity was already the triangle inequality) are among its first examples.

::: {.check}
For \( \cvec{x} = (3, -4) \), find a \( \cvec{y} \) with \( \norm{\cvec{y}}_\infty = 1 \) and \( \inner{\cvec{x}}{\cvec{y}} = \norm{\cvec{x}}_1 \), and a \( \cvec{y} \) with \( \norm{\cvec{y}}_1 = 1 \) and \( \inner{\cvec{x}}{\cvec{y}} = \norm{\cvec{x}}_\infty \).
:::

::: {.solution}
The dual of \( \norm{\cdot}_1 \) is \( \norm{\cdot}_\infty \) (@prp-dual-of-one-two-infinity (a)), so the first \( \cvec{y} \) is a sign vector: \( \cvec{y} = (1, -1) \) gives \( 3 + 4 = 7 = \norm{\cvec{x}}_1 \). The dual of \( \norm{\cdot}_\infty \) is \( \norm{\cdot}_1 \), so the second \( \cvec{y} \) puts all its weight on the largest coordinate: \( \cvec{y} = (0, -1) \) gives \( 4 = \norm{\cvec{x}}_\infty \). Each is the witness from the proof of @prp-dual-of-one-two-infinity, with the roles of \( \cvec{x} \) and \( \cvec{y} \) exchanged.
:::

## Operator norms as maxima of bilinear values

The corollary also rewrites Chapter 16's operator norm. Fix a norm \( \norm{\cdot}_\alpha \) on \( \nR^n \) and a norm \( \norm{\cdot}_\beta \) on \( \nR^m \), and write \( \norm{\A}_{\alpha\to\beta} \) for the operator norm of \( \A \in M_{m\times n}(\nR) \) that they induce (@def-operator-norm). By the equivalent descriptions after that definition, \( \norm{\A}_{\alpha\to\beta} = \max\{\norm{\A\cvec{x}}_\beta : \norm{\cvec{x}}_\alpha \le 1\} \).

::: {#prp-operator-norm-bilinear}
[Operator Norms through Dual Norms]

Let \( \A \in M_{m \times n}(\nR) \), and let \( \norm{\cdot}_\alpha \), \( \norm{\cdot}_\beta \) be norms on \( \nR^n \) and \( \nR^m \), with duals \( \norm{\cdot}_{\alpha*} \) and \( \norm{\cdot}_{\beta*} \). Then

::: {.enumerate options="label=(\alph*)"}
1. \( \norm{\A}_{\alpha\to\beta} = \max\{\cvec{y}\tp\A\cvec{x} : \norm{\cvec{x}}_\alpha \le 1,\ \norm{\cvec{y}}_{\beta*} \le 1\} \);
2. \( \norm{\A\tp}_{\beta*\to\alpha*} = \norm{\A}_{\alpha\to\beta} \).
:::
:::

::: {.idea}
Write the outer norm \( \norm{\A\cvec{x}}_\beta \) as a maximum over its dual ball by @cor-norm-as-max, and the operator norm becomes one maximum over pairs \( (\cvec{x}, \cvec{y}) \). Since \( \cvec{y}\tp\A\cvec{x} = \cvec{x}\tp\A\tp\cvec{y} \), the same double maximum, taken with \( \cvec{x} \) innermost, is the operator norm of \( \A\tp \), which gives (b).
:::

::: {.proof}
(a) For \( \norm{\cvec{x}}_\alpha \le 1 \), @cor-norm-as-max in \( \nR^m \) gives \( \norm{\A\cvec{x}}_\beta = \max\{\cvec{y}\tp\A\cvec{x} : \norm{\cvec{y}}_{\beta*} \le 1\} \). So every value \( \cvec{y}\tp\A\cvec{x} \) in the set is at most \( \norm{\A\cvec{x}}_\beta \le \norm{\A}_{\alpha\to\beta} \). Conversely, choose \( \cvec{x}_0 \) with \( \norm{\cvec{x}_0}_\alpha \le 1 \) and \( \norm{\A\cvec{x}_0}_\beta = \norm{\A}_{\alpha\to\beta} \), which exists by @lem-operator-norm-attained, and then \( \cvec{y}_0 \) attaining the maximum for \( \norm{\A\cvec{x}_0}_\beta \). The value \( \cvec{y}_0\tp\A\cvec{x}_0 \) equals \( \norm{\A}_{\alpha\to\beta} \), so the maximum exists and has this value.

(b) By the equivalent descriptions after @def-operator-norm, and then @def-dual-norm for \( \norm{\cdot}_{\alpha*} \),
\[
\norm{\A\tp}_{\beta*\to\alpha*}
= \max_{\norm{\cvec{y}}_{\beta*} \le 1}\norm{\A\tp\cvec{y}}_{\alpha*}
= \max_{\norm{\cvec{y}}_{\beta*} \le 1}\ \max_{\norm{\cvec{x}}_\alpha \le 1}\inner{\cvec{x}}{\A\tp\cvec{y}} .
\]
Since \( \inner{\cvec{x}}{\A\tp\cvec{y}} = \cvec{x}\tp\A\tp\cvec{y} = \cvec{y}\tp\A\cvec{x} \), this is the maximum in (a).
:::

With \( \alpha = \beta = \infty \), part (b) and @prp-dual-of-one-two-infinity say \( \norm{\A\tp}_1 = \norm{\A}_\infty \): the largest column sum of \( \A\tp \) is the largest row sum of \( \A \), which is also what @thm-operator-norm-formulas gives directly. With \( \alpha = \beta = 2 \) it says \( \norm{\A\tp}_2 = \norm{\A}_2 \), that is, \( \sigma_1(\A\tp) = \sigma_1(\A) \). For the matrix \( \A = \begin{psmallmatrix} 3 & 0 \\ 4 & 5\end{psmallmatrix} \) of @exm-three-norms-of-a-matrix, \( \norm{\A}_1 = 7 \) and \( \norm{\A}_\infty = 9 \). Its transpose \( \begin{psmallmatrix} 3 & 4 \\ 0 & 5\end{psmallmatrix} \) has column sums \( 3 \) and \( 9 \) and row sums \( 7 \) and \( 5 \), so \( \norm{\A\tp}_1 = 9 = \norm{\A}_\infty \) and \( \norm{\A\tp}_\infty = 7 = \norm{\A}_1 \), as (b) predicts.

## Exercises

### A. Check your understanding

:::: {#exr-gauges-support-functions-dual-norms-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. Define the gauge \( p_K \), the support function \( h_K \) and the dual norm \( \norm{\cdot}_{*} \), stating what each needs of the set or norm involved.
2. Determine whether the following statement is correct, and justify your answer: the support function of every non-empty bounded subset of \( \nR^2 \) is a norm.
3. What is the dual of \( \norm{\cdot}_\infty \) on \( \nR^n \)? What is the dual of that?
4. Which result of §03 does the proof of @thm-dual-dual-norm use, and at which point?
5. Determine whether the following statement is correct, and justify your answer: \( K^{\circ\circ} = K \) for every non-empty closed convex \( K \subseteq \nR^n \).
:::
::::

::: {.solution}
(a) For \( K \) convex with \( \cvec{0} \) an interior point, \( p_K(\cvec{x}) = \inf\{t > 0 : \cvec{x} \in tK\} \) (@def-gauge). For \( K \) non-empty, \( h_K(\cvec{y}) = \sup_{\cvec{x} \in K}\inner{\cvec{x}}{\cvec{y}} \), possibly \( +\infty \) (@def-support-function). For a norm \( \norm{\cdot} \) with ball \( B \), \( \norm{\cvec{y}}_{*} = \max_{\cvec{x} \in B}\inner{\cvec{x}}{\cvec{y}} = h_B(\cvec{y}) \) (@def-dual-norm).

(b) Incorrect. For \( K = \{\cvec{0}\} \), \( h_K = 0 \), which violates (N1). For the segment \( [-\cvec{e}_1, \cvec{e}_1] \), \( h_K(\cvec{y}) = \lvert y_1\rvert \) vanishes at \( \cvec{e}_2 \). Support functions are sublinear (@prp-support-function-properties (a)) but need not be norms.

(c) \( \norm{\cdot}_1 \), by @prp-dual-of-one-two-infinity (b); and the dual of \( \norm{\cdot}_1 \) is \( \norm{\cdot}_\infty \) again, by (a) of the same proposition, as @thm-dual-dual-norm requires.

(d) @thm-supporting-hyperplane, applied to the unit ball \( B \) at a point \( \cvec{x} \) with \( \norm{\cvec{x}} = 1 \), to produce a normal \( \cvec{a} \) at which the maximum defining \( \norm{\cvec{a}}_{*} \) is attained at \( \cvec{x} \).

(e) Incorrect. For \( K = \{\cvec{e}_1\} \) in \( \nR^2 \), \( K^{\circ\circ} \) is the segment \( [\cvec{0}, \cvec{e}_1] \). @thm-bipolar needs \( \cvec{0} \in K \).
:::

### B. Practice

:::: {#exr-gauges-support-functions-dual-norms-b1}
[B1: A weighted norm and its dual]

On \( \nR^2 \) let \( N(\cvec{x}) = \max\bigl(\lvert x_1\rvert, 2\lvert x_2\rvert\bigr) \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( N_{*}(\cvec{y}) = \lvert y_1\rvert + \tfrac12\lvert y_2\rvert \).
2. Verify @thm-dual-dual-norm for \( N \) by computing \( N_{**} \) directly.
:::
::::

::: {.solution}
(a) The ball of \( N \) is the rectangle \( \lvert x_1\rvert \le 1 \), \( \lvert x_2\rvert \le \tfrac12 \). On it, \( \inner{\cvec{x}}{\cvec{y}} \le \lvert x_1\rvert\lvert y_1\rvert + \lvert x_2\rvert\lvert y_2\rvert \le \lvert y_1\rvert + \tfrac12\lvert y_2\rvert \). The point \( \cvec{x} = (s_1, \tfrac12 s_2) \), where \( s_i = 1 \) if \( y_i \ge 0 \) and \( s_i = -1 \) otherwise, lies in the ball and gives equality. So \( N_{*}(\cvec{y}) = \lvert y_1\rvert + \tfrac12\lvert y_2\rvert \).

(b) The ball of \( N_{*} \) is \( \{\lvert y_1\rvert + \tfrac12\lvert y_2\rvert \le 1\} \). On it,
\[
\inner{\cvec{x}}{\cvec{y}} \le \lvert x_1\rvert\lvert y_1\rvert + 2\lvert x_2\rvert\cdot\tfrac12\lvert y_2\rvert
\le N(\cvec{x})\bigl(\lvert y_1\rvert + \tfrac12\lvert y_2\rvert\bigr) \le N(\cvec{x}) .
\]
If \( N(\cvec{x}) = \lvert x_1\rvert \), the point \( \cvec{y} = \pm\cvec{e}_1 \) (sign of \( x_1 \)) lies in the ball and gives \( \inner{\cvec{x}}{\cvec{y}} = \lvert x_1\rvert \). If \( N(\cvec{x}) = 2\lvert x_2\rvert \), the point \( \cvec{y} = \pm2\cvec{e}_2 \) (sign of \( x_2 \)) lies in the ball, since \( \tfrac12\cdot 2 = 1 \), and gives \( \inner{\cvec{x}}{\cvec{y}} = 2\lvert x_2\rvert \). So \( N_{**} = N \).
:::

:::: {#exr-gauges-support-functions-dual-norms-b2}
[B2: A hexagonal norm]

Let \( K = \{\cvec{x} \in \nR^2 : \lvert x_1\rvert \le 1,\ \lvert x_2\rvert \le 1,\ \lvert x_1 - x_2\rvert \le 1\} \).

::: {.enumerate options="label=(\alph*)"}
1. Check that \( K \) satisfies the hypotheses of @thm-gauge-is-norm (a).
2. Show that \( p_K(\cvec{x}) = \max\bigl(\lvert x_1\rvert, \lvert x_2\rvert, \lvert x_1 - x_2\rvert\bigr) \), and compute \( p_K\bigl((2, -1)\bigr) \).
3. Determine whether \( p_K \) is induced by an inner product. Justify your answer.
:::
::::

::: {.solution}
(a) \( K \) is the intersection of six closed half-planes, such as \( \{x_1 \le 1\} \) and \( \{x_1 - x_2 \ge -1\} \), each closed and convex (§03, before @def-separation); so \( K \) is closed and convex. It is bounded, since \( \norm{\cvec{x}}_2 \le \sqrt2 \) when \( \lvert x_1\rvert, \lvert x_2\rvert \le 1 \). It is symmetric, since each condition is unchanged by \( \cvec{x} \mapsto -\cvec{x} \). And if \( \norm{\cvec{x}}_2 < \tfrac12 \), then \( \lvert x_1\rvert, \lvert x_2\rvert < \tfrac12 \) and \( \lvert x_1 - x_2\rvert < 1 \), so \( \cvec{x} \in K \) and \( \cvec{0} \) is an interior point.

(b) For \( t > 0 \), \( \cvec{x} \in tK \) exactly when \( \cvec{x}/t \in K \), that is, when \( \lvert x_1\rvert \le t \), \( \lvert x_2\rvert \le t \) and \( \lvert x_1 - x_2\rvert \le t \). The infimum of such \( t \) is \( M = \max(\lvert x_1\rvert, \lvert x_2\rvert, \lvert x_1 - x_2\rvert) \) when \( \cvec{x} \ne \cvec{0} \), and \( 0 = M \) when \( \cvec{x} = \cvec{0} \). So \( p_K\bigl((2,-1)\bigr) = \max(2, 1, 3) = 3 \).

(c) No. With \( \cvec{u} = \cvec{e}_1 \) and \( \cvec{v} = \cvec{e}_2 \), \( p_K(\cvec{u} + \cvec{v}) = \max(1, 1, 0) = 1 \) and \( p_K(\cvec{u} - \cvec{v}) = \max(1, 1, 2) = 2 \), so the left side of the parallelogram law is \( 1 + 4 = 5 \), while the right side is \( 2\cdot 1 + 2\cdot 1 = 4 \). By @thm-parallelogram-characterization, no inner product induces \( p_K \).
:::

:::: {#exr-gauges-support-functions-dual-norms-b3}
[B3: The polar of a triangle]

Let \( K = \conv\{(-1,-1), (2,-1), (-1,2)\} \subseteq \nR^2 \).

::: {.enumerate options="label=(\alph*)"}
1. Compute \( h_K(\cvec{e}_1) \), \( h_K(-\cvec{e}_1) \) and \( h_K\bigl((1,1)\bigr) \).
2. Describe \( K^{\circ} \) by three linear inequalities.
3. Show that \( (-1, 0) \), \( (0, -1) \) and \( (1, 1) \) lie in \( K^{\circ} \), and that \( (1, 0) \) does not.
:::
::::

::: {.solution}
(a) By @prp-support-function-properties (c), \( h_K(\cvec{y}) \) is the largest of \( \inner{\cvec{v}}{\cvec{y}} \) over the three vertices \( \cvec{v} \), that is, of \( -y_1 - y_2 \), \( 2y_1 - y_2 \), \( -y_1 + 2y_2 \). So \( h_K(\cvec{e}_1) = \max(-1, 2, -1) = 2 \), \( h_K(-\cvec{e}_1) = \max(1, -2, 1) = 1 \), and \( h_K\bigl((1,1)\bigr) = \max(-2, 1, 1) = 1 \).

(b) \( \cvec{y} \in K^{\circ} \) exactly when \( h_K(\cvec{y}) \le 1 \), that is,
\[
-y_1 - y_2 \le 1, \qquad 2y_1 - y_2 \le 1, \qquad -y_1 + 2y_2 \le 1 .
\]

(c) At \( (-1, 0) \) the three left sides are \( 1, -2, 1 \); at \( (0, -1) \) they are \( 1, 1, -2 \); at \( (1, 1) \) they are \( -2, 1, 1 \). All are \( \le 1 \). At \( (1, 0) \) the second is \( 2 > 1 \), so \( (1, 0) \notin K^{\circ} \), in agreement with \( h_K(\cvec{e}_1) = 2 \).
:::

### C. Going deeper

:::: {#exr-gauges-support-functions-dual-norms-c1}
[C1: The norm from 1 to infinity]

Let \( \A \in M_{m \times n}(\nR) \), and let \( \norm{\A}_{1\to\infty} \) be the operator norm with \( \norm{\cdot}_1 \) on \( \nR^n \) and \( \norm{\cdot}_\infty \) on \( \nR^m \).

::: {.enumerate options="label=(\alph*)"}
1. Using @prp-operator-norm-bilinear (a), prove that \( \norm{\A}_{1\to\infty} = \max_{i,j}\lvert a_{ij}\rvert \).
2. Deduce from @prp-operator-norm-bilinear (b) that the operator norm of \( \A\tp \) with \( \norm{\cdot}_1 \) on \( \nR^m \) and \( \norm{\cdot}_\infty \) on \( \nR^n \) is the same number.
3. Explain why this does not contradict the warning of Chapter 16 §03 that the entrywise maximum is not a matrix norm.
:::
::::

::: {.solution}
(a) By @prp-dual-of-one-two-infinity (b), the dual of \( \norm{\cdot}_\infty \) is \( \norm{\cdot}_1 \), so @prp-operator-norm-bilinear (a) gives \( \norm{\A}_{1\to\infty} = \max\{\cvec{y}\tp\A\cvec{x} : \norm{\cvec{x}}_1 \le 1,\ \norm{\cvec{y}}_1 \le 1\} \). Write \( M = \max_{i,j}\lvert a_{ij}\rvert \). For such \( \cvec{x}, \cvec{y} \),
\[
\cvec{y}\tp\A\cvec{x} = \sum_{i,j}y_ia_{ij}x_j \le M\sum_i\lvert y_i\rvert\sum_j\lvert x_j\rvert \le M .
\]
If \( \lvert a_{kl}\rvert = M \), then \( \cvec{x} = \cvec{e}_l \) and \( \cvec{y} = \pm\cvec{e}_k \), with the sign of \( a_{kl} \), give \( \cvec{y}\tp\A\cvec{x} = M \). So \( \norm{\A}_{1\to\infty} = M \).

(b) By @prp-operator-norm-bilinear (b) with \( \alpha = 1 \) and \( \beta = \infty \), \( \norm{\A\tp}_{\beta*\to\alpha*} = \norm{\A\tp}_{1\to\infty} \) equals \( \norm{\A}_{1\to\infty} \), using \( \beta* = 1 \) and \( \alpha* = \infty \) from @prp-dual-of-one-two-infinity. This is consistent with (a), since \( \A \) and \( \A\tp \) have the same entries.

(c) \( \norm{\cdot}_{1\to\infty} \) uses **different** norms on the source and the target, so the product \( \A\B \) of two square matrices is measured by a norm that does not compose: submultiplicativity in @thm-operator-norm-properties (d) needs the target norm of \( \B \) to be the source norm of \( \A \). With one norm on \( M_n(\nR) \) the entrywise maximum is not submultiplicative (@exm-entrywise-max-not-submultiplicative), and nothing here says otherwise.
:::

:::: {#exr-gauges-support-functions-dual-norms-c2}
[C2: Equivalence constants dualize]

Let \( N_1, N_2 \) be norms on \( \nR^n \) and \( 0 < m \le M \) constants with \( mN_1(\cvec{x}) \le N_2(\cvec{x}) \le MN_1(\cvec{x}) \) for every \( \cvec{x} \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( \tfrac1M N_{1*}(\cvec{y}) \le N_{2*}(\cvec{y}) \le \tfrac1m N_{1*}(\cvec{y}) \) for every \( \cvec{y} \).
2. Apply (a) to \( \norm{\cvec{x}}_2 \le \norm{\cvec{x}}_1 \le \sqrt n\,\norm{\cvec{x}}_2 \) from @prp-p-norm-inequalities, and compare the result with that proposition.
:::
::::

::: {.solution}
(a) If \( N_2(\cvec{x}) \le 1 \), then \( N_1(\cvec{x}) \le 1/m \), so \( \cvec{x} = \tfrac1m\cvec{x}' \) with \( N_1(\cvec{x}') \le 1 \), and \( \inner{\cvec{x}}{\cvec{y}} = \tfrac1m\inner{\cvec{x}'}{\cvec{y}} \le \tfrac1m N_{1*}(\cvec{y}) \). Taking the maximum over the ball of \( N_2 \) gives \( N_{2*}(\cvec{y}) \le \tfrac1m N_{1*}(\cvec{y}) \). If \( N_1(\cvec{x}) \le 1 \), then \( N_2(\cvec{x}) \le M \), and @prp-dual-norm-properties (b) gives \( \inner{\cvec{x}}{\cvec{y}} \le N_2(\cvec{x})N_{2*}(\cvec{y}) \le MN_{2*}(\cvec{y}) \); so \( N_{1*}(\cvec{y}) \le MN_{2*}(\cvec{y}) \).

(b) Take \( N_1 = \norm{\cdot}_2 \), \( N_2 = \norm{\cdot}_1 \), \( m = 1 \), \( M = \sqrt n \). The duals are \( \norm{\cdot}_2 \) and \( \norm{\cdot}_\infty \) (@prp-dual-of-one-two-infinity), so (a) gives \( \tfrac{1}{\sqrt n}\norm{\cvec{y}}_2 \le \norm{\cvec{y}}_\infty \le \norm{\cvec{y}}_2 \). These are exactly the other two inequalities \( \norm{\cvec{y}}_\infty \le \norm{\cvec{y}}_2 \le \sqrt n\,\norm{\cvec{y}}_\infty \) of @prp-p-norm-inequalities: that proposition is closed under duality, with the constants carried over unchanged.
:::

:::: {#exr-gauges-support-functions-dual-norms-c3}
[C3: The gauge is the support function of the polar]

Let \( K \subseteq \nR^n \) be closed and convex, with \( \cvec{0} \) an interior point.

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( p_K(\cvec{x}) = h_{K^{\circ}}(\cvec{x}) \) for every \( \cvec{x} \). *Hint: for \( t > 0 \), rewrite "\( \cvec{x} \in tK \)" using @thm-bipolar.*
2. Deduce @thm-dual-dual-norm again from (a), @thm-gauge-is-norm (b) and @prp-dual-norm-properties (d).
:::
::::

::: {.solution}
(a) The polar \( K^{\circ} \) contains \( \cvec{0} \), so \( h_{K^{\circ}}(\cvec{x}) \ge \inner{\cvec{x}}{\cvec{0}} = 0 \). Let \( t > 0 \). By @thm-bipolar, \( K = K^{\circ\circ} \), so
\[
\cvec{x} \in tK \eqv \cvec{x}/t \in K^{\circ\circ} \eqv \inner{\cvec{x}}{\cvec{y}} \le t \text{ for every } \cvec{y} \in K^{\circ} \eqv h_{K^{\circ}}(\cvec{x}) \le t .
\]
So the admissible \( t \) in @def-gauge are the \( t > 0 \) with \( t \ge h_{K^{\circ}}(\cvec{x}) \), and their infimum is \( h_{K^{\circ}}(\cvec{x}) \) (if \( h_{K^{\circ}}(\cvec{x}) = 0 \), the admissible \( t \) are all \( t > 0 \), with infimum \( 0 \)). In particular \( h_{K^{\circ}}(\cvec{x}) \) is finite.

(b) Let \( B \) be the ball of \( \norm{\cdot} \). By @thm-gauge-is-norm (b), \( B \) is closed and convex with \( \cvec{0} \) interior, and \( \norm{\cdot} = p_B \). By (a), \( p_B = h_{B^{\circ}} \), and \( B^{\circ} \) is the ball of \( \norm{\cdot}_{*} \) by @prp-dual-norm-properties (d). So \( \norm{\cvec{x}} = \max\{\inner{\cvec{x}}{\cvec{y}} : \norm{\cvec{y}}_{*} \le 1\} = \norm{\cvec{x}}_{**} \), the maximum existing by @def-dual-norm applied to \( \norm{\cdot}_{*} \).
:::
