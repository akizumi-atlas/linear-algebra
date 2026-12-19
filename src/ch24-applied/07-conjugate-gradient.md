# Steepest Descent and Conjugate Gradients

Section 2 solved \( \A\cvec{x} = \cvec{b} \) by elimination: about \( \tfrac23 n^3 \) operations, an exact answer after finitely many of them, and a factorization that fills in most of the zeros the matrix had. For a large sparse matrix that is the wrong bargain. This section builds two iterations that touch \( \A \) only through the product \( \cvec{x} \mapsto \A\cvec{x} \), for the case where \( \A \) is positive definite, and counts what each of them buys. The first costs about \( \kappa \) steps per decimal digit of accuracy, the second about \( \sqrt{\kappa} \). Where that square root comes from is the point of the section.

**Throughout, \( \A \in M_n(\nR) \) is symmetric and positive definite, \( \cvec{b} \in \nR^n \), and \( \cvec{x}^{\star} = \A^{-1}\cvec{b} \) is the exact solution.** Iteration indices are superscripts in parentheses. We work over \( \nR \) because the function this section minimizes is built from \( \cvec{b}\tp\cvec{x} \), which over \( \nC \) is not a real number; everything below survives over \( \nC \) with \( \cvec{b}^{*}\cvec{x} \) replaced by its real part, and nothing else changes.

## A linear system is a minimization problem

Positive definiteness is a statement about the number \( \cvec{x}\tp\A\cvec{x} \) (@def-positive-semidefinite), so it invites us to look for a *quantity* that the solution makes small, rather than an equation the solution satisfies. There is one, and it is the simplest possible candidate: a quadratic minus a linear term.

*Solving \( \A\cvec{x} = \cvec{b} \) is the same as sitting at the bottom of a bowl.*

