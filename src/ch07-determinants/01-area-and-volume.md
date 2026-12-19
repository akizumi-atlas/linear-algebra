# Signed Area and Volume

In Chapter 0 a single number, \( ad - bc \), decided whether a \( 2 \times 2 \) matrix is invertible (@thm-two-by-two-inverse). For an \( n \times n \) matrix, Chapter 3 answered the same question by row reduction, which is a procedure, not a number. Is there one number for every square matrix that does the job of \( ad - bc \)? This section does not define it yet. Instead it asks what such a number should **mean**, finds the answer in area and volume, and extracts a short list of rules. From the rules alone, \( ad - bc \) comes out, with no other choice possible.

## Area as a function of two vectors

Take two vectors \( \cvec{u}, \cvec{v} \in \nR^2 \) and the parallelogram they span,
\[
  P(\cvec{u}, \cvec{v}) = \{ s\cvec{u} + t\cvec{v} : 0 \le s \le 1,\ 0 \le t \le 1 \}.
\]
Its corners are \( \cvec{0} \), \( \cvec{u} \), \( \cvec{v} \) and \( \cvec{u} + \cvec{v} \). We want to understand its area as a **function of the two vectors**, without drawing a coordinate grid and counting squares. Four features are visible without any formula.

**Scaling a side scales the area.** Replacing \( \cvec{v} \) by \( 2\cvec{v} \) stacks two copies of \( P(\cvec{u}, \cvec{v}) \) on top of each other, so the area doubles. Replacing \( \cvec{v} \) by \( 3\cvec{v} \) triples it, and replacing \( \cvec{v} \) by \( \frac12\cvec{v} \) halves it.

**Shearing does not change the area.** Replace \( \cvec{v} \) by \( \cvec{v} + c\cvec{u} \). The top edge slides along its own line, parallel to the base \( \cvec{u} \). The base stays the same, and so does the height, so the area stays the same. The picture shows \( c = 1 \): the triangle cut off on the left of \( P(\cvec{u}, \cvec{v}) \) reappears, moved by \( \cvec{u} \), on the right of \( P(\cvec{u}, \cvec{v} + \cvec{u}) \).

\begin{center}
\begin{tikzpicture}[scale=0.9]
  \fill[gray!25] (0,0) -- (1,2) -- (4,2) -- cycle;
  \fill[gray!25] (3,0) -- (7,2) -- (4,2) -- cycle;
  \draw[thick] (0,0) -- (3,0) -- (4,2) -- (1,2) -- cycle;
  \draw[thick, dashed] (3,0) -- (7,2) -- (4,2);
  \draw[very thick, ->] (0,0) -- (3,0) node[below] {$\cvec{u}$};
  \draw[very thick, ->] (0,0) -- (1,2) node[above left] {$\cvec{v}$};
  \draw[very thick, ->] (0,0) -- (4,2) node[above] {$\cvec{v}+\cvec{u}$};
  \node at (1.6,1.45) {$T$};
  \node at (4.6,1.45) {$T + \cvec{u}$};
  \draw[<->] (-0.5,0) -- (-0.5,2) node[midway, left] {height};
\end{tikzpicture}
\end{center}

The solid outline is \( P(\cvec{u}, \cvec{v}) \) and the dashed one completes \( P(\cvec{u}, \cvec{v} + \cvec{u}) \). Both consist of the unshaded middle triangle plus a shaded triangle, and the two shaded triangles \( T \) and \( T + \cvec{u} \) are translates of each other.

**Equal sides give area zero.** \( P(\cvec{u}, \cvec{u}) \) is a segment, which has no area. More generally, if \( \cvec{v} \) is a multiple of \( \cvec{u} \), the parallelogram is flat.

**The unit square has area one.** \( P(\cvec{e}_1, \cvec{e}_2) \) is the unit square. This fixes the unit of measurement.

## Why the area needs a sign

The first feature is not quite right as stated. Replacing \( \cvec{v} \) by \( -\cvec{v} \) moves the parallelogram to the other side of the line of \( \cvec{u} \) (the point reflection \( \cvec{x} \mapsto \cvec{u} - \cvec{x} \) carries \( P(\cvec{u}, \cvec{v}) \) onto \( P(\cvec{u}, -\cvec{v}) \)) and does **not** change its area, so ordinary area satisfies \( \operatorname{area}(\cvec{u}, c\cvec{v}) = \lvert c \rvert \operatorname{area}(\cvec{u}, \cvec{v}) \), with an absolute value. That absolute value spoils a second, very useful property.

