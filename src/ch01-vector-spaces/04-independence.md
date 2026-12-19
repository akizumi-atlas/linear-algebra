# Linear Independence

A spanning list tells us that every vector of a space can be built. It says nothing about waste. The list \( ((1, 0), (0, 1), (1, 1)) \) spans \( \nR^2 \), but its third vector adds nothing that the first two did not already reach. To measure a space by the length of a list, we need lists with no such waste. This section makes "no vector is wasted" precise, proves the lemma that finds a wasted vector whenever there is one, and shows that lists without waste give every vector in their span a unique description.

## Redundant vectors

The previous section gave a way to shorten a list: if a vector lies in the span of the others, we may delete it without changing the span (@thm-span-absorb). Call such a vector **redundant**. We want a test for "this list has no redundant vector".

A first guess is that a vector is wasted when it repeats the direction of another one, so the test would be "no vector is a scalar multiple of another". This guess fails. In \( \nR^3 \), take
\[
\cvec{u} = (1, 0, 1), \qquad \cvec{v} = (0, 1, 1), \qquad \cvec{w} = (1, 1, 2).
\]
No one of them is a multiple of another: a multiple of \( \cvec{u} \) has second entry \( 0 \), a multiple of \( \cvec{v} \) has first entry \( 0 \), a multiple \( (c, c, 2c) \) of \( \cvec{w} \) has equal first and second entries, and in each case neither of the other two vectors has that shape. Yet \( \cvec{w} = \cvec{u} + \cvec{v} \). All three lie in the plane \( z = x + y \), and by @thm-span-absorb, \( \Span(\cvec{u}, \cvec{v}, \cvec{w}) = \Span(\cvec{u}, \cvec{v}) \). The vector \( \cvec{w} \) is redundant even though it is not parallel to anything.

A second guess is correct but clumsy: "no vector is a linear combination of the others". For a list of length \( k \) this is \( k \) separate conditions, one for each vector. Here is a way to fold them into one. Move everything in \( \cvec{w} = \cvec{u} + \cvec{v} \) to one side:
\[
1\cvec{u} + 1\cvec{v} + (-1)\cvec{w} = \cvec{0} .
\]
This is a way to build \( \cvec{0} \) from the list with coefficients that are **not all zero**. Conversely, suppose \( a\cvec{u} + b\cvec{v} + c\cvec{w} = \cvec{0} \) with, say, \( c \neq 0 \). Then \( \cvec{w} = -\tfrac{a}{c}\cvec{u} - \tfrac{b}{c}\cvec{v} \), so \( \cvec{w} \) is redundant. The same works whichever coefficient is non-zero. So a redundant vector exists exactly when \( \cvec{0} \) can be built in a non-trivial way. Building \( \cvec{0} \) trivially, with every coefficient \( 0 \), is always possible, so the condition we want is that this is the only way.

*A list is independent when the only way to build the zero vector from it is the trivial way.*

## Definition and examples

::: {#def-linear-independence}
[Linear Independence]

Let \( V \) be a vector space over \( F \) and let \( (\elem{v}_1, \dots, \elem{v}_k) \) be a list of vectors in \( V \), where \( k \ge 0 \). The list is **linearly independent** (over \( F \)) if, **for all** \( a_1, \dots, a_k \in F \),
\[
a_1\elem{v}_1 + a_2\elem{v}_2 + \dots + a_k\elem{v}_k = \elem{0} \quad \Longrightarrow \quad a_1 = a_2 = \dots = a_k = 0 .
\]
The list is **linearly dependent** if it is not linearly independent: that is, if there exist \( a_1, \dots, a_k \in F \), **not all zero**, with \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = \elem{0} \). Such an equation is a **linear relation** among the vectors. The empty list is linearly independent.
:::

In words: the hypothesis is an arbitrary linear combination that happens to equal \( \elem{0} \). The conclusion says that **every** coefficient in it is \( 0 \). Dependence is the negation, obtained by the rules of @def-negation-of-quantifiers: "for all \( a \), (combination \( = \elem{0} \) \( \imp \) all \( a_i = 0 \))" becomes "there exist \( a \) with combination \( = \elem{0} \) and **not** all \( a_i = 0 \)". This is exactly the negation worked out in @exm-negation-not-all-zero. The empty list is independent because the condition is vacuous: there are no coefficients, so "all of them are \( 0 \)" holds automatically.

The definition also dictates how every independence proof starts. It is a "for all" statement about coefficients, so we take arbitrary coefficients and assume the hypothesis:

**Let \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = \elem{0} \).** Then … hence all \( a_i = 0 \).

Between "Let" and "hence", the work is to turn one vector equation into scalar equations. How we do that depends on what \( \elem{0} \) means in the space: in \( F^n \) we compare entries, in \( F[x] \) we compare coefficients, in a function space we evaluate at points, and in \( M_{m \times n}(F) \) we compare entries.

