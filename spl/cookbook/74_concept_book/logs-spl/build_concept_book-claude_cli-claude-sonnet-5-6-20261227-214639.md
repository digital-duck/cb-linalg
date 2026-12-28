# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3102 in / 2001 out
- **Latency:** 56018ms
- **Timestamp:** 2026-12-27 21:46:39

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

## Solutions As Linear Combinations

Let $A$ be an $m \times n$ matrix with columns $\mathbf{A}_1, \dots, \mathbf{A}_n$, and let $\mathbf{b}$ be a vector with $m$ entries. $LS(A,\mathbf{b})$ denotes the linear system with coefficient matrix $A$ and constant vector $\mathbf{b}$.

**Theorem.** A vector $\mathbf{x}$ is a solution to $LS(A,\mathbf{b})$ if and only if

$$x_1\mathbf{A}_1 + x_2\mathbf{A}_2 + \cdots + x_n\mathbf{A}_n = \mathbf{b}.$$

**Proof.** Entry $i$ of the left side is $a_{i1}x_1 + a_{i2}x_2 + \cdots + a_{in}x_n$. Two vectors are equal exactly when all their entries are equal. So the vector equation holds precisely when $a_{i1}x_1 + \cdots + a_{in}x_n = b_i$ for every $i = 1, \dots, m$, which is what it means for $\mathbf{x}$ to solve the system. $\blacksquare$

This gives two views of one problem. The *row view* asks which values satisfy every equation at once. The *column view* asks how much of each column is needed to build $\mathbf{b}$.

### Worked Example

Consider

$$\begin{aligned} x_1 + 2x_2 + 3x_3 &= 8 \\ 2x_1 + x_2 \phantom{{}+3x_3} &= 4. \end{aligned}$$

The vector $\mathbf{x} = (1, 2, 1)$ is a solution because

$$1\begin{bmatrix}1\\2\end{bmatrix} + 2\begin{bmatrix}2\\1\end{bmatrix} + 1\begin{bmatrix}3\\0\end{bmatrix} = \begin{bmatrix}8\\4\end{bmatrix}.$$

It is not the only one. Setting $x_1 = t$ and solving gives $\mathbf{x} = (t,\; 4-2t,\; t)$, so there are infinitely many ways to build $\mathbf{b}$ from these three columns. This happens because the columns are redundant: $\mathbf{A}_1 - 2\mathbf{A}_2 + \mathbf{A}_3 = \mathbf{0}$. Adding any multiple of this combination changes the weights but not the result.

### Problem-Solving Application

**Problem.** For which value of $k$ is $\mathbf{b} = (3, 2, k)$ a linear combination of $\mathbf{u} = (1, 0, 2)$ and $\mathbf{v} = (0, 1, -1)$?

**Strategy.** By the theorem, this asks when $LS(A,\mathbf{b})$ has a solution, where $A$ has columns $\mathbf{u}$ and $\mathbf{v}$.

**Solution.** We need $x_1\mathbf{u} + x_2\mathbf{v} = \mathbf{b}$. Comparing entries:

$$x_1 = 3, \qquad x_2 = 2, \qquad 2x_1 - x_2 = k.$$

The first two equations fix the weights, and the third then forces $k = 4$. If $k = 4$, the unique solution is $\mathbf{x} = (3, 2)$. For any other $k$, the system is inconsistent: no combination of $\mathbf{u}$ and $\mathbf{v}$ reaches $\mathbf{b}$.

**Takeaway.** To test whether a target vector can be built from given vectors, make those vectors the columns of $A$ and solve $LS(A,\mathbf{b})$. Any solution supplies the weights, and no solution means the target cannot be built.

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

## Vector Form Of Solutions

**Definition.** The **vector form** of the solution set of a consistent system $A\mathbf{x}=\mathbf{b}$ is

$$\mathbf{x} = \mathbf{p} + t_1\mathbf{v}_1 + \cdots + t_k\mathbf{v}_k, \qquad t_1,\dots,t_k \in \mathbb{R}.$$

Here $\mathbf{p}$ is one **particular solution**, the vectors $\mathbf{v}_i$ generate all solutions of the homogeneous system $A\mathbf{x}=\mathbf{0}$, and $k = n - \operatorname{rank}(A)$ is the number of free variables among the $n$ unknowns.

**Why it works.** Suppose $A\mathbf{p}=\mathbf{b}$. Then $\mathbf{x}$ solves the system exactly when $A(\mathbf{x}-\mathbf{p}) = \mathbf{b}-\mathbf{b} = \mathbf{0}$. So every solution is $\mathbf{p}$ plus a homogeneous solution. Geometrically, the solution set is a point, line, plane, or higher-dimensional flat, shifted from the origin by $\mathbf{p}$.

