# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 31505ms
- **Timestamp:** 2026-12-27 23:21:47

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

## Matrix Representation

Every linear transformation $T: \mathbb{R}^n \to \mathbb{R}^m$ can be encoded as a single $m \times n$ matrix $A$, so that computing $T(\mathbf{x})$ reduces to the matrix-vector product $A\mathbf{x}$. The construction relies on a key fact: a linear transformation is completely determined by what it does to a basis. If $\{\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n\}$ is the standard basis of $\mathbb{R}^n$, then any vector $\mathbf{x} = x_1\mathbf{e}_1 + x_2\mathbf{e}_2 + \cdots + x_n\mathbf{e}_n$, and linearity gives

$$T(\mathbf{x}) = x_1 T(\mathbf{e}_1) + x_2 T(\mathbf{e}_2) + \cdots + x_n T(\mathbf{e}_n).$$

This says $T(\mathbf{x})$ is always a linear combination of the vectors $T(\mathbf{e}_1), \dots, T(\mathbf{e}_n)$, with the entries of $\mathbf{x}$ as coefficients. If we place these image vectors as the columns of a matrix,

$$A = \big[\, T(\mathbf{e}_1) \ \ T(\mathbf{e}_2) \ \ \cdots \ \ T(\mathbf{e}_n) \,\big],$$

then $A\mathbf{x}$ computes exactly the sum above — so $T(\mathbf{x}) = A\mathbf{x}$ for every $\mathbf{x}$. The matrix $A$ *is* the transformation, expressed in coordinates.

**Worked example.** Let $T: \mathbb{R}^2 \to \mathbb{R}^2$ rotate every vector counterclockwise by $90^\circ$. Apply $T$ to the standard basis: $T(\mathbf{e}_1) = T(1,0) = (0,1)$, and $T(\mathbf{e}_2) = T(0,1) = (-1,0)$. Stacking these as columns gives

$$A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}.$$

Check it on $\mathbf{x} = (3, 2)$: $A\mathbf{x} = (0\cdot3 + (-1)\cdot2,\ 1\cdot3 + 0\cdot2) = (-2, 3)$, which is indeed $(3,2)$ rotated $90^\circ$ counterclockwise.

**Problem-solving application.** This construction turns geometric or verbal descriptions of a transformation into a computational object you can manipulate — invert, multiply, diagonalize, or feed into software. To find the matrix of *any* linear transformation, you only ever need to do two things: (1) identify what it does to each basis vector, and (2) write those images as columns, in order. This is the standard first move whenever a problem gives you a transformation defined by a rule (rotation, projection, reflection, differentiation on polynomials) and asks you to compute it repeatedly, compose it with another transformation, or analyze its long-term behavior.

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

## Change Of Basis Matrix

**Definition.** Let $B=\{\mathbf b_1,\dots,\mathbf b_n\}$ and $C=\{\mathbf c_1,\dots,\mathbf c_n\}$ be ordered bases of a vector space $V$. The **change of basis matrix** from $B$ to $C$ is the matrix of the identity map $I:V\to V$, using $B$ for inputs and $C$ for outputs:

$$P_{C\leftarrow B}=[I]_B^C=\big[\,[\mathbf b_1]_C\;\cdots\;[\mathbf b_n]_C\,\big]$$

Each column is an *old* basis vector written in *new* coordinates.

**Theorem.** For every $\mathbf v\in V$, $[\mathbf v]_C=P_{C\leftarrow B}[\mathbf v]_B$.

*Proof.* Write $\mathbf v=\sum_j x_j\mathbf b_j$. Taking coordinates is linear, so $[\mathbf v]_C=\sum_j x_j[\mathbf b_j]_C$, which is exactly the matrix above times $(x_1,\dots,x_n)^T$. $\qquad\blacksquare$

Since converting from $B$ to $C$ and back changes nothing, $P_{C\leftarrow B}$ is invertible, with inverse $P_{B\leftarrow C}$.

### Worked example

In $\mathbb R^2$, let $B=\{(1,1),(1,-1)\}$ and $C=\{(1,0),(1,1)\}$. Express each vector of $B$ in terms of $C$:

$$(1,1)=0(1,0)+1(1,1),\qquad (1,-1)=2(1,0)-1(1,1)$$

Therefore

$$P_{C\leftarrow B}=\begin{bmatrix}0&2\\1&-1\end{bmatrix}$$

If $[\mathbf v]_B=(3,1)^T$, then $[\mathbf v]_C=P_{C\leftarrow B}(3,1)^T=(2,2)^T$.