::: {#exm-linear-independence}
[Independent Lists in Four Families]

Show that each list is linearly independent.

::: {.enumerate options="label=(\alph*)"}
1. \( (\cvec{e}_1, \dots, \cvec{e}_n) \) in \( F^n \).
2. \( (1, x, x^2) \) in \( F[x] \).
3. \( ((1, 1), (1, -1)) \) in \( \nR^2 \).
4. \( (\sin, \cos) \) in the space \( \nR^\nR \) of all functions \( \nR \to \nR \).
:::
:::

::: {.solution}
::: {.enumerate options="label=(\alph*)"}
1. Let \( a_1\cvec{e}_1 + \dots + a_n\cvec{e}_n = \cvec{0} \). The left side is the vector \( (a_1, \dots, a_n) \), and \( \cvec{0} = (0, \dots, 0) \). Comparing entries, \( a_1 = \dots = a_n = 0 \). Hence the list is independent.
2. Let \( a + bx + cx^2 = 0 \), where \( 0 \) is the **zero polynomial**, the polynomial with every coefficient \( 0 \). Two polynomials are equal exactly when all their coefficients agree (@def-polynomial). Comparing the coefficients of \( 1, x, x^2 \) gives \( a = b = c = 0 \). Hence the list is independent.
3. Let \( a(1, 1) + b(1, -1) = (0, 0) \). Comparing entries, \( a + b = 0 \) and \( a - b = 0 \). Adding the two equations gives \( 2a = 0 \), so \( a = 0 \) since \( 2 \neq 0 \) in \( \nR \); then \( b = -a = 0 \). Hence the list is independent.
4. Let \( a\sin + b\cos = 0 \), where \( 0 \) is the **zero function**. Equality of functions means equality at every point (@def-function), so \( a\sin t + b\cos t = 0 \) for **every** \( t \in \nR \). We may choose convenient points. At \( t = 0 \): \( a \cdot 0 + b \cdot 1 = 0 \), so \( b = 0 \). At \( t = \pi/2 \): \( a \cdot 1 + b \cdot 0 = 0 \), so \( a = 0 \). Hence the list is independent.
:::
:::

In (d) we did not need the equation at every point, only at two well-chosen ones. That is the general move for functions: **choose good points**, where most terms vanish. Note the logic. Evaluating at a point can only prove independence; if the equations at our chosen points had allowed non-zero solutions, we would have learned nothing, and would have to try other points or another method.

The degenerate cases are worth settling once, because they come up inside every later argument.

::: {#exm-independence-degenerate}
[Degenerate Lists]

Let \( V \) be a vector space over \( F \). Decide whether each list is independent.

::: {.enumerate options="label=(\alph*)"}
1. A list \( (\elem{v}_1, \dots, \elem{v}_k) \) with some \( \elem{v}_j = \elem{0} \).
2. A list \( (\elem{v}) \) of length one.
3. A list \( (\elem{v}_1, \dots, \elem{v}_k) \) with a repeat: \( \elem{v}_i = \elem{v}_j \) for some \( i \neq j \).
:::
:::

::: {.solution}
::: {.enumerate options="label=(\alph*)"}
1. Dependent. Take \( a_j = 1 \) and every other coefficient \( 0 \). By @thm-zero-scalar-mult and @thm-scalar-zero-vector, every term is \( \elem{0} \), so the combination is \( \elem{0} \), and the coefficient \( a_j = 1 \) is not zero.
2. Independent if and only if \( \elem{v} \neq \elem{0} \). If \( \elem{v} = \elem{0} \), use (a). If \( \elem{v} \neq \elem{0} \), let \( a\elem{v} = \elem{0} \); by @thm-zero-product, \( a = 0 \) or \( \elem{v} = \elem{0} \), and the second is false, so \( a = 0 \).
3. Dependent. Take \( a_i = 1 \), \( a_j = -1 \), and every other coefficient \( 0 \). The combination is \( \elem{v}_i + (-1)\elem{v}_j = \elem{v}_i - \elem{v}_j = \elem{0} \) by @thm-negation-scalar, since \( \elem{v}_i = \elem{v}_j \), and \( a_i = 1 \neq 0 \).
:::
:::

Now the non-example, by a minimal change. Add one vector to the independent list \( ((1, 0), (0, 1)) \) of @exm-linear-independence (a), to get \( ((1, 0), (0, 1), (1, 1)) \). Each vector is still non-zero, and any two of the three still form an independent list. But
\[
1(1, 0) + 1(0, 1) + (-1)(1, 1) = (0, 0)
\]
with coefficients not all zero, so the clause "\( \Longrightarrow a_1 = \dots = a_k = 0 \)" fails, and the list is **dependent**. The polynomial version behaves the same way: \( (1, x) \) is independent, but \( (1, x, 1 + x) \) is dependent, because \( 1 \cdot 1 + 1 \cdot x + (-1)(1 + x) = 0 \).

::: {.check}
Is the list \( ((1, 2, 0), (0, 1, 1), (1, 0, -2)) \) in \( \nR^3 \) linearly independent?
:::

::: {.solution}
No. Let \( a(1, 2, 0) + b(0, 1, 1) + c(1, 0, -2) = \cvec{0} \). Comparing entries: \( a + c = 0 \), \( 2a + b = 0 \), \( b - 2c = 0 \). The first two give \( c = -a \) and \( b = -2a \), and then the third reads \( -2a + 2a = 0 \), which holds for every \( a \). Taking \( a = 1 \) gives the relation \( (1, 2, 0) - 2(0, 1, 1) - (1, 0, -2) = \cvec{0} \), with coefficients not all zero.
:::

Two more kinds of question come up constantly: lists that depend on a parameter, and lists of matrices. The method does not change.

::: {#exm-independence-parameter-and-matrices}
[A Parameter and a List of Matrices]

::: {.enumerate options="label=(\alph*)"}
1. For which \( k \in \nR \) is the list \( ((1, 1, 0), (1, 0, 1), (0, 1, k)) \) in \( \nR^3 \) linearly independent?
2. Is the list \( \left( \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \right) \) in \( M_2(\nR) \) linearly independent?
:::
:::

::: {.solution}
::: {.enumerate options="label=(\alph*)"}
1. Let \( a(1, 1, 0) + b(1, 0, 1) + c(0, 1, k) = \cvec{0} \). Comparing entries gives \( a + b = 0 \), \( a + c = 0 \) and \( b + kc = 0 \). The first two give \( b = -a \) and \( c = -a \); substituting into the third, \( -a - ka = -(1 + k)a = 0 \).

    If \( k \neq -1 \), then \( 1 + k \neq 0 \), so \( a = 0 \) by @thm-field-basic-properties, and then \( b = c = 0 \). The list is independent.

    If \( k = -1 \), the equations hold for every \( a \); taking \( a = 1 \) gives \( (1, 1, 0) - (1, 0, 1) - (0, 1, -1) = \cvec{0} \) with coefficients not all zero. The list is dependent.

    So the list is independent exactly when \( k \neq -1 \). Notice the shape of the argument: the parameter ends up as a factor multiplying one unknown, and the only question is when that factor can be zero.
2. Let \( a\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} + b\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} + c\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix} \). The left side is \( \begin{pmatrix} a & b + c \\ b & a \end{pmatrix} \). Two matrices are equal when their entries agree (@def-matrix), so \( a = 0 \), \( b + c = 0 \) and \( b = 0 \); hence \( c = 0 \) too. The list is independent.

    For matrices, "compare entries" turns one matrix equation into four scalar equations, one per entry.