### Worked Example

Solve

$$\begin{aligned} x_1+2x_2\phantom{{}+x_3}-x_4 &= 3\\ x_3+4x_4 &= 2\\ x_1+2x_2+x_3+3x_4 &= 5 \end{aligned}$$

**Step 1: Row reduce.** Subtracting the first two equations from the third gives $0=0$, so the system is consistent with rank 2.

**Step 2: Solve for the pivot variables.** Let the free variables be $x_2=s$ and $x_4=t$. Then $x_1 = 3-2s+t$ and $x_3 = 2-4t$.

**Step 3: Separate constants, $s$-terms, and $t$-terms.**

$$\mathbf{x} = \begin{bmatrix}3\\0\\2\\0\end{bmatrix} + s\begin{bmatrix}-2\\1\\0\\0\end{bmatrix} + t\begin{bmatrix}1\\0\\-4\\1\end{bmatrix}$$

### Problem-Solving Application

**Problem.** Find a solution of this system with $x_1=0$ and $x_4=1$.

The vector form turns this into a question about parameters. Since $x_4=t$, we need $t=1$. The first component then gives $3-2s+1=0$, so $s=2$. Therefore

$$\mathbf{x} = (0,\,2,\,-2,\,1).$$

Check the third equation: $0+4-2+3=5$. ✓

**Strategy.** To impose extra conditions on solutions, substitute the vector form into those conditions and solve for the parameters. No solution for the parameters means no solution of the system meets the conditions.

**Common pitfalls.**
- The vectors $\mathbf{v}_i$ must satisfy $A\mathbf{v}_i=\mathbf{0}$, *not* $A\mathbf{v}_i=\mathbf{b}$. Testing this catches most arithmetic errors.
- The representation is not unique. Any solution can serve as $\mathbf{p}$, and the $\mathbf{v}_i$ can be replaced by any other basis for the homogeneous solutions.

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

## Spanning Set Of Null Space

The **null space** of an $m \times n$ matrix $A$ is $\operatorname{Nul} A = \{\mathbf{x} \in \mathbb{R}^n : A\mathbf{x} = \mathbf{0}\}$. It usually contains infinitely many vectors, but a finite **spanning set** describes all of them: vectors $\mathbf{v}_1, \dots, \mathbf{v}_k$ whose linear combinations are exactly $\operatorname{Nul} A$.

To find one, row reduce $A$ to reduced row echelon form, solve for the pivot variables in terms of the free variables, and write the solution in vector form. Each free variable contributes one vector.

**Theorem.** If $x_{f_1}, \dots, x_{f_k}$ are the free variables, let $\mathbf{v}_i$ be the solution obtained by setting $x_{f_i} = 1$ and all other free variables to $0$. Then $\operatorname{Nul} A = \operatorname{Span}\{\mathbf{v}_1, \dots, \mathbf{v}_k\}$.

**Proof.** Let $\mathbf{x} \in \operatorname{Nul} A$ and set $\mathbf{y} = \mathbf{x} - \sum_i x_{f_i}\mathbf{v}_i$. Then $A\mathbf{y} = \mathbf{0}$ and every free entry of $\mathbf{y}$ is $0$. Since the free variables determine the pivot variables, $\mathbf{y} = \mathbf{0}$. Hence $\mathbf{x}$ is a combination of the $\mathbf{v}_i$. Conversely, every such combination solves $A\mathbf{x} = \mathbf{0}$. $\blacksquare$

These vectors are also linearly independent, so they form a **basis**, and $\dim \operatorname{Nul} A = k$. If there are no free variables, $\operatorname{Nul} A = \{\mathbf{0}\}$.

### Worked Example

$$A = \begin{bmatrix} 1 & 2 & 0 & 3 \\ 2 & 4 & 1 & 4 \\ 3 & 6 & 1 & 7 \end{bmatrix} \sim \begin{bmatrix} 1 & 2 & 0 & 3 \\ 0 & 0 & 1 & -2 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

The pivot variables are $x_1, x_3$, and the free variables are $x_2, x_4$. The equations give $x_1 = -2x_2 - 3x_4$ and $x_3 = 2x_4$, so

$$\mathbf{x} = x_2 \begin{bmatrix} -2 \\ 1 \\ 0 \\ 0 \end{bmatrix} + x_4 \begin{bmatrix} -3 \\ 0 \\ 2 \\ 1 \end{bmatrix} = x_2\mathbf{v}_1 + x_4\mathbf{v}_2.$$

