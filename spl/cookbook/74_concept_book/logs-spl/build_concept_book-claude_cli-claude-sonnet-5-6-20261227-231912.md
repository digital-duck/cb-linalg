# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 18319ms
- **Timestamp:** 2026-12-27 23:19:12

## Output

```output


---

## Column Vector

A column vector is an ordered list of $n$ complex numbers arranged vertically:
$$
\mathbf{v} = \begin{pmatrix} v_1 \\ v_2 \\ \vdots \\ v_n \end{pmatrix}, \qquad v_i \in \mathbb{C}.
$$
The vertical arrangement is not cosmetic — it fixes how the vector interacts with matrices under multiplication and how it pairs with its dual, the row vector. Column vectors live in the complex vector space $\mathbb{C}^n$, where addition and scalar multiplication proceed entrywise: $(\mathbf{u}+\mathbf{v})_i = u_i + v_i$ and $(\alpha\mathbf{v})_i = \alpha v_i$ for $\alpha \in \mathbb{C}$.

**Worked example.** Consider the two-component column vector
$$
\mathbf{\psi} = \begin{pmatrix} \frac{1}{\sqrt{2}} \\[4pt] \frac{i}{\sqrt{2}} \end{pmatrix}.
$$
To find its norm, take the conjugate transpose $\mathbf{\psi}^\dagger$ (a row vector with each entry complex-conjugated) and compute
$$
\|\mathbf{\psi}\|^2 = \mathbf{\psi}^\dagger \mathbf{\psi} = \frac{1}{\sqrt{2}}\cdot\frac{1}{\sqrt{2}} + \left(\frac{-i}{\sqrt{2}}\right)\cdot\frac{i}{\sqrt{2}} = \frac{1}{2} + \frac{1}{2} = 1.
$$
Because the squared magnitudes sum to $1$, this vector is normalized — a property essential when $\mathbf{\psi}$ represents a quantum state, where $|v_i|^2$ gives the probability of measuring outcome $i$.

**Problem-solving application.** Given
$$
\mathbf{a} = \begin{pmatrix} 3+i \\ 2-i \end{pmatrix}, \qquad \mathbf{b} = \begin{pmatrix} 1 \\ -i \end{pmatrix},
$$
find $\mathbf{a} + 2\mathbf{b}$ and the inner product $\langle \mathbf{b}, \mathbf{a}\rangle = \mathbf{b}^\dagger\mathbf{a}$. First, $2\mathbf{b} = \begin{pmatrix} 2 \\ -2i \end{pmatrix}$, so $\mathbf{a}+2\mathbf{b} = \begin{pmatrix} 5+i \\ 2-3i \end{pmatrix}$. Second, $\mathbf{b}^\dagger = (1,\ i)$, so
$$
\langle \mathbf{b}, \mathbf{a}\rangle = 1\cdot(3+i) + i\cdot(2-i) = 3+i+2i+1 = 4+3i.
$$
Notice the inner product is generally complex and not symmetric: $\langle \mathbf{a}, \mathbf{b}\rangle = \overline{\langle \mathbf{b}, \mathbf{a}\rangle}$. This conjugate-linearity is what forces the "column vector paired with conjugated row vector" convention, and it is the operation that underlies computing probabilities, projections, and expectation values throughout linear algebra and quantum mechanics.

---

## Complex Number

A complex number is an expression of the form $a + bi$, where $a$ and $b$ are real numbers and $i$ is the imaginary unit, defined by the property $i^2 = -1$. Here $a$ is called the real part and $b$ the imaginary part. Complex numbers form a field — closed under addition, subtraction, multiplication, and division (except by zero) — which is exactly what qualifies them, alongside $\mathbb{R}$, to serve as the scalar field underlying a vector space: any vector space defined "over $\mathbb{C}$" simply means its scalars are drawn from this set, and all vector space axioms (distributivity, associativity, existence of inverses) hold with complex scalars just as they do with real ones.

Arithmetic follows directly from treating $i$ as a symbol satisfying $i^2 = -1$. Addition combines real and imaginary parts separately: $(3 + 2i) + (1 - 5i) = 4 - 3i$. Multiplication uses distribution: $(2 + i)(1 - 3i) = 2 - 6i + i - 3i^2 = 2 - 5i + 3 = 5 - 5i$. Division requires the complex conjugate $\bar{a+bi} = a - bi$, used to clear the imaginary part from the denominator: for example, $\dfrac{1}{2+i} = \dfrac{2-i}{(2+i)(2-i)} = \dfrac{2-i}{5}$.

Consider a vector space over $\mathbb{C}$, such as $\mathbb{C}^2$, whose elements are pairs of complex numbers, e.g. $(3+i,\ 2-4i)$. Scalar multiplication now uses a complex scalar: multiplying $(3+i, 2-4i)$ by the scalar $i$ gives $(i(3+i),\ i(2-4i)) = (3i + i^2,\ 2i - 4i^2) = (-1+3i,\ 4+2i)$. Notice that multiplying by $i$ does not just scale a vector — over $\mathbb{R}^2$ this operation would have no analogue, since $i \notin \mathbb{R}$. This is the essential reason complex scalars matter in applications like quantum mechanics and signal processing: multiplying by $i$ acts as a "quarter-turn" in the complex plane (since $i = 1 \cdot e^{i\pi/2}$), giving vector spaces over $\mathbb{C}$ a built-in rotational structure unavailable over $\mathbb{R}$.

When solving problems in a complex vector space, always verify that scalar operations respect field closure — check that the result of any combination $\alpha v$ or $\alpha v + \beta w$ with $\alpha, \beta \in \mathbb{C}$ stays a valid complex-coordinate vector, and simplify $i^2 = -1$ immediately wherever it appears to avoid arithmetic errors.

---

## Scalar Multiplication

Scalar multiplication takes a vector $\mathbf{v} = (v_1, v_2, \ldots, v_n)$ and a scalar $c \in \mathbb{R}$, producing a new vector $c\mathbf{v} = (cv_1, cv_2, \ldots, cv_n)$ — every entry scaled by the same factor. Geometrically, this stretches or shrinks the vector's length by $|c|$; if $c < 0$, the vector also reverses direction. If $c = 0$, the result is the zero vector regardless of the original.

**Worked example.** Let $\mathbf{v} = (3, -2, 1)$. Then:
$$2\mathbf{v} = (6, -4, 2), \qquad -1\mathbf{v} = (-3, 2, -1), \qquad 0.5\mathbf{v} = (1.5, -1, 0.5)$$
Notice that $2\mathbf{v}$ points the same direction as $\mathbf{v}$ but is twice as long, while $-\mathbf{v}$ points exactly opposite, same length. This is the defining geometric signature of scalar multiplication: it never rotates a vector off its original line, only rescales and possibly flips it.

**Why this matters — formal structure.** Scalar multiplication is one of the two operations (along with vector addition) that make $\mathbb{R}^n$ a *vector space*. It must satisfy specific axioms for every scalars $a, b$ and vectors $\mathbf{u}, \mathbf{v}$:
$$a(\mathbf{u} + \mathbf{v}) = a\mathbf{u} + a\mathbf{v}, \qquad (a+b)\mathbf{v} = a\mathbf{v} + b\mathbf{v}, \qquad a(b\mathbf{v}) = (ab)\mathbf{v}, \qquad 1\mathbf{v} = \mathbf{v}$$
These axioms are not arbitrary bookkeeping — they guarantee that *linear combinations* $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots$ behave predictably, which underlies span, linear independence, and every later concept built from combining vectors.

**Problem-solving application.** Given $\mathbf{v} = (4, 6)$, find the unit vector in the same direction. Compute $\|\mathbf{v}\| = \sqrt{4^2+6^2} = \sqrt{52}$, then scale: $\hat{\mathbf{v}} = \frac{1}{\sqrt{52}}(4,6) \approx (0.555, 0.832)$. This "normalize by scalar multiplication with $c = 1/\|\mathbf{v}\|$" technique is used constantly — in computer graphics to get surface normals, in physics to isolate direction from magnitude, and in machine learning to normalize feature vectors before computing cosine similarity.

```mermaid
graph LR
    A["v = (3, -2, 1)"] -->|"c = 2"| B["2v = (6, -4, 2)<br/>same direction, longer"]
    A -->|"c = -1"| C["-v = (-3, 2, -1)<br/>opposite direction"]
    A -->|"c = 0.5"| D["0.5v = (1.5, -1, 0.5)<br/>same direction, shorter"]