:::
:::

## Why lists, and why this definition

::: {.remark}
**Why lists, not sets.** In a set, repeats disappear: \( \{ \elem{v}, \elem{v} \} = \{ \elem{v} \} \). If independence were defined for sets, the "list" \( (\elem{v}, \elem{v}) \), which has the obvious relation \( \elem{v} - \elem{v} = \elem{0} \), would silently become the independent set \( \{ \elem{v} \} \) when \( \elem{v} \neq \elem{0} \). The repeat can also be hidden: \( x + 1 \) and \( 1 + x \) look different on the page but are the same vector. A list keeps both entries and so records the dependence. The second reason is order. Coordinates with respect to a basis (next section) are read off in order, so \( (\cvec{e}_1, \cvec{e}_2) \) and \( (\cvec{e}_2, \cvec{e}_1) \) must be different objects. The Linear Dependence Lemma below also refers to "the vectors before \( \elem{v}_j \)", which needs an order. Reordering a list does not change whether it is independent, since a relation can be rearranged term by term.
:::

For an arbitrary subset \( S \subseteq V \), finite or infinite, we say \( S \) is **linearly independent** if **every** finite list of **distinct** vectors of \( S \) is linearly independent. The word "distinct" is essential: without it, the list \( (\elem{s}, \elem{s}) \) would make every non-empty set dependent. For a finite set \( S = \{ \elem{v}_1, \dots, \elem{v}_k \} \) with the \( \elem{v}_i \) distinct, this agrees with independence of the list \( (\elem{v}_1, \dots, \elem{v}_k) \): every list of distinct vectors of \( S \) is a reordered sub-list, and a sub-list of an independent list is independent (@exr-independence-b3). Together with "\( S \) spans \( V \)" from the previous section, this is the language section 8 of this chapter uses for spaces with no finite spanning list.

**Why "all \( a_i = 0 \)", and why is the empty list independent?** Suppose we only asked that **some** \( a_i \) be \( 0 \). The list \( ((1, 0), (0, 1), (0, 2)) \) has the redundant vector \( (0, 2) = 2(0, 1) \). But in any relation \( a(1, 0) + b(0, 1) + c(0, 2) = \cvec{0} \), comparing first entries forces \( a = 0 \), so every relation has a zero coefficient, and the list would pass the weaker test. Only "**all** \( a_i = 0 \)" rules out every non-trivial relation. The empty list is independent because it wastes nothing, and this convention makes the empty list a basis of the zero space in the next section, just as \( \Span() = \{ \cvec{0} \} \) makes it a spanning list.

::: {.warning}
**"Not all zero" is not "all non-zero".** A dependence relation needs **one** non-zero coefficient, not every coefficient non-zero. The list \( ((1, 0), (0, 1), (0, 2)) \) is dependent, by \( 0(1, 0) + 2(0, 1) - (0, 2) = \cvec{0} \). But no relation has all three coefficients non-zero: comparing first entries in \( a(1, 0) + b(0, 1) + c(0, 2) = \cvec{0} \) forces \( a = 0 \). Hunting for a relation with no zero coefficient would wrongly conclude that the list is independent.
:::

::: {.warning}
**Pairwise independence is not independence.** Checking pairs is not enough. In the list \( ((1, 0, 1), (0, 1, 1), (1, 1, 2)) \) from the start of the section, every two of the three vectors form an independent list, but the three together are dependent, since \( (1, 0, 1) + (0, 1, 1) - (1, 1, 2) = \cvec{0} \). For three or more vectors, independence is a condition on all of them at once.
:::

## The Linear Dependence Lemma

The definition says that a dependent list has a relation. It does not say which vector is redundant, and the discussion at the start of the section only found a redundant vector where the coefficient was non-zero. The next lemma makes a definite choice, and chooses it so that the redundant vector depends only on vectors **before** it in the list. This one-directional form is what later proofs need, because they build lists from left to right.