Therefore $\operatorname{Nul} A = \operatorname{Span}\{\mathbf{v}_1, \mathbf{v}_2\}$, a plane through the origin in $\mathbb{R}^4$.

### Problem-Solving Application

**Problem.** Find a vector in $\operatorname{Nul} A$ with $x_1 = 0$ and $x_3 = 4$.

**Solution.** Every candidate has the form $c_1\mathbf{v}_1 + c_2\mathbf{v}_2$, so the condition $A\mathbf{x} = \mathbf{0}$ is automatically satisfied. We only need to impose the two new requirements:

$$x_3 = 2c_2 = 4, \qquad x_1 = -2c_1 - 3c_2 = 0.$$

Thus $c_2 = 2$ and $c_1 = -3$, giving

$$\mathbf{x} = -3\mathbf{v}_1 + 2\mathbf{v}_2 = (0, -3, 4, 2).$$

**Check.** The first row of $A$ gives $0 - 6 + 0 + 6 = 0$, and the second gives $0 - 12 + 4 + 8 = 0$. The third row is the sum of the first two minus $(0,0,-1,0)\cdot\mathbf{x}$ adjustments already captured by row reduction; directly, $0 - 18 + 4 + 14 = 0$.

**Strategy.** When a problem asks for solutions of $A\mathbf{x} = \mathbf{0}$ with extra properties, find the spanning set first, then solve for the weights.

---

## Basis For Null Space

The **null space** of an $m \times n$ matrix $A$ is $\operatorname{Nul} A = \{\mathbf{x} \in \mathbb{R}^n : A\mathbf{x} = \mathbf{0}\}$. A **basis** for $\operatorname{Nul} A$ is a set of vectors that spans it and is linearly independent. Every solution can then be built from the basis vectors in exactly one way.

To find a basis, row reduce $A$, solve for the pivot variables in terms of the free variables, and write the solution in parametric vector form. The vectors multiplying the free variables form the basis.

**Theorem.** If $A\mathbf{x}=\mathbf{0}$ has free variables, the vectors $\mathbf{v}_1, \dots, \mathbf{v}_k$ obtained this way are a basis for $\operatorname{Nul} A$.

**Proof.** They span $\operatorname{Nul} A$ because every solution has the form $\mathbf{x} = c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k$, where the $c_i$ are the values of the free variables. For independence, note that $\mathbf{v}_i$ has a $1$ in the position of the $i$th free variable, while every other $\mathbf{v}_j$ has a $0$ there. So if $\mathbf{x} = \mathbf{0}$, reading that position gives $c_i = 0$ for each $i$. $\blacksquare$

It follows that $\dim(\operatorname{Nul} A)$ equals the number of free variables, $n - \operatorname{rank} A$. If there are no free variables, $\operatorname{Nul} A = \{\mathbf{0}\}$, whose basis is the empty set.

### Worked Example

$$A=\begin{bmatrix}1&2&0&3\\2&4&1&4\\3&6&1&7\end{bmatrix} \sim \begin{bmatrix}1&2&0&3\\0&0&1&-2\\0&0&0&0\end{bmatrix}$$

The pivot variables are $x_1, x_3$, and the free variables are $x_2=s$ and $x_4=t$. Then $x_1=-2s-3t$ and $x_3=2t$, so

$$\mathbf{x}= s\begin{bmatrix}-2\\1\\0\\0\end{bmatrix}+t\begin{bmatrix}-3\\0\\2\\1\end{bmatrix}.$$

These two vectors, $\mathbf{v}_1$ and $\mathbf{v}_2$, form a basis, and $\dim(\operatorname{Nul} A)=4-2=2$.

### Problem-Solving Application

**Problem.** Is $\mathbf{w}=(-7,2,2,1)$ in $\operatorname{Nul} A$? If so, find its coordinates relative to $\{\mathbf{v}_1,\mathbf{v}_2\}$.

**Solution.** If $\mathbf{w}=s\mathbf{v}_1+t\mathbf{v}_2$, the free positions (second and fourth) force $s=2$ and $t=1$. Now check the remaining entries:

- $x_1=-2(2)-3(1)=-7$ ✓
- $x_3=2(1)=2$ ✓

Therefore $\mathbf{w}\in\operatorname{Nul} A$, with coordinates $(2,1)$. No new system needed to be solved, because the basis stores each coordinate directly in a free-variable position.

**Watch out:** take basis vectors from the solutions of $A\mathbf{x}=\mathbf{0}$, not from the columns of $A$ or its reduced form. Columns are used to describe the *column space*, a different subspace.
```