```
*Scalar multiplication rescales a vector along its original line; the sign of the scalar determines whether direction is preserved or reversed.*

---

## Vector Addition

Vector addition combines two vectors by adding their corresponding components. For vectors $\mathbf{v} = (v_1, v_2, \dots, v_n)$ and $\mathbf{w} = (w_1, w_2, \dots, w_n)$ in $\mathbb{R}^n$, the sum is

$$\mathbf{v} + \mathbf{w} = (v_1 + w_1,\ v_2 + w_2,\ \dots,\ v_n + w_n).$$

This operation is only defined when both vectors have the same dimension — you cannot add a vector in $\mathbb{R}^2$ to one in $\mathbb{R}^3$. Geometrically, addition has two equivalent interpretations. In the **parallelogram rule**, $\mathbf{v}$ and $\mathbf{w}$ are drawn tail-to-tail, and their sum is the diagonal of the parallelogram they span. In the **tip-to-tail rule**, $\mathbf{w}$ is redrawn starting at the tip of $\mathbf{v}$; the sum is the vector from the tail of $\mathbf{v}$ to the new tip of $\mathbf{w}$. Both constructions produce the same resultant vector, which is why physicists use vector addition to combine forces, velocities, or displacements acting on an object.

**Worked example.** Let $\mathbf{v} = (3, 1)$ and $\mathbf{w} = (-1, 2)$. Adding componentwise:

$$\mathbf{v} + \mathbf{w} = (3 + (-1),\ 1 + 2) = (2, 3).$$

Plotted on a grid, this matches the parallelogram rule: starting at the origin, tracing $\mathbf{v}$ then $\mathbf{w}$ (tip-to-tail) lands at the point $(2,3)$, the same endpoint as tracing $\mathbf{w}$ then $\mathbf{v}$ — vector addition is commutative, $\mathbf{v} + \mathbf{w} = \mathbf{w} + \mathbf{v}$.

**Problem-solving application.** Suppose a boat's engine produces a velocity vector $\mathbf{b} = (4, 0)$ km/h (due east) and a river current adds $\mathbf{c} = (0, -3)$ km/h (due south). The boat's actual velocity relative to the shore is $\mathbf{b} + \mathbf{c} = (4, -3)$ km/h. Its speed is $|\mathbf{b}+\mathbf{c}| = \sqrt{4^2+3^2} = 5$ km/h. This illustrates the general strategy for physics and engineering problems: decompose every influence into vector components, add componentwise, then extract magnitude and direction from the resultant.

```mermaid
flowchart LR
    A["Tail of v"] -->|"v"| B["Tip of v = Tail of w"]
    B -->|"w"| C["Tip of w"]
    A -->|"v + w (diagonal)"| C