::: {#thm-linear-dependence-lemma}
[Linear Dependence Lemma]

Let \( V \) be a vector space over \( F \), and let \( (\elem{v}_1, \dots, \elem{v}_k) \) be a linearly dependent list in \( V \). Then:

::: {.enumerate options="label=(\arabic*)"}
1. there is an index \( j \in \{ 1, \dots, k \} \) with \( \elem{v}_j \in \Span(\elem{v}_1, \dots, \elem{v}_{j-1}) \). For \( j = 1 \) this means \( \elem{v}_1 = \elem{0} \), so if \( \elem{v}_1 \neq \elem{0} \), then \( j \ge 2 \);
2. for any such \( j \), removing \( \elem{v}_j \) does not change the span:
\[
\Span(\elem{v}_1, \dots, \elem{v}_{j-1}, \elem{v}_{j+1}, \dots, \elem{v}_k) = \Span(\elem{v}_1, \dots, \elem{v}_k).
\]
:::
:::

::: {.idea}
Take a relation with coefficients not all zero. We want to solve for one vector in terms of the vectors before it, so we need a vector whose coefficient is non-zero and which comes **after** every other vector with a non-zero coefficient. That is the **largest** index \( j \) with \( a_j \neq 0 \). Everything after it has coefficient zero and drops out, and we divide by \( a_j \). Part (2) is then @thm-span-absorb read backwards.
:::

::: {.proof}
(1) Since the list is dependent, there are \( a_1, \dots, a_k \in F \), not all zero, with \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = \elem{0} \). The set \( \{ i : a_i \neq 0 \} \) is non-empty and finite, so it has a largest element; call it \( j \). Then \( a_j \neq 0 \), and \( a_i = 0 \) for every \( i > j \). By @thm-zero-scalar-mult the terms with \( i > j \) are \( \elem{0} \), so
\[
a_1\elem{v}_1 + \dots + a_{j-1}\elem{v}_{j-1} + a_j\elem{v}_j = \elem{0} .
\]
Adding the negative of \( a_1\elem{v}_1 + \dots + a_{j-1}\elem{v}_{j-1} \) to both sides gives \( a_j\elem{v}_j = -(a_1\elem{v}_1 + \dots + a_{j-1}\elem{v}_{j-1}) \). Since \( a_j \neq 0 \) and \( F \) is a field, \( a_j \) has an inverse \( a_j^{-1} \in F \) (@def-field). Multiplying both sides by \( a_j^{-1} \), and using \( a_j^{-1}(a_j\elem{v}_j) = (a_j^{-1}a_j)\elem{v}_j = 1\elem{v}_j = \elem{v}_j \) on the left, and \( -\elem{x} = (-1)\elem{x} \) (@thm-negation-scalar) with the distributive laws on the right, we get
\[
\elem{v}_j = (-a_j^{-1}a_1)\elem{v}_1 + \dots + (-a_j^{-1}a_{j-1})\elem{v}_{j-1} .
\]
Hence \( \elem{v}_j \in \Span(\elem{v}_1, \dots, \elem{v}_{j-1}) \). When \( j = 1 \) the right side is the empty sum, so \( \elem{v}_1 = \elem{0} \); therefore if \( \elem{v}_1 \neq \elem{0} \), then \( j \ge 2 \).

(2) Let \( j \) be any index with \( \elem{v}_j \in \Span(\elem{v}_1, \dots, \elem{v}_{j-1}) \), and let \( L = (\elem{v}_1, \dots, \elem{v}_{j-1}, \elem{v}_{j+1}, \dots, \elem{v}_k) \). Each of \( \elem{v}_1, \dots, \elem{v}_{j-1} \) is an entry of \( L \), so by monotonicity (@prp-span-basic-properties (2)) \( \Span(\elem{v}_1, \dots, \elem{v}_{j-1}) \subseteq \Span(L) \), and hence \( \elem{v}_j \in \Span(L) \). By @thm-span-absorb, inserting \( \elem{v}_j \) back into \( L \) at position \( j \) does not change the span. That is, \( \Span(\elem{v}_1, \dots, \elem{v}_k) = \Span(L) \), as claimed.
:::

The index \( j \) need not be unique, and the lemma does **not** say that every vector depends on earlier ones. A small example shows both.