::: {#def-energy-norm}
[The Energy Inner Product and the Energy Norm]

Let \( \A \in M_n(\nR) \) be symmetric positive definite. The **energy inner product** is
\[
\inner{\cvec{x}}{\cvec{y}}_{\A} \coloneqq \cvec{y}\tp\A\cvec{x} \qquad (\cvec{x}, \cvec{y} \in \nR^n),
\]
and the **energy norm** is \( \norm{\cvec{x}}_{\A} \coloneqq \inner{\cvec{x}}{\cvec{x}}_{\A}^{1/2} = (\cvec{x}\tp\A\cvec{x})^{1/2} \). Two vectors are **\( \A \)-orthogonal**, or **conjugate**, when \( \inner{\cvec{x}}{\cvec{y}}_{\A} = 0 \).
:::

This is the inner product of Chapter 13 §04, written there as \( \cvec{y}^{*}\A\cvec{x} \). It really is one: it is bilinear because matrix multiplication is; it is symmetric because the \( 1 \times 1 \) matrix \( \cvec{y}\tp\A\cvec{x} \) equals its own transpose \( \cvec{x}\tp\A\cvec{y} \); and \( \inner{\cvec{x}}{\cvec{x}}_{\A} > 0 \) for \( \cvec{x} \ne \cvec{0} \) is clause (P2) of @def-positive-semidefinite in its strict form. So \( \norm{\cdot}_{\A} \) is the induced norm of @def-induced-norm, and every fact about norms and orthogonality from Chapter 11 applies verbatim. That is the reason for introducing it: it lets us reuse the Pythagorean theorem in a geometry bent by \( \A \).

The word *energy* comes from the springs of Section 9, where \( \tfrac12\cvec{x}\tp\K\cvec{x} \) is the potential energy stored in a displacement \( \cvec{x} \).

::: {#prp-quadratic-minimizer}
[The Solution Minimizes the Energy Functional]

Let \( \A \in M_n(\nR) \) be symmetric positive definite, \( \cvec{b} \in \nR^n \), and define
\[
\phi(\cvec{x}) \coloneqq \tfrac12\,\cvec{x}\tp\A\cvec{x} - \cvec{b}\tp\cvec{x} \qquad (\cvec{x} \in \nR^n).
\]
Then, with \( \cvec{x}^{\star} = \A^{-1}\cvec{b} \),
\[
\phi(\cvec{x}) - \phi(\cvec{x}^{\star}) = \tfrac12\norm{\cvec{x} - \cvec{x}^{\star}}_{\A}^{2}
\qquad \text{for every } \cvec{x} \in \nR^n .
\]
In particular \( \cvec{x}^{\star} \) is the **unique** minimizer of \( \phi \).
:::

::: {.proof}
\( \A \) is invertible, since \( \A \succ \O \) has only positive eigenvalues (@thm-pd-characterizations, (a) \( \imp \) (b)), so \( \cvec{x}^{\star} \) is defined and \( \A\cvec{x}^{\star} = \cvec{b} \). Expand, using \( \A\tp = \A \):
\[
\begin{aligned}
\tfrac12\norm{\cvec{x} - \cvec{x}^{\star}}_{\A}^{2}
&= \tfrac12\cvec{x}\tp\A\cvec{x} - \cvec{x}\tp\A\cvec{x}^{\star} + \tfrac12(\cvec{x}^{\star})\tp\A\cvec{x}^{\star}\\
&= \tfrac12\cvec{x}\tp\A\cvec{x} - \cvec{b}\tp\cvec{x} + \tfrac12\,\cvec{b}\tp\cvec{x}^{\star} ,
\end{aligned}
\]
where the second line uses \( \A\cvec{x}^{\star} = \cvec{b} \) twice and \( \cvec{x}\tp\cvec{b} = \cvec{b}\tp\cvec{x} \). The first two terms are \( \phi(\cvec{x}) \). Putting \( \cvec{x} = \cvec{x}^{\star} \) gives \( 0 = \phi(\cvec{x}^{\star}) + \tfrac12\cvec{b}\tp\cvec{x}^{\star} \), so the leftover constant is \( -\phi(\cvec{x}^{\star}) \), which is the identity. Since \( \norm{\cdot}_{\A} \) is a norm, the right-hand side is \( \ge 0 \) with equality only at \( \cvec{x} = \cvec{x}^{\star} \). This proves the proposition.
:::

So every iteration below may be read twice: as an attempt to solve a linear system, and as an attempt to walk downhill on a bowl whose shape is \( \A \). The identity also tells us which error to measure. The natural yardstick is not \( \norm{\cvec{x} - \cvec{x}^{\star}}_2 \) but \( \norm{\cvec{x} - \cvec{x}^{\star}}_{\A} \), because that is the one the algorithms actually make small.

Two quantities recur. The **error** is \( \cvec{\varepsilon} = \cvec{x} - \cvec{x}^{\star} \) and the **residual** is \( \cvec{r} = \cvec{b} - \A\cvec{x} \), and they are related by
\[
\cvec{r} = \cvec{b} - \A\cvec{x} = \A\cvec{x}^{\star} - \A\cvec{x} = -\A\cvec{\varepsilon} .
\]{#eq-residual-error}
The residual is computable and the error is not; @eq-residual-error is the exchange rate between them.

## Steepest descent

Fix \( \cvec{x} \) and a direction \( \cvec{d} \ne \cvec{0} \), and ask what happens along the line \( \cvec{x} + t\cvec{d} \). Expanding \( \phi \) and using \( \A\tp = \A \),
\[
\phi(\cvec{x} + t\cvec{d}) = \phi(\cvec{x}) - t\,\cvec{d}\tp\cvec{r} + \tfrac12 t^2\,\cvec{d}\tp\A\cvec{d} ,
\]{#eq-line-search}
where \( \cvec{r} = \cvec{b} - \A\cvec{x} \). Since \( \cvec{d}\tp\A\cvec{d} > 0 \), the right-hand side is a parabola in \( t \) opening upwards, so it has one minimum, at

\[
t = \frac{\cvec{d}\tp\cvec{r}}{\cvec{d}\tp\A\cvec{d}},
\qquad\text{with decrease}\quad
\frac{(\cvec{d}\tp\cvec{r})^2}{2\,\cvec{d}\tp\A\cvec{d}} .
\]{#eq-exact-line-search}

Choosing \( t \) this way is an **exact line search**; it costs one product \( \A\cvec{d} \).

Which \( \cvec{d} \) should we take? Read @eq-line-search for small \( t \): the decrease is \( t\,\cvec{d}\tp\cvec{r} \) to first order, and among unit vectors \( \cvec{d} \) the quantity \( \cvec{d}\tp\cvec{r} \) is largest exactly at \( \cvec{d} = \cvec{r}/\norm{\cvec{r}}_2 \), by Cauchy--Schwarz (@thm-cauchy-schwarz) with its equality case. So the residual is the direction in which \( \phi \) falls fastest *at the starting point*, measured in the ordinary Euclidean norm.

::: {.warning}
**"Steepest" is a statement about the first instant, not about the step.** The direction that minimizes \( \phi \) over the whole line is not \( \cvec{r} \) but \( \A^{-1}\cvec{r} \): with \( \cvec{d} = \A^{-1}\cvec{r} \), @eq-exact-line-search gives \( t = 1 \) and \( \cvec{x} + \cvec{d} = \cvec{x} + \A^{-1}(\cvec{b} - \A\cvec{x}) = \cvec{x}^{\star} \), the exact answer in one step. That direction is unavailable, because producing it means solving the very system we are trying to solve. Every method in this section is an attempt to approximate \( \A^{-1}\cvec{r} \) cheaply.
:::

::: {#def-steepest-descent}
[Steepest Descent]

Let \( \A \succ \O \) and \( \cvec{b} \in \nR^n \), and let \( \cvec{x}^{(0)} \in \nR^n \). **Steepest descent** is the iteration: for \( k = 0, 1, 2, \dots \), set \( \cvec{r}^{(k)} = \cvec{b} - \A\cvec{x}^{(k)} \); if \( \cvec{r}^{(k)} = \cvec{0} \), stop, since \( \cvec{x}^{(k)} = \cvec{x}^{\star} \); otherwise put
\[
t_k = \frac{(\cvec{r}^{(k)})\tp\cvec{r}^{(k)}}{(\cvec{r}^{(k)})\tp\A\cvec{r}^{(k)}},
\qquad
\cvec{x}^{(k+1)} = \cvec{x}^{(k)} + t_k\,\cvec{r}^{(k)} .
\]
:::

The denominator is positive because \( \cvec{r}^{(k)} \ne \cvec{0} \) and \( \A \succ \O \), so \( t_k \) is defined, and \( t_k > 0 \). One step costs one matrix--vector product.

To see how fast this is we need one inequality, and it is a statement about weighted averages, not about matrices at all.

::: {#lem-kantorovich}
[Kantorovich's Inequality]

Let \( \A \in M_n(\nR) \) be symmetric positive definite with eigenvalues \( \lambda_1 \ge \dots \ge \lambda_n > 0 \). Then for every \( \cvec{y} \in \nR^n \),
\[
(\cvec{y}\tp\A\cvec{y})(\cvec{y}\tp\A^{-1}\cvec{y}) \le \frac{(\lambda_1 + \lambda_n)^2}{4\lambda_1\lambda_n}\,(\cvec{y}\tp\cvec{y})^2 .
\]
:::

::: {.idea}
In an orthonormal eigenbasis both factors become weighted averages of the eigenvalues, one of \( \lambda \) and one of \( 1/\lambda \), with the same weights. The obstacle is that \( 1/\lambda \) is not linear, so the second average is not determined by the first. It is, however, *bounded* by it: on the interval \( [\lambda_n, \lambda_1] \) the curve \( 1/\lambda \) lies below the straight line joining its endpoints. Replacing the curve by that line makes the second average a linear function of the first, and the product becomes a scalar quadratic that we maximize by hand.
:::

::: {.proof}
Write \( a = \lambda_1 \) and \( c = \lambda_n \). For every \( \lambda \) with \( c \le \lambda \le a \),
\[
\frac{a + c - \lambda}{ac} - \frac{1}{\lambda}
= \frac{\lambda(a + c - \lambda) - ac}{ac\lambda}
= \frac{-(\lambda - a)(\lambda - c)}{ac\lambda} \ \ge\ 0 ,
\tag{$\ast$}
\]
because \( \lambda - a \le 0 \), \( \lambda - c \ge 0 \) and \( ac\lambda > 0 \).

We may assume \( \cvec{y} \ne \cvec{0} \), the case \( \cvec{y} = \cvec{0} \) being an equality \( 0 = 0 \), and by homogeneity (both sides scale by \( s^4 \) under \( \cvec{y} \mapsto s\cvec{y} \)) we may assume \( \cvec{y}\tp\cvec{y} = 1 \). By the spectral theorem (@cor-spectral-real-matrix) there is an orthonormal basis \( \cvec{q}_1, \dots, \cvec{q}_n \) of \( \nR^n \) with \( \A\cvec{q}_i = \lambda_i\cvec{q}_i \). Let \( u_i = \cvec{q}_i\tp\cvec{y} \) be the coordinates of \( \cvec{y} \) in that basis, and put \( w_i = u_i^2 \). Then \( \sum_i w_i = \norm{\cvec{y}}_2^2 = 1 \) by Parseval's identity (@thm-parseval-identity), every \( w_i \ge 0 \), and
\[
\cvec{y}\tp\A\cvec{y} = \sum_i \lambda_i w_i \eqqcolon \mu ,
\qquad
\cvec{y}\tp\A^{-1}\cvec{y} = \sum_i \frac{w_i}{\lambda_i} ,
\]
the second because \( \A^{-1}\cvec{q}_i = \lambda_i^{-1}\cvec{q}_i \). Since the \( w_i \) are weights summing to \( 1 \) and every \( \lambda_i \in [c, a] \), the number \( \mu \) lies in \( [c, a] \). Averaging \( (\ast) \) with the weights \( w_i \),
\[
\cvec{y}\tp\A^{-1}\cvec{y} \le \sum_i w_i\,\frac{a + c - \lambda_i}{ac} = \frac{a + c - \mu}{ac} .
\]
Hence \( (\cvec{y}\tp\A\cvec{y})(\cvec{y}\tp\A^{-1}\cvec{y}) \le \mu(a + c - \mu)/(ac) \). Finally, for any real \( \mu \),
\[
\mu(a + c - \mu) = \frac{(a+c)^2}{4} - \Bigl(\frac{a+c}{2} - \mu\Bigr)^{2} \le \frac{(a+c)^2}{4} ,
\]
and dividing by \( ac \) gives the bound. This proves the lemma.
:::

::: {.remark}
Equality is attainable: take \( \cvec{y} = (\cvec{q}_1 + \cvec{q}_n)/\sqrt2 \), so that \( w_1 = w_n = \tfrac12 \) and every other weight is \( 0 \). Then \( (\ast) \) is an equality at each \( \lambda_i \) carrying weight, since those are \( a \) and \( c \), and \( \mu = (a+c)/2 \) makes the last step an equality too. Only the weights \( w_i = u_i^2 \) enter, so \( (\cvec{q}_1 - \cvec{q}_n)/\sqrt2 \) serves just as well, and so does any non-zero multiple of either. @exm-steepest-descent-sharp does exactly this, up to sign and scale.
:::

We also record the condition number in the form we shall use it. For \( \A \succ \O \), @lem-hermitian-spectral-norm gives \( \norm{\A}_2 = \lambda_1 \), since all eigenvalues are positive; the eigenvalues of \( \A^{-1} \) are the \( \lambda_i^{-1} \), so the same lemma gives \( \norm{\A^{-1}}_2 = \lambda_n^{-1} \). Hence, by @def-condition-number,
\[
\kappa \coloneqq \kappa_2(\A) = \frac{\lambda_1}{\lambda_n} \ \ge 1 .
\]{#eq-kappa-of-a-positive-matrix}

::: {#thm-steepest-descent}
[Convergence of Steepest Descent]

Let \( \A \in M_n(\nR) \) be symmetric positive definite with \( \kappa = \kappa_2(\A) \), let \( \cvec{b} \in \nR^n \), and let \( \cvec{x}^{(0)}, \cvec{x}^{(1)}, \dots \) be the steepest descent iterates. Then for every \( k \) for which \( \cvec{x}^{(k)} \) is defined,
\[
\norm{\cvec{x}^{(k)} - \cvec{x}^{\star}}_{\A}
\le \Bigl(\frac{\kappa - 1}{\kappa + 1}\Bigr)^{k}\,\norm{\cvec{x}^{(0)} - \cvec{x}^{\star}}_{\A} .
\]
:::

::: {.idea}
One step at a time. Write the new energy-norm error in terms of the old one; the exact line search makes the difference a single explicit fraction, whose numerator and denominator are exactly the three quantities Kantorovich's inequality compares. What comes out is \( 1 - 4\lambda_1\lambda_n/(\lambda_1+\lambda_n)^2 \), and that number is the square of \( (\kappa-1)/(\kappa+1) \).
:::

::: {.proof}
It is enough to prove the estimate for one step and then iterate. Fix \( k \) and write \( \cvec{x} = \cvec{x}^{(k)} \), \( \cvec{r} = \cvec{r}^{(k)} \), \( t = t_k \) and \( \cvec{\varepsilon} = \cvec{\varepsilon}^{(k)} \coloneqq \cvec{x}^{(k)} - \cvec{x}^{\star} \), and assume \( \cvec{r} \ne \cvec{0} \). By @eq-residual-error, \( \cvec{r} = -\A\cvec{\varepsilon} \), so
\[
\norm{\cvec{\varepsilon}}_{\A}^2 = \cvec{\varepsilon}\tp\A\cvec{\varepsilon} = (\A^{-1}\cvec{r})\tp\A(\A^{-1}\cvec{r}) = \cvec{r}\tp\A^{-1}\cvec{r} ,
\]
using \( \A\tp = \A \) and \( (\A^{-1})\tp = \A^{-1} \). The new error is \( \cvec{\varepsilon} + t\cvec{r} \), so
\[
\begin{aligned}
\norm{\cvec{\varepsilon} + t\cvec{r}}_{\A}^2
&= \norm{\cvec{\varepsilon}}_{\A}^2 + 2t\,\cvec{r}\tp\A\cvec{\varepsilon} + t^2\,\cvec{r}\tp\A\cvec{r}\\
&= \norm{\cvec{\varepsilon}}_{\A}^2 - 2t\,\cvec{r}\tp\cvec{r} + t^2\,\cvec{r}\tp\A\cvec{r} ,
\end{aligned}
\]
the second line because \( \A\cvec{\varepsilon} = -\cvec{r} \). Substituting \( t = (\cvec{r}\tp\cvec{r})/(\cvec{r}\tp\A\cvec{r}) \) collapses the last two terms:
\[
\norm{\cvec{\varepsilon} + t\cvec{r}}_{\A}^2
= \norm{\cvec{\varepsilon}}_{\A}^2 - \frac{(\cvec{r}\tp\cvec{r})^2}{\cvec{r}\tp\A\cvec{r}}
= \norm{\cvec{\varepsilon}}_{\A}^2\Bigl(1 - \frac{(\cvec{r}\tp\cvec{r})^2}{(\cvec{r}\tp\A\cvec{r})(\cvec{r}\tp\A^{-1}\cvec{r})}\Bigr),
\]
where the last step divides and multiplies by \( \norm{\cvec{\varepsilon}}_{\A}^2 = \cvec{r}\tp\A^{-1}\cvec{r} \), which is non-zero because \( \cvec{r} \ne \cvec{0} \). By @lem-kantorovich applied to \( \cvec{y} = \cvec{r} \),
\[
\frac{(\cvec{r}\tp\cvec{r})^2}{(\cvec{r}\tp\A\cvec{r})(\cvec{r}\tp\A^{-1}\cvec{r})} \ \ge\ \frac{4\lambda_1\lambda_n}{(\lambda_1+\lambda_n)^2},
\]
so the bracket is at most
\[
1 - \frac{4\lambda_1\lambda_n}{(\lambda_1 + \lambda_n)^2}
= \frac{(\lambda_1 - \lambda_n)^2}{(\lambda_1 + \lambda_n)^2}
= \Bigl(\frac{\kappa - 1}{\kappa + 1}\Bigr)^{2},
\]
the last equality on dividing numerator and denominator by \( \lambda_n^2 \) and using @eq-kappa-of-a-positive-matrix. Since \( \cvec{\varepsilon} + t\cvec{r} = \cvec{x}^{(k+1)} - \cvec{x}^{\star} = \cvec{\varepsilon}^{(k+1)} \), taking square roots gives \( \norm{\cvec{\varepsilon}^{(k+1)}}_{\A} \le \frac{\kappa-1}{\kappa+1}\norm{\cvec{\varepsilon}^{(k)}}_{\A} \), and an induction on \( k \) proves the theorem.
:::

::: {#exm-steepest-descent-sharp}
[The bound is attained]

Let \( \A = \diag(9, 1) \), \( \cvec{b} = (9, 1) \) and \( \cvec{x}^{(0)} = (2, -8) \). Run three steps of steepest descent and compare with @thm-steepest-descent.
:::

::: {.solution}
Here \( \cvec{x}^{\star} = (1, 1) \) and \( \kappa = 9 \), so the bound's factor is \( \tfrac45 \). The first residual is
\[
\cvec{r}^{(0)} = \cvec{b} - \A\cvec{x}^{(0)} = (9,1) - (18, -8) = (-9, 9),
\]
so \( \cvec{r}\tp\cvec{r} = 162 \) and \( \cvec{r}\tp\A\cvec{r} = 9\cdot 81 + 81 = 810 \), giving \( t_0 = \tfrac15 \). Then
\[
\cvec{x}^{(1)} = (2,-8) + \tfrac15(-9,9) = \bigl(\tfrac15, -\tfrac{31}{5}\bigr),
\qquad
\cvec{r}^{(1)} = \bigl(\tfrac{36}{5}, \tfrac{36}{5}\bigr).
\]
The two components of \( \cvec{r}^{(1)} \) are again equal in absolute value, so \( t_1 = \tfrac15 \) as well, and
\( \cvec{x}^{(2)} = \bigl(\tfrac{41}{25}, -\tfrac{119}{25}\bigr) \), \( \cvec{x}^{(3)} = \bigl(\tfrac{61}{125}, -\tfrac{451}{125}\bigr) \). The squared energy-norm errors are
\[
90, \qquad \tfrac{288}{5}, \qquad \tfrac{4608}{125}, \qquad \tfrac{73728}{3125},
\]
and each is exactly \( \tfrac{16}{25} \) times the one before. So the ratio is \( \tfrac45 \) at every step: the bound of @thm-steepest-descent holds with equality here, and no better constant is possible.
:::

The picture behind the example is a staircase. On an elongated bowl the steepest direction points across the valley rather than along it, so the iterates cross and re-cross. The residuals \( \cvec{r}^{(0)} \) and \( \cvec{r}^{(2)} \) in @exm-steepest-descent-sharp are parallel: the method keeps searching in directions it has already used.

::: {.check}
Show that consecutive steepest descent residuals are always orthogonal, \( (\cvec{r}^{(k+1)})\tp\cvec{r}^{(k)} = 0 \). What does that say about the shape of the path?
:::

::: {.solution}
\( \cvec{r}^{(k+1)} = \cvec{b} - \A\cvec{x}^{(k+1)} = \cvec{b} - \A\cvec{x}^{(k)} - t_k\A\cvec{r}^{(k)} = \cvec{r}^{(k)} - t_k\A\cvec{r}^{(k)} \), so
\[
(\cvec{r}^{(k+1)})\tp\cvec{r}^{(k)} = \cvec{r}\tp\cvec{r} - t_k\,\cvec{r}\tp\A\cvec{r} = 0
\]
by the choice of \( t_k \), writing \( \cvec{r} = \cvec{r}^{(k)} \). So each step turns a right angle: the path is a staircase. In two dimensions that forces every second direction to be parallel, which is why @exm-steepest-descent-sharp never escapes its worst case.
:::

## Conjugate directions

The defect is now visible: each line search spoils the minimality achieved along the previous direction. We want directions \( \cvec{p}^{(0)}, \cvec{p}^{(1)}, \dots \) for which a search along \( \cvec{p}^{(k)} \) leaves the earlier work intact, so that after \( k \) steps the iterate is optimal over the whole \( k \)-dimensional affine piece explored so far.

Read the requirement off the goal. Being optimal over \( \cvec{x}^{(0)} + \Span(\cvec{p}^{(0)}, \dots, \cvec{p}^{(k-1)}) \) means, by @prp-quadratic-minimizer, that the error is \( \A \)-orthogonal to that span; and one step changes the error by \( t_k\cvec{p}^{(k)} \). So the condition that preserves the earlier orthogonality is that \( \cvec{p}^{(k)} \) itself be \( \A \)-orthogonal to \( \cvec{p}^{(0)}, \dots, \cvec{p}^{(k-1)} \). That is forced, not guessed. Which conjugate directions? The cheapest answer: take the residual and remove only what \( \A \)-orthogonality forbids.

::: {#def-conjugate-gradient}
[The Conjugate Gradient Iteration]

Let \( \A \in M_n(\nR) \) be symmetric positive definite, \( \cvec{b} \in \nR^n \) and \( \cvec{x}^{(0)} \in \nR^n \). Set
\[
\cvec{r}^{(0)} = \cvec{b} - \A\cvec{x}^{(0)}, \qquad \cvec{p}^{(0)} = \cvec{r}^{(0)} .
\]
For \( k = 0, 1, 2, \dots \): if \( \cvec{r}^{(k)} = \cvec{0} \), stop. Otherwise put
\[
\begin{aligned}
\alpha_k &= \frac{(\cvec{r}^{(k)})\tp\cvec{r}^{(k)}}{(\cvec{p}^{(k)})\tp\A\cvec{p}^{(k)}}, &
\cvec{x}^{(k+1)} &= \cvec{x}^{(k)} + \alpha_k\cvec{p}^{(k)},\\
\cvec{r}^{(k+1)} &= \cvec{r}^{(k)} - \alpha_k\A\cvec{p}^{(k)}, &
\beta_k &= \frac{(\cvec{r}^{(k+1)})\tp\cvec{r}^{(k+1)}}{(\cvec{r}^{(k)})\tp\cvec{r}^{(k)}},
\end{aligned}
\]
and \( \cvec{p}^{(k+1)} = \cvec{r}^{(k+1)} + \beta_k\cvec{p}^{(k)} \). This is the **conjugate gradient** iteration, or **CG**.
:::

**A non-example, by dropping one clause.** Keep everything about the recursion and only weaken \( \A \succ \O \) to "symmetric and invertible". Take
\[
\A = \begin{pmatrix} 1 & 0 \\ 0 & -1\end{pmatrix},
\qquad \cvec{b} = (1, 1), \qquad \cvec{x}^{(0)} = \cvec{0} .
\]
Then \( \cvec{p}^{(0)} = \cvec{r}^{(0)} = (1,1) \) and \( (\cvec{p}^{(0)})\tp\A\cvec{p}^{(0)} = 1 - 1 = 0 \): the very first \( \alpha_0 \) divides by zero, and the iteration does not start. What failed is exactly clause (P2) of @def-positive-semidefinite in its strict form, which is what guarantees \( \cvec{p}\tp\A\cvec{p} > 0 \) for \( \cvec{p} \ne \cvec{0} \). Symmetry alone is not enough, and nor is invertibility; both @prp-quadratic-minimizer (the bowl has a bottom) and @thm-cg-optimality (the search directions are usable) need definiteness.

Three remarks on the shape of the recursion. The update of \( \cvec{r} \) is not a fresh evaluation of \( \cvec{b} - \A\cvec{x} \) but a consequence of the update of \( \cvec{x} \); the two agree, since \( \cvec{b} - \A\cvec{x}^{(k+1)} = \cvec{r}^{(k)} - \alpha_k\A\cvec{p}^{(k)} \). Only one product \( \A\cvec{p}^{(k)} \) is formed per step, serving both \( \alpha_k \) and \( \cvec{r}^{(k+1)} \). And the new direction corrects the residual by a multiple of the **single** previous direction, not of all of them — the surprise, and the reason CG is short.

::: {#thm-cg-optimality}
[Conjugate Gradients: Orthogonality and Optimality]

Let \( \A \succ \O \), \( \cvec{b} \in \nR^n \), \( \cvec{x}^{(0)} \in \nR^n \), and write \( \cK_k = \cK_k(\A, \cvec{r}^{(0)}) \) for the Krylov subspaces of @def-krylov-subspace, with \( \cK_0 = \{\cvec{0}\} \). Suppose the iteration of @def-conjugate-gradient has produced non-zero \( \cvec{r}^{(0)}, \dots, \cvec{r}^{(k)} \). Then:

::: {.enumerate options="label=(\alph*)"}
1. \( \cvec{p}^{(0)}, \dots, \cvec{p}^{(k)} \) are non-zero and pairwise \( \A \)-orthogonal, and every \( \alpha_j \) and \( \beta_j \) with \( j \le k \) is defined, with \( \alpha_j > 0 \);
2. \( \cvec{r}^{(0)}, \dots, \cvec{r}^{(k)} \) are pairwise orthogonal, and \( (\cvec{r}^{(k+1)})\tp\cvec{p}^{(j)} = 0 \) for every \( j \le k \);
3. \( \Span(\cvec{r}^{(0)}, \dots, \cvec{r}^{(k)}) = \Span(\cvec{p}^{(0)}, \dots, \cvec{p}^{(k)}) = \cK_{k+1} \), a space of dimension \( k+1 \);
4. \( \cvec{x}^{(k+1)} \) is the **unique** minimizer of \( \norm{\cvec{x} - \cvec{x}^{\star}}_{\A} \) over the affine set \( \cvec{x}^{(0)} + \cK_{k+1} \).
:::
:::

::: {.idea}
Everything is one induction, and the two coefficients are exactly what the induction needs. Step \( k \) has to deliver two orthogonality relations: the new residual against the old directions, and the new direction against the old directions in the \( \A \)-inner product. The first is forced by \( \alpha_k \), the second by \( \beta_k \), and each forces it only against the *latest* predecessor; the older ones come free, because \( \A\cvec{p}^{(j)} \) is a combination of \( \cvec{r}^{(j)} \) and \( \cvec{r}^{(j+1)} \), and the new residual is already orthogonal to both. Optimality (d) is then the Pythagorean theorem, applied in the energy inner product.
:::

::: {.proof}
Parts (a), (b) and (c) are proved together by induction on \( k \). Throughout, \( \A\tp = \A \) is used silently to move \( \A \) across a dot product, and \( \A\cK_j \subseteq \cK_{j+1} \) directly from @def-krylov-subspace.

**Base \( k = 0 \).** Here \( \cvec{p}^{(0)} = \cvec{r}^{(0)} \ne \cvec{0} \), so \( (\cvec{p}^{(0)})\tp\A\cvec{p}^{(0)} > 0 \) and \( \alpha_0 = \norm{\cvec{r}^{(0)}}_2^2/(\cvec{p}^{(0)})\tp\A\cvec{p}^{(0)} \) is defined and positive; that is (a). Part (c) is \( \Span(\cvec{r}^{(0)}) = \Span(\cvec{p}^{(0)}) = \cK_1 \), which is @def-krylov-subspace, and the dimension is \( 1 \) because \( \cvec{r}^{(0)} \ne \cvec{0} \). For (b), a single vector is vacuously an orthogonal list, and
\[
(\cvec{r}^{(1)})\tp\cvec{p}^{(0)} = (\cvec{r}^{(0)})\tp\cvec{p}^{(0)} - \alpha_0(\cvec{p}^{(0)})\tp\A\cvec{p}^{(0)}
= \norm{\cvec{r}^{(0)}}_2^2 - \norm{\cvec{r}^{(0)}}_2^2 = 0 ,
\]
using \( \cvec{r}^{(1)} = \cvec{r}^{(0)} - \alpha_0\A\cvec{p}^{(0)} \), \( \cvec{p}^{(0)} = \cvec{r}^{(0)} \) and the definition of \( \alpha_0 \).

**Inductive step.** Assume (a), (b), (c) for \( k \), and assume \( \cvec{r}^{(k+1)} \ne \cvec{0} \), so that \( \beta_k \) and \( \cvec{p}^{(k+1)} \) are formed. We prove (a), (b), (c) for \( k+1 \).

**Step 1: the residuals stay orthogonal.** By (b), \( \cvec{r}^{(k+1)} \) is orthogonal to \( \cvec{p}^{(0)}, \dots, \cvec{p}^{(k)} \), and by (c) that list spans the same space as \( \cvec{r}^{(0)}, \dots, \cvec{r}^{(k)} \). Hence \( \cvec{r}^{(k+1)} \perp \cvec{r}^{(j)} \) for every \( j \le k \), and with (b) this makes \( \cvec{r}^{(0)}, \dots, \cvec{r}^{(k+1)} \) pairwise orthogonal.

**Step 2: (c) for \( k+1 \).** From \( \cvec{r}^{(k+1)} = \cvec{r}^{(k)} - \alpha_k\A\cvec{p}^{(k)} \) with \( \cvec{r}^{(k)}, \cvec{p}^{(k)} \in \cK_{k+1} \), we get \( \cvec{r}^{(k+1)} \in \cK_{k+2} \), and then \( \cvec{p}^{(k+1)} = \cvec{r}^{(k+1)} + \beta_k\cvec{p}^{(k)} \in \cK_{k+2} \) as well. Moreover
\[
\Span(\cvec{p}^{(0)}, \dots, \cvec{p}^{(k+1)}) = \Span(\cvec{p}^{(0)}, \dots, \cvec{p}^{(k)}, \cvec{r}^{(k+1)})
= \Span(\cvec{r}^{(0)}, \dots, \cvec{r}^{(k+1)}),
\]
the first equality because \( \cvec{p}^{(k+1)} \) differs from \( \cvec{r}^{(k+1)} \) by a multiple of \( \cvec{p}^{(k)} \), the second by (c). By Step 1 the vectors \( \cvec{r}^{(0)}, \dots, \cvec{r}^{(k+1)} \) are non-zero and pairwise orthogonal, hence independent (@thm-orthogonal-independent), so this common span has dimension \( k+2 \). It sits inside \( \cK_{k+2} \), which is spanned by \( k+2 \) vectors and so has dimension at most \( k+2 \); equal dimensions force equal spaces.

**Step 3: \( \cvec{p}^{(k+1)} \ne \cvec{0} \), and \( \alpha_{k+1} \) is defined.** By (b), \( (\cvec{r}^{(k+1)})\tp\cvec{p}^{(k)} = 0 \), so
\[
(\cvec{p}^{(k+1)})\tp\cvec{r}^{(k+1)} = \norm{\cvec{r}^{(k+1)}}_2^2 + \beta_k(\cvec{p}^{(k)})\tp\cvec{r}^{(k+1)} = \norm{\cvec{r}^{(k+1)}}_2^2 > 0 .
\tag{$\dagger$}
\]
Hence \( \cvec{p}^{(k+1)} \ne \cvec{0} \), so \( (\cvec{p}^{(k+1)})\tp\A\cvec{p}^{(k+1)} > 0 \) and \( \alpha_{k+1} \) is defined and positive.

**Step 4: (a) for \( k+1 \).** We must show \( (\cvec{p}^{(k+1)})\tp\A\cvec{p}^{(j)} = 0 \) for \( j \le k \). For \( j = k \), use \( \A\cvec{p}^{(k)} = (\cvec{r}^{(k)} - \cvec{r}^{(k+1)})/\alpha_k \):
\[
(\cvec{p}^{(k+1)})\tp\A\cvec{p}^{(k)}
= (\cvec{r}^{(k+1)})\tp\A\cvec{p}^{(k)} + \beta_k(\cvec{p}^{(k)})\tp\A\cvec{p}^{(k)} .
\]
By Step 1 the first term is \( \bigl(0 - \norm{\cvec{r}^{(k+1)}}_2^2\bigr)/\alpha_k \), and \( (\cvec{p}^{(k)})\tp\A\cvec{p}^{(k)} = \norm{\cvec{r}^{(k)}}_2^2/\alpha_k \) by the definition of \( \alpha_k \). The two cancel exactly when \( \beta_k = \norm{\cvec{r}^{(k+1)}}_2^2/\norm{\cvec{r}^{(k)}}_2^2 \), which is how \( \beta_k \) was defined. For \( j < k \), the term \( \beta_k(\cvec{p}^{(k)})\tp\A\cvec{p}^{(j)} \) vanishes by (a), and
\[
\A\cvec{p}^{(j)} = \frac{\cvec{r}^{(j)} - \cvec{r}^{(j+1)}}{\alpha_j} \in \Span(\cvec{r}^{(0)}, \dots, \cvec{r}^{(k)}),
\]
so \( (\cvec{r}^{(k+1)})\tp\A\cvec{p}^{(j)} = 0 \) by Step 1.

**Step 5: (b) for \( k+1 \).** The first half is Step 1. For the second, \( \cvec{r}^{(k+2)} = \cvec{r}^{(k+1)} - \alpha_{k+1}\A\cvec{p}^{(k+1)} \), so for \( j = k+1 \),
\[
(\cvec{r}^{(k+2)})\tp\cvec{p}^{(k+1)} = (\cvec{r}^{(k+1)})\tp\cvec{p}^{(k+1)} - \alpha_{k+1}(\cvec{p}^{(k+1)})\tp\A\cvec{p}^{(k+1)} = 0
\]
by \( (\dagger) \) and the definition of \( \alpha_{k+1} \); and for \( j \le k \),
\[
(\cvec{r}^{(k+2)})\tp\cvec{p}^{(j)} = (\cvec{r}^{(k+1)})\tp\cvec{p}^{(j)} - \alpha_{k+1}(\cvec{p}^{(k+1)})\tp\A\cvec{p}^{(j)} = 0 - 0 = 0
\]
by (b) and Step 4. This completes the induction.

**Proof of (d).** By construction \( \cvec{x}^{(k+1)} = \cvec{x}^{(0)} + \sum_{j \le k}\alpha_j\cvec{p}^{(j)} \), which lies in \( \cvec{x}^{(0)} + \cK_{k+1} \) by (c). Let \( \cvec{\varepsilon} = \cvec{x}^{(k+1)} - \cvec{x}^{\star} \). By @eq-residual-error, \( \A\cvec{\varepsilon} = -\cvec{r}^{(k+1)} \), so for every \( \cvec{w} \in \cK_{k+1} = \Span(\cvec{p}^{(0)}, \dots, \cvec{p}^{(k)}) \),
\[
\inner{\cvec{\varepsilon}}{\cvec{w}}_{\A} = \cvec{w}\tp\A\cvec{\varepsilon} = -\cvec{w}\tp\cvec{r}^{(k+1)} = 0
\]
by (b). Now take any \( \cvec{x} = \cvec{x}^{(0)} + \cvec{z} \) with \( \cvec{z} \in \cK_{k+1} \), and write \( \cvec{x} - \cvec{x}^{\star} = \cvec{\varepsilon} + \cvec{w} \) with \( \cvec{w} = \cvec{z} - \sum_{j\le k}\alpha_j\cvec{p}^{(j)} \in \cK_{k+1} \). By the Pythagorean theorem (@thm-pythagoras) in the energy inner product,
\[
\norm{\cvec{x} - \cvec{x}^{\star}}_{\A}^2 = \norm{\cvec{\varepsilon}}_{\A}^2 + \norm{\cvec{w}}_{\A}^2 \ \ge\ \norm{\cvec{\varepsilon}}_{\A}^2 ,
\]
with equality only for \( \cvec{w} = \cvec{0} \), that is only for \( \cvec{x} = \cvec{x}^{(k+1)} \). This proves the theorem.
:::

::: {#cor-cg-finite-termination}
[Finite Termination]

In exact arithmetic the conjugate gradient iteration reaches \( \cvec{r}^{(m)} = \cvec{0} \), and hence \( \cvec{x}^{(m)} = \cvec{x}^{\star} \), for some \( m \le n \). If \( \A \) has only \( d \) distinct eigenvalues, then \( m \le d \).
:::

::: {.proof}
Suppose \( \cvec{r}^{(0)}, \dots, \cvec{r}^{(k)} \) are all non-zero. By @thm-cg-optimality (c), \( \dim\cK_{k+1} = k+1 \). Since \( \cK_{k+1} \subseteq \nR^n \), this forces \( k + 1 \le n \); so the residuals cannot all be non-zero for \( k = n \), and \( \cvec{r}^{(m)} = \cvec{0} \) for some \( m \le n \). Then \( \A\cvec{x}^{(m)} = \cvec{b} \), so \( \cvec{x}^{(m)} = \cvec{x}^{\star} \).

For the refinement, let \( \mu_1, \dots, \mu_d \) be the distinct eigenvalues and put \( q(x) = (x - \mu_1)\cdots(x - \mu_d) \). By @cor-spectral-real-matrix, \( \A = \Q\D\Q\tp \) with \( \Q \) orthogonal and \( \D \) diagonal carrying the eigenvalues, so \( q(\A) = \Q\,q(\D)\,\Q\tp = \O \), every diagonal entry of \( q(\D) \) being \( q \) at an eigenvalue. Hence \( \A^{d}\cvec{r}^{(0)} \) is a combination of \( \cvec{r}^{(0)}, \A\cvec{r}^{(0)}, \dots, \A^{d-1}\cvec{r}^{(0)} \), so \( \cK_{d+1} = \cK_d \) and \( \dim\cK_{k} \le d \) for every \( k \). If \( \cvec{r}^{(0)}, \dots, \cvec{r}^{(d)} \) were all non-zero we would get \( \dim\cK_{d+1} = d+1 > d \), a contradiction. So \( m \le d \).
:::

::: {#exm-cg-two-eigenvalues}
[Two distinct eigenvalues, two steps]

Let \( \A = \I_3 + \J \), where \( \J \) is the all-ones matrix, let \( \cvec{b} = \cvec{e}_1 \) and \( \cvec{x}^{(0)} = \cvec{0} \). Run CG.
:::

::: {.solution}
\( \A \) has rows \( (2,1,1) \), \( (1,2,1) \), \( (1,1,2) \). Since \( \J\cvec{1} = 3\cvec{1} \) and \( \J \) kills \( \cvec{1}^{\perp} \), the eigenvalues of \( \A \) are \( 4 \) (once) and \( 1 \) (twice): \( d = 2 \). Also \( \A^{-1} = \I - \tfrac14\J \), so \( \cvec{x}^{\star} = \cvec{e}_1 - \tfrac14\cvec{1} = \bigl(\tfrac34, -\tfrac14, -\tfrac14\bigr) \).

*Step 0.* \( \cvec{r}^{(0)} = \cvec{p}^{(0)} = (1,0,0) \), \( (\cvec{r}^{(0)})\tp\cvec{r}^{(0)} = 1 \), \( \A\cvec{p}^{(0)} = (2,1,1) \), \( (\cvec{p}^{(0)})\tp\A\cvec{p}^{(0)} = 2 \), so \( \alpha_0 = \tfrac12 \) and
\[
\cvec{x}^{(1)} = \bigl(\tfrac12, 0, 0\bigr), \qquad
\cvec{r}^{(1)} = (1,0,0) - \tfrac12(2,1,1) = \bigl(0, -\tfrac12, -\tfrac12\bigr).
\]
Then \( \beta_0 = \tfrac12/1 = \tfrac12 \) and \( \cvec{p}^{(1)} = \bigl(0,-\tfrac12,-\tfrac12\bigr) + \tfrac12(1,0,0) = \bigl(\tfrac12,-\tfrac12,-\tfrac12\bigr) \).

*Step 1.* The rows of \( \A \) applied to \( \cvec{p}^{(1)} \) give \( 1 - \tfrac12 - \tfrac12 = 0 \), then \( \tfrac12 - 1 - \tfrac12 = -1 \), then \( \tfrac12 - \tfrac12 - 1 = -1 \); so \( \A\cvec{p}^{(1)} = (0,-1,-1) \) and \( (\cvec{p}^{(1)})\tp\A\cvec{p}^{(1)} = 1 \). With \( (\cvec{r}^{(1)})\tp\cvec{r}^{(1)} = \tfrac12 \) this gives \( \alpha_1 = \tfrac12 \) and
\[
\cvec{x}^{(2)} = \bigl(\tfrac12,0,0\bigr) + \tfrac12\bigl(\tfrac12,-\tfrac12,-\tfrac12\bigr)
= \bigl(\tfrac34, -\tfrac14, -\tfrac14\bigr) = \cvec{x}^{\star},
\]
with \( \cvec{r}^{(2)} = \bigl(0,-\tfrac12,-\tfrac12\bigr) - \tfrac12(0,-1,-1) = \cvec{0} \). Two steps, as @cor-cg-finite-termination predicts, for a \( 3 \times 3 \) system. Checks: \( (\cvec{r}^{(1)})\tp\cvec{r}^{(0)} = 0 \) and \( (\cvec{p}^{(1)})\tp\A\cvec{p}^{(0)} = \bigl(\tfrac12,-\tfrac12,-\tfrac12\bigr)\cdot(2,1,1) = 1 - \tfrac12 - \tfrac12 = 0 \).
:::

::: {.warning}
**Finite termination is a theorem about exact arithmetic, and it is not how CG is used.** In the floating-point model of Section 1 the computed residuals lose their orthogonality, as the Lanczos vectors of Section 6 do. The two algorithms are closely related: started from the same \( \A \) and the same vector they build bases of the same Krylov spaces, and the tridiagonal matrix of @thm-lanczos can be assembled from the CG coefficients — which are *not* the \( \alpha_j \) and \( \beta_j \) of @thm-lanczos, those being the entries of that tridiagonal matrix, but different numbers. **That correspondence, due to Lanczos and to Hestenes and Stiefel, and the rounding behavior it carries across, due to Paige and Greenbaum, are described here and not proved; nothing in this section depends on either.** A run of CG on a matrix of order \( 10^6 \) is stopped after a few hundred steps, and the theorem that matters is @thm-cg-convergence below.
:::

## Chebyshev polynomials

@thm-cg-optimality (d) has an equivalent form that turns the whole question of speed into a question about polynomials, and that question has a classical answer. We need one family of polynomials and two facts about it.

*The Chebyshev polynomials stay within \( 1 \) on \( [-1,1] \) and then grow geometrically outside it.*

::: {#def-chebyshev-polynomials}
[Chebyshev Polynomials]

The **Chebyshev polynomials** \( T_0, T_1, T_2, \dots \in \nR[x] \) are defined by
\[
T_0 = 1, \qquad T_1 = x, \qquad
T_{k+1} = 2x\,T_k - T_{k-1} \ \ (k \ge 1).
\]
:::

The name comes from Chapter 11. Its table at the end of §10 lists the **monic** orthogonal polynomial sequence of @def-orthogonal-polynomial-sequence for the weight \( (1-t^2)^{-1/2} \) on \( (-1,1) \), and the \( T_k \) above are its members rescaled — which is why the recurrence here is not the one of @thm-three-term-recurrence, that theorem being stated for the monic normalization, where no factor \( 2 \) appears. The book has not proved that identification and nothing below uses it. Here the recurrence *is* the definition, and we prove what we need from it directly. The first few are
\[
T_2 = 2x^2 - 1, \quad T_3 = 4x^3 - 3x, \quad T_4 = 8x^4 - 8x^2 + 1 .
\]

We shall need the degrees, and the recurrence supplies them by induction on \( k \). For \( k = 0 \) and \( k = 1 \), \( \deg T_k = k \), with leading coefficient \( 1 \) in both cases. Let \( k \ge 1 \) and suppose \( \deg T_{k-1} = k-1 \) and \( \deg T_k = k \) with leading coefficient \( c_k \). Then \( 2xT_k \) has degree \( k+1 \) with leading coefficient \( 2c_k \), while \( \deg T_{k-1} = k - 1 < k+1 \), so no cancellation is possible in \( T_{k+1} = 2xT_k - T_{k-1} \) and \( \deg T_{k+1} = k+1 \) with leading coefficient \( 2c_k \). Hence \( \deg T_k = k \) for every \( k \), and since \( c_1 = 1 \) the doubling gives \( c_k = 2^{k-1} \) for \( k \ge 1 \).

The one trick in the subject is a change of variable. Every complex number \( x \) can be written as \( \tfrac12(w + w^{-1}) \) for some \( w \ne 0 \): the equation \( w^2 - 2xw + 1 = 0 \) has two roots in \( \nC \), neither of them \( 0 \) since their product is \( 1 \). In that variable the recurrence becomes trivial.

::: {#lem-chebyshev-extremal}
[Chebyshev Polynomials: Size Inside and Growth Outside]

For every \( k \ge 0 \) and every \( w \in \nC \setminus\{0\} \),
\[
T_k\Bigl(\frac{w + w^{-1}}{2}\Bigr) = \frac{w^{k} + w^{-k}}{2} .
\]{#eq-chebyshev-substitution}
Consequently:

::: {.enumerate options="label=(\alph*)"}
1. \( \lvert T_k(x)\rvert \le 1 \) for every real \( x \in [-1, 1] \), and \( T_k(1) = 1 \);
2. for every real \( z > 1 \),
\[
T_k(z) = \tfrac12\Bigl(\bigl(z + \sqrt{z^2-1}\bigr)^{k} + \bigl(z + \sqrt{z^2-1}\bigr)^{-k}\Bigr)
\ \ge\ \tfrac12\bigl(z + \sqrt{z^2-1}\bigr)^{k} ,
\]
and, separately, \( T_k(z) \ge 1 \).
:::
:::

::: {.idea}
Under \( x = \tfrac12(w + w^{-1}) \) the recurrence of @def-chebyshev-polynomials says nothing more than \( w^{k+1} + w^{-(k+1)} = (w + w^{-1})(w^k + w^{-k}) - (w^{k-1} + w^{-(k-1)}) \), which is true because the cross terms cancel. The two facts are then two choices of \( w \): on \( [-1,1] \) take \( \lvert w\rvert = 1 \), so that \( w^{k} \) and \( w^{-k} \) are again on the unit circle; outside, take \( w \) real and greater than \( 1 \), so that \( w^{k} \) grows geometrically.
:::

::: {.proof}
*The identity @eq-chebyshev-substitution.* Induct on \( k \). For \( k = 0 \) both sides are \( 1 \), and for \( k = 1 \) both are \( \tfrac12(w + w^{-1}) \). Assume the identity for \( k-1 \) and \( k \), with \( k \ge 1 \), and write \( x = \tfrac12(w + w^{-1}) \). Then
\[
\begin{aligned}
T_{k+1}(x) &= 2x\,T_k(x) - T_{k-1}(x)\\
&= (w + w^{-1})\frac{w^k + w^{-k}}{2} - \frac{w^{k-1} + w^{-(k-1)}}{2}\\
&= \frac{w^{k+1} + w^{-(k-1)} + w^{k-1} + w^{-(k+1)} - w^{k-1} - w^{-(k-1)}}{2},
\end{aligned}
\]
which is \( \tfrac12(w^{k+1} + w^{-(k+1)}) \), as required.

*(a).* Let \( x \in [-1,1] \) and put \( w = x + i\sqrt{1 - x^2} \). Then \( \lvert w\rvert^2 = x^2 + (1 - x^2) = 1 \), so \( w \ne 0 \) and \( w^{-1} = \conj{w} \) (@thm-conjugate-properties), whence \( \tfrac12(w + w^{-1}) = \tfrac12(w + \conj w) = x \). By @eq-chebyshev-substitution and \( \lvert u + v\rvert \le \lvert u\rvert + \lvert v\rvert \) (@thm-complex-triangle-inequality),
\[
\lvert T_k(x)\rvert = \tfrac12\lvert w^k + w^{-k}\rvert \le \tfrac12\bigl(\lvert w\rvert^k + \lvert w\rvert^{-k}\bigr) = 1 .
\]
For \( x = 1 \) take \( w = 1 \), giving \( T_k(1) = \tfrac12(1 + 1) = 1 \).

*(b).* Let \( z > 1 \) and put \( w = z + \sqrt{z^2 - 1} \), a real number \( > 1 \). Then
\[
w\bigl(z - \sqrt{z^2-1}\bigr) = z^2 - (z^2 - 1) = 1 ,
\]
so \( w^{-1} = z - \sqrt{z^2-1} \) and \( \tfrac12(w + w^{-1}) = z \). Now @eq-chebyshev-substitution gives the displayed formula. Both \( w^{k} \) and \( w^{-k} \) are positive, so dropping the second gives the displayed inequality. For the separate bound, \( \tfrac12(s + s^{-1}) \ge 1 \) for every \( s > 0 \), because \( s + s^{-1} - 2 = (s^{1/2} - s^{-1/2})^2 \ge 0 \); applying this with \( s = w^{k} > 0 \) gives \( T_k(z) = \tfrac12(w^k + w^{-k}) \ge 1 \). This proves the lemma.
:::

::: {.warning}
**Part (a) is false the moment \( x \) leaves \( [-1,1] \), and spectacularly so.** \( T_{10}(1.1) \) is already about \( 42.2 \), and \( T_{50}(1.1) \) exceeds \( 2 \times 10^{9} \). That explosion is not a defect; it is the whole resource. The polynomial in the next theorem is small where the eigenvalues live and large at \( 0 \), and the ratio of the two is what CG converts into speed.
:::


::: {.remark}
That the Chebyshev polynomials are also **extremal** — among monic polynomials of degree \( k \), the scaled \( T_k/2^{k-1} \) has the smallest maximum modulus on \( [-1,1] \) — is classical, is not proved here, and is not needed. What @thm-cg-convergence uses is only that \( T_k \), rescaled, is an admissible competitor in the minimum of @eq-cg-polynomial-min: small on the interval where the eigenvalues lie, and large at \( 0 \).
:::

## The square root

::: {#thm-cg-convergence}
[Convergence of Conjugate Gradients]

Let \( \A \in M_n(\nR) \) be symmetric positive definite with \( \kappa = \kappa_2(\A) \), let \( \cvec{b} \in \nR^n \), and let \( \cvec{x}^{(k)} \) be the conjugate gradient iterates from \( \cvec{x}^{(0)} \), with \( \cvec{x}^{(k)} \coloneqq \cvec{x}^{\star} \) once the iteration has terminated. Then for every \( k \ge 0 \),
\[
\norm{\cvec{x}^{(k)} - \cvec{x}^{\star}}_{\A}
\ \le\ 2\Bigl(\frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1}\Bigr)^{k}\,\norm{\cvec{x}^{(0)} - \cvec{x}^{\star}}_{\A} .
\]
:::

::: {.idea}
Three moves. ① @thm-cg-optimality says the CG error is the smallest among all errors reachable from the Krylov space; writing out what "reachable" means turns that into: the smallest value of \( \norm{q(\A)\cvec{\varepsilon}^{(0)}}_{\A} \) over polynomials \( q \) of degree \( \le k \) with \( q(0) = 1 \). ② In an eigenbasis that quantity is at most \( \max_i\lvert q(\lambda_i)\rvert \) times the initial error, so we need one polynomial that is \( 1 \) at \( 0 \) and small on \( [\lambda_n, \lambda_1] \). ③ Chebyshev's polynomial, rescaled so that the interval becomes \( [-1,1] \), is that polynomial, and @lem-chebyshev-extremal measures it.
:::

::: {.proof}
If \( \kappa = 1 \) then \( \lambda_1 = \lambda_n \), so \( \A = \lambda_1\I \) by the spectral theorem, and \( \cvec{p}^{(0)} = \cvec{r}^{(0)} \) gives \( \alpha_0 = 1/\lambda_1 \) and \( \cvec{x}^{(1)} = \cvec{x}^{\star} \); the bound then reads \( 0 \le 0 \) for \( k \ge 1 \) and \( \norm{\cvec{\varepsilon}^{(0)}}_{\A} \le 2\norm{\cvec{\varepsilon}^{(0)}}_{\A} \) for \( k = 0 \), both true. So assume \( \kappa > 1 \). We may also assume the iteration has not terminated before step \( k \), since once it has, the left-hand side is \( 0 \).

**Step 1: the error is a polynomial in \( \A \) applied to the initial error.** Write \( \cvec{\varepsilon}^{(0)} = \cvec{x}^{(0)} - \cvec{x}^{\star} \), so \( \cvec{r}^{(0)} = -\A\cvec{\varepsilon}^{(0)} \) by @eq-residual-error. A vector of \( \cvec{x}^{(0)} + \cK_k \) has the form \( \cvec{x} = \cvec{x}^{(0)} + \sum_{j=0}^{k-1}c_j\A^{j}\cvec{r}^{(0)} \), and then
\[
\cvec{x} - \cvec{x}^{\star} = \cvec{\varepsilon}^{(0)} - \sum_{j=0}^{k-1}c_j\A^{j+1}\cvec{\varepsilon}^{(0)} = q(\A)\,\cvec{\varepsilon}^{(0)},
\qquad q(x) = 1 - \sum_{j=0}^{k-1}c_jx^{j+1} .
\]
As the \( c_j \) range over \( \nR^k \), \( q \) ranges over **all** polynomials of degree at most \( k \) with \( q(0) = 1 \). So @thm-cg-optimality (d) says
\[
\norm{\cvec{\varepsilon}^{(k)}}_{\A}
= \min\bigl\{\norm{q(\A)\cvec{\varepsilon}^{(0)}}_{\A} : \deg q \le k,\ q(0) = 1\bigr\} .
\]{#eq-cg-polynomial-min}

**Step 2: one eigenbasis estimate.** By @cor-spectral-real-matrix take an orthonormal basis \( \cvec{q}_1, \dots, \cvec{q}_n \) with \( \A\cvec{q}_i = \lambda_i\cvec{q}_i \), and write \( \cvec{\varepsilon}^{(0)} = \sum_i u_i\cvec{q}_i \). Then \( q(\A)\cvec{q}_i = q(\lambda_i)\cvec{q}_i \), so
\[
\norm{q(\A)\cvec{\varepsilon}^{(0)}}_{\A}^2 = \sum_i \lambda_i\,q(\lambda_i)^2u_i^2
\le \Bigl(\max_i \lvert q(\lambda_i)\rvert\Bigr)^{2}\sum_i\lambda_iu_i^2 ,
\]
and \( \sum_i\lambda_iu_i^2 = \norm{\cvec{\varepsilon}^{(0)}}_{\A}^2 \). Every \( \lambda_i \) lies in \( [\lambda_n, \lambda_1] \), so with @eq-cg-polynomial-min, for any admissible \( q \),
\[
\norm{\cvec{\varepsilon}^{(k)}}_{\A} \le \Bigl(\max_{\lambda_n \le \lambda \le \lambda_1}\lvert q(\lambda)\rvert\Bigr)\norm{\cvec{\varepsilon}^{(0)}}_{\A} .
\]{#eq-cg-any-polynomial}

**Step 3: the polynomial.** Put
\[
z = \frac{\lambda_1 + \lambda_n}{\lambda_1 - \lambda_n} = \frac{\kappa + 1}{\kappa - 1} > 1,
\qquad
q(\lambda) = \frac{1}{T_k(z)}\,T_k\Bigl(\frac{\lambda_1 + \lambda_n - 2\lambda}{\lambda_1 - \lambda_n}\Bigr).
\]
The inner expression is an affine function of \( \lambda \) carrying \( \lambda_n \) to \( 1 \) and \( \lambda_1 \) to \( -1 \), so it maps \( [\lambda_n, \lambda_1] \) into \( [-1,1] \); and it sends \( \lambda = 0 \) to \( z \). By @lem-chebyshev-extremal (b), \( T_k(z) \ge 1 > 0 \), so \( q \) is a well-defined polynomial of degree at most \( k \), and \( q(0) = T_k(z)/T_k(z) = 1 \). By @lem-chebyshev-extremal (a),
\[
\max_{\lambda_n \le \lambda \le \lambda_1}\lvert q(\lambda)\rvert \le \frac{1}{T_k(z)} .
\]

**Step 4: measuring \( T_k(z) \).** Since \( \kappa > 1 \),
\[
z^2 - 1 = \frac{(\kappa+1)^2 - (\kappa-1)^2}{(\kappa-1)^2} = \frac{4\kappa}{(\kappa-1)^2},
\qquad \sqrt{z^2-1} = \frac{2\sqrt\kappa}{\kappa - 1},
\]
so, using \( \kappa - 1 = (\sqrt\kappa-1)(\sqrt\kappa+1) \),
\[
z + \sqrt{z^2-1} = \frac{\kappa + 1 + 2\sqrt\kappa}{\kappa - 1}
= \frac{(\sqrt\kappa + 1)^2}{(\sqrt\kappa-1)(\sqrt\kappa+1)}
= \frac{\sqrt\kappa + 1}{\sqrt\kappa - 1} .
\]
By @lem-chebyshev-extremal (b), \( T_k(z) \ge \tfrac12\bigl((\sqrt\kappa+1)/(\sqrt\kappa-1)\bigr)^{k} \), so \( 1/T_k(z) \le 2\bigl((\sqrt\kappa-1)/(\sqrt\kappa+1)\bigr)^{k} \). Feeding this into @eq-cg-any-polynomial proves the theorem.
:::

The square root is the whole gain. Take \( \kappa = 100 \). Steepest descent contracts by at most \( 99/101 \approx 0.9802 \) per step, so reducing the energy-norm error by \( 10^{-6} \) needs about \( 691 \) steps; conjugate gradients contracts by \( 9/11 \approx 0.8182 \), and \( 2(9/11)^k \le 10^{-6} \) already at \( k = 73 \). Both cost one product with \( \A \) per step, so the ratio of the counts is the ratio of the work.

::: {.check}
Why does the factor \( 2 \) in @thm-cg-convergence cost so little, and why is it there at all?
:::

::: {.solution}
It costs little because it is a constant against a geometric factor: absorbing it changes the step count by \( \log 2/\log\bigl((\sqrt\kappa+1)/(\sqrt\kappa-1)\bigr) \), about \( 3.5 \) steps out of \( 73 \) when \( \kappa = 100 \). It is there because the lower bound for \( T_k(z) \) in @lem-chebyshev-extremal (b) throws away the term \( w^{-k} \); the surviving \( \tfrac12 \) is exactly this \( 2 \).
:::

::: {.remark}
The bound uses only the two ends of the spectrum, and it is often pessimistic. @eq-cg-any-polynomial holds for *every* admissible polynomial, so if the eigenvalues fall into a few tight clusters one may take \( q \) small near each cluster and do far better; @cor-cg-finite-termination is the extreme case. Conjugate gradients sees the whole spectrum, not just its ends.
:::

## Two footnotes: Chebyshev iteration and preconditioning

The polynomial in Step 3 depends only on \( \lambda_1 \) and \( \lambda_n \), so one can *fix* it in advance and update the iterates by the recurrence of @def-chebyshev-polynomials. This is the **Chebyshev iteration**. Three things are said about it: that it attains the bound of @thm-cg-convergence rather than beating it; that it needs estimates of \( \lambda_1 \) and \( \lambda_n \) which CG does not; and that in exchange it forms no inner products, which matters when the work is split across many processors. **None of the three is proved here.** The method and its analysis are due to Golub and Varga, and nothing in this section depends on them.

Since the cost is governed by \( \sqrt\kappa \), it pays to replace \( \A\cvec{x} = \cvec{b} \) by an equivalent system of smaller condition number. Choosing a symmetric positive definite \( \M \) close to \( \A \), and writing \( \M = \C\C\tp \), one applies CG to
\[
(\C^{-1}\A\C^{-\top})\cvec{y} = \C^{-1}\cvec{b}, \qquad \cvec{x} = \C^{-\top}\cvec{y} ,
\]
whose matrix is symmetric positive definite (@prp-congruence-positivity) and whose eigenvalues are the generalized eigenvalues of the pencil \( \A - \lambda\M \) of @def-generalized-eigenvalue, as Exercise C3 below asks you to check. This is **preconditioning**, and it is a subject rather than a theorem: which \( \M \) to choose depends on where \( \A \) came from, and no theorem of linear algebra answers that. We state the mechanism and stop.

## Exercises

### A. Check your understanding

:::: {#exr-conjugate-gradient-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. Define the energy inner product of a symmetric positive definite \( \A \), and say which clause of @def-positive-semidefinite makes it an inner product.
2. State @prp-quadratic-minimizer, and explain in one sentence why it makes \( \norm{\cdot}_{\A} \) the natural yardstick for the error.
3. State the optimality property of the \( k \)-th conjugate gradient iterate, naming the set over which it is optimal.
4. Determine whether the following statement is correct, and justify your answer: in exact arithmetic, conjugate gradients applied to a \( 1000 \times 1000 \) positive definite matrix with \( 5 \) distinct eigenvalues terminates after at most \( 5 \) steps.
5. Write down the two Chebyshev facts of @lem-chebyshev-extremal, and say which of the two supplies the \( \sqrt\kappa \) in @thm-cg-convergence.
:::
::::

::: {.solution}
(a) \( \inner{\cvec{x}}{\cvec{y}}_{\A} = \cvec{y}\tp\A\cvec{x} \). Symmetry and bilinearity hold for any symmetric \( \A \); what makes it an inner product is \( \inner{\cvec{x}}{\cvec{x}}_{\A} = \cvec{x}\tp\A\cvec{x} > 0 \) for \( \cvec{x} \ne \cvec{0} \), which is clause (P2) of @def-positive-semidefinite in its strict form.

(b) \( \phi(\cvec{x}) - \phi(\cvec{x}^{\star}) = \tfrac12\norm{\cvec{x}-\cvec{x}^{\star}}_{\A}^2 \), where \( \phi(\cvec{x}) = \tfrac12\cvec{x}\tp\A\cvec{x} - \cvec{b}\tp\cvec{x} \) and \( \cvec{x}^{\star} = \A^{-1}\cvec{b} \). So the energy norm of the error *is* the excess of \( \phi \) over its minimum, up to the factor \( \tfrac12 \): it is the quantity every descent method is built to decrease.

(c) By @thm-cg-optimality (d), \( \cvec{x}^{(k)} \) is the unique minimizer of \( \norm{\cvec{x} - \cvec{x}^{\star}}_{\A} \) over the affine set \( \cvec{x}^{(0)} + \cK_k(\A, \cvec{r}^{(0)}) \).

(d) Correct. By @cor-cg-finite-termination the number of steps is at most the number \( d \) of distinct eigenvalues, here \( 5 \), and the order \( 1000 \) plays no part. The proof is that \( q(\A) = \O \) for the degree-\( 5 \) polynomial with the distinct eigenvalues as roots, so the Krylov spaces stop growing at dimension \( 5 \).

(e) \( \lvert T_k\rvert \le 1 \) on \( [-1,1] \), and \( T_k(z) \ge \tfrac12(z + \sqrt{z^2-1})^k \) for \( z > 1 \). The second supplies the square root: at \( z = (\kappa+1)/(\kappa-1) \) the number \( z + \sqrt{z^2-1} \) equals \( (\sqrt\kappa+1)/(\sqrt\kappa-1) \), and the square root enters through \( \sqrt{z^2-1} = 2\sqrt\kappa/(\kappa-1) \).
:::

### B. Practice

:::: {#exr-conjugate-gradient-b1}
[B1: Steepest descent by hand]

Let \( \A = \begin{pmatrix} 2 & 0 \\ 0 & 1\end{pmatrix} \), \( \cvec{b} = (2, 1) \) and \( \cvec{x}^{(0)} = (0, 0) \).

::: {.enumerate options="label=(\alph*)"}
1. Compute \( \cvec{x}^{(1)} \) and \( \cvec{x}^{(2)} \) by steepest descent.
2. Compute \( \norm{\cvec{x}^{(k)} - \cvec{x}^{\star}}_{\A}^2 \) for \( k = 0, 1, 2 \) and compare the ratios with the bound of @thm-steepest-descent.
:::
::::

::: {.solution}
Here \( \cvec{x}^{\star} = (1,1) \) and \( \kappa = 2 \), so the bound's factor is \( (\kappa-1)/(\kappa+1) = \tfrac13 \).

(a) \( \cvec{r}^{(0)} = (2,1) \), \( \cvec{r}\tp\cvec{r} = 5 \), \( \cvec{r}\tp\A\cvec{r} = 2\cdot4 + 1 = 9 \), so \( t_0 = \tfrac59 \) and \( \cvec{x}^{(1)} = \bigl(\tfrac{10}{9}, \tfrac59\bigr) \). Then \( \cvec{r}^{(1)} = (2,1) - \A\cvec{x}^{(1)} = \bigl(2 - \tfrac{20}{9},\ 1 - \tfrac59\bigr) = \bigl(-\tfrac29, \tfrac49\bigr) \). Now \( \cvec{r}\tp\cvec{r} = \tfrac{20}{81} \) and \( \cvec{r}\tp\A\cvec{r} = 2\cdot\tfrac{4}{81} + \tfrac{16}{81} = \tfrac{24}{81} \), so \( t_1 = \tfrac{20}{24} = \tfrac56 \) and
\[
\cvec{x}^{(2)} = \Bigl(\tfrac{10}{9} - \tfrac56\cdot\tfrac29,\ \tfrac59 + \tfrac56\cdot\tfrac49\Bigr)
= \Bigl(\tfrac{25}{27}, \tfrac{25}{27}\Bigr).
\]

(b) The errors are \( (-1,-1) \), \( \bigl(\tfrac19, -\tfrac49\bigr) \), \( \bigl(-\tfrac{2}{27}, -\tfrac{2}{27}\bigr) \), with squared energy norms
\[
3, \qquad 2\cdot\tfrac1{81} + \tfrac{16}{81} = \tfrac{18}{81} = \tfrac29, \qquad
3\cdot\tfrac{4}{729} = \tfrac{4}{243}.
\]
The ratios are \( \tfrac{2}{27} \) and \( \tfrac{2}{27} \), both well below the bound's \( (\tfrac13)^2 = \tfrac19 \). The bound is not attained here because the initial residual does not split its weight equally between the two eigenvector directions, which is what equality in @lem-kantorovich demands.
:::

:::: {#exr-conjugate-gradient-b2}
[B2: Conjugate gradients by hand]

Let \( \A = \begin{pmatrix} 4 & 1 \\ 1 & 3\end{pmatrix} \), \( \cvec{b} = (1, 2) \) and \( \cvec{x}^{(0)} = (0,0) \). Run conjugate gradients to termination, and verify at each stage that the residuals are orthogonal and the directions \( \A \)-orthogonal.
::::

::: {.solution}
\( \det\A = 11 \), so \( \cvec{x}^{\star} = \tfrac1{11}(3\cdot1 - 1\cdot2,\ -1\cdot1 + 4\cdot2) = \bigl(\tfrac1{11}, \tfrac7{11}\bigr) \).

*Step 0.* \( \cvec{r}^{(0)} = \cvec{p}^{(0)} = (1,2) \); \( (\cvec{r}^{(0)})\tp\cvec{r}^{(0)} = 5 \); \( \A\cvec{p}^{(0)} = (6, 7) \); \( (\cvec{p}^{(0)})\tp\A\cvec{p}^{(0)} = 6 + 14 = 20 \). So \( \alpha_0 = \tfrac14 \), \( \cvec{x}^{(1)} = \bigl(\tfrac14, \tfrac12\bigr) \) and
\[
\cvec{r}^{(1)} = (1,2) - \tfrac14(6,7) = \bigl(-\tfrac12, \tfrac14\bigr).
\]
Check: \( (\cvec{r}^{(1)})\tp\cvec{r}^{(0)} = -\tfrac12 + \tfrac12 = 0 \). Then \( (\cvec{r}^{(1)})\tp\cvec{r}^{(1)} = \tfrac14 + \tfrac1{16} = \tfrac5{16} \), \( \beta_0 = \tfrac{5/16}{5} = \tfrac1{16} \) and
\[
\cvec{p}^{(1)} = \bigl(-\tfrac12, \tfrac14\bigr) + \tfrac1{16}(1,2) = \bigl(-\tfrac7{16}, \tfrac38\bigr).
\]
Check: \( (\cvec{p}^{(1)})\tp\A\cvec{p}^{(0)} = \bigl(-\tfrac7{16}\bigr)6 + \tfrac38\cdot 7 = -\tfrac{42}{16} + \tfrac{42}{16} = 0 \).

*Step 1.* \( \A\cvec{p}^{(1)} = \bigl(4(-\tfrac7{16}) + \tfrac38,\ -\tfrac7{16} + 3\cdot\tfrac38\bigr) = \bigl(-\tfrac{11}{8}, \tfrac{11}{16}\bigr) \), so
\[
(\cvec{p}^{(1)})\tp\A\cvec{p}^{(1)} = \tfrac{77}{128} + \tfrac{33}{128} = \tfrac{55}{64},
\qquad
\alpha_1 = \frac{5/16}{55/64} = \frac{4}{11} .
\]
Then
\[
\cvec{x}^{(2)} = \bigl(\tfrac14, \tfrac12\bigr) + \tfrac4{11}\bigl(-\tfrac7{16}, \tfrac38\bigr)
= \bigl(\tfrac{11}{44} - \tfrac{7}{44},\ \tfrac{11}{22} + \tfrac{3}{22}\bigr)
= \bigl(\tfrac1{11}, \tfrac7{11}\bigr) = \cvec{x}^{\star} ,
\]
and
\[
\cvec{r}^{(2)} = \bigl(-\tfrac12, \tfrac14\bigr) - \tfrac4{11}\bigl(-\tfrac{11}{8}, \tfrac{11}{16}\bigr)
= \bigl(-\tfrac12 + \tfrac12,\ \tfrac14 - \tfrac14\bigr) = \cvec{0} .
\]
Two steps for a \( 2 \times 2 \) system, which is what @cor-cg-finite-termination allows.
:::

:::: {#exr-conjugate-gradient-b3}
[B3: Chebyshev by recurrence]

::: {.enumerate options="label=(\alph*)"}
1. Compute \( T_5 \) from @def-chebyshev-polynomials.
2. Evaluate \( T_5(1) \), \( T_5(-1) \) and \( T_5(0) \), and check them against @lem-chebyshev-extremal (a).
3. Evaluate \( T_5(2) \) from the polynomial, and check it against the closed formula of @lem-chebyshev-extremal (b).
:::
::::

::: {.solution}
(a) \( T_2 = 2x^2-1 \), \( T_3 = 2x(2x^2-1) - x = 4x^3-3x \), \( T_4 = 2x(4x^3-3x) - (2x^2-1) = 8x^4 - 8x^2 + 1 \), and
\[
T_5 = 2x(8x^4-8x^2+1) - (4x^3-3x) = 16x^5 - 20x^3 + 5x .
\]

(b) \( T_5(1) = 16 - 20 + 5 = 1 \), \( T_5(-1) = -1 \), \( T_5(0) = 0 \). All three have absolute value at most \( 1 \), as (a) of the lemma requires, and the first is the equality \( T_k(1) = 1 \).

(c) \( T_5(2) = 16\cdot32 - 20\cdot8 + 10 = 512 - 160 + 10 = 362 \). By the closed formula with \( z = 2 \), \( w = 2 + \sqrt3 \) and \( w^{-1} = 2 - \sqrt3 \), so
\[
T_5(2) = \tfrac12\bigl((2+\sqrt3)^5 + (2-\sqrt3)^5\bigr) .
\]
Expanding, \( (2\pm\sqrt3)^5 = 362 \pm 209\sqrt3 \), so the half-sum is \( 362 \). The two agree, and the growth is visible: \( T_5 \) is at most \( 1 \) on \( [-1,1] \) and already \( 362 \) at \( 2 \).
:::

### C. Going deeper

:::: {#exr-conjugate-gradient-c1}
[C1: Sharpness of Kantorovich]

Let \( a \ge c > 0 \) and let \( \A = \diag(a, c) \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that for \( \cvec{y} = (1, 1) \) the inequality of @lem-kantorovich is an equality.
2. Hence deduce that the constant \( (\kappa-1)/(\kappa+1) \) in @thm-steepest-descent cannot be replaced by any smaller one.
:::
::::

::: {.solution}
(a) \( \cvec{y}\tp\A\cvec{y} = a + c \), \( \cvec{y}\tp\A^{-1}\cvec{y} = a^{-1} + c^{-1} = (a+c)/(ac) \), and \( \cvec{y}\tp\cvec{y} = 2 \). So the left side is \( (a+c)^2/(ac) \) and the right side is \( \bigl((a+c)^2/(4ac)\bigr)\cdot 4 = (a+c)^2/(ac) \). They agree.

(b) Take \( \cvec{b} = (a, c) \), so that \( \cvec{x}^{\star} = (1,1) \), and \( \cvec{x}^{(0)} = \bigl(1 - \tfrac1a,\ 1 - \tfrac1c\bigr) \), so that \( \cvec{\varepsilon}^{(0)} = \bigl(-\tfrac1a, -\tfrac1c\bigr) \). Then \( \cvec{r}^{(0)} = -\A\cvec{\varepsilon}^{(0)} = (1,1) \), which is the vector of part (a). By the proof of @thm-steepest-descent the one-step ratio is
\[
1 - \frac{(\cvec{r}\tp\cvec{r})^2}{(\cvec{r}\tp\A\cvec{r})(\cvec{r}\tp\A^{-1}\cvec{r})} = 1 - \frac{4ac}{(a+c)^2} = \Bigl(\frac{\kappa-1}{\kappa+1}\Bigr)^2 ,
\]
so the first step attains the bound exactly. Moreover \( \cvec{r}^{(1)} = \cvec{r}^{(0)} - t_0\A\cvec{r}^{(0)} = (1 - t_0a,\ 1 - t_0c) \) with \( t_0 = 2/(a+c) \), giving \( \cvec{r}^{(1)} = \bigl((c-a)/(a+c)\bigr)(1, -1) \); its two components again have equal absolute value, so part (a) applies to it up to sign and scale. That is enough: replacing \( \cvec{y} \) by \( s\cvec{y} \) multiplies both sides of @lem-kantorovich by \( s^4 \), and changing the sign of a coordinate changes neither side, since \( \A \) and \( \A^{-1} \) are diagonal. So every step attains the bound. Hence no constant smaller than \( (\kappa-1)/(\kappa+1) \) can work. (@exm-steepest-descent-sharp is the case \( a = 9 \), \( c = 1 \), rescaled.)
:::

:::: {#exr-conjugate-gradient-c2}
[C2: Finite termination, from polynomials]

Give a second proof of the second statement of @cor-cg-finite-termination — that \( d \) distinct eigenvalues force termination in at most \( d \) steps — using @eq-cg-polynomial-min instead of a dimension count. *Hint: consider \( q(x) = \prod_{i=1}^{d}(1 - x/\mu_i) \).*
::::

::: {.solution}
Let \( \mu_1, \dots, \mu_d \) be the distinct eigenvalues of \( \A \); all are positive, so \( q(x) = \prod_{i=1}^{d}(1 - x/\mu_i) \) is defined, has degree \( d \), and satisfies \( q(0) = 1 \). It is therefore admissible in @eq-cg-polynomial-min with \( k = d \). By Step 2 of the proof of @thm-cg-convergence,
\[
\norm{\cvec{\varepsilon}^{(d)}}_{\A}^2 \le \sum_i\lambda_i\,q(\lambda_i)^2u_i^2 = 0 ,
\]
since every eigenvalue \( \lambda_i \) of \( \A \) equals some \( \mu_j \) and so is a root of \( q \). Hence \( \cvec{\varepsilon}^{(d)} = \cvec{0} \) and \( \cvec{x}^{(d)} = \cvec{x}^{\star} \). (@eq-cg-polynomial-min was stated for iterates before termination; if the iteration stops earlier the conclusion is immediate.)
:::

:::: {#exr-conjugate-gradient-c3}
[C3: What preconditioning does to the spectrum]

Let \( \A, \M \in M_n(\nR) \) be symmetric positive definite and write \( \M = \C\C\tp \) with \( \C \) invertible, which is possible by @thm-cholesky.

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( \C^{-1}\A\C^{-\top} \) is symmetric positive definite.
2. Prove that \( \C^{-1}\A\C^{-\top} \) and \( \M^{-1}\A \) are similar, and deduce that their eigenvalues coincide.
3. Hence show that those eigenvalues are exactly the generalized eigenvalues of the pencil \( \A - \lambda\M \) in the sense of @def-generalized-eigenvalue, and say what @thm-cg-convergence then predicts for preconditioned conjugate gradients.
:::
::::

::: {.solution}
(a) It is symmetric because \( (\C^{-1}\A\C^{-\top})\tp = \C^{-1}\A\tp\C^{-\top} = \C^{-1}\A\C^{-\top} \). It is positive definite by @prp-congruence-positivity (b) applied with \( \S = \C^{-\top} \), which is invertible.

(b) Put \( \P = \C^{-\top} \), which is invertible. Then
\[
\P\bigl(\C^{-1}\A\C^{-\top}\bigr)\P^{-1}
= \C^{-\top}\C^{-1}\A\C^{-\top}\C\tp
= \C^{-\top}\C^{-1}\A
= (\C\C\tp)^{-1}\A = \M^{-1}\A ,
\]
using \( (\C\C\tp)^{-1} = \C^{-\top}\C^{-1} \). So the two matrices are similar, and similar matrices have the same characteristic polynomial (@thm-charpoly-similarity-invariant), hence the same eigenvalues with multiplicity.

(c) By @def-generalized-eigenvalue, \( \lambda \) is a generalized eigenvalue of the pencil \( \A - \lambda\M \) exactly when \( \A\cvec{v} = \lambda\M\cvec{v} \) for some \( \cvec{v} \ne \cvec{0} \), that is when \( \M^{-1}\A\cvec{v} = \lambda\cvec{v} \); so the generalized eigenvalues are the eigenvalues of \( \M^{-1}\A \), which by (b) are those of \( \C^{-1}\A\C^{-\top} \). Running conjugate gradients on \( (\C^{-1}\A\C^{-\top})\cvec{y} = \C^{-1}\cvec{b} \) therefore converges at the rate of @thm-cg-convergence with \( \kappa \) replaced by the ratio of the largest to the smallest generalized eigenvalue of \( \A \) relative to \( \M \). Choosing \( \M \) close to \( \A \) makes that ratio close to \( 1 \); choosing \( \M = \A \) makes it exactly \( 1 \), at the cost of having to solve with \( \A \).
:::