Fix the base \( \cvec{u} \) and let the second vector vary. The area is base times height, and heights along a fixed direction add up: if \( \cvec{v} \) reaches height \( 1 \) above the line of \( \cvec{u} \) and \( \cvec{w} \) reaches height \( 1.5 \), then \( \cvec{v} + \cvec{w} \) reaches height \( 2.5 \). So we expect
\[
  \operatorname{area}(\cvec{u}, \cvec{v} + \cvec{w}) = \operatorname{area}(\cvec{u}, \cvec{v}) + \operatorname{area}(\cvec{u}, \cvec{w}).
\]
The picture shows it: \( P(\cvec{u}, \cvec{w}) \), moved up by \( \cvec{v} \), sits exactly on top of \( P(\cvec{u}, \cvec{v}) \), and the two together have the same base and total height as \( P(\cvec{u}, \cvec{v} + \cvec{w}) \) (dashed).

\begin{center}
\begin{tikzpicture}[scale=1.0]
  \fill[gray!15] (0,0) -- (3,0) -- (4,1) -- (1,1) -- cycle;
  \fill[gray!35] (1,1) -- (4,1) -- (3.5,2.5) -- (0.5,2.5) -- cycle;
  \draw[thick] (0,0) -- (3,0) -- (4,1) -- (1,1) -- cycle;
  \draw[thick] (1,1) -- (4,1) -- (3.5,2.5) -- (0.5,2.5) -- cycle;
  \draw[thick, dashed] (0,0) -- (0.5,2.5) -- (3.5,2.5) -- (3,0);
  \draw[very thick, ->] (0,0) -- (3,0) node[below] {$\cvec{u}$};
  \draw[very thick, ->] (0,0) -- (1,1) node[below right] {$\cvec{v}$};
  \draw[very thick, ->] (1,1) -- (0.5,2.5) node[midway, right] {$\cvec{w}$};
  \node at (2.0,0.45) {$P(\cvec{u},\cvec{v})$};
  \node at (2.3,1.75) {$\cvec{v} + P(\cvec{u},\cvec{w})$};
  \draw[<->] (5,0) -- (5,1) node[midway, right] {$1$};
  \draw[<->] (5,1) -- (5,2.5) node[midway, right] {$1.5$};
\end{tikzpicture}
\end{center}

Now take \( \cvec{w} = -\cvec{v} \). Then \( \cvec{v} + \cvec{w} = \cvec{0} \) and the left side is \( \operatorname{area}(\cvec{u}, \cvec{0}) = 0 \), while the right side is \( 2 \operatorname{area}(\cvec{u}, \cvec{v}) \), which is positive. Additivity fails, because \( -\cvec{v} \) points **below** the line of \( \cvec{u} \) and its height should count as negative. The repair is to give area a sign.

*Signed area is ordinary area, counted positive when the second vector lies on the counterclockwise side of the first, and negative when it lies on the clockwise side.*

So \( P(\cvec{e}_1, \cvec{e}_2) \) has signed area \( +1 \), because \( \cvec{e}_2 \) is a quarter turn counterclockwise from \( \cvec{e}_1 \), and \( P(\cvec{e}_2, \cvec{e}_1) \) has signed area \( -1 \). With the sign in place, scaling holds with \( c \) instead of \( \lvert c \rvert \), and heights add with their signs, so additivity holds for all \( \cvec{v}, \cvec{w} \).

Write \( D(\cvec{u}, \cvec{v}) \) for the signed area. The pictures suggest that \( D \colon \nR^2 \times \nR^2 \to \nR \) obeys the following rules, **for all** \( \cvec{u}, \cvec{v}, \cvec{w} \in \nR^2 \) and **all** \( c \in \nR \):

::: {.enumerate options="label=(R\arabic*)"}
1. **(Scaling)** \( D(c\cvec{u}, \cvec{v}) = cD(\cvec{u}, \cvec{v}) \) and \( D(\cvec{u}, c\cvec{v}) = cD(\cvec{u}, \cvec{v}) \).
2. **(Shear)** \( D(\cvec{u} + c\cvec{v}, \cvec{v}) = D(\cvec{u}, \cvec{v}) \) and \( D(\cvec{u}, \cvec{v} + c\cvec{u}) = D(\cvec{u}, \cvec{v}) \).
3. **(Equal sides)** \( D(\cvec{u}, \cvec{u}) = 0 \).
4. **(Normalization)** \( D(\cvec{e}_1, \cvec{e}_2) = 1 \).
5. **(Additivity)** \( D(\cvec{u} + \cvec{w}, \cvec{v}) = D(\cvec{u}, \cvec{v}) + D(\cvec{w}, \cvec{v}) \) and \( D(\cvec{u}, \cvec{v} + \cvec{w}) = D(\cvec{u}, \cvec{v}) + D(\cvec{u}, \cvec{w}) \).
:::