::: {#exm-dependence-lemma}
[The Lemma on a Concrete List]

In \( \nR^2 \), let \( \cvec{v}_1 = (1, 1) \), \( \cvec{v}_2 = (1, -1) \), \( \cvec{v}_3 = (2, 0) \), \( \cvec{v}_4 = (0, 1) \). Find two different linear relations, and the index \( j \) that the proof of @thm-linear-dependence-lemma extracts from each. Which indices \( j \) satisfy \( \cvec{v}_j \in \Span(\cvec{v}_1, \dots, \cvec{v}_{j-1}) \)?
:::

::: {.solution}
First relation: \( \cvec{v}_1 + \cvec{v}_2 - \cvec{v}_3 = (1 + 1 - 2, 1 - 1 - 0) = (0, 0) \). The largest index with a non-zero coefficient is \( j = 3 \), and solving gives \( \cvec{v}_3 = \cvec{v}_1 + \cvec{v}_2 \in \Span(\cvec{v}_1, \cvec{v}_2) \).

Second relation: \( \cvec{v}_1 - \cvec{v}_2 - 2\cvec{v}_4 = (1 - 1 - 0, 1 + 1 - 2) = (0, 0) \). Here the largest index is \( j = 4 \), and \( \cvec{v}_4 = \tfrac12 \cvec{v}_1 - \tfrac12 \cvec{v}_2 \in \Span(\cvec{v}_1, \cvec{v}_2, \cvec{v}_3) \).

So \( j = 3 \) and \( j = 4 \) both qualify, and by part (2) of the lemma either \( \cvec{v}_3 \) or \( \cvec{v}_4 \) can be removed without changing the span. On the other hand, \( j = 2 \) does not qualify: \( \cvec{v}_2 = (1, -1) \) is not a multiple of \( \cvec{v}_1 = (1, 1) \), because a multiple \( (c, c) \) has equal entries. And \( j = 1 \) does not occur since \( \cvec{v}_1 \neq \cvec{0} \). Removing \( \cvec{v}_3 \) and then (by the lemma applied to \( (\cvec{v}_1, \cvec{v}_2, \cvec{v}_4) \), which is still dependent by the second relation) \( \cvec{v}_4 \) leaves \( (\cvec{v}_1, \cvec{v}_2) \), whose span is \( \nR^2 \) by @exm-spanning-set.

The lemma only locates vectors that depend on **earlier** ones. Here \( \cvec{v}_1 \) and \( \cvec{v}_2 \) could also be removed without changing the span, since \( \cvec{v}_1 = \cvec{v}_3 - \cvec{v}_2 \) and \( \cvec{v}_2 = \cvec{v}_3 - \cvec{v}_1 \), but the lemma never points at them.
:::

Read the other way round, part (1) is a test for independence that works left to right.

::: {.remark}
**Independence, one vector at a time.** A list \( (\elem{v}_1, \dots, \elem{v}_k) \) is linearly independent **if and only if** no \( \elem{v}_j \) lies in \( \Span(\elem{v}_1, \dots, \elem{v}_{j-1}) \). The "if" direction is the contrapositive of part (1). For "only if", suppose \( \elem{v}_j = c_1\elem{v}_1 + \dots + c_{j-1}\elem{v}_{j-1} \). Then \( c_1\elem{v}_1 + \dots + c_{j-1}\elem{v}_{j-1} + (-1)\elem{v}_j = \elem{0} \), with zero coefficients on \( \elem{v}_{j+1}, \dots, \elem{v}_k \), is a relation whose coefficient \( -1 \) is non-zero. So the list is dependent. In words: a list is independent exactly when each vector reaches something new beyond the vectors before it. For instance \( (1, x, x^2) \) passes: \( 1 \neq 0 \), \( x \) is not a constant, and \( x^2 \) has degree too high to be in \( \Span(1, x) \).
:::

Combining the two parts of the lemma gives a clean statement about spans alone: a list is dependent exactly when it contains a vector that can be thrown away for free.

::: {#thm-span-preservation}
[Span Preservation]

Let \( V \) be a vector space and \( (\elem{v}_1, \dots, \elem{v}_k) \) a list in \( V \) with \( k \ge 1 \). Then the list is linearly dependent **if and only if** there is an index \( j \) such that
\[
\Span(\elem{v}_1, \dots, \elem{v}_{j-1}, \elem{v}_{j+1}, \dots, \elem{v}_k) = \Span(\elem{v}_1, \dots, \elem{v}_k).
\]
:::

::: {.proof}
\( (\imp) \) By @thm-linear-dependence-lemma (1) there is an index \( j \) with \( \elem{v}_j \in \Span(\elem{v}_1, \dots, \elem{v}_{j-1}) \), and by part (2) removing that \( \elem{v}_j \) does not change the span.

\( (\impby) \) Let \( L \) be the list with \( \elem{v}_j \) removed, and suppose \( \Span(L) = \Span(\elem{v}_1, \dots, \elem{v}_k) \). By @thm-span-subspace (2), \( \elem{v}_j \in \Span(\elem{v}_1, \dots, \elem{v}_k) = \Span(L) \). So \( \elem{v}_j = \sum_{i \neq j} c_i\elem{v}_i \) for some scalars \( c_i \), and therefore \( \sum_{i \neq j} c_i\elem{v}_i + (-1)\elem{v}_j = \elem{0} \). The coefficient of \( \elem{v}_j \) is \( -1 \neq 0 \), so the list is dependent.
:::

So a spanning list that is dependent can always be shortened and still span. Repeating this until the list becomes independent is the idea behind the next section's proof that every finite spanning list contains a basis.

## Unique representations

Independence was introduced to rule out waste. Its most useful consequence is about uniqueness. If a vector could be built from a list in two different ways, subtracting the two recipes would give a non-trivial way to build \( \elem{0} \). So for an independent list, every vector in the span has exactly one recipe.

::: {#thm-independence-unique-combination}
[Independence and Uniqueness of Coefficients]

Let \( V \) be a vector space over \( F \) and \( (\elem{v}_1, \dots, \elem{v}_k) \) a list in \( V \). The following are equivalent:

::: {.enumerate options="label=(\alph*)"}
1. \( (\elem{v}_1, \dots, \elem{v}_k) \) is linearly independent;
2. every \( \elem{v} \in \Span(\elem{v}_1, \dots, \elem{v}_k) \) has **exactly one** representation as a linear combination: if \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = b_1\elem{v}_1 + \dots + b_k\elem{v}_k \), then \( a_i = b_i \) for every \( i \).
:::
:::

::: {.proof}
(a \( \imp \) b) Suppose the list is independent, and let \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = b_1\elem{v}_1 + \dots + b_k\elem{v}_k \). Subtracting the right side from both sides and using \( a\elem{v} - b\elem{v} = (a - b)\elem{v} \) (@thm-negative-scalar-dist and @def-vector-space) gives
\[
(a_1 - b_1)\elem{v}_1 + \dots + (a_k - b_k)\elem{v}_k = \elem{0} .
\]
By independence, \( a_i - b_i = 0 \) for every \( i \), that is, \( a_i = b_i \).

(b \( \imp \) a) Suppose (b) holds, and let \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = \elem{0} \). By @thm-zero-scalar-mult, also \( 0\elem{v}_1 + \dots + 0\elem{v}_k = \elem{0} \). These are two representations of \( \elem{0} \in \Span(\elem{v}_1, \dots, \elem{v}_k) \), so by (b), \( a_i = 0 \) for every \( i \). Hence the list is independent.
:::

Every vector of a span has **at least** one representation, by definition of the span; independence is what makes it **at most** one. For a dependent list uniqueness fails: with the list \( ((1, 0), (0, 1), (1, 1)) \),
\[
(1, 1) = 1(1, 0) + 1(0, 1) + 0(1, 1) = 0(1, 0) + 0(0, 1) + 1(1, 1).
\]
In the next section, a list that is independent **and** spans is called a basis. By this theorem every vector then has a unique list of coefficients, its coordinates.

## Polynomials of distinct degrees

For polynomials there is a test that needs no equations at all. The list \( (x^2 + x, x - 3, 5) \) is independent, and the reason is visible: the degrees are \( 2 \), \( 1 \) and \( 0 \), and combining lower-degree polynomials can never produce a higher degree.