**Check:** $3(1,1)+1(1,-1)=(4,2)$, and $2(1,0)+2(1,1)=(4,2)$.

### Problem-solving application

**Problem.** Rewrite $p(t)=3+5t+4t^2$ in powers of $(1+t)$.

**Strategy.** Let $E=\{1,t,t^2\}$ and $C=\{1,\,1+t,\,(1+t)^2\}$. The easy matrix to write down is $P_{E\leftarrow C}$, because the vectors of $C$ expand directly into $E$. We need the reverse direction, so we solve $P_{E\leftarrow C}\,\mathbf x=[p]_E$:

$$\begin{bmatrix}1&1&1\\0&1&2\\0&0&1\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}3\\5\\4\end{bmatrix}$$

Back-substitution gives $x_3=4$, $x_2=-3$, and $x_1=2$. Hence

$$p(t)=2-3(1+t)+4(1+t)^2$$

Solving the system is more efficient than computing the full inverse when you only need to convert one vector.

**General tip.** When neither basis is standard, route through a standard basis $E$:

$$P_{C\leftarrow B}=(P_{E\leftarrow C})^{-1}P_{E\leftarrow B}$$

In practice, row-reduce $[\,P_{E\leftarrow C}\mid P_{E\leftarrow B}\,]$ to $[\,I\mid P_{C\leftarrow B}\,]$.

---

## Fundamental Theorem Matrix Representation

Let $T: V \to W$ be a linear transformation between finite-dimensional vector spaces, with ordered bases $B = \{v_1, \dots, v_n\}$ for $V$ and $C = \{w_1, \dots, w_m\}$ for $W$. Every vector $v \in V$ has a unique coordinate representation $[v]_B \in \mathbb{R}^n$, and every $T$ has a unique matrix representation $[T]_C^B$, an $m \times n$ matrix whose $j$-th column is $[T(v_j)]_C$. The Fundamental Theorem of Matrix Representation states:
$$[T(v)]_C = [T]_C^B \, [v]_B.$$

In words: to compute $T(v)$, you may instead coordinatize $v$ into a column vector, multiply by the matrix $[T]_C^B$, and interpret the resulting column vector as coordinates in $C$. This converts an abstract linear map — which might act on polynomials, functions, or matrices — into ordinary matrix-vector multiplication.

**Worked example.** Let $T: P_2 \to P_1$ be differentiation, $T(p) = p'$, with basis $B = \{1, x, x^2\}$ for $P_2$ and $C = \{1, x\}$ for $P_1$. Compute $T(1) = 0$, $T(x) = 1$, $T(x^2) = 2x$, and coordinatize each in $C$: $[0]_C = \binom{0}{0}$, $[1]_C = \binom{1}{0}$, $[2x]_C = \binom{0}{2}$. Stack these as columns:
$$[T]_C^B = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}.$$
Now take $p(x) = 3 + 2x - x^2$, so $[p]_B = (3, 2, -1)^T$. Then
$$[T]_C^B [p]_B = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}\begin{pmatrix} 3 \\ 2 \\ -1 \end{pmatrix} = \begin{pmatrix} 2 \\ -2 \end{pmatrix},$$
which un-coordinatizes to $2(1) + (-2)(x) = 2 - 2x$ — exactly $p'(x)$, confirming the theorem.

**Problem-solving application.** This theorem is what makes computing with linear transformations tractable: once you know $[T]_C^B$, applying $T$ to *any* vector reduces to a single matrix multiplication, without recomputing $T$ from its definition each time. It also explains why composition of linear maps corresponds to matrix multiplication ($[S \circ T] = [S][T]$) and why invertibility of $T$ corresponds to invertibility of $[T]_C^B$. In practice, when solving problems involving differential operators, rotations, or projections, the standard strategy is: build the matrix once from the basis vectors' images, then let matrix algebra — powers, inverses, eigenvalues — do the rest of the work.

---

## Eigenvalue Eigenvector Linear Transformation

**Definition.** Let $T: V \to V$ be a linear transformation on a vector space $V$. A nonzero vector $v \in V$ is an **eigenvector** of $T$ if there exists a scalar $\lambda$ such that
$$
T(v) = \lambda v.
$$
The scalar $\lambda$ is the corresponding **eigenvalue**. Geometrically, $T$ does not rotate or distort $v$ — it only stretches, shrinks, or flips it along the same line. For a matrix representation $A$ of $T$ (relative to some basis), the condition becomes $Av = \lambda v$, equivalently $(A - \lambda I)v = 0$. Since $v \neq 0$, this forces $A - \lambda I$ to be singular, so eigenvalues are exactly the roots of the **characteristic polynomial**
$$
\det(A - \lambda I) = 0.
$$

