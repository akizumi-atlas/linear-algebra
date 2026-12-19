# Multilinear Alternating Forms

The previous section found that signed area obeys a few rules: it is linear in each side separately, it vanishes when two sides are equal, and swapping the sides changes its sign. This section gives these rules names for functions of \( k \) vectors in an arbitrary vector space, and derives everything that follows from them before any formula exists. The main result is that "zero on equal arguments" already implies the swap rule, the shear rule and vanishing on dependent lists. The swap rule, in turn, gives back "zero on equal arguments" only when \( 1 + 1 \neq 0 \) in the field.

Throughout, \( V \) is a vector space over a field \( F \), \( k \ge 1 \) is an integer, and \( V^k = V \times \cdots \times V \) is the set of \( k \)-tuples of vectors (@def-n-tuple).

## Multilinear forms

Signed area is not a linear function of the pair \( (\cvec{u}, \cvec{v}) \): doubling both sides multiplies the area by four, not by two. What it does have is linearity in \( \cvec{u} \) when \( \cvec{v} \) is held fixed, and linearity in \( \cvec{v} \) when \( \cvec{u} \) is held fixed. This "one slot at a time" linearity recurs throughout the book: in the dot product, later in inner products and bilinear forms, and in the determinant. So we give it a name.

*A multilinear form is a function of several vectors that is linear in each vector while the others are held fixed.*