```
*Tip-to-tail construction: placing $\mathbf{w}$ at the tip of $\mathbf{v}$ produces the same resultant $\mathbf{v}+\mathbf{w}$ as the parallelogram diagonal from the shared tail.*

---

## Linear Combination

A **linear combination** of vectors $\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_n$ is any vector formed by scaling each one and adding the results:

$$
\mathbf{w} = c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_n\mathbf{v}_n
$$

where $c_1, \dots, c_n$ are scalars. This single operation — scale, then add — underlies almost all of linear algebra: it is how we describe coordinates, solve systems of equations, and build the notion of span.

**Worked example.** Let $\mathbf{v}_1 = (1, 0)$ and $\mathbf{v}_2 = (0, 1)$ in $\mathbb{R}^2$. Any vector $\mathbf{w} = (3, -2)$ is the linear combination

$$
\mathbf{w} = 3\mathbf{v}_1 + (-2)\mathbf{v}_2 = 3(1,0) - 2(0,1) = (3, -2).
$$

Here $c_1 = 3$ and $c_2 = -2$ are the coordinates of $\mathbf{w}$ relative to $\mathbf{v}_1, \mathbf{v}_2$. This is why "coordinates" and "linear combination coefficients" are really the same idea viewed from different angles.

**Problem-solving application.** Given a target vector, finding the scalars that produce it as a linear combination of given vectors is equivalent to solving a linear system. Suppose we want $\mathbf{w} = (5, 1)$ from $\mathbf{v}_1 = (1, 2)$ and $\mathbf{v}_2 = (3, -1)$. We need $c_1, c_2$ satisfying

$$
c_1(1,2) + c_2(3,-1) = (5,1) \quad\Longrightarrow\quad
\begin{cases} c_1 + 3c_2 = 5 \\ 2c_1 - c_2 = 1 \end{cases}
$$

Solving gives $c_1 = 2$, $c_2 = 1$, so $\mathbf{w} = 2\mathbf{v}_1 + \mathbf{v}_2$. If no solution exists, $\mathbf{w}$ cannot be reached by combining $\mathbf{v}_1$ and $\mathbf{v}_2$ — it lies outside their span. This test (does a solution to the resulting linear system exist?) is exactly how you determine, in general, whether one vector lies in the span of a set of others.

```mermaid
graph TD
    v1["v1"] -->|scale by c1| cv1["c1 * v1"]
    v2["v2"] -->|scale by c2| cv2["c2 * v2"]
    cv1 --> w["w = c1*v1 + c2*v2"]
    cv2 --> w