::: {#thm-distinct-degrees-independent}
[Polynomials of Distinct Degrees Are Independent]

Let \( F \) be a field and let \( p_1, \dots, p_k \in F[x] \) be **non-zero** polynomials whose degrees are **pairwise distinct**. Then the list \( (p_1, \dots, p_k) \) is linearly independent.
:::

::: {.idea}
Put the polynomials in order of increasing degree. If the list were dependent, the Linear Dependence Lemma would give a polynomial lying in the span of the ones before it. Those all have smaller degree, so their span consists of polynomials of smaller degree, and cannot contain it.
:::

::: {.proof}
A linear relation among the \( p_i \) can be rearranged term by term, so reordering the list does not affect independence. Hence we may assume \( \deg p_1 < \deg p_2 < \dots < \deg p_k \).

Suppose, for a contradiction, that the list is dependent. Since \( p_1 \neq 0 \), @thm-linear-dependence-lemma gives an index \( j \ge 2 \) with \( p_j \in \Span(p_1, \dots, p_{j-1}) \). Let \( n = \deg p_{j-1} \), a natural number since \( p_{j-1} \neq 0 \). For every \( i \le j - 1 \) we have \( \deg p_i \le n \), so \( p_1, \dots, p_{j-1} \) lie in \( F[x]_{\le n} \), which is a subspace of \( F[x] \) by @exm-poly-degree-bound. By @thm-span-subspace (3), \( \Span(p_1, \dots, p_{j-1}) \subseteq F[x]_{\le n} \). Hence \( \deg p_j \le n = \deg p_{j-1} \), contradicting \( \deg p_{j-1} < \deg p_j \). Therefore the list is linearly independent.
:::

Both hypotheses matter. The zero polynomial must be excluded, because a list containing \( 0 \) is dependent (@exm-independence-degenerate). And the converse fails: distinct degrees are sufficient, not necessary. The list \( (x, x + 1) \) has equal degrees but is independent, since \( ax + b(x + 1) = (a + b)x + b = 0 \) forces \( b = 0 \) and then \( a = 0 \).

## Independence depends on the field

The same set can be a vector space over two fields, and the answer to "independent?" can change with the field, because the field decides which coefficients are allowed.

::: {.warning}
**Always ask: independent over which field?** In \( \nC^2 \), let \( \cvec{v}_1 = (1, i) \) and \( \cvec{v}_2 = (i, -1) \). Over \( \nC \) the list \( (\cvec{v}_1, \cvec{v}_2) \) is **dependent**: \( i\cvec{v}_1 = (i, i^2) = (i, -1) = \cvec{v}_2 \), so \( i\cvec{v}_1 + (-1)\cvec{v}_2 = \cvec{0} \) with coefficient \( i \neq 0 \). Over \( \nR \) (the same addition, but only real scalars, as in @exr-span-c2) the list is **independent**: if \( a\cvec{v}_1 + b\cvec{v}_2 = (a + bi, ai - b) = (0, 0) \) with \( a, b \in \nR \), then the first entry \( a + bi = 0 \) forces \( a = b = 0 \), since a complex number is zero only when its real and imaginary parts are. The relation over \( \nC \) used the coefficient \( i \), which is not available over \( \nR \).
:::

A second example of the same phenomenon: \( ((1, 1), (1, -1)) \) is independent in \( \nR^2 \) (@exm-linear-independence (c)), but in \( \nF_2^2 \), where \( -1 = 1 \), it is the list \( ((1, 1), (1, 1)) \) with a repeat, hence dependent. The proof over \( \nR \) divided by \( 2 \), which is \( 0 \) in \( \nF_2 \).

## Exercises

### A. Check your understanding

::: {#exr-independence-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. Define what it means for a list \( (\elem{v}_1, \dots, \elem{v}_k) \) in a vector space over \( F \) to be linearly independent, and what it means for it to be linearly dependent.
2. Determine whether the following statement is true: "a list of vectors is linearly dependent if and only if one of its vectors is a scalar multiple of another." Justify your answer.
3. Is the empty list linearly independent? Is the list \( (\elem{0}) \)?
4. Determine whether the following statement is true: "if \( (\elem{v}_1, \elem{v}_2, \elem{v}_3) \) is linearly dependent, then \( \elem{v}_3 \in \Span(\elem{v}_1, \elem{v}_2) \)." Justify your answer.
5. To prove that a list of functions \( \nR \to \nR \) is independent, what does "\( = 0 \)" mean, and what is a standard way to extract scalar equations?
:::
:::

::: {.solution}
::: {.enumerate options="label=(\alph*)"}
1. It is independent if for all \( a_1, \dots, a_k \in F \), \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = \elem{0} \) implies \( a_1 = \dots = a_k = 0 \). It is dependent if there are \( a_1, \dots, a_k \in F \), not all zero, with \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = \elem{0} \).
2. False. The list \( ((1, 0, 1), (0, 1, 1), (1, 1, 2)) \) in \( \nR^3 \) is dependent, since the third vector is the sum of the first two, but no vector is a multiple of another. (The "if" direction is true: \( \elem{v}_i = c\elem{v}_j \) with \( i \neq j \) gives the relation \( \elem{v}_i - c\elem{v}_j = \elem{0} \) with coefficient \( 1 \neq 0 \).)
3. The empty list is independent: there are no coefficients, so the condition holds vacuously. The list \( (\elem{0}) \) is dependent: \( 1 \cdot \elem{0} = \elem{0} \) with coefficient \( 1 \neq 0 \) (@exm-independence-degenerate).
4. False. Take \( \cvec{v}_1 = (1, 0) \), \( \cvec{v}_2 = (2, 0) \), \( \cvec{v}_3 = (0, 1) \) in \( \nR^2 \). The list is dependent, since \( 2\cvec{v}_1 - \cvec{v}_2 = \cvec{0} \). But every combination of \( \cvec{v}_1, \cvec{v}_2 \) has second entry \( 0 \), so \( \cvec{v}_3 \notin \Span(\cvec{v}_1, \cvec{v}_2) \). @thm-linear-dependence-lemma only promises **some** \( j \); here \( j = 2 \).
5. It means the zero function: the combination takes the value \( 0 \) at **every** point. Evaluating at well-chosen points turns it into scalar equations for the coefficients.
:::
:::

### B. Practice