**Worked example.** Let $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$. The characteristic equation is
$$
\det\begin{pmatrix} 2-\lambda & 1 \\ 1 & 2-\lambda \end{pmatrix} = (2-\lambda)^2 - 1 = \lambda^2 - 4\lambda + 3 = 0,
$$
giving $\lambda_1 = 1$, $\lambda_2 = 3$. For $\lambda_1 = 1$: solve $(A - I)v = 0$, i.e. $\begin{pmatrix}1 & 1\\ 1 & 1\end{pmatrix}v = 0$, yielding $v_1 = (1, -1)$. For $\lambda_2 = 3$: $\begin{pmatrix}-1 & 1\\ 1 & -1\end{pmatrix}v = 0$, yielding $v_2 = (1, 1)$. Check: $Av_2 = (2+1, 1+2) = (3,3) = 3v_2$. ✓

**Problem-solving application.** Eigenvalues/eigenvectors let you decouple a coupled system into independent scalar behaviors. If $A$ is diagonalizable, write $A = PDP^{-1}$ where columns of $P$ are eigenvectors and $D = \text{diag}(\lambda_1, \lambda_2, \dots)$. Then $A^n = PD^nP^{-1}$, turning an otherwise expensive repeated matrix multiplication into raising scalars to a power — essential for solving systems of linear differential equations, analyzing long-run behavior of Markov chains, and computing population or financial growth models iterated many steps into the future. The key diagnostic skill: once you find $\lambda$, finding $v$ is just solving a homogeneous linear system $(A-\lambda I)v=0$, which you already know how to do via row reduction.

```mermaid
flowchart LR
    A["Matrix A"] --> B["Characteristic polynomial: det(A - λI) = 0"]
    B --> C["Solve for eigenvalues λ"]
    C --> D["For each λ, solve (A - λI)v = 0"]
    D --> E["Eigenvectors v"]
    E --> F["Diagonalization A = PDP^-1"]
    F --> G["Fast computation of A^n, dynamics, stability"]
```
*How eigenvalues and eigenvectors are computed from a matrix and then used to simplify repeated transformations.*

---

## Matrix Representation And Similarity

Let $T: V \to V$ be a linear map and $\mathcal{B} = \{b_1, \dots, b_n\}$ a basis of $V$. The **matrix representation** $[T]_{\mathcal{B}}$ is the $n \times n$ matrix whose $j$-th column is the coordinate vector $[T(b_j)]_{\mathcal{B}}$. It satisfies $[T(v)]_{\mathcal{B}} = [T]_{\mathcal{B}}[v]_{\mathcal{B}}$.

Matrices $A$ and $C$ are **similar** if $C = P^{-1}AP$ for some invertible $P$.

**Theorem.** If $\mathcal{B}$ and $\mathcal{C}$ are bases of $V$, and $P$ has columns $[c_j]_{\mathcal{B}}$, then $[T]_{\mathcal{C}} = P^{-1}[T]_{\mathcal{B}}P$.

**Proof.** $P$ converts $\mathcal{C}$-coordinates to $\mathcal{B}$-coordinates: $[v]_{\mathcal{B}} = P[v]_{\mathcal{C}}$. Therefore, for every $v$,

$$P^{-1}[T]_{\mathcal{B}}P[v]_{\mathcal{C}} = P^{-1}[T]_{\mathcal{B}}[v]_{\mathcal{B}} = P^{-1}[T(v)]_{\mathcal{B}} = [T(v)]_{\mathcal{C}}.$$

This is exactly the defining property of $[T]_{\mathcal{C}}$. $\blacksquare$

### Worked Example

Let $T(x,y) = (4x-2y,\; x+y)$. In the standard basis,

$$A = \begin{pmatrix} 4 & -2 \\ 1 & 1 \end{pmatrix}.$$

Choose the new basis $c_1 = (1,1)$, $c_2 = (2,1)$. Then

$$P = \begin{pmatrix} 1 & 2 \\ 1 & 1 \end{pmatrix}, \qquad P^{-1} = \begin{pmatrix} -1 & 2 \\ 1 & -1 \end{pmatrix},$$

and

$$D = P^{-1}AP = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}.$$

The new matrix is diagonal because $T(c_1) = 2c_1$ and $T(c_2) = 3c_2$: these basis vectors are **eigenvectors**. In this basis, $T$ simply stretches two directions.

### Problem-Solving Application