```
*Scaling $\mathbf{v}_1$ and $\mathbf{v}_2$ by $c_1$ and $c_2$ and adding the results produces $\mathbf{w}$, which lies in the span of $\mathbf{v}_1$ and $\mathbf{v}_2$.*

---

## Relation Of Linear Dependence

A **relation of linear dependence** among vectors $\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_n$ is a true equation of the form

$$c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_n\mathbf{v}_n = \mathbf{0}$$

in which at least one coefficient $c_i$ is nonzero. If the *only* choice of scalars satisfying this equation is $c_1 = c_2 = \cdots = c_n = 0$ — the **trivial relation** — then the vectors are called linearly independent. If a nontrivial relation exists, the vectors are linearly dependent, and the relation itself is the explicit certificate of that dependence: it tells you exactly how one vector can be rewritten in terms of the others.

**Worked example.** Let $\mathbf{v}_1 = (1, 2, 3)$, $\mathbf{v}_2 = (2, 4, 6)$, and $\mathbf{v}_3 = (1, 0, 1)$. Try to solve $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + c_3\mathbf{v}_3 = \mathbf{0}$. Since $\mathbf{v}_2 = 2\mathbf{v}_1$, choosing $c_1 = 2,\ c_2 = -1,\ c_3 = 0$ gives

$$2(1,2,3) - 1(2,4,6) + 0(1,0,1) = (0,0,0).$$

This is a genuine relation of linear dependence, since not all coefficients are zero. It reveals that $\mathbf{v}_2$ is redundant: $\mathbf{v}_2 = 2\mathbf{v}_1$, so $\{\mathbf{v}_1,\mathbf{v}_2,\mathbf{v}_3\}$ spans no more than $\{\mathbf{v}_1,\mathbf{v}_3\}$ does alone.

**Problem-solving application.** Finding a relation of linear dependence is a computational task: form the matrix $A$ whose columns are the given vectors, row-reduce $A$ to echelon form, and identify the free variables in the homogeneous system $A\mathbf{c} = \mathbf{0}$. Each free variable, set to a nonzero value, generates a nontrivial relation. This is the standard method for pruning a spanning set down to a basis — whenever row reduction produces a free column, the corresponding vector is expressible via the others and can be discarded without shrinking the span. Conversely, if row reduction of $A$ yields *no* free variables (every column is a pivot column), the only solution is $\mathbf{c} = \mathbf{0}$, confirming independence. This link between relations of linear dependence and pivot structure is what makes checking independence and constructing a basis a mechanical, algorithmic process rather than a guessing game.

---

## Span

**Definition.** The **span** of vectors $\mathbf{v}_1, \dots, \mathbf{v}_k$ in $\mathbb{R}^n$ is the set of all their linear combinations:

$$\operatorname{span}\{\mathbf{v}_1,\dots,\mathbf{v}_k\} = \{c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k : c_1,\dots,c_k \in \mathbb{R}\}.$$

Geometrically, the span of one nonzero vector is a line through the origin. Two non-parallel vectors span a plane through the origin. A parallel second vector adds nothing new.

Every span is a **subspace**. It contains $\mathbf{0}$ (set every $c_i = 0$). It is also closed under addition and scalar multiplication, because adding or rescaling linear combinations of the $\mathbf{v}_i$ produces another linear combination of them.

The key computational fact is that $\mathbf{b}$ is in the span exactly when $A\mathbf{x} = \mathbf{b}$ has at least one solution, where the columns of $A$ are $\mathbf{v}_1, \dots, \mathbf{v}_k$. A question about span is therefore a question about solving a linear system.

**Worked example.** Let $\mathbf{v}_1 = (1,0,1)$ and $\mathbf{v}_2 = (0,1,1)$. Is $\mathbf{b} = (2,3,5)$ in their span?

We need $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{b}$, or

$$c_1 = 2, \qquad c_2 = 3, \qquad c_1 + c_2 = 5.$$

The first two equations determine $c_1$ and $c_2$, and the third checks out. So $\mathbf{b} = 2\mathbf{v}_1 + 3\mathbf{v}_2$ is in the span.

By contrast, $(2,3,4)$ is not, since $2 + 3 \neq 4$. The span is the plane $z = x + y$, and this point lies off it.

**Problem-solving application.** For which value of $k$ does $\mathbf{b} = (1,2,k)$ lie in the span of $\mathbf{u} = (1,1,2)$ and $\mathbf{w} = (2,3,5)$?

*Step 1: Translate into equations.*

$$c_1 + 2c_2 = 1, \qquad c_1 + 3c_2 = 2, \qquad 2c_1 + 5c_2 = k.$$

*Step 2: Solve the equations without the unknown.* Subtracting the first from the second gives $c_2 = 1$, so $c_1 = -1$.

*Step 3: Enforce consistency.* The third equation requires $k = 2(-1) + 5(1) = 3$.

So $\mathbf{b}$ is in the span only when $k = 3$. For any other $k$, the system has no solution.

**Takeaway.** To test membership, row-reduce $[A \mid \mathbf{b}]$ and look for a contradictory row. To test whether vectors span *all* of $\mathbb{R}^n$, check that $A$ has a pivot in every row. This requires at least $n$ vectors, so the two vectors above could never fill $\mathbb{R}^3$. Having enough vectors is not sufficient, however: three vectors lying in one plane still span only that plane.

---

## Linear Independence

A set of vectors $\{v_1, v_2, \dots, v_n\}$ in a vector space $V$ is **linearly independent** if the only scalars $c_1, c_2, \dots, c_n$ satisfying

$$c_1 v_1 + c_2 v_2 + \cdots + c_n v_n = 0$$

are $c_1 = c_2 = \cdots = c_n = 0$ — the *trivial* solution. If some other combination of scalars, not all zero, also produces the zero vector, the set is **linearly dependent**: at least one vector can be written as a combination of the others, so it carries no new directional information.

**Worked example.** Consider $v_1 = (1, 2, 3)$, $v_2 = (0, 1, 4)$, $v_3 = (2, 1, -2)$ in $\mathbb{R}^3$. Set up $c_1 v_1 + c_2 v_2 + c_3 v_3 = 0$ and solve:

$$
\begin{aligned}
c_1 + 2c_3 &= 0 \\
2c_1 + c_2 + c_3 &= 0 \\
3c_1 + 4c_2 - 2c_3 &= 0
\end{aligned}
$$

Row-reducing the coefficient matrix $\begin{bmatrix} 1 & 0 & 2 \\ 2 & 1 & 1 \\ 3 & 4 & -2 \end{bmatrix}$ yields a unique solution $c_1 = c_2 = c_3 = 0$ (the matrix has full rank 3, hence nonzero determinant). Since no nontrivial combination vanishes, the three vectors are linearly independent — and because there are exactly three of them in $\mathbb{R}^3$, they form a basis.

**Why this matters — the practical test.** For $n$ vectors in $\mathbb{R}^n$, linear independence is equivalent to the matrix formed from them (as columns) having a nonzero determinant, or equivalently, having rank $n$. This equivalence is the workhorse test used throughout linear algebra: checking independence reduces to Gaussian elimination or determinant computation, both of which are algorithmic and machine-checkable.

**Problem-solving application.** Linear independence determines whether a spanning set is "wasteful." Given vectors that span a subspace, discarding any that are linear combinations of the others (i.e., removing dependencies) yields a minimal spanning set — a basis. This is exactly the procedure behind dimensionality reduction: identifying and eliminating redundant directions in a dataset, retaining only the independent ones needed to reconstruct all the information.

```mermaid
flowchart LR
    A["Set of vectors"] --> B{"Only trivial<br/>combination = 0?"}
    B -->|Yes| C["Linearly independent"]
    B -->|No| D["Linearly dependent"]
    C --> E["Candidate for a basis"]
    D --> F["At least one vector<br/>is redundant"]
