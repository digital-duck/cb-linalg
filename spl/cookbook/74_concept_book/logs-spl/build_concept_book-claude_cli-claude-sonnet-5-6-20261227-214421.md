# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3141 in / 1887 out
- **Latency:** 56267ms
- **Timestamp:** 2026-12-27 21:44:21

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

## Particular Plus Homogeneous

Consider a linear system $A\mathbf{x} = \mathbf{b}$. Its **associated homogeneous system** is $A\mathbf{x} = \mathbf{0}$. A **particular solution** $\mathbf{x}_p$ is any one vector satisfying $A\mathbf{x}_p = \mathbf{b}$.

**Theorem.** If $A\mathbf{x}_p = \mathbf{b}$, then the solutions of $A\mathbf{x} = \mathbf{b}$ are exactly the vectors $\mathbf{x} = \mathbf{x}_p + \mathbf{x}_h$, where $A\mathbf{x}_h = \mathbf{0}$.

**Proof.** We need both directions.

- *Every such sum is a solution:* $A(\mathbf{x}_p + \mathbf{x}_h) = \mathbf{b} + \mathbf{0} = \mathbf{b}$.
- *Every solution is such a sum:* if $A\mathbf{x} = \mathbf{b}$, set $\mathbf{x}_h = \mathbf{x} - \mathbf{x}_p$. Then $A\mathbf{x}_h = \mathbf{b} - \mathbf{b} = \mathbf{0}$, and $\mathbf{x} = \mathbf{x}_p + \mathbf{x}_h$. $\qquad\blacksquare$

Geometrically, the solution set is the homogeneous solution set (a point, line, plane, or higher-dimensional subspace through the origin) shifted by $\mathbf{x}_p$.

### Worked Example

Solve

$$x + 2y - z = 4, \qquad 2x + 4y + z = 11.$$

Adding the equations gives $3x + 6y = 15$, so $x = 5 - 2y$. The first equation then gives $z = 1$. With $y = t$ as the free variable,

$$\begin{bmatrix} x \\ y \\ z \end{bmatrix} = \underbrace{\begin{bmatrix} 5 \\ 0 \\ 1 \end{bmatrix}}_{\mathbf{x}_p} + \underbrace{t\begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix}}_{\mathbf{x}_h}.$$

Check the two pieces separately: $\mathbf{x}_p$ produces the right-hand sides $(4, 11)$, while $(-2, 1, 0)$ produces $(0, 0)$.

The particular solution is not unique. Choosing $t = 1$ gives $(3, 1, 1)$, which could serve as $\mathbf{x}_p$ and would describe the same line.

### Problem-Solving Application

**Problem.** An unknown system $A\mathbf{x} = \mathbf{b}$ has solutions $\mathbf{u} = (1, 2, 0)$ and $\mathbf{v} = (3, 1, 1)$. Find a solution with $z = 4$.

**Strategy.** The difference of two solutions solves the homogeneous system:

$$A(\mathbf{v} - \mathbf{u}) = \mathbf{b} - \mathbf{b} = \mathbf{0}.$$

So $\mathbf{d} = \mathbf{v} - \mathbf{u} = (2, -1, 1)$ is a homogeneous solution, and every $\mathbf{u} + t\mathbf{d}$ solves the original system. Setting the third component equal to $4$ gives $t = 4$:

$$\mathbf{x} = (1, 2, 0) + 4(2, -1, 1) = (9, -2, 4).$$

**Interpret carefully.** We have found a line of solutions, but there may be more. The homogeneous solution set could have dimension greater than one. Also, do not simply add $\mathbf{u} + \mathbf{v}$: since $A(\mathbf{u} + \mathbf{v}) = 2\mathbf{b}$, that sum solves the original system only when $\mathbf{b} = \mathbf{0}$.
```