**Problem 1: Compute $A^5$.** Since $A = PDP^{-1}$, the inner factors $P^{-1}P$ cancel in the product, giving $A^5 = PD^5P^{-1}$:

$$A^5 = \begin{pmatrix} 1 & 2 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 32 & 0 \\ 0 & 243 \end{pmatrix}\begin{pmatrix} -1 & 2 \\ 1 & -1 \end{pmatrix} = \begin{pmatrix} 454 & -422 \\ 211 & -179 \end{pmatrix}.$$

**Problem 2: Could $M = \begin{pmatrix} 1 & 0 \\ 0 & 4 \end{pmatrix}$ also represent $T$?** Similar matrices share determinant, trace, and characteristic polynomial. For instance,

$$\det(P^{-1}AP) = \det(P^{-1})\det(A)\det(P) = \det(A).$$

Here $\operatorname{tr}(M) = 5 = \operatorname{tr}(A)$, but $\det(M) = 4 \neq 6 = \det(A)$. So $M$ cannot represent $T$ in any basis.

**Caution:** matching invariants do not guarantee similarity. $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ and $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ have the same characteristic polynomial, yet they are not similar, since $P^{-1}IP = I$ for every invertible $P$.

---

## Eigenvalues Eigenvectors Representations

**Definition.** Let $V$ be an $n$-dimensional vector space over a field $F$, and let $T: V \to V$ be linear. A nonzero $v \in V$ is an **eigenvector** of $T$ with **eigenvalue** $\lambda \in F$ if $T(v) = \lambda v$. No basis appears in this definition.

To compute, choose an ordered basis $B$. The coordinate map $\rho_B: V \to F^n$ sends $v$ to its coordinate vector, and the representation $A = [T]_B$ satisfies $\rho_B(T(v)) = A\,\rho_B(v)$.

**Theorem.** $T(v) = \lambda v$ with $v \neq 0$ if and only if $A\rho_B(v) = \lambda \rho_B(v)$ with $\rho_B(v) \neq 0$.

**Proof.** Since $\rho_B$ is linear and one-to-one,

$$T(v) = \lambda v \iff \rho_B(T(v)) = \lambda\rho_B(v) \iff A\rho_B(v) = \lambda\rho_B(v),$$

and $v \neq 0 \iff \rho_B(v) \neq 0$. $\qquad\blacksquare$

Thus every representation of $T$ has the same eigenvalues. The eigenvectors' coordinates change with $B$, but they describe the same vectors in $V$.

**Worked example.** On polynomials of degree at most 1, let $T(a+bx) = b + ax$. With $B = (1, x)$,

$$A = \begin{pmatrix}0&1\\1&0\end{pmatrix}, \qquad \det(A-\lambda I) = \lambda^2 - 1,$$

so $\lambda = \pm 1$. The eigenvectors of $A$ are nonzero multiples of $(1,1)^T$ and $(1,-1)^T$. Applying $\rho_B^{-1}$ gives the eigenvectors of $T$: multiples of $1+x$ and $1-x$.

Now take $C = (1+x,\ 1-x)$. Since $T(1+x) = 1+x$ and $T(1-x) = -(1-x)$,

$$[T]_C = \begin{pmatrix}1&0\\0&-1\end{pmatrix}.$$

The eigenvalues are unchanged, while the eigenvectors now have coordinates along $(1,0)^T$ and $(0,1)^T$.

**Problem-solving application.** Compute $T^{101}(3+x)$.

*Strategy:* use coordinates in an eigenvector basis, where applying $T$ only scales each component.

1. Decompose: $3 + x = 2(1+x) + 1(1-x)$.
2. Apply eigenvalues: $T^{101}(3+x) = 2(1)^{101}(1+x) + (-1)^{101}(1-x)$.
3. Simplify: $2(1+x) - (1-x) = 1 + 3x$.

In general, if $V$ has a basis of eigenvectors $v_i$ and $v = \sum c_i v_i$, then $T^k(v) = \sum c_i \lambda_i^k v_i$. Such a basis need not exist: $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ has only one independent eigenvector. Also, over $\mathbb{R}$, a plane rotation by $90^\circ$ has none.

```mermaid
flowchart LR
    v["Eigenvector v in V"] -->|"apply T"| Tv["λv in V"]
    v -->|"coordinates in basis B"| x["Eigenvector x in Fⁿ"]
    Tv -->|"coordinates in basis B"| Ax["λx in Fⁿ"]
    x -->|"multiply by A"| Ax
```

*Both routes from $v$ give the same coordinate vector, so eigenvectors of $T$ correspond to eigenvectors of $A$ with the same eigenvalue.*
```