::: {#def-multilinear-form}
[Multilinear Form]

A function \( f \colon V^k \to F \) is **\( k \)-linear**, or a **multilinear form** on \( V \), if **for every** position \( i \in \{1, \dots, k\} \) and **every** choice of \( \elem{v}_1, \dots, \elem{v}_{i-1}, \elem{v}_{i+1}, \dots, \elem{v}_k \in V \), the function
\[
  V \to F, \qquad \elem{x} \mapsto f(\elem{v}_1, \dots, \elem{v}_{i-1}, \elem{x}, \elem{v}_{i+1}, \dots, \elem{v}_k)
\]
is linear. A \( 2 \)-linear form is called **bilinear**.
:::

In words: fix all arguments except the one in position \( i \). What remains is a function of one vector, and it must be a linear functional (@def-linear-functional). Written out, for all \( \elem{x}, \elem{y} \in V \) and \( c \in F \),
\[
  \begin{aligned}
  f(\dots, \elem{x} + \elem{y}, \dots) &= f(\dots, \elem{x}, \dots) + f(\dots, \elem{y}, \dots), \\
  f(\dots, c\elem{x}, \dots) &= c\,f(\dots, \elem{x}, \dots),
  \end{aligned}
\]
where the dots stand for the same fixed vectors on both sides. The condition is imposed for **every** position \( i \), one at a time.

Some examples:

- **Signed area.** On \( F^2 \), \( f(\cvec{u}, \cvec{v}) = u_1v_2 - u_2v_1 \) is bilinear. For fixed \( \cvec{v} \), the map \( \cvec{u} \mapsto v_2u_1 - v_1u_2 \) is a linear functional on \( F^2 \), and for fixed \( \cvec{u} \), so is \( \cvec{v} \mapsto u_1v_2 - u_2v_1 \).
- **The dot product.** On \( F^n \), \( (\cvec{u}, \cvec{v}) \mapsto u_1v_1 + \dots + u_nv_n \) is bilinear, by the same one-slot check.
- **Products of functionals.** If \( \varphi_1, \dots, \varphi_k \in V^{*} \), then \( f(\elem{v}_1, \dots, \elem{v}_k) = \varphi_1(\elem{v}_1)\varphi_2(\elem{v}_2) \cdots \varphi_k(\elem{v}_k) \) is \( k \)-linear: in position \( i \) it is the linear functional \( \varphi_i \) multiplied by the fixed scalar \( \prod_{j \neq i} \varphi_j(\elem{v}_j) \). For instance, on \( F[x] \), \( (p, q) \mapsto p(0)q(1) \) is bilinear, since evaluation at a point is linear (@thm-evaluation-respects-operations).
- **The degenerate case \( k = 1 \).** A \( 1 \)-linear form is exactly a linear functional on \( V \). So multilinear forms generalize the dual space of Chapter 5.

::: {.warning}
**Multilinear is not linear.** A bilinear form is **not** a linear function of the pair. For the signed area \( f(\cvec{u}, \cvec{v}) = u_1v_2 - u_2v_1 \) on \( \nR^2 \), scaling both arguments by \( 2 \) gives \( f(2\cvec{e}_1, 2\cvec{e}_2) = 4 \), not \( 2f(\cvec{e}_1, \cvec{e}_2) = 2 \). Adding in both slots at once is not allowed either: \( f(\cvec{e}_1 + \cvec{0}, \cvec{e}_1 + \cvec{e}_2) = f(\cvec{e}_1, \cvec{e}_1 + \cvec{e}_2) = 1 \), while \( f(\cvec{e}_1, \cvec{e}_1) + f(\cvec{0}, \cvec{e}_2) = 0 \). Pull out scalars and split sums **one slot at a time**.
:::

## Alternating and skew-symmetric forms

The second rule of signed area was geometric: if two edges coincide, the parallelogram or box is flat. There are two natural ways to put this into algebra. One says the value is **zero** when two arguments are equal. The other says the value **changes sign** when two arguments are swapped. They look like two phrasings of one idea, but they are not the same, and we must choose.

*An alternating form vanishes as soon as two of its arguments coincide.*

::: {#def-alternating-form}
[Alternating Form]

A \( k \)-linear form \( f \colon V^k \to F \) is **alternating** if \( f(\elem{v}_1, \dots, \elem{v}_k) = 0 \) **whenever** \( \elem{v}_i = \elem{v}_j \) for **some** pair of positions \( i \neq j \).
:::

::: {#def-skew-symmetric-form}
[Skew-Symmetric Form]

A \( k \)-linear form \( f \colon V^k \to F \) is **skew-symmetric** if, **for all** \( \elem{v}_1, \dots, \elem{v}_k \in V \) and **all** positions \( i < j \), swapping the arguments in positions \( i \) and \( j \) multiplies the value by \( -1 \):
\[
  f(\elem{v}_1, \dots, \elem{v}_j, \dots, \elem{v}_i, \dots, \elem{v}_k) = -f(\elem{v}_1, \dots, \elem{v}_i, \dots, \elem{v}_j, \dots, \elem{v}_k),
\]
where on the left \( \elem{v}_j \) sits in position \( i \), \( \elem{v}_i \) sits in position \( j \), and all other positions are unchanged.
:::

In words: "alternating" asks for the value \( 0 \) as soon as **any two** positions, adjacent or not, hold the same vector, whatever the remaining arguments are. It is a condition on the inputs where two entries coincide, and says nothing directly about other inputs. "Skew-symmetric" is a condition on **every** input: it compares the value at a list with the value at the list with two entries exchanged.

::: {#exm-alternating-forms}
[Alternating Forms]

Check that each of the following is an alternating form.

::: {.enumerate options="label=(\alph*)"}
1. On \( F^2 \), for a fixed \( c \in F \): \( f_c(\cvec{u}, \cvec{v}) = c(u_1v_2 - u_2v_1) \).
2. On \( F^3 \), for fixed coordinate indices \( 1 \le r < s \le 3 \): \( g_{rs}(\cvec{u}, \cvec{v}) = u_rv_s - u_sv_r \).
3. On \( F[x] \): \( h(p, q) = p(0)q(1) - p(1)q(0) \).
4. On any \( V \), with \( k = 1 \): any linear functional \( \varphi \in V^{*} \).
:::
:::

::: {.solution}
(a) Bilinearity is the one-slot check above, multiplied by the constant \( c \). With \( k = 2 \) the only pair of positions is \( (1, 2) \), and \( f_c(\cvec{u}, \cvec{u}) = c(u_1u_2 - u_2u_1) = 0 \) by commutativity in \( F \). So \( f_c \) is alternating. For \( c = 0 \) it is the zero form, which is alternating for the silly reason that it is zero everywhere; for \( c = 1 \) it is the signed area of the previous section.

(b) In each slot \( g_{rs} \) is a linear functional, as in (a), and \( g_{rs}(\cvec{u}, \cvec{u}) = u_ru_s - u_su_r = 0 \). Over \( \nR \) these three forms are, up to sign and order, the components of the cross product: \( \cvec{u} \times \cvec{v} = \bigl(g_{23}(\cvec{u}, \cvec{v}), -g_{13}(\cvec{u}, \cvec{v}), g_{12}(\cvec{u}, \cvec{v})\bigr) \). This example shows that the number of arguments need not equal the dimension: here \( k = 2 \) and \( \dim F^3 = 3 \).

(c) Evaluation at \( 0 \) and at \( 1 \) are linear in \( p \) (@thm-evaluation-respects-operations), so for fixed \( q \) the map \( p \mapsto q(1)\,p(0) - q(0)\,p(1) \) is linear, and similarly in \( q \). Also \( h(p, p) = p(0)p(1) - p(1)p(0) = 0 \). It is not the zero form: \( h(1, x) = 1 \cdot 1 - 1 \cdot 0 = 1 \).

(d) A linear functional is \( 1 \)-linear. With a single position there is **no** pair \( i \neq j \), so the alternating condition holds vacuously (@exm-vacuous-truth). This degenerate case matters because it shows that "alternating" is purely a condition about **pairs** of positions; the interesting content starts at \( k = 2 \).
:::

Now a non-example, by a minimal change of (a). Over \( \nR \), replace the minus sign by a plus: \( s(\cvec{u}, \cvec{v}) = u_1v_2 + u_2v_1 \). Bilinearity survives, by the same one-slot check. But \( s(\cvec{e}_1 + \cvec{e}_2, \cvec{e}_1 + \cvec{e}_2) = 1 + 1 = 2 \neq 0 \), so the alternating clause fails. The dot product fails in the same way, \( \cvec{e}_1 \cdot \cvec{e}_1 = 1 \). A different minimal change keeps the alternating clause and breaks the other one. The unsigned area \( \lvert u_1v_2 - u_2v_1 \rvert \) on \( \nR^2 \) is still \( 0 \) whenever \( \cvec{u} = \cvec{v} \), but it is not linear in \( \cvec{u} \): at \( \cvec{v} = \cvec{e}_2 \) it sends \( \cvec{e}_1 \mapsto 1 \) and \( -\cvec{e}_1 \mapsto 1 \neq -1 \). This is the failure that forced a sign onto area in the previous section.

::: {.check}
Is \( f(\cvec{u}, \cvec{v}) = u_1v_2 \) on \( F^2 \) alternating? Is it skew-symmetric?
:::

::: {.solution}
It is bilinear, but neither. With \( \cvec{u} = \cvec{v} = \cvec{e}_1 + \cvec{e}_2 \), \( f(\cvec{u}, \cvec{u}) = 1 \cdot 1 = 1 \neq 0 \), so it is not alternating. And \( f(\cvec{e}_1, \cvec{e}_2) = 1 \) while \( f(\cvec{e}_2, \cvec{e}_1) = 0 \); skew-symmetry would need \( 0 = -1 \), which fails in every field.
:::

**Why this definition.** We chose "zero when two arguments are equal" as the basic notion, and in the form "**any** two positions". There are two reasons. First, it is what the picture says directly: two equal edges make a flat box. Second, as we prove next, it implies the swap rule over **every** field, while the swap rule implies it only when \( 1 + 1 \neq 0 \). Allowing any pair of positions, not just adjacent ones, also spares us a separate argument moving equal entries next to each other.

## Consequences of the alternating condition

Everything that elimination does to a determinant will come from the following theorem. Its four parts are the column operations of Chapter 3 seen through a form: swap two arguments, add a multiple of one to another, scale one, and the extreme case of a dependent list.

::: {#thm-alternating-properties}
[Properties of Alternating Forms]

Let \( f \colon V^k \to F \) be an alternating \( k \)-linear form, let \( \elem{v}_1, \dots, \elem{v}_k \in V \), and let \( i \neq j \) be positions in \( \{1, \dots, k\} \).

::: {.enumerate options="label=(\alph*)"}
1. **(Swap)** Exchanging the arguments in positions \( i \) and \( j \) multiplies \( f(\elem{v}_1, \dots, \elem{v}_k) \) by \( -1 \). In particular, \( f \) is skew-symmetric.
2. **(Shear)** For every \( c \in F \), replacing \( \elem{v}_i \) by \( \elem{v}_i + c\elem{v}_j \) does not change \( f(\elem{v}_1, \dots, \elem{v}_k) \).
3. **(Scaling)** For every \( c \in F \), replacing \( \elem{v}_i \) by \( c\elem{v}_i \) multiplies \( f(\elem{v}_1, \dots, \elem{v}_k) \) by \( c \).
4. **(Dependence)** If the list \( (\elem{v}_1, \dots, \elem{v}_k) \) is linearly dependent, then \( f(\elem{v}_1, \dots, \elem{v}_k) = 0 \). In particular, \( f(\elem{v}_1, \dots, \elem{v}_k) = 0 \) if some \( \elem{v}_i = \elem{0} \).
:::
:::

::: {.idea}
Parts (a)–(c) involve at most the two slots \( i \) and \( j \), so freeze the other \( k - 2 \) arguments. What is left is a bilinear form \( g(\elem{x}, \elem{y}) \) with \( g(\elem{x}, \elem{x}) = 0 \), and the \( k \)-argument statements become two-argument statements about \( g \). For the swap, the move is to feed \( g \) a sum in both slots, \( g(\elem{x} + \elem{y}, \elem{x} + \elem{y}) = 0 \), and expand: the two "square" terms die and the two cross terms must cancel. For (d), write one vector as a combination of the others and expand in its slot: every resulting term has a repeated argument.
:::

::: {.proof}
Suppose first \( i < j \); the case \( i > j \) is the same with the roles of \( i \) and \( j \) exchanged. For \( \elem{x}, \elem{y} \in V \), let
\[
  g(\elem{x}, \elem{y}) = f(\elem{v}_1, \dots, \elem{v}_{i-1}, \elem{x}, \elem{v}_{i+1}, \dots, \elem{v}_{j-1}, \elem{y}, \elem{v}_{j+1}, \dots, \elem{v}_k),
\]
the value of \( f \) with \( \elem{x} \) in position \( i \), \( \elem{y} \) in position \( j \), and \( \elem{v}_m \) in every other position \( m \). Since \( f \) is \( k \)-linear, \( g \) is bilinear, and since \( f \) is alternating, \( g(\elem{x}, \elem{x}) = 0 \) for every \( \elem{x} \in V \). In this notation \( f(\elem{v}_1, \dots, \elem{v}_k) = g(\elem{v}_i, \elem{v}_j) \).

(c) This is linearity of \( f \) in position \( i \): \( g(c\elem{v}_i, \elem{v}_j) = c\,g(\elem{v}_i, \elem{v}_j) \).

(b) By linearity in the first slot of \( g \) and \( g(\elem{v}_j, \elem{v}_j) = 0 \),
\[
  g(\elem{v}_i + c\elem{v}_j, \elem{v}_j) = g(\elem{v}_i, \elem{v}_j) + c\,g(\elem{v}_j, \elem{v}_j) = g(\elem{v}_i, \elem{v}_j).
\]

(a) By bilinearity of \( g \),
\[
  \begin{aligned}
  0 &= g(\elem{v}_i + \elem{v}_j, \elem{v}_i + \elem{v}_j) \\
  &= g(\elem{v}_i, \elem{v}_i) + g(\elem{v}_i, \elem{v}_j) + g(\elem{v}_j, \elem{v}_i) + g(\elem{v}_j, \elem{v}_j) \\
  &= g(\elem{v}_i, \elem{v}_j) + g(\elem{v}_j, \elem{v}_i),
  \end{aligned}
\]
where the first and last equalities use \( g(\elem{x}, \elem{x}) = 0 \). Hence \( g(\elem{v}_j, \elem{v}_i) = -g(\elem{v}_i, \elem{v}_j) \), which is the swap statement. Since \( \elem{v}_1, \dots, \elem{v}_k \) and \( i < j \) were arbitrary, \( f \) is skew-symmetric (@def-skew-symmetric-form).

(d) Suppose \( (\elem{v}_1, \dots, \elem{v}_k) \) is linearly dependent. By the Linear Dependence Lemma (@thm-linear-dependence-lemma), there is an index \( j \) with \( \elem{v}_j \in \Span(\elem{v}_1, \dots, \elem{v}_{j-1}) \). If \( j = 1 \), then \( \elem{v}_1 = \elem{0} = 0 \cdot \elem{v}_1 \), and by (c) with \( c = 0 \), \( f(\elem{v}_1, \dots, \elem{v}_k) = 0 \cdot f(\elem{v}_1, \dots, \elem{v}_k) = 0 \). If \( j \ge 2 \), write \( \elem{v}_j = a_1\elem{v}_1 + \dots + a_{j-1}\elem{v}_{j-1} \) with \( a_m \in F \). By linearity of \( f \) in position \( j \),
\[
  f(\elem{v}_1, \dots, \elem{v}_k) = \sum_{m=1}^{j-1} a_m\, f(\elem{v}_1, \dots, \elem{v}_{j-1}, \elem{v}_m, \elem{v}_{j+1}, \dots, \elem{v}_k).
\]
In the \( m \)-th term, the vector \( \elem{v}_m \) sits both in position \( m \) and in position \( j \neq m \), so the term is \( 0 \) because \( f \) is alternating. Hence \( f(\elem{v}_1, \dots, \elem{v}_k) = 0 \). The last sentence of (d) holds because a list containing \( \elem{0} \) is dependent. This proves the theorem.
:::

For the determinant, (a)–(c) will be the rules for column operations, and (d) explains at once why a matrix with dependent columns must have determinant \( 0 \). Part (d) also bounds the number of arguments: on a space of dimension \( n \), any \( k > n \) vectors are dependent, so a non-zero alternating form needs \( k \le n \) (Exercise C1).

## Alternating versus skew-symmetric

Part (a) says alternating forms are skew-symmetric. The converse depends on the field.

::: {#thm-skew-symmetric-alternating}
[Skew-Symmetric and Alternating Forms]

Let \( f \colon V^k \to F \) be a \( k \)-linear form.

::: {.enumerate options="label=(\alph*)"}
1. If \( f \) is alternating, then \( f \) is skew-symmetric.
2. If \( f \) is skew-symmetric and the characteristic of \( F \) is **not** \( 2 \), then \( f \) is alternating.
:::
:::

::: {.proof}
(a) is @thm-alternating-properties (a).

(b) Suppose \( \elem{v}_i = \elem{v}_j \) for some \( i < j \). Exchanging the arguments in positions \( i \) and \( j \) does not change the list, so skew-symmetry gives \( f(\elem{v}_1, \dots, \elem{v}_k) = -f(\elem{v}_1, \dots, \elem{v}_k) \), that is, \( (1 + 1)\,f(\elem{v}_1, \dots, \elem{v}_k) = 0 \). If \( 1 + 1 = 0 \) in \( F \), then \( 2 \cdot 1 = 0 \) while \( 1 \cdot 1 = 1 \neq 0 \), so the smallest positive \( n \) with \( n \cdot 1 = 0 \) would be \( 2 \), and the characteristic of \( F \) would be \( 2 \) (@def-characteristic). So \( 1 + 1 \neq 0 \), and multiplying by \( (1 + 1)^{-1} \) gives \( f(\elem{v}_1, \dots, \elem{v}_k) = 0 \). Hence \( f \) is alternating.
:::

::: {.warning}
**Skew-symmetric does not imply alternating over \( \nF_2 \).** In \( \nF_2 \) we have \( -1 = 1 \), so "skew-symmetric" just means "symmetric". Take \( f(\cvec{u}, \cvec{v}) = u_1v_1 \) on \( \nF_2^2 \). It is bilinear, and \( f(\cvec{v}, \cvec{u}) = v_1u_1 = u_1v_1 = -f(\cvec{u}, \cvec{v}) \), so it is skew-symmetric. But \( f(\cvec{e}_1, \cvec{e}_1) = 1 \neq 0 \), so it is **not** alternating. Checking all \( 16 \) pairs \( (\cvec{u}, \cvec{v}) \) confirms both claims: \( f(\cvec{u}, \cvec{v}) = f(\cvec{v}, \cvec{u}) \) always, and \( f(\cvec{u}, \cvec{u}) = u_1 \) is \( 1 \) for \( \cvec{u} = (1, 0) \) and \( \cvec{u} = (1, 1) \). This is why the determinant is built on alternating forms, not skew-symmetric ones: the construction must work over \( \nF_2 \) too.
:::

## The space of alternating forms

Alternating forms can be added and scaled, and the result is again alternating. This is what makes the uniqueness question later in the chapter a question about dimension.

::: {#thm-alternating-forms-space}
[Alternating Forms Form a Vector Space]

The \( k \)-linear forms on \( V \) form a subspace of the vector space \( F^{V^k} \) of all functions \( V^k \to F \), with the pointwise operations of @exm-vector-spaces (d). The alternating \( k \)-linear forms on \( V \) form a subspace of it. In particular, both are vector spaces over \( F \).
:::

::: {.proof}
We use the Subspace Test (@thm-subspace-test) twice.

The zero function is \( k \)-linear, since in each position it is the zero functional, and it is alternating, since all its values are \( 0 \).

Let \( f \) and \( g \) be \( k \)-linear and \( a \in F \). Fix a position \( i \) and vectors in the other positions, and write \( f(\dots, \elem{x}, \dots) \) for the value with \( \elem{x} \) in position \( i \). For \( \elem{x}, \elem{y} \in V \) and \( c \in F \), the pointwise definition and linearity of \( f \) and \( g \) in position \( i \) give
\[
  \begin{aligned}
  (f + g)(\dots, \elem{x} + \elem{y}, \dots) &= f(\dots, \elem{x}, \dots) + f(\dots, \elem{y}, \dots) \\
  &\qquad + g(\dots, \elem{x}, \dots) + g(\dots, \elem{y}, \dots) \\
  &= (f + g)(\dots, \elem{x}, \dots) + (f + g)(\dots, \elem{y}, \dots)
  \end{aligned}
\]
and
\[
  (f + g)(\dots, c\elem{x}, \dots) = c\,f(\dots, \elem{x}, \dots) + c\,g(\dots, \elem{x}, \dots) = c\,(f + g)(\dots, \elem{x}, \dots).
\]
So \( f + g \) is \( k \)-linear. In the same way \( (af)(\dots, \elem{x} + \elem{y}, \dots) = a f(\dots, \elem{x}, \dots) + a f(\dots, \elem{y}, \dots) \) and \( (af)(\dots, c\elem{x}, \dots) = c\,(af)(\dots, \elem{x}, \dots) \), using commutativity in \( F \), so \( af \) is \( k \)-linear.

If moreover \( f \) and \( g \) are alternating and \( \elem{v}_i = \elem{v}_j \) for some \( i \neq j \), then \( (f + g)(\elem{v}_1, \dots, \elem{v}_k) = 0 + 0 = 0 \) and \( (af)(\elem{v}_1, \dots, \elem{v}_k) = a \cdot 0 = 0 \). So the alternating forms are closed under both operations. This proves the theorem.
:::

For \( V = F^2 \) and \( k = 2 \), Exercise B2 shows that every alternating bilinear form is one of the forms \( f_c \) of @exm-alternating-forms (a), with \( c = f(\cvec{e}_1, \cvec{e}_2) \). So that space is spanned by the single non-zero form \( f_1 \), and has dimension \( 1 \). Later in this chapter we prove the same for all \( n \): the alternating \( n \)-linear forms on \( F^n \) form a space of dimension exactly \( 1 \), spanned by the determinant. The missing ingredient is how the value of an alternating form changes when its arguments are rearranged by more than one swap, which is the subject of the next section.

## Exercises

### A. Check your understanding

:::: {#exr-multilinear-alternating-forms-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. Define an alternating \( k \)-linear form on a vector space \( V \) over \( F \).
2. True or false: a bilinear form \( f \) on \( \nR^2 \) with \( f(\cvec{e}_1, \cvec{e}_1) = f(\cvec{e}_2, \cvec{e}_2) = 0 \) is alternating. Justify your answer.
3. True or false: every skew-symmetric bilinear form on \( \nR^5 \) is alternating. Justify your answer.
4. Let \( f \) be an alternating \( 3 \)-linear form on \( \nR^3 \) and \( \cvec{u}, \cvec{v} \in \nR^3 \). What is \( f(\cvec{u}, \cvec{v}, 2\cvec{u} - \cvec{v}) \)?
5. Name the move that proves an alternating form changes sign under a swap.
:::
::::

::: {.solution}
(a) A function \( f \colon V^k \to F \) that is linear in each argument when the others are fixed (@def-multilinear-form), and satisfies \( f(\elem{v}_1, \dots, \elem{v}_k) = 0 \) whenever \( \elem{v}_i = \elem{v}_j \) for some \( i \neq j \) (@def-alternating-form).

(b) False. The form \( s(\cvec{u}, \cvec{v}) = u_1v_2 + u_2v_1 \) is bilinear with \( s(\cvec{e}_1, \cvec{e}_1) = s(\cvec{e}_2, \cvec{e}_2) = 0 \), but \( s(\cvec{e}_1 + \cvec{e}_2, \cvec{e}_1 + \cvec{e}_2) = 2 \neq 0 \). Checking the basis vectors is not enough, because the alternating condition is about **all** vectors.

(c) True. \( \nR \) has characteristic \( 0 \), so @thm-skew-symmetric-alternating (b) applies.

(d) \( 0 \). The list \( (\cvec{u}, \cvec{v}, 2\cvec{u} - \cvec{v}) \) is linearly dependent, since \( 2\cvec{u} - \cvec{v} - (2\cvec{u} - \cvec{v}) = \cvec{0} \) with coefficients \( 2, -1, -1 \) not all zero. By @thm-alternating-properties (d) the value is \( 0 \).

(e) Put the sum of the two arguments into both positions, use \( f(\dots, \elem{x} + \elem{y}, \dots, \elem{x} + \elem{y}, \dots) = 0 \), and expand by linearity in both positions; the terms with equal arguments vanish and the two cross terms must cancel.
:::

### B. Practice

:::: {#exr-multilinear-alternating-forms-b1}
[B1: Multilinear or Alternating?]

Determine which of the following functions are multilinear, and which of those are alternating. Justify your answer.

::: {.enumerate options="label=(\alph*)"}
1. \( \nR^2 \times \nR^2 \to \nR \), \( (\cvec{u}, \cvec{v}) \mapsto 3u_1v_2 - 3u_2v_1 \).
2. \( \nR^2 \times \nR^2 \to \nR \), \( (\cvec{u}, \cvec{v}) \mapsto u_1v_2 - u_2v_1 + 1 \).
3. \( \nR^3 \times \nR^3 \times \nR^3 \to \nR \), \( (\cvec{u}, \cvec{v}, \cvec{w}) \mapsto u_1v_2w_3 \).
4. \( M_2(\nR) \times M_2(\nR) \to \nR \), \( (\A, \B) \mapsto \tr(\A\B) - \tr(\B\A) \).
5. \( \nR[x] \times \nR[x] \to \nR \), \( (p, q) \mapsto p(1)q'(1) - p'(1)q(1) \).
:::
::::

::: {.solution}
(a) Multilinear and alternating: it is \( f_3 \) from @exm-alternating-forms (a) with \( c = 3 \).

(b) Not multilinear. A linear functional sends \( \cvec{0} \) to \( 0 \), but at \( \cvec{u} = \cvec{0} \) the map \( \cvec{v} \mapsto 0 - 0 + 1 = 1 \) does not. So it is not an alternating form either; in any case its value at \( (\cvec{u}, \cvec{u}) \) is \( 1 \neq 0 \).

(c) Multilinear: in each position it is a coordinate functional times a fixed scalar, as for products of functionals. Not alternating: with \( \cvec{u} = \cvec{v} = \cvec{e}_1 + \cvec{e}_2 \) and \( \cvec{w} = \cvec{e}_3 \), the value is \( 1 \cdot 1 \cdot 1 = 1 \neq 0 \).

(d) By @thm-trace-properties, \( \tr(\A\B) = \tr(\B\A) \), so this is the zero function. The zero function is multilinear and alternating (@thm-alternating-forms-space). This is the degenerate case.

(e) Multilinear: \( p \mapsto p(1) \) and \( p \mapsto p'(1) \) are linear, the second as a composition of differentiation (@exm-differentiation) with evaluation (@thm-evaluation-respects-operations). So for fixed \( q \), \( p \mapsto q'(1)\,p(1) - q(1)\,p'(1) \) is linear, and similarly in \( q \). Alternating: \( p(1)p'(1) - p'(1)p(1) = 0 \).
:::

:::: {#exr-multilinear-alternating-forms-b2}
[B2: Alternating Bilinear Forms on \( F^2 \)]

Let \( f \) be an alternating bilinear form on \( F^2 \). Prove that
\[
  f(\cvec{u}, \cvec{v}) = f(\cvec{e}_1, \cvec{e}_2)\,(u_1v_2 - u_2v_1) \qquad \text{for all } \cvec{u}, \cvec{v} \in F^2.
\]
Hence show that the alternating bilinear forms on \( F^2 \) form a space of dimension \( 1 \).
::::

::: {.solution}
Write \( \cvec{u} = u_1\cvec{e}_1 + u_2\cvec{e}_2 \) and \( \cvec{v} = v_1\cvec{e}_1 + v_2\cvec{e}_2 \). By linearity in the first and then in the second argument,
\[
  f(\cvec{u}, \cvec{v}) = u_1v_1 f(\cvec{e}_1, \cvec{e}_1) + u_1v_2 f(\cvec{e}_1, \cvec{e}_2) + u_2v_1 f(\cvec{e}_2, \cvec{e}_1) + u_2v_2 f(\cvec{e}_2, \cvec{e}_2).
\]
Since \( f \) is alternating, \( f(\cvec{e}_1, \cvec{e}_1) = f(\cvec{e}_2, \cvec{e}_2) = 0 \), and by @thm-alternating-properties (a), \( f(\cvec{e}_2, \cvec{e}_1) = -f(\cvec{e}_1, \cvec{e}_2) \). Hence \( f(\cvec{u}, \cvec{v}) = f(\cvec{e}_1, \cvec{e}_2)(u_1v_2 - u_2v_1) \).

By @thm-alternating-forms-space these forms form a vector space, and we have just shown \( f = f(\cvec{e}_1, \cvec{e}_2)\, f_1 \), where \( f_1(\cvec{u}, \cvec{v}) = u_1v_2 - u_2v_1 \) is alternating by @exm-alternating-forms (a). So \( (f_1) \) spans the space. It is non-zero, since \( f_1(\cvec{e}_1, \cvec{e}_2) = 1 \), so the list \( (f_1) \) is linearly independent and hence a basis. The dimension is \( 1 \).
:::

:::: {#exr-multilinear-alternating-forms-b3}
[B3: The Triple Product]

For \( \cvec{v}, \cvec{w} \in \nR^3 \) let \( \cvec{v} \times \cvec{w} = (v_2w_3 - v_3w_2,\ v_3w_1 - v_1w_3,\ v_1w_2 - v_2w_1) \), and define \( f(\cvec{u}, \cvec{v}, \cvec{w}) = u_1(\cvec{v} \times \cvec{w})_1 + u_2(\cvec{v} \times \cvec{w})_2 + u_3(\cvec{v} \times \cvec{w})_3 \). Show that \( f \) is an alternating \( 3 \)-linear form on \( \nR^3 \) with \( f(\cvec{e}_1, \cvec{e}_2, \cvec{e}_3) = 1 \).
::::

::: {.solution}
*Multilinear.* Each component of \( \cvec{v} \times \cvec{w} \) is \( g_{rs}(\cvec{v}, \cvec{w}) \) or \( -g_{rs}(\cvec{v}, \cvec{w}) \) for a form of @exm-alternating-forms (b), hence bilinear in \( (\cvec{v}, \cvec{w}) \). For fixed \( \cvec{v}, \cvec{w} \), \( f \) is a linear functional of \( \cvec{u} \) with coefficients \( (\cvec{v} \times \cvec{w})_m \). For fixed \( \cvec{u} \) and \( \cvec{w} \), \( f = \sum_m u_m (\cvec{v} \times \cvec{w})_m \) is a combination of linear functionals of \( \cvec{v} \), hence linear in \( \cvec{v} \); likewise in \( \cvec{w} \).

*Alternating.* There are three pairs of positions. If \( \cvec{v} = \cvec{w} \), every component \( v_rv_s - v_sv_r \) is \( 0 \), so \( \cvec{v} \times \cvec{v} = \cvec{0} \) and \( f = 0 \). If \( \cvec{u} = \cvec{v} \),
\[
  f(\cvec{u}, \cvec{u}, \cvec{w}) = u_1(u_2w_3 - u_3w_2) + u_2(u_3w_1 - u_1w_3) + u_3(u_1w_2 - u_2w_1) = 0,
\]
since the six terms cancel in pairs: \( u_1u_2w_3 \) with \( -u_2u_1w_3 \), \( -u_1u_3w_2 \) with \( u_3u_1w_2 \), and \( u_2u_3w_1 \) with \( -u_3u_2w_1 \). If \( \cvec{u} = \cvec{w} \), the same expansion \( u_1(v_2u_3 - v_3u_2) + u_2(v_3u_1 - v_1u_3) + u_3(v_1u_2 - v_2u_1) \) cancels in pairs in the same way.

*Value.* \( \cvec{e}_2 \times \cvec{e}_3 = (1 \cdot 1 - 0 \cdot 0,\ 0 \cdot 0 - 0 \cdot 1,\ 0 \cdot 0 - 1 \cdot 0) = (1, 0, 0) \), so \( f(\cvec{e}_1, \cvec{e}_2, \cvec{e}_3) = 1 \).
:::

### C. Going deeper

:::: {#exr-multilinear-alternating-forms-c1}
[C1: Too Many Arguments]

Let \( V \) be finite-dimensional with \( \dim V = n \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that every alternating \( k \)-linear form on \( V \) with \( k > n \) is the zero form.
2. Deduce that the only alternating \( 3 \)-linear form on \( F^2 \) is zero, and give a non-zero alternating \( 2 \)-linear form on \( F^2 \) to show that the bound in (a) cannot be lowered to \( k \ge n \).
:::
::::

::: {.solution}
(a) Let \( f \) be an alternating \( k \)-linear form with \( k > n \), and let \( \elem{v}_1, \dots, \elem{v}_k \in V \). By @thm-size-bounds (a), a list of length \( k > \dim V \) is linearly dependent. By @thm-alternating-properties (d), \( f(\elem{v}_1, \dots, \elem{v}_k) = 0 \). Since the vectors were arbitrary, \( f \) is the zero form.

(b) Here \( \dim F^2 = 2 < 3 \), so (a) applies. For \( k = n = 2 \), the form \( f_1(\cvec{u}, \cvec{v}) = u_1v_2 - u_2v_1 \) of @exm-alternating-forms (a) is alternating with \( f_1(\cvec{e}_1, \cvec{e}_2) = 1 \neq 0 \).
:::

:::: {#exr-multilinear-alternating-forms-c2}
[C2: Bilinear Forms over \( \nF_2 \)]

::: {.enumerate options="label=(\alph*)"}
1. Let \( f \) be a bilinear form on \( F^2 \) and write \( b_{rs} = f(\cvec{e}_r, \cvec{e}_s) \). Show that \( f(\cvec{u}, \cvec{v}) = \sum_{r, s = 1}^{2} b_{rs} u_r v_s \), and that conversely every choice of four scalars \( b_{rs} \) defines a bilinear form this way. Hence there are exactly \( 16 \) bilinear forms on \( \nF_2^2 \).
2. Prove that a bilinear form on \( \nF_2^2 \) is skew-symmetric if and only if \( b_{12} = b_{21} \). How many are there?
3. Prove that a bilinear form on \( \nF_2^2 \) is alternating if and only if \( b_{11} = b_{22} = 0 \) and \( b_{12} = b_{21} \). How many are there?
4. Over \( \nR \), how do the analogous two sets of bilinear forms on \( \nR^2 \) compare? Justify your answer.
:::
::::

::: {.solution}
(a) Expanding \( \cvec{u} = u_1\cvec{e}_1 + u_2\cvec{e}_2 \) and \( \cvec{v} = v_1\cvec{e}_1 + v_2\cvec{e}_2 \) by linearity in each argument gives \( f(\cvec{u}, \cvec{v}) = \sum_{r, s} u_rv_s f(\cvec{e}_r, \cvec{e}_s) = \sum_{r, s} b_{rs}u_rv_s \). Conversely, for any scalars \( b_{rs} \), the function \( \sum_{r, s} b_{rs}u_rv_s \) is linear in \( \cvec{u} \) for fixed \( \cvec{v} \) (a combination of the coordinates \( u_r \) with coefficients \( \sum_s b_{rs}v_s \)) and similarly in \( \cvec{v} \), and it takes the value \( b_{rs} \) at \( (\cvec{e}_r, \cvec{e}_s) \). So bilinear forms on \( F^2 \) correspond exactly to quadruples \( (b_{11}, b_{12}, b_{21}, b_{22}) \), and over \( \nF_2 \) there are \( 2^4 = 16 \).

(b) In \( \nF_2 \), \( -a = a \) for every \( a \), so \( f \) is skew-symmetric exactly when \( f(\cvec{v}, \cvec{u}) = f(\cvec{u}, \cvec{v}) \) for all \( \cvec{u}, \cvec{v} \). \( (\imp) \) Taking \( \cvec{u} = \cvec{e}_1 \), \( \cvec{v} = \cvec{e}_2 \) gives \( b_{21} = b_{12} \). \( (\impby) \) If \( b_{12} = b_{21} \), then \( b_{rs} = b_{sr} \) for all \( r, s \), and \( f(\cvec{v}, \cvec{u}) = \sum_{r, s} b_{rs}v_ru_s = \sum_{r, s} b_{sr}u_sv_r = f(\cvec{u}, \cvec{v}) \). The entries \( b_{11}, b_{22} \) and the common value \( b_{12} = b_{21} \) are free, so there are \( 2^3 = 8 \) skew-symmetric forms.

(c) \( (\imp) \) If \( f \) is alternating, then \( b_{11} = f(\cvec{e}_1, \cvec{e}_1) = 0 \) and \( b_{22} = 0 \), and \( 0 = f(\cvec{e}_1 + \cvec{e}_2, \cvec{e}_1 + \cvec{e}_2) = b_{11} + b_{12} + b_{21} + b_{22} = b_{12} + b_{21} \), so \( b_{21} = -b_{12} = b_{12} \). \( (\impby) \) With \( b_{11} = b_{22} = 0 \) and \( b_{12} = b_{21} = b \), \( f(\cvec{u}, \cvec{u}) = b(u_1u_2 + u_2u_1) = (1 + 1)\,b\,u_1u_2 = 0 \). Only \( b \in \{0, 1\} \) is free, so there are \( 2 \) alternating forms. Hence \( 8 - 2 = 6 \) skew-symmetric forms over \( \nF_2 \) are not alternating; \( u_1v_1 \) (with \( b_{11} = 1 \), all others \( 0 \)) is one of them, as in the warning. A brute-force check of all \( 16 \) forms against all pairs in \( \nF_2^2 \) gives the same counts, \( 8 \) and \( 2 \).

(d) Over \( \nR \) the two sets are **equal**. Alternating forms are skew-symmetric by @thm-skew-symmetric-alternating (a), and since \( \nR \) has characteristic \( 0 \), skew-symmetric forms are alternating by part (b) of that theorem. Concretely, both conditions say \( b_{11} = b_{22} = 0 \) and \( b_{21} = -b_{12} \).
:::