These are rules read off from pictures, not yet a definition. The question is what they force.

## The rules force \( ad - bc \)

A \( 2 \times 2 \) matrix \( \A = \begin{pmatrix} a & b \\ c & d \end{pmatrix} \) has columns \( \cvec{u} = (a, c) \) and \( \cvec{v} = (b, d) \), and \( P(\cvec{u}, \cvec{v}) \) is the image of the unit square under \( \cvec{x} \mapsto \A\cvec{x} \). We now show that the first four rules leave no freedom at all. The method is the column version of elimination: use shears to clear entries until the parallelogram becomes a rectangle.

::: {#exm-two-by-two-from-rules}
[\( ad - bc \) from the Rules]

Let \( D \colon \nR^2 \times \nR^2 \to \nR \) be **any** function satisfying (R1)–(R4). Show that \( D((a, c), (b, d)) = ad - bc \) for all \( a, b, c, d \in \nR \).
:::

::: {.solution}
Write \( \cvec{u} = (a, c) \) and \( \cvec{v} = (b, d) \). Two consequences of (R1) come first. Taking the scalar \( 0 \) in (R1) gives \( D(\cvec{u}, \cvec{0}) = D(\cvec{u}, 0\cvec{v}) = 0 \cdot D(\cvec{u}, \cvec{v}) = 0 \), and likewise \( D(\cvec{0}, \cvec{v}) = 0 \). Using (R1) twice and then (R4),
\[
  \begin{aligned}
  D((p, 0), (0, q)) &= D(p\cvec{e}_1, q\cvec{e}_2) = pq\,D(\cvec{e}_1, \cvec{e}_2) \\
  &= pq \qquad \text{for all } p, q \in \nR.
  \end{aligned} \tag{$\ast$}
\]

*Case 1: \( a \neq 0 \).* By the second shear rule with scalar \( -b/a \),
\[
  D(\cvec{u}, \cvec{v}) = D\bigl(\cvec{u}, \cvec{v} - \tfrac{b}{a}\cvec{u}\bigr) = D\bigl(\cvec{u}, (0, d')\bigr), \qquad \text{where } d' = d - \tfrac{bc}{a}.
\]
If \( d' = 0 \), this is \( D(\cvec{u}, \cvec{0}) = 0 = ad' \). If \( d' \neq 0 \), the first shear rule with scalar \( -c/d' \) clears the second entry of \( \cvec{u} \):
\[
  D\bigl(\cvec{u}, (0, d')\bigr) = D\bigl(\cvec{u} - \tfrac{c}{d'}(0, d'), (0, d')\bigr) = D\bigl((a, 0), (0, d')\bigr) = ad'
\]
by \( (\ast) \). In both sub-cases \( D(\cvec{u}, \cvec{v}) = ad' = ad - bc \).

*Case 2: \( a = 0 \) and \( b \neq 0 \).* By the first shear rule with scalar \( 1 \), \( D(\cvec{u}, \cvec{v}) = D(\cvec{u} + \cvec{v}, \cvec{v}) \), and \( \cvec{u} + \cvec{v} = (b, c + d) \) has first entry \( b \neq 0 \). Case 1, applied to the columns \( (b, c + d) \) and \( (b, d) \), gives
\[
  D(\cvec{u}, \cvec{v}) = bd - b(c + d) = -bc = ad - bc,
\]
since \( a = 0 \).

*Case 3: \( a = b = 0 \).* If \( c = 0 \), then \( \cvec{u} = \cvec{0} \) and \( D(\cvec{u}, \cvec{v}) = 0 \). If \( c \neq 0 \), the second shear rule with scalar \( -d/c \) gives \( D(\cvec{u}, \cvec{v}) = D(\cvec{u}, \cvec{v} - \tfrac{d}{c}\cvec{u}) = D(\cvec{u}, \cvec{0}) = 0 \). In both sub-cases \( D(\cvec{u}, \cvec{v}) = 0 = ad - bc \).

The three cases cover all \( a, b, c, d \), so \( D((a, c), (b, d)) = ad - bc \), as claimed.
:::

So **at most one** function obeys (R1)–(R4). Conversely, \( (a, c), (b, d) \mapsto ad - bc \) obeys all five rules; for instance, for the second shear rule, replacing \( (b, d) \) by \( (b + ta, d + tc) \) gives \( a(d + tc) - (b + ta)c = ad - bc \). The other checks are just as short. Hence **exactly one** function satisfies (R1)–(R4), and it satisfies (R5) as well.

Two things in this computation are worth noticing. First, (R3) was never used. It follows from the others: \( D(\cvec{u}, \cvec{u}) = D(\cvec{u}, \cvec{u} - \cvec{u}) = D(\cvec{u}, \cvec{0}) = 0 \), by a shear and then scaling by \( 0 \). Second, the argument used only addition, subtraction, multiplication and division by non-zero numbers. So over **any** field \( F \), exactly one function \( F^2 \times F^2 \to F \) satisfies (R1)–(R4), namely \( ad - bc \). The picture needs \( \nR \); the algebra does not.

There is also a shorter route, if we allow additivity. Expanding \( \cvec{u} = a\cvec{e}_1 + c\cvec{e}_2 \) and \( \cvec{v} = b\cvec{e}_1 + d\cvec{e}_2 \) with (R5) and (R1) gives four terms:
\[
  D(\cvec{u}, \cvec{v}) = ab\,D(\cvec{e}_1, \cvec{e}_1) + ad\,D(\cvec{e}_1, \cvec{e}_2) + cb\,D(\cvec{e}_2, \cvec{e}_1) + cd\,D(\cvec{e}_2, \cvec{e}_2).
\]
The first and last vanish by (R3), \( D(\cvec{e}_1, \cvec{e}_2) = 1 \) by (R4), and \( D(\cvec{e}_2, \cvec{e}_1) = -1 \) (see the Quick check below). This expansion is the route that generalizes to \( n \) vectors later in the chapter, while the elimination route of @exm-two-by-two-from-rules becomes the practical way to compute.

::: {.check}
Using only (R1) and (R2), show that \( D(\cvec{u}, \cvec{v}) = -D(\cvec{v}, \cvec{u}) \) for all \( \cvec{u}, \cvec{v} \). Deduce \( D(\cvec{e}_2, \cvec{e}_1) \).
:::

::: {.solution}
Apply shears and one scaling:
\[
  \begin{aligned}
  D(\cvec{u}, \cvec{v}) &\overset{\text{(R2)}}{=} D(\cvec{u} + \cvec{v}, \cvec{v}) \\
  &\overset{\text{(R2)}}{=} D\bigl(\cvec{u} + \cvec{v}, \cvec{v} - (\cvec{u} + \cvec{v})\bigr) = D(\cvec{u} + \cvec{v}, -\cvec{u}) \\
  &\overset{\text{(R2)}}{=} D\bigl((\cvec{u} + \cvec{v}) + (-\cvec{u}), -\cvec{u}\bigr) = D(\cvec{v}, -\cvec{u}) \\
  &\overset{\text{(R1)}}{=} -D(\cvec{v}, \cvec{u}).
  \end{aligned}
\]
With \( \cvec{u} = \cvec{e}_1 \), \( \cvec{v} = \cvec{e}_2 \) and (R4), \( D(\cvec{e}_2, \cvec{e}_1) = -D(\cvec{e}_1, \cvec{e}_2) = -1 \). This agrees with \( ad - bc = 0 \cdot 0 - 1 \cdot 1 \) for the columns \( (0, 1), (1, 0) \).
:::

Now compare with Chapter 0. By @thm-two-by-two-inverse, \( \A \) is invertible **if and only if** \( ad - bc \neq 0 \). In the language of this section: \( \A \) is invertible exactly when the parallelogram spanned by its columns is **not flat**, that is, when the columns do not lie on a common line through the origin. The number that decides invertibility and the signed area of the image of the unit square are the same number. Drag the images of \( \cvec{e}_1 \) and \( \cvec{e}_2 \) below and watch the signed area pass through \( 0 \) exactly when the two columns line up.

::: {.widget src="widgets/linear-map.js" matrix="2,1,1,3" readout="area"}
::: {.print}
\begin{center}
\begin{tikzpicture}[scale=0.9]
    \draw[->] (-0.5,0) -- (3.8,0) node[right] {$x$};
    \draw[->] (0,-0.5) -- (0,4.4) node[above] {$y$};
    \draw[dashed] (0,0) rectangle (1,1);
    \fill[gray!25] (0,0) -- (2,1) -- (3,4) -- (1,3) -- cycle;
    \draw (0,0) -- (2,1) -- (3,4) -- (1,3) -- cycle;
    \draw[very thick, ->] (0,0) -- (2,1) node[right] {$\A\cvec{e}_1 = (2,1)$};
    \draw[very thick, ->] (0,0) -- (1,3) node[left] {$\A\cvec{e}_2 = (1,3)$};
\end{tikzpicture}
\end{center}

The unit square (dashed) and its image under \( \A = \begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix} \), a parallelogram of signed area \( 2 \cdot 3 - 1 \cdot 1 = 5 \). The second column lies counterclockwise from the first, so the sign is positive.
:::
:::

## Volume in three dimensions

The same story plays out one dimension up. Three vectors \( \cvec{u}, \cvec{v}, \cvec{w} \in \nR^3 \) span a **parallelepiped**
\[
  P(\cvec{u}, \cvec{v}, \cvec{w}) = \{ r\cvec{u} + s\cvec{v} + t\cvec{w} : 0 \le r, s, t \le 1 \},
\]
a slanted box whose faces are parallelograms.

\begin{center}
\begin{tikzpicture}[x={(1cm,0cm)}, y={(0.55cm,0.4cm)}, z={(0cm,1cm)}, scale=1.1]
  \coordinate (O) at (0,0,0);
  \coordinate (U) at (3,0,0);
  \coordinate (V) at (0.6,2.4,0);
  \coordinate (W) at (0.8,0.3,2);
  \coordinate (UV) at (3.6,2.4,0);
  \coordinate (UW) at (3.8,0.3,2);
  \coordinate (VW) at (1.4,2.7,2);
  \coordinate (UVW) at (4.4,2.7,2);
  \fill[gray!20] (O) -- (U) -- (UV) -- (V) -- cycle;
  \draw[dashed] (O) -- (V) -- (UV);
  \draw[dashed] (V) -- (VW);
  \draw (U) -- (UV);
  \draw (W) -- (UW) -- (UVW) -- (VW) -- cycle;
  \draw (U) -- (UW);
  \draw (UV) -- (UVW);
  \draw[very thick, ->] (O) -- (U) node[below] {$\cvec{u}$};
  \draw[very thick, ->, dashed] (O) -- (V) node[above left] {$\cvec{v}$};
  \draw[very thick, ->] (O) -- (W) node[above left] {$\cvec{w}$};
  \draw[<->] (-0.7,0,0) -- (-0.7,0,2) node[midway, left] {height};
\end{tikzpicture}
\end{center}

Its volume is the area of the base \( P(\cvec{u}, \cvec{v}) \) (shaded) times the height of \( \cvec{w} \) above the plane of the base. Each feature from the plane has a counterpart:

- scaling one edge scales the volume;
- replacing \( \cvec{w} \) by \( \cvec{w} + a\cvec{u} + b\cvec{v} \) slides the top face within its own plane, so the base and height, hence the volume, are unchanged, and similarly for shears of \( \cvec{u} \) or \( \cvec{v} \);
- if two edges are equal, the box is flat and the volume is \( 0 \);
- the unit cube \( P(\cvec{e}_1, \cvec{e}_2, \cvec{e}_3) \) has volume \( 1 \);
- with a sign attached, heights add, so the signed volume is additive in each edge.

The sign in three dimensions records whether \( (\cvec{u}, \cvec{v}, \cvec{w}) \) is arranged like \( (\cvec{e}_1, \cvec{e}_2, \cvec{e}_3) \), the right-hand rule. We make this precise as orientation later in the chapter. For now the point is that the rules are **the same rules**, now for a function \( D(\cvec{u}, \cvec{v}, \cvec{w}) \) of three vectors. The Quick check above also carries over word for word: shearing and scaling two of the arguments while the third stays fixed shows that swapping two arguments changes the sign.

## What we will prove

Here is the goal for the next three sections. Let \( F \) be a field and \( n \ge 1 \).

> There is **exactly one** function \( D \) of \( n \) vectors in \( F^n \) that is linear in each argument separately, is \( 0 \) whenever two arguments are equal, and takes the value \( 1 \) at \( (\cvec{e}_1, \dots, \cvec{e}_n) \).

Its value on the columns of a matrix \( \A \) will be the determinant \( \det \A \). The plan follows the shorter route for \( n = 2 \). Expanding every argument in the standard basis gives \( n^n \) terms. The rule for equal arguments kills every term with a repeated basis vector, which leaves one term for each rearrangement \( (\cvec{e}_{\sigma(1)}, \dots, \cvec{e}_{\sigma(n)}) \) of the standard basis. Each surviving value is \( \pm 1 \), reached from \( D(\cvec{e}_1, \dots, \cvec{e}_n) = 1 \) by swaps, with one sign change per swap. That creates two tasks:

1. Name and study functions of several vectors with these rules. This is the next section, on multilinear alternating forms.
2. Make sure the sign of a rearrangement is well defined, even though it can be reached by different sequences of swaps. This is the section on permutations and sign.

The existence and uniqueness theorem itself comes after both.

::: {.warning}
**Sarrus's rule is a \( 3 \times 3 \) coincidence.** For a \( 3 \times 3 \) matrix, the "diagonals" shortcut (add the three products along the down-right diagonals of the array with its first two columns copied to the right, subtract the three along the up-right diagonals) gives the correct six terms, because there are exactly \( 3! = 6 \) rearrangements. The same picture for \( 4 \times 4 \) gives \( 4 + 4 = 8 \) products, while the expansion above has \( 4! = 24 \) terms. It fails already for the matrix with columns \( \cvec{e}_2, \cvec{e}_1, \cvec{e}_3, \cvec{e}_4 \): every one of the eight wrapped diagonals passes through a zero entry, so the shortcut returns \( 0 \), but the swap rule gives \( D(\cvec{e}_2, \cvec{e}_1, \cvec{e}_3, \cvec{e}_4) = -D(\cvec{e}_1, \cvec{e}_2, \cvec{e}_3, \cvec{e}_4) = -1 \). Never use Sarrus's rule beyond \( 3 \times 3 \), and never use it as a proof tool.
:::

## Exercises

### A. Check your understanding

:::: {#exr-area-and-volume-a1}
[A1]

::: {.enumerate options="label=(\alph*)"}
1. State the four rules (R1)–(R4) for signed area.
2. True or false: ordinary (unsigned) area satisfies \( \operatorname{area}(\cvec{u}, \cvec{v} + \cvec{w}) = \operatorname{area}(\cvec{u}, \cvec{v}) + \operatorname{area}(\cvec{u}, \cvec{w}) \) for all \( \cvec{u}, \cvec{v}, \cvec{w} \in \nR^2 \). Justify your answer.
3. Find the signed area of \( P((1, 3), (2, 4)) \). Is \( \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} \) invertible?
4. Explain why any \( D \) satisfying (R1) and (R2) has \( D(\cvec{u}, 5\cvec{u}) = 0 \).
5. How many terms does the full expansion for \( 4 \times 4 \) matrices have, and how many products does the \( 4 \times 4 \) analogue of Sarrus's rule use?
:::
::::

::: {.solution}
(a) For all \( \cvec{u}, \cvec{v} \in \nR^2 \) and \( c \in \nR \): \( D(c\cvec{u}, \cvec{v}) = cD(\cvec{u}, \cvec{v}) = D(\cvec{u}, c\cvec{v}) \); \( D(\cvec{u} + c\cvec{v}, \cvec{v}) = D(\cvec{u}, \cvec{v}) = D(\cvec{u}, \cvec{v} + c\cvec{u}) \); \( D(\cvec{u}, \cvec{u}) = 0 \); \( D(\cvec{e}_1, \cvec{e}_2) = 1 \).

(b) False. Take \( \cvec{u} = \cvec{e}_1 \), \( \cvec{v} = \cvec{e}_2 \), \( \cvec{w} = -\cvec{e}_2 \). The left side is the area of \( P(\cvec{e}_1, \cvec{0}) \), which is \( 0 \); the right side is \( 1 + 1 = 2 \).

(c) With \( a = 1 \), \( b = 2 \), \( c = 3 \), \( d = 4 \), the signed area is \( ad - bc = 4 - 6 = -2 \). Since \( -2 \neq 0 \), the matrix is invertible by @thm-two-by-two-inverse.

(d) By the second shear rule with scalar \( -5 \), \( D(\cvec{u}, 5\cvec{u}) = D(\cvec{u}, 5\cvec{u} - 5\cvec{u}) = D(\cvec{u}, \cvec{0}) \), and \( D(\cvec{u}, \cvec{0}) = D(\cvec{u}, 0 \cdot \cvec{u}) = 0 \cdot D(\cvec{u}, \cvec{u}) = 0 \) by (R1).

(e) The expansion has \( 4! = 24 \) terms, one for each rearrangement of \( \cvec{e}_1, \dots, \cvec{e}_4 \). The Sarrus-type diagram has only \( 8 \) products, so it must miss \( 16 \) of them.
:::

### B. Practice

:::: {#exr-area-and-volume-b1}
[B1: Signed Areas from the Rules]

Using only (R1)–(R4), in the manner of @exm-two-by-two-from-rules, compute the following. Then check each answer against \( ad - bc \).

::: {.enumerate options="label=(\alph*)"}
1. \( D((2, 1), (4, 5)) \).
2. \( D((1, 2), (3, 6)) \).
3. \( D((0, 3), (2, 0)) \).
:::
::::

::: {.solution}
(a) By the second shear rule with scalar \( -2 \), \( D((2, 1), (4, 5)) = D((2, 1), (4, 5) - 2(2, 1)) = D((2, 1), (0, 3)) \). By the first shear rule with scalar \( -\tfrac13 \), this equals \( D((2, 1) - \tfrac13(0, 3), (0, 3)) = D((2, 0), (0, 3)) \). By (R1) twice and (R4), \( D(2\cvec{e}_1, 3\cvec{e}_2) = 6D(\cvec{e}_1, \cvec{e}_2) = 6 \). Check: \( 2 \cdot 5 - 4 \cdot 1 = 6 \).

(b) By the second shear rule with scalar \( -3 \), \( D((1, 2), (3, 6)) = D((1, 2), (0, 0)) \), and \( D(\cvec{u}, \cvec{0}) = D(\cvec{u}, 0 \cdot \cvec{u}) = 0 \) by (R1). So the value is \( 0 \). Check: \( 1 \cdot 6 - 3 \cdot 2 = 0 \). The columns lie on one line, and the parallelogram is flat.

(c) By (R1) twice, \( D(3\cvec{e}_2, 2\cvec{e}_1) = 6D(\cvec{e}_2, \cvec{e}_1) \). By the Quick check (which uses only (R1) and (R2)), \( D(\cvec{e}_2, \cvec{e}_1) = -D(\cvec{e}_1, \cvec{e}_2) = -1 \) by (R4). So the value is \( -6 \). Check: with columns \( (0, 3) \) and \( (2, 0) \), \( a = 0 \), \( b = 2 \), \( c = 3 \), \( d = 0 \), and \( ad - bc = -6 \). The sign is negative because \( (2, 0) \) lies clockwise from \( (0, 3) \).
:::

:::: {#exr-area-and-volume-b2}
[B2: Equal Sides Force the Swap Rule]

Let \( D \colon \nR^2 \times \nR^2 \to \nR \) satisfy (R1), (R3) and (R5), but not necessarily (R2).

::: {.enumerate options="label=(\alph*)"}
1. Prove that \( D(\cvec{u}, \cvec{v}) = -D(\cvec{v}, \cvec{u}) \) for all \( \cvec{u}, \cvec{v} \in \nR^2 \).
2. Suppose moreover that (R4) holds. Deduce that \( D((a, c), (b, d)) = ad - bc \).
:::

*Hint: expand \( D(\cvec{u} + \cvec{v}, \cvec{u} + \cvec{v}) \).*
::::

::: {.solution}
(a) Let \( \cvec{u}, \cvec{v} \in \nR^2 \). By (R3), \( D(\cvec{u} + \cvec{v}, \cvec{u} + \cvec{v}) = 0 \). Expanding with (R5) in the first argument and then in the second,
\[
  0 = D(\cvec{u}, \cvec{u}) + D(\cvec{u}, \cvec{v}) + D(\cvec{v}, \cvec{u}) + D(\cvec{v}, \cvec{v}) = D(\cvec{u}, \cvec{v}) + D(\cvec{v}, \cvec{u}),
\]
where the second equality uses (R3) twice. Hence \( D(\cvec{u}, \cvec{v}) = -D(\cvec{v}, \cvec{u}) \).

(b) Write \( (a, c) = a\cvec{e}_1 + c\cvec{e}_2 \) and \( (b, d) = b\cvec{e}_1 + d\cvec{e}_2 \). By (R5) and (R1) in each argument,
\[
  D((a, c), (b, d)) = ab\,D(\cvec{e}_1, \cvec{e}_1) + ad\,D(\cvec{e}_1, \cvec{e}_2) + cb\,D(\cvec{e}_2, \cvec{e}_1) + cd\,D(\cvec{e}_2, \cvec{e}_2).
\]
By (R3) the first and last terms are \( 0 \). By (R4), \( D(\cvec{e}_1, \cvec{e}_2) = 1 \), and by (a), \( D(\cvec{e}_2, \cvec{e}_1) = -1 \). Hence \( D((a, c), (b, d)) = ad - bc \).
:::

### C. Going deeper

:::: {#exr-area-and-volume-c1}
[C1: Area of a Triangle]

Let \( \cvec{p}, \cvec{q}, \cvec{r} \in \nR^2 \).

::: {.enumerate options="label=(\alph*)"}
1. Explain why the triangle with vertices \( \cvec{p}, \cvec{q}, \cvec{r} \) has area \( \tfrac12 \lvert D(\cvec{q} - \cvec{p}, \cvec{r} - \cvec{p}) \rvert \), where \( D(\cvec{u}, \cvec{v}) \) is the signed area.
2. Find the area of the triangle with vertices \( (1, 2) \), \( (4, 3) \), \( (2, 6) \).
3. Hence decide whether the points \( (0, 1) \), \( (2, 4) \), \( (6, 10) \) lie on a line. Justify your answer.
:::
::::

::: {.solution}
(a) Translating by \( -\cvec{p} \) does not change areas, so the triangle has the same area as the triangle with vertices \( \cvec{0} \), \( \cvec{u} = \cvec{q} - \cvec{p} \), \( \cvec{v} = \cvec{r} - \cvec{p} \). That triangle is half of the parallelogram \( P(\cvec{u}, \cvec{v}) \): the diagonal from \( \cvec{u} \) to \( \cvec{v} \) cuts \( P(\cvec{u}, \cvec{v}) \) into the triangle with vertices \( \cvec{0}, \cvec{u}, \cvec{v} \) and the triangle with vertices \( \cvec{u} + \cvec{v}, \cvec{v}, \cvec{u} \), and the point reflection \( \cvec{x} \mapsto \cvec{u} + \cvec{v} - \cvec{x} \) maps the first onto the second, so they have equal area. The area of \( P(\cvec{u}, \cvec{v}) \) is \( \lvert D(\cvec{u}, \cvec{v}) \rvert \), since the signed area differs from the area only by its sign. Hence the triangle has area \( \tfrac12 \lvert D(\cvec{q} - \cvec{p}, \cvec{r} - \cvec{p}) \rvert \).

(b) Here \( \cvec{q} - \cvec{p} = (3, 1) \) and \( \cvec{r} - \cvec{p} = (1, 4) \), so \( D = 3 \cdot 4 - 1 \cdot 1 = 11 \) and the area is \( \tfrac{11}{2} \).

(c) With \( \cvec{p} = (0, 1) \), \( \cvec{q} - \cvec{p} = (2, 3) \) and \( \cvec{r} - \cvec{p} = (6, 9) \), so \( D = 2 \cdot 9 - 6 \cdot 3 = 0 \) and the "triangle" has area \( 0 \). Indeed \( (6, 9) = 3(2, 3) \), so \( \cvec{r} - \cvec{p} \) is a multiple of \( \cvec{q} - \cvec{p} \), and all three points lie on the line through \( (0, 1) \) with direction \( (2, 3) \). Yes, they are collinear.
:::

:::: {#exr-area-and-volume-c2}
[C2: The \( 1 \times 1 \) Case]

For \( n = 1 \), the rules ask for a function \( f \colon F \to F \) of one vector in \( F^1 = F \).

::: {.enumerate options="label=(\alph*)"}
1. Explain why the rule "zero whenever two arguments are equal" imposes no condition when \( n = 1 \).
2. Prove that the only function \( f \colon F \to F \) that is linear with \( f(1) = 1 \) is \( f(a) = a \). Hence the determinant of a \( 1 \times 1 \) matrix \( (a) \) must be \( a \).
:::
::::

::: {.solution}
(a) The rule speaks about two **different** positions \( i \neq j \) holding equal vectors. With one argument there is no pair of positions, so the condition is vacuously true (@exm-vacuous-truth).

(b) Let \( f \) be linear with \( f(1) = 1 \), and let \( a \in F \). Since \( a = a \cdot 1 \), homogeneity gives \( f(a) = f(a \cdot 1) = a f(1) = a \). Conversely, \( a \mapsto a \) is linear and sends \( 1 \) to \( 1 \). Hence \( f(a) = a \) is the only such function.
:::