::: {#exr-independence-b1}
[B1: Independent or Not?]

Determine which of the following lists are linearly independent. Justify your answer.

::: {.enumerate options="label=(\alph*)"}
1. \( ((1, 0, 2), (0, 1, 1), (1, 1, 3)) \) in \( \nR^3 \).
2. \( ((1, 1, 0), (0, 1, 1), (1, 0, 1)) \) in \( \nR^3 \).
3. \( (x^2 + 1, x^2 - 1, x) \) in \( \nR[x] \).
4. \( \left( \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} \right) \) in \( M_2(\nR) \).
5. \( (f, g) \) in \( \nR^\nR \), where \( f(t) = e^t \) and \( g(t) = e^{2t} \).
:::
:::

::: {.solution}
::: {.enumerate options="label=(\alph*)"}
1. Dependent. Since \( (1, 0, 2) + (0, 1, 1) = (1, 1, 3) \), we have \( (1, 0, 2) + (0, 1, 1) - (1, 1, 3) = \cvec{0} \), with coefficients not all zero.
2. Independent. Let \( a(1, 1, 0) + b(0, 1, 1) + c(1, 0, 1) = \cvec{0} \). Comparing entries: \( a + c = 0 \), \( a + b = 0 \), \( b + c = 0 \). The first two give \( c = -a \) and \( b = -a \); then the third gives \( -2a = 0 \), so \( a = 0 \), and hence \( b = c = 0 \).
3. Independent. Let \( a(x^2 + 1) + b(x^2 - 1) + cx = 0 \). The left side is \( (a + b)x^2 + cx + (a - b) \). Comparing coefficients (@def-polynomial): \( a + b = 0 \), \( c = 0 \), \( a - b = 0 \). Adding the first and third gives \( 2a = 0 \), so \( a = 0 \), and then \( b = 0 \).
4. Dependent. The first two matrices add up to the third, so \( 1 \cdot \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} + 1 \cdot \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} + (-1) \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} \) is the zero matrix.
5. Independent. Let \( af + bg = 0 \), the zero function. Then \( ae^t + be^{2t} = 0 \) for every \( t \in \nR \). At \( t = 0 \): \( a + b = 0 \). At \( t = \ln 2 \): \( 2a + 4b = 0 \), so \( a + 2b = 0 \). Subtracting the first equation gives \( b = 0 \), and then \( a = 0 \).
:::
:::