```

*Decision flow for testing and interpreting linear independence.*

---

## Spanning Set

**Definition.** Let $V$ be a vector space over a field $F$. A subset $S \subseteq V$ is a **spanning set** for $V$ if $\operatorname{span}(S) = V$. Here $\operatorname{span}(S)$ is the set of all *finite* linear combinations

$$c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_k\mathbf{v}_k, \qquad c_i \in F,\ \mathbf{v}_i \in S,$$

with $\operatorname{span}(\varnothing) = \{\mathbf{0}\}$. Because $V$ is closed under addition and scalar multiplication, $\operatorname{span}(S) \subseteq V$ automatically. The real test is whether **every** $\mathbf{b} \in V$ can be built from $S$. The coefficients need not be unique.

For $S = \{\mathbf{v}_1, \dots, \mathbf{v}_k\} \subset \mathbb{R}^m$, place the vectors in the columns of an $m \times k$ matrix $A$.

**Theorem.** $S$ spans $\mathbb{R}^m$ if and only if $A$ has a pivot in every row, that is, $\operatorname{rank}(A) = m$.

*Proof.* Spanning means $A\mathbf{c} = \mathbf{b}$ is solvable for every $\mathbf{b}$. Row-reduce $A$ to echelon form $U$. If every row of $U$ has a pivot, no equation can read $0 = \text{nonzero}$, so a solution always exists. If the last row of $U$ is zero, choose a right-hand side with last entry $1$ and reverse the row operations. This produces a $\mathbf{b}$ with no solution. $\blacksquare$

It follows that fewer than $m$ vectors can never span $\mathbb{R}^m$.

**Worked example.** Does $S = \{(1,2), (2,4), (1,3)\}$ span $\mathbb{R}^2$?

$$A = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & 3 \end{bmatrix} \xrightarrow{R_2 - 2R_1} \begin{bmatrix} 1 & 2 & 1 \\ 0 & 0 & 1 \end{bmatrix}$$

Both rows have pivots, so $S$ spans $\mathbb{R}^2$. To write $\mathbf{b} = (x, y)$ explicitly, note that $(2,4)$ is redundant and set its coefficient to $0$. Solving $c_1(1,2) + c_3(1,3) = (x,y)$ gives $c_1 = 3x - y$ and $c_3 = y - 2x$.

**Problem-solving application.** For which values of $t$ does $\{1 + x,\ x + x^2,\ 1 + tx^2\}$ span $P_2$, the polynomials of degree at most $2$?

*Strategy:* convert each polynomial to its coordinate vector in the basis $\{1, x, x^2\}$. This turns the question into one about $\mathbb{R}^3$:

$$A = \begin{bmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & t \end{bmatrix}, \qquad \det A = 1(t) + 1(1) = t + 1.$$

A square matrix has a pivot in every row exactly when $\det A \neq 0$. So the set spans $P_2$ if and only if $t \neq -1$.

*Check the failure case:* when $t = -1$, the third polynomial is $1 - x^2 = (1+x) - (x + x^2)$. It contributes nothing new, leaving only a two-dimensional span.

**Takeaway.** To test spanning, translate to a matrix and count pivot rows. A spanning set with no redundant vectors is a **basis**.

---

## Vector Representation

Every vector space $V$ of dimension $n$ over a field $\mathbb{C}$ becomes concrete once we fix an ordered basis $B = (b_1, b_2, \dots, b_n)$. Because $B$ spans $V$ and its vectors are linearly independent, any $w \in V$ can be written as a *unique* linear combination
$$
w = c_1 b_1 + c_2 b_2 + \cdots + c_n b_n.
$$
The coordinate map $\rho_B : V \to \mathbb{C}^n$ sends $w$ to the column vector of these coefficients:
$$
\rho_B(w) = \begin{pmatrix} c_1 \\ c_2 \\ \vdots \\ c_n \end{pmatrix}.
$$
Uniqueness of the coefficients is what makes $\rho_B$ a well-defined function, and it follows directly from linear independence of $B$: if $w$ had two different coordinate representations, subtracting them would produce a nontrivial linear combination of the $b_i$ equal to zero, contradicting independence. Because $\rho_B$ is linear and bijective, it is a **linear isomorphism** — it lets us translate every question about an abstract vector space into a question about ordinary column vectors in $\mathbb{C}^n$, where we already know how to compute.

**Worked example.** Let $V = \mathbb{R}^2$ with the basis $B = (b_1, b_2) = \big((1,1), (1,-1)\big)$. Take $w = (4, 2)$. We solve $c_1(1,1) + c_2(1,-1) = (4,2)$, giving $c_1 + c_2 = 4$ and $c_1 - c_2 = 2$, so $c_1 = 3$, $c_2 = 1$. Thus $\rho_B(w) = (3, 1)^T$. Note that this differs from the standard-basis coordinates $(4,2)$ — the numbers describing $w$ depend entirely on which basis you choose, even though $w$ itself never changes.

**Problem-solving application.** Coordinate maps are the workhorse behind representing linear operators as matrices, changing basis, and computing in coordinate systems adapted to a problem (e.g., eigenbases, which turn a general linear transformation into simple scaling). To find $\rho_B(w)$ for any $w$, solve the linear system $Bc = w$, where $B$ is the matrix whose columns are the basis vectors — equivalently, $c = B^{-1}w$. This single computation — inverting the basis matrix — is the practical core of every basis-change technique you will use later, including diagonalization and change-of-basis matrices between two representations $\rho_B$ and $\rho_{B'}$.

---

## Vector Representation Is Linear Transformation

Let $V$ be a vector space over $\mathbb{C}$ with basis $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$. Every $\mathbf{u}\in V$ can be written in exactly one way as $\mathbf{u}=a_1\mathbf{v}_1+\cdots+a_n\mathbf{v}_n$. The **vector representation** function $\rho_B:V\to\mathbb{C}^n$ records those coefficients:

$$\rho_B(\mathbf{u})=\begin{bmatrix}a_1\\ \vdots\\ a_n\end{bmatrix}$$

**Theorem.** $\rho_B$ is a linear transformation.

**Proof.** Take $\mathbf{u}=\sum a_i\mathbf{v}_i$, $\mathbf{w}=\sum b_i\mathbf{v}_i$, and $c\in\mathbb{C}$. Then

$$\mathbf{u}+\mathbf{w}=\sum (a_i+b_i)\mathbf{v}_i,\qquad c\,\mathbf{u}=\sum (ca_i)\mathbf{v}_i.$$

Because coordinates relative to a basis are unique, these *are* the coordinates of $\mathbf{u}+\mathbf{w}$ and $c\mathbf{u}$. Reading them off gives $\rho_B(\mathbf{u}+\mathbf{w})=\rho_B(\mathbf{u})+\rho_B(\mathbf{w})$ and $\rho_B(c\mathbf{u})=c\,\rho_B(\mathbf{u})$. $\blacksquare$

The payoff is that questions about abstract vectors (polynomials, matrices, functions) can be translated into column vectors, where row reduction works.

### Worked example

In $P_2$, the polynomials of degree at most 2, let $B=\{1,\;1+x,\;1+x+x^2\}$ and $p=4+3x+2x^2$. Solving $a_1(1)+a_2(1+x)+a_3(1+x+x^2)=p$ by matching powers gives $a_3=2$, $a_2=1$, $a_1=1$. So $\rho_B(p)=(1,1,2)^T$.

For $q=1+x^2$, the same method gives $\rho_B(q)=(1,-1,1)^T$. Linearity then yields, with no new system to solve,

$$\rho_B(2p-3q)=2\begin{bmatrix}1\\1\\2\end{bmatrix}-3\begin{bmatrix}1\\-1\\1\end{bmatrix}=\begin{bmatrix}-1\\5\\1\end{bmatrix}.$$

Check: $-1+5(1+x)+(1+x+x^2)=5+6x+x^2=2p-3q$.

### Problem-solving application

**Problem.** Is $S=\{1+x,\;x+x^2,\;1+2x+x^2\}$ linearly independent in $P_2$?

**Strategy.** $\rho_B$ is linear and also one-to-one (only $\mathbf{0}$ has all-zero coordinates). Therefore a dependence relation holds among vectors in $V$ exactly when the same relation holds among their coordinate vectors. We may use any basis, so choose the easiest, $C=\{1,x,x^2\}$:

$$\begin{bmatrix}1&0&1\\1&1&2\\0&1&1\end{bmatrix}\xrightarrow{\text{RREF}}\begin{bmatrix}1&0&1\\0&1&1\\0&0&0\end{bmatrix}$$

The third column has no pivot, so $S$ is **dependent**. The column entries reveal the relation: $1+2x+x^2=(1+x)+(x+x^2)$.

**Your turn.** Use $\rho_C$ to decide whether $3+x^2$ lies in the span of $S$. (Set up an augmented matrix and test for consistency.)

---

## Vector Representation Invertible

Let $V$ be a vector space over a field $F$ with ordered basis $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$. Every $\mathbf{v}\in V$ can be written as $\mathbf{v}=a_1\mathbf{v}_1+\cdots+a_n\mathbf{v}_n$. The **vector representation** $\rho_B:V\to F^n$ records these coefficients:

$$\rho_B(\mathbf{v})=(a_1,\dots,a_n)^T$$

**Theorem.** $\rho_B$ is an invertible linear transformation, that is, an isomorphism from $V$ to $F^n$.

**Proof.** *Linearity:* adding two vectors, or scaling one, adds or scales their coefficients in the same way.

*Injective:* if $\rho_B(\mathbf{v})=\mathbf{0}$, then $\mathbf{v}=0\mathbf{v}_1+\cdots+0\mathbf{v}_n=\mathbf{0}$. The kernel is trivial.

*Surjective:* given any $(c_1,\dots,c_n)^T\in F^n$, the vector $c_1\mathbf{v}_1+\cdots+c_n\mathbf{v}_n$ lies in $V$ and has exactly those coordinates.

Therefore $\rho_B$ is invertible, with

$$\rho_B^{-1}\big((c_1,\dots,c_n)^T\big)=c_1\mathbf{v}_1+\cdots+c_n\mathbf{v}_n.\qquad\blacksquare$$

The consequence is that any $n$-dimensional space over $F$ behaves exactly like $F^n$. You can translate a problem into column vectors, solve it, and translate the answer back.

### Worked Example

Let $B=\{1,\;1+x,\;1+x+x^2\}$ be a basis of $P_2$, the polynomials of degree at most 2. Find $\rho_B(3+5x+2x^2)$.

We need

$$c_1(1)+c_2(1+x)+c_3(1+x+x^2)=3+5x+2x^2.$$

Matching coefficients gives $c_1+c_2+c_3=3$, $c_2+c_3=5$, and $c_3=2$. Back-substitution yields $\rho_B(3+5x+2x^2)=(-2,3,2)^T$.

Check with the inverse: $-2+3(1+x)+2(1+x+x^2)=3+5x+2x^2$. ✓

### Problem-Solving Application

**Problem.** Is $\{1+x,\;x+x^2,\;1+2x+x^2\}$ linearly independent in $P_2$?

**Strategy.** Since $\rho_C$ is linear,

$$\rho_C\Big(\sum k_i p_i\Big)=\sum k_i\,\rho_C(p_i).$$

Since it is injective, the left side is zero exactly when $\sum k_ip_i=0$. So the polynomials and their coordinate vectors satisfy the *same* linear relations.

**Solution.** Choose the convenient basis $C=\{1,x,x^2\}$. The coordinate vectors are

$$(1,1,0)^T,\quad(0,1,1)^T,\quad(1,2,1)^T.$$

The third is the sum of the first two, so the set is **dependent**. Translating back with $\rho_C^{-1}$:

$$1+2x+x^2=(1+x)+(x+x^2).$$

**Your turn.** Do these three polynomials span $P_2$? Decide using the rank of the matrix whose columns are their coordinate vectors, and explain why surjectivity of $\rho_C$ justifies your conclusion.

---

## Coordinatization And Linear Independence Spanning

**Definition.** Let $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$ be a basis of a complex vector space $V$. Each $\mathbf{u}\in V$ can be written uniquely as $\mathbf{u}=a_1\mathbf{v}_1+\dots+a_n\mathbf{v}_n$. The **coordinate map** $\rho_B:V\to\mathbb{C}^n$ sends $\mathbf{u}$ to $(a_1,\dots,a_n)^T$. It is linear, one-to-one, and onto.

**Theorem.** For $\mathbf{u}_1,\dots,\mathbf{u}_k,\mathbf{w}\in V$:

1. $\{\mathbf{u}_i\}$ is linearly independent iff $\{\rho_B(\mathbf{u}_i)\}$ is.
2. $\mathbf{w}\in\operatorname{span}\{\mathbf{u}_i\}$ iff $\rho_B(\mathbf{w})\in\operatorname{span}\{\rho_B(\mathbf{u}_i)\}$.
3. $\{\mathbf{u}_i\}$ spans $V$ iff $\{\rho_B(\mathbf{u}_i)\}$ spans $\mathbb{C}^n$.

**Proof.** By linearity,

$$\rho_B\Big(\sum c_i\mathbf{u}_i\Big)=\sum c_i\,\rho_B(\mathbf{u}_i).$$

Since $\rho_B$ is one-to-one,

$$\sum c_i\mathbf{u}_i=\mathbf{w}\iff\sum c_i\,\rho_B(\mathbf{u}_i)=\rho_B(\mathbf{w}).$$

Both equations therefore have exactly the same solutions $c_i$. Taking $\mathbf{w}=\mathbf{0}$ gives (1), and arbitrary $\mathbf{w}$ gives (2). Because $\rho_B$ is onto, applying (2) to every $\mathbf{w}\in V$ gives (3). $\blacksquare$

**Worked example.** In $P_2$, let $p_1=1+x$, $p_2=x+x^2$, $p_3=1+2x+x^2$, and $q=2+3x+x^2$. Are the $p_i$ independent, and is $q$ in their span?

Using $B=\{1,x,x^2\}$, place the coordinate vectors in an augmented matrix and row-reduce:

$$\left[\begin{array}{ccc|c}1&0&1&2\\1&1&2&3\\0&1&1&1\end{array}\right]\longrightarrow\left[\begin{array}{ccc|c}1&0&1&2\\0&1&1&1\\0&0&0&0\end{array}\right]$$

The third column has no pivot, so the set is **dependent**: $p_3=p_1+p_2$. The system is consistent, so $q$ **is in the span**: $q=2p_1+p_2$.

**Problem-solving application.** Suppose you need a basis for $P_2$ containing $p_1$ and $p_2$. The candidate $p_3$ fails because it adds no new direction. Try $r=1+x^2$ instead:

$$\det\begin{bmatrix}1&0&1\\1&1&0\\0&1&1\end{bmatrix}=2\neq 0$$

The coordinate vectors are independent and span $\mathbb{C}^3$, so $\{p_1,p_2,r\}$ is a basis of $P_2$.

**Strategy.** For any finite-dimensional problem involving polynomials, matrices, or other abstract vectors:

1. Choose one convenient basis.
2. Convert *every* vector using that same ordered basis.
3. Row-reduce.
4. Translate the conclusion back to $V$.

A pivot in every column means independence; a pivot in every row of the coefficient matrix means spanning.

---

## Coordinatization Principle

**Definition.** Let $V$ be a vector space over $\mathbb{C}$ with basis $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$. Every $\mathbf{v}\in V$ can be written uniquely as $\mathbf{v}=a_1\mathbf{v}_1+\cdots+a_n\mathbf{v}_n$. The **vector representation** $\rho_B:V\to\mathbb{C}^n$ records these coordinates:

$$\rho_B(\mathbf{v})=(a_1,\dots,a_n)^T$$

The **coordinatization principle** says that questions involving addition, scalar multiplication, linear independence, or spanning can be answered in $\mathbb{C}^n$ and translated back to $V$.

**Theorem.** Let $S=\{\mathbf{u}_1,\dots,\mathbf{u}_k\}\subseteq V$ and $R=\{\rho_B(\mathbf{u}_1),\dots,\rho_B(\mathbf{u}_k)\}$. Then $S$ is linearly independent if and only if $R$ is, and $\mathbf{w}\in\langle S\rangle$ (the span of $S$) if and only if $\rho_B(\mathbf{w})\in\langle R\rangle$.

**Proof.** The map $\rho_B$ is linear and bijective. Therefore

$$\mathbf{w}=\sum_{i=1}^k c_i\mathbf{u}_i \iff \rho_B(\mathbf{w})=\sum_{i=1}^k c_i\,\rho_B(\mathbf{u}_i).$$

Linearity gives the forward direction, and injectivity gives the reverse. This proves the span claim. Taking $\mathbf{w}=\mathbf{0}$ shows that $S$ and $R$ have exactly the same dependence relations. $\blacksquare$

Since $\rho_B$ is surjective, it also follows that $S$ spans $V$ exactly when $R$ spans $\mathbb{C}^n$.

### Worked Example

Is $\{1+x,\; x+x^2,\; 1+x^2\}$ a basis for $P_2$, the polynomials of degree at most 2?

Using $B=\{1,x,x^2\}$, place the coordinate vectors in the columns of a matrix:

$$M=\begin{bmatrix}1&0&1\\1&1&0\\0&1&1\end{bmatrix}$$

Since $\det M=2\neq 0$, the columns are linearly independent and span $\mathbb{C}^3$. Hence the three polynomials form a basis for $P_2$.

### Problem-Solving Application

Find a basis for the span of

$$A_1=\begin{bmatrix}1&2\\0&1\end{bmatrix},\quad A_2=\begin{bmatrix}0&1\\1&1\end{bmatrix},\quad A_3=\begin{bmatrix}2&7\\3&5\end{bmatrix}.$$

**1. Translate.** Use the standard basis of $M_{22}$, reading entries row by row.

**2. Compute.** Row-reduce the matrix of coordinate vectors:

$$\begin{bmatrix}1&0&2\\2&1&7\\0&1&3\\1&1&5\end{bmatrix}\longrightarrow\begin{bmatrix}1&0&2\\0&1&3\\0&0&0\\0&0&0\end{bmatrix}$$

**3. Translate back.** The pivots are in columns 1 and 2, so $\{A_1,A_2\}$ is a basis for the span, which has dimension 2. The third column shows that $A_3=2A_1+3A_2$.

**Strategy:** choose one convenient basis, use it for *every* vector, solve the problem in $\mathbb{C}^n$, and state your answer in terms of the original objects.
```