::: {#exr-independence-b2}
[B2: A Parameter]

For which \( t \in \nR \) is the list \( ((1, t), (t, 1)) \) in \( \nR^2 \) linearly independent? Justify your answer.
:::

::: {.solution}
Let \( a(1, t) + b(t, 1) = (0, 0) \), that is, \( a + tb = 0 \) and \( ta + b = 0 \). The first equation gives \( a = -tb \). Substituting into the second, \( -t^2b + b = (1 - t^2)b = 0 \).

If \( t \neq \pm 1 \), then \( 1 - t^2 \neq 0 \), so \( b = 0 \) by @thm-field-basic-properties, and then \( a = -tb = 0 \). The list is independent.

If \( t = 1 \), the list is \( ((1, 1), (1, 1)) \), which has a repeat and is dependent. If \( t = -1 \), the list is \( ((1, -1), (-1, 1)) \), and \( 1 \cdot (1, -1) + 1 \cdot (-1, 1) = (0, 0) \), so it is dependent.

Hence the list is linearly independent exactly when \( t \neq 1 \) and \( t \neq -1 \).
:::

::: {#exr-independence-b3}
[B3: Sub-Lists]

A **sub-list** of \( (\elem{v}_1, \dots, \elem{v}_k) \) is a list \( (\elem{v}_{i_1}, \dots, \elem{v}_{i_m}) \) with \( 1 \le i_1 < i_2 < \dots < i_m \le k \).

::: {.enumerate options="label=(\alph*)"}
1. Prove that every sub-list of a linearly independent list is linearly independent.
2. Deduce that if some sub-list of a list is linearly dependent, then the whole list is linearly dependent.
:::
:::

::: {.solution}
::: {.enumerate options="label=(\alph*)"}
1. Let \( (\elem{v}_1, \dots, \elem{v}_k) \) be independent, and let \( b_1\elem{v}_{i_1} + \dots + b_m\elem{v}_{i_m} = \elem{0} \). Define \( a_i = b_r \) if \( i = i_r \) for some \( r \) (the indices \( i_r \) are distinct, so this is well defined), and \( a_i = 0 \) otherwise. By @thm-zero-scalar-mult the extra terms are \( \elem{0} \), so \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = b_1\elem{v}_{i_1} + \dots + b_m\elem{v}_{i_m} = \elem{0} \). By independence, every \( a_i = 0 \); in particular every \( b_r = a_{i_r} = 0 \). Hence the sub-list is independent.
2. This is the contrapositive of (a): if the whole list were independent, every sub-list would be independent by (a).
:::
:::

### C. Going deeper

::: {#exr-independence-c1}
[C1: Sums of Pairs, and the Field \( \nF_2 \)]

Let \( V \) be a vector space over \( F \) and \( (\elem{u}, \elem{v}, \elem{w}) \) a linearly independent list in \( V \).

::: {.enumerate options="label=(\alph*)"}
1. Suppose \( F = \nR \). Prove that \( (\elem{u} + \elem{v}, \elem{v} + \elem{w}, \elem{w} + \elem{u}) \) is linearly independent.
2. Suppose \( F = \nF_2 \). Prove that \( (\elem{u} + \elem{v}, \elem{v} + \elem{w}, \elem{w} + \elem{u}) \) is linearly dependent, and give an example of an independent list \( (\elem{u}, \elem{v}, \elem{w}) \) over \( \nF_2 \), so that the statement is not vacuous.
3. Which property of \( \nR \) did (a) use that \( \nF_2 \) lacks? Deduce that (a) holds over every field in which \( 1 + 1 \neq 0 \).
:::
:::

::: {.solution}
::: {.enumerate options="label=(\alph*)"}
1. Let \( a(\elem{u} + \elem{v}) + b(\elem{v} + \elem{w}) + c(\elem{w} + \elem{u}) = \elem{0} \). Expanding and regrouping with the axioms of @def-vector-space gives \( (a + c)\elem{u} + (a + b)\elem{v} + (b + c)\elem{w} = \elem{0} \). By independence of \( (\elem{u}, \elem{v}, \elem{w}) \), \( a + c = 0 \), \( a + b = 0 \) and \( b + c = 0 \). The first two give \( c = -a \) and \( b = -a \), and then the third gives \( -2a = 0 \). Since \( 2 \neq 0 \) in \( \nR \), \( a = 0 \), and hence \( b = c = 0 \). This proves independence.
2. Over \( \nF_2 \),
\[
\begin{aligned}
1(\elem{u} + \elem{v}) + 1(\elem{v} + \elem{w}) + 1(\elem{w} + \elem{u})
&= (1 + 1)\elem{u} + (1 + 1)\elem{v} + (1 + 1)\elem{w} \\
&= 0\elem{u} + 0\elem{v} + 0\elem{w} = \elem{0} ,
\end{aligned}
\]
using \( 1 + 1 = 0 \) in \( \nF_2 \) and @thm-zero-scalar-mult. The coefficients are \( 1 \neq 0 \), so the list is dependent. For an example, \( (\cvec{e}_1, \cvec{e}_2, \cvec{e}_3) \) in \( \nF_2^3 \) is independent by the argument of @exm-linear-independence (a), which works over any field.
3. Part (a) divided by \( 2 = 1 + 1 \), that is, used \( 2 \neq 0 \), to pass from \( -2a = 0 \) to \( a = 0 \). In \( \nF_2 \), \( 2 = 0 \). In any field with \( 1 + 1 \neq 0 \), the element \( 2 \) has an inverse, and the proof of (a) goes through word for word.
:::
:::

::: {#exr-independence-c2}
[C2: Adding a Vector outside the Span]

Let \( (\elem{v}_1, \dots, \elem{v}_k) \) be a linearly independent list in \( V \), and let \( \elem{v} \in V \) with \( \elem{v} \notin \Span(\elem{v}_1, \dots, \elem{v}_k) \). Prove that \( (\elem{v}_1, \dots, \elem{v}_k, \elem{v}) \) is linearly independent. Give an example showing that the hypothesis \( \elem{v} \notin \Span(\elem{v}_1, \dots, \elem{v}_k) \) cannot be dropped.
:::

::: {.solution}
Let \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k + a\elem{v} = \elem{0} \). Suppose \( a \neq 0 \). Then, as in the proof of @thm-linear-dependence-lemma, \( \elem{v} = (-a^{-1}a_1)\elem{v}_1 + \dots + (-a^{-1}a_k)\elem{v}_k \in \Span(\elem{v}_1, \dots, \elem{v}_k) \), contradicting the hypothesis. Hence \( a = 0 \), and the relation becomes \( a_1\elem{v}_1 + \dots + a_k\elem{v}_k = \elem{0} \). By independence of \( (\elem{v}_1, \dots, \elem{v}_k) \), \( a_1 = \dots = a_k = 0 \). So all coefficients are zero, and the longer list is independent.

For the example, take \( (\cvec{e}_1) \) in \( \nR^2 \) and \( \cvec{v} = 2\cvec{e}_1 \in \Span(\cvec{e}_1) \). The list \( (\cvec{e}_1) \) is independent, but \( (\cvec{e}_1, 2\cvec{e}_1) \) is dependent, by \( 2\cvec{e}_1 - 2\cvec{e}_1 = \cvec{0} \).
:::

::: {#exr-independence-c3}
[C3: \( 1, \sqrt 2, \sqrt 3 \) over \( \nQ \)]

Regard \( \nR \) as a vector space over \( \nQ \). Prove that the list \( (1, \sqrt 2, \sqrt 3) \) is linearly independent over \( \nQ \). Is it linearly independent over \( \nR \)?

*Hint: you may use without proof that \( \sqrt 3 \) and \( \sqrt 6 \) are irrational (the proof of @thm-sqrt2-irrational adapts). Isolate one square root and square.*
:::

::: {.solution}
Let \( a + b\sqrt 2 + c\sqrt 3 = 0 \) with \( a, b, c \in \nQ \). Then \( a + b\sqrt 2 = -c\sqrt 3 \), and squaring both sides gives \( a^2 + 2b^2 + 2ab\sqrt 2 = 3c^2 \).

If \( ab \neq 0 \), then \( \sqrt 2 = \dfrac{3c^2 - a^2 - 2b^2}{2ab} \in \nQ \), contradicting @thm-sqrt2-irrational. Hence \( ab = 0 \), so \( a = 0 \) or \( b = 0 \).

*Case 1: \( b = 0 \).* Then \( a + c\sqrt 3 = 0 \). If \( c \neq 0 \), then \( \sqrt 3 = -a/c \in \nQ \), a contradiction. So \( c = 0 \), and then \( a = 0 \).

*Case 2: \( a = 0 \).* Then \( b\sqrt 2 + c\sqrt 3 = 0 \). Multiplying by \( \sqrt 2 \) gives \( 2b + c\sqrt 6 = 0 \). If \( c \neq 0 \), then \( \sqrt 6 = -2b/c \in \nQ \), a contradiction. So \( c = 0 \), then \( b\sqrt 2 = 0 \), and \( b = 0 \) since \( \sqrt 2 \neq 0 \).

In both cases \( a = b = c = 0 \), so the list is linearly independent over \( \nQ \).

Over \( \nR \) it is dependent: \( \sqrt 2 \cdot 1 + (-1) \cdot \sqrt 2 + 0 \cdot \sqrt 3 = 0 \), and the coefficient \( \sqrt 2 \) is a non-zero real number. Over \( \nR \) any two non-zero real numbers form a dependent list.
:::
