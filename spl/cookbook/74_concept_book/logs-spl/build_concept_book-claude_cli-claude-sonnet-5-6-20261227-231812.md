# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 13071ms
- **Timestamp:** 2026-12-27 23:18:12

## Output

```output


---

## Matrix

**Definition.** A *matrix* is a rectangular array of numbers arranged in $m$ rows and $n$ columns. We say it has size $m \times n$. The entry in row $i$, column $j$ is written $a_{ij}$:

$$A = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix}$$

A linear system of $m$ equations in $n$ unknowns has a **coefficient matrix** $A$ ($m \times n$) and a constant vector $\mathbf{b}$ ($m \times 1$). Joining them gives the **augmented matrix** $[A \mid \mathbf{b}]$, of size $m \times (n+1)$.

Three **elementary row operations** preserve the solution set: swapping two rows, multiplying a row by a nonzero number, and adding a multiple of one row to another. Each is reversible, so no solutions are gained or lost.

**Worked example.** Solve

$$\begin{aligned} x + 2y &= 8 \\ 3x - y &= 3 \end{aligned}$$

Encode the system, then eliminate $x$ from row 2 using $R_2 \to R_2 - 3R_1$:

$$\left[\begin{array}{cc|c} 1 & 2 & 8 \\ 3 & -1 & 3 \end{array}\right] \to \left[\begin{array}{cc|c} 1 & 2 & 8 \\ 0 & -7 & -21 \end{array}\right]$$

Row 2 says $-7y = -21$, so $y = 3$. Row 1 then gives $x = 8 - 2(3) = 2$. Check in the second equation: $3(2) - 3 = 3$. ✓

```mermaid
flowchart LR
    A["Linear system"] --> B["Augmented matrix"]
    B --> C["Row operations"]
    C --> D["Triangular form"]
    D --> E["Back-substitution"]
    E --> F["Solution"]
```
*Solving a linear system with a matrix (here, one with a unique solution).*

**Problem-solving application.** A theater sells adult tickets for \$12 and student tickets for \$8. It sells 200 tickets for \$2,000. How many of each were sold?

Let $a$ and $s$ be the numbers of adult and student tickets. One equation counts tickets and the other counts dollars:

$$\left[\begin{array}{cc|c} 1 & 1 & 200 \\ 12 & 8 & 2000 \end{array}\right] \xrightarrow{R_2 - 12R_1} \left[\begin{array}{cc|c} 1 & 1 & 200 \\ 0 & -4 & -400 \end{array}\right]$$

Thus $s = 100$ and $a = 100$.

**Reading the outcome.** Elimination also reveals when there is no unique answer. A row $[0 \;\cdots\; 0 \mid c]$ with $c \neq 0$ claims $0 = c$, so the system has **no solution**. If no such row appears but there are fewer pivots (leading nonzero entries) than unknowns, there are **infinitely many solutions**.

**Try it:** For what value of $k$ does the system $x + 2y = 4$, $3x + 6y = k$ have solutions? Apply $R_2 - 3R_1$ and interpret the last row. (Answer: $k = 12$, giving infinitely many.)

---

## Function

**Definition.** A **function** $f$ from a set $A$ (the **domain**) to a set $B$ (the **codomain**), written $f: A \to B$, is a rule that assigns to *each* $x \in A$ *exactly one* element $f(x) \in B$. The **range** (or image) is the set of outputs actually produced:

$$\text{range}(f) = \{\, f(x) : x \in A \,\} \subseteq B.$$

Many textbooks use "range" for the output set in general, but separating it from the codomain helps when a function does not reach every element of $B$.

Two requirements must hold:

1. **Existence:** every input has an output.
2. **Uniqueness:** no input has two different outputs.

Different inputs *may* share an output. For $f(x) = x^2$, both $2$ and $-2$ map to $4$. On a graph, uniqueness becomes the **vertical line test**: a curve is the graph of $y$ as a function of $x$ only if no vertical line meets it more than once.

**Worked example.** Find the domain and range of $f(x) = \sqrt{9 - x^2}$ over the real numbers.

*Domain.* The square root requires a nonnegative argument:

$$9 - x^2 \ge 0 \iff x^2 \le 9 \iff -3 \le x \le 3.$$

*Range.* On this interval, $9 - x^2$ takes every value from $0$ (at $x = \pm 3$) to $9$ (at $x = 0$). Taking square roots gives $0 \le f(x) \le 3$.

So the domain is $[-3, 3]$ and the range is $[0, 3]$. The graph is the upper half of the circle $x^2 + y^2 = 9$. The full circle fails the vertical line test, since $x = 0$ gives both $y = 3$ and $y = -3$.

**Problem-solving application.** A rectangle has perimeter $20$ m. Express its area as a function of its width $x$, and find the largest possible area.

*Build the function.* The length is $10 - x$, so

$$A(x) = x(10 - x).$$

*Restrict the domain.* Both sides must have positive length, so $0 < x < 10$. The formula alone accepts any real number, but the physical situation does not.

*Analyze the output.* Completing the square gives

$$A(x) = 25 - (x - 5)^2.$$

Since $(x-5)^2 \ge 0$, we have $A(x) \le 25$, with equality exactly when $x = 5$. The maximum area is $25\ \text{m}^2$, achieved by a square, and the range of $A$ is $(0, 25]$.

**Strategy.** When modeling with functions, identify the input, write the rule, state the domain, and only then determine which outputs are possible.

---

## Matrix Vector Product

Let $A$ be an $m \times n$ matrix with columns $\mathbf{a}_1, \dots, \mathbf{a}_n \in \mathbb{R}^m$, and let $\mathbf{u} \in \mathbb{R}^n$. The **matrix vector product** $A\mathbf{u}$ is the linear combination of the columns of $A$, using the entries of $\mathbf{u}$ as scalars:

$$A\mathbf{u} = u_1\mathbf{a}_1 + u_2\mathbf{a}_2 + \cdots + u_n\mathbf{a}_n$$

The number of entries in $\mathbf{u}$ must equal the number of columns of $A$. The result lies in $\mathbb{R}^m$. Entry by entry, $(A\mathbf{u})_i = \sum_{j=1}^{n} a_{ij}u_j$, which is the dot product of row $i$ with $\mathbf{u}$. Computing all $m$ entries this way takes $O(mn)$ arithmetic operations.

### Worked Example

$$A = \begin{bmatrix} 2 & 1 \\ 0 & 3 \\ -1 & 4 \end{bmatrix}, \quad \mathbf{u} = \begin{bmatrix} 3 \\ -2 \end{bmatrix}$$

Weight the columns and add:

$$A\mathbf{u} = 3\begin{bmatrix} 2 \\ 0 \\ -1 \end{bmatrix} + (-2)\begin{bmatrix} 1 \\ 3 \\ 4 \end{bmatrix} = \begin{bmatrix} 4 \\ -6 \\ -11 \end{bmatrix}$$

As a check, the first row gives $2(3) + 1(-2) = 4$.

### A Key Property: Linearity

For vectors $\mathbf{u}, \mathbf{v} \in \mathbb{R}^n$ and scalars $c, d$:

$$A(c\mathbf{u} + d\mathbf{v}) = cA\mathbf{u} + dA\mathbf{v}$$

**Proof.** By definition, the left side is $\sum_j (cu_j + dv_j)\mathbf{a}_j$. Splitting the sum gives $c\sum_j u_j\mathbf{a}_j + d\sum_j v_j\mathbf{a}_j$, which is the right side. $\blacksquare$

### Problem-Solving Application

The column view turns the question "Does $A\mathbf{x} = \mathbf{b}$ have a solution?" into "Can $\mathbf{b}$ be built from the columns of $A$?"

**Problem.** Can $\mathbf{b} = (2, 3, 4)$ be written as $A\mathbf{x}$, where the columns of $A$ are $(1,0,1)$ and $(0,1,1)$?

**Solution.** We need

$$x_1\begin{bmatrix}1\\0\\1\end{bmatrix} + x_2\begin{bmatrix}0\\1\\1\end{bmatrix} = \begin{bmatrix}2\\3\\4\end{bmatrix}$$

The first two entries force $x_1 = 2$ and $x_2 = 3$. The third entry then equals $2 + 3 = 5$, not $4$. Therefore no solution exists: $\mathbf{b}$ is outside the **span** of the columns.

If the target were $(2,3,5)$ instead, then $\mathbf{x} = (2,3)$ would solve it. In general, $A\mathbf{x} = \mathbf{b}$ is solvable exactly when $\mathbf{b}$ is in the span of the columns of $A$.

**Try it.** If $A\mathbf{u} = (1, 4)$ and $A\mathbf{v} = (2, -1)$, find $A(3\mathbf{u} - \mathbf{v})$ without knowing $A$. Linearity gives $3(1,4) - (2,-1) = (1, 13)$.

---

## Vector Space

A **vector space** over a field $F$ (such as $\mathbb{R}$ or $\mathbb{C}$) is a set $V$ with vector addition and scalar multiplication satisfying the following for all $u,v,w\in V$ and $a,b\in F$:

| Addition | Scalar multiplication |
|---|---|
| 1. $u+v\in V$ | 6. $av\in V$ |
| 2. $u+v=v+u$ | 7. $a(u+v)=au+av$ |
| 3. $(u+v)+w=u+(v+w)$ | 8. $(a+b)v=av+bv$ |
| 4. Some $\mathbf{0}\in V$ gives $v+\mathbf{0}=v$ | 9. $a(bv)=(ab)v$ |
| 5. Each $v$ has $-v$ with $v+(-v)=\mathbf{0}$ | 10. $1v=v$ |

"Vectors" need not be arrows: polynomials, matrices, and functions can all qualify. Anything proved from these axioms holds in every such space. For example, $0v=(0+0)v=0v+0v$, and adding $-(0v)$ to both sides gives $0v=\mathbf{0}$.

**Subspace test.** A subset $W\subseteq V$ is itself a vector space under the same operations if $\mathbf{0}\in W$ and $au+bv\in W$ whenever $u,v\in W$ and $a,b\in F$. Most axioms are inherited from $V$, so you need not check all ten.

### Worked Example

Is $W=\{z\in\mathbb{C}^3 : z_1+iz_2-z_3=0\}$ a vector space over $\mathbb{C}$?

1. **Zero:** $(0,0,0)$ satisfies the equation.
2. **Closure:** Let $u,v\in W$. For $au+bv$,
$$(au_1+bv_1)+i(au_2+bv_2)-(au_3+bv_3)$$
$$=a(u_1+iu_2-u_3)+b(v_1+iv_2-v_3)=0.$$

So $W$ is a subspace. If the right side of the defining equation were $1$ instead of $0$, the zero vector would be excluded, and the test would fail immediately.

### Problem-Solving Application

Unfamiliar operations require care. On $V=\mathbb{R}$, define
$$x\oplus y=x+y+1,\qquad c\odot x=cx+c-1.$$

**Find the zero vector.** Solve $x\oplus e=x$: $x+e+1=x$, so $e=-1$. The "zero vector" is the number $-1$.

**Find inverses.** Solve $x\oplus y=-1$: $y=-x-2$.

**Test a distributive law.**
$$c\odot(x\oplus y)=cx+cy+2c-1,$$
$$(c\odot x)\oplus(c\odot y)=cx+cy+2c-1.\ \checkmark$$

The remaining axioms also hold, so this is a vector space. The hidden pattern is that relabeling each $x$ as $x+1$ turns these operations into ordinary addition and multiplication.

**Strategy:** To *disprove* that something is a vector space, find one counterexample to one axiom. To *prove* it, verify all ten for arbitrary elements, or use the subspace test inside a known space.

---

## Linear Transformation

**Definition.** Let $V$ and $W$ be vector spaces over the same field (here $\mathbb{R}$). A function $T: V \to W$ is a **linear transformation** if, for all $\mathbf{u}, \mathbf{v} \in V$ and every scalar $c$:

1. $T(\mathbf{u}+\mathbf{v}) = T(\mathbf{u}) + T(\mathbf{v})$ (additivity)
2. $T(c\mathbf{u}) = c\,T(\mathbf{u})$ (homogeneity)

Setting $c=0$ shows that $T(\mathbf{0}) = \mathbf{0}$. So any map that moves the origin, such as a translation, is not linear.

**Key theorem.** If $\{\mathbf{e}_1,\dots,\mathbf{e}_n\}$ is the standard basis of $\mathbb{R}^n$ and $T:\mathbb{R}^n\to\mathbb{R}^m$ is linear, then $T(\mathbf{x}) = A\mathbf{x}$, where

$$A = \begin{bmatrix} T(\mathbf{e}_1) & \cdots & T(\mathbf{e}_n)\end{bmatrix}.$$

*Proof.* Write $\mathbf{x} = \sum_i x_i\mathbf{e}_i$. By linearity, $T(\mathbf{x}) = \sum_i x_i\,T(\mathbf{e}_i)$, which is exactly $A\mathbf{x}$. $\blacksquare$

In short, knowing what $T$ does to a basis tells you what it does to every vector.

**Worked example.** Find the matrix that rotates the plane counterclockwise by $90^\circ$, then apply it to $(3,2)$.

The rotation sends $\mathbf{e}_1=(1,0)$ to $(0,1)$ and $\mathbf{e}_2=(0,1)$ to $(-1,0)$. These images form the columns:

$$A=\begin{bmatrix}0&-1\\1&0\end{bmatrix},\qquad A\begin{bmatrix}3\\2\end{bmatrix}=\begin{bmatrix}-2\\3\end{bmatrix}.$$

As a check, $(3,2)\cdot(-2,3)=0$, so the output is perpendicular to the input, and both have length $\sqrt{13}$.

**Problem-solving application.** A linear map $T:\mathbb{R}^2\to\mathbb{R}^2$ satisfies $T(1,1)=(3,1)$ and $T(1,-1)=(1,5)$. Find $T(4,2)$.

*Strategy:* express the target in terms of the known inputs. Solve $(4,2)=a(1,1)+b(1,-1)$:

$$a+b=4,\quad a-b=2 \;\Rightarrow\; a=3,\ b=1.$$

Then apply linearity:

$$T(4,2)=3(3,1)+1(1,5)=(10,8).$$

No formula for $T$ was needed.

**Try it.** Is $D(p)=p'$, differentiation on polynomials, linear? What about $S(x)=x+1$ on $\mathbb{R}$?

*Answers:* $D$ is linear, because $(p+q)' = p'+q'$ and $(cp)'=cp'$. $S$ is not, because $S(0)=1\neq 0$. Although its graph is a straight line, $S$ is *affine* rather than linear.

---

## Identity Linear Transformation

The identity linear transformation on a vector space $V$ is the map $I: V \to V$ defined by
$$I(\mathbf{v}) = \mathbf{v} \quad \text{for every } \mathbf{v} \in V.$$
It sends each vector to itself, changing nothing. Despite its simplicity, $I$ is a genuine linear transformation: it satisfies additivity, $I(\mathbf{u}+\mathbf{v}) = \mathbf{u}+\mathbf{v} = I(\mathbf{u})+I(\mathbf{v})$, and homogeneity, $I(c\mathbf{v}) = c\mathbf{v} = cI(\mathbf{v})$, for any scalar $c$. In any finite-dimensional vector space with a chosen basis, the matrix representing $I$ is the identity matrix $I_n$ — the $n \times n$ array with $1$'s on the diagonal and $0$'s elsewhere.

**Worked example.** Let $V = \mathbb{R}^3$ with the standard basis, and let $\mathbf{v} = (2, -5, 7)$. Applying the identity transformation gives $I(\mathbf{v}) = (2, -5, 7)$. In matrix form,
$$
I_3 \mathbf{v} =
\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}
\begin{pmatrix} 2 \\ -5 \\ 7 \end{pmatrix}
=
\begin{pmatrix} 2 \\ -5 \\ 7 \end{pmatrix}.
$$
Each row of $I_3$ selects exactly one coordinate of $\mathbf{v}$ and leaves it unchanged, which is why the product reproduces $\mathbf{v}$ exactly.

**Why it matters for problem-solving.** The identity transformation is the multiplicative identity for composition: for any linear transformation $T: V \to V$, $T \circ I = I \circ T = T$. This makes $I$ the reference point for defining an *inverse* transformation: $T^{-1}$ exists precisely when $T \circ T^{-1} = T^{-1} \circ T = I$. Concretely, if you are solving a matrix equation $A\mathbf{x} = \mathbf{b}$, finding $A^{-1}$ and checking $A^{-1}A = I$ confirms your inverse is correct — a direct application appears whenever you verify a computed inverse matrix, solve a linear system via $\mathbf{x} = A^{-1}\mathbf{b}$, or prove that a transformation is invertible (bijective) by exhibiting a two-sided inverse that composes to $I$. Recognizing $I$ also simplifies eigenvalue problems: every nonzero vector is an eigenvector of $I$ with eigenvalue $1$, since $I\mathbf{v} = 1 \cdot \mathbf{v}$, a fact used when analyzing transformations like $A - \lambda I$ in the characteristic equation $\det(A - \lambda I) = 0$.

---

## Linear Transformation Composition

**Definition.** Let $T:\mathbb{R}^n \to \mathbb{R}^m$ and $S:\mathbb{R}^m \to \mathbb{R}^p$ be linear transformations. Their **composition** $S \circ T:\mathbb{R}^n \to \mathbb{R}^p$ applies $T$ first and then $S$:

$$(S \circ T)(\mathbf{x}) = S(T(\mathbf{x}))$$

The output space of $T$ must match the input space of $S$.

**Theorem.** $S \circ T$ is linear, and if $T(\mathbf{x}) = A\mathbf{x}$ and $S(\mathbf{y}) = B\mathbf{y}$, its matrix is $BA$.

**Proof.** For any vectors $\mathbf{u}, \mathbf{v}$ and scalars $c, d$, using the linearity of $T$ and then of $S$:

$$S(T(c\mathbf{u}+d\mathbf{v})) = S(cT(\mathbf{u})+dT(\mathbf{v})) = cS(T(\mathbf{u}))+dS(T(\mathbf{v}))$$

So the composition is linear. Moreover, $S(T(\mathbf{x})) = B(A\mathbf{x}) = (BA)\mathbf{x}$. $\blacksquare$

Read $BA$ from **right to left**: the matrix nearest $\mathbf{x}$ acts first.

### Worked Example

In the plane, let $T$ rotate vectors $90^\circ$ counterclockwise and $S$ reflect them across the $x$-axis:

$$A=\begin{bmatrix}0&-1\\1&0\end{bmatrix},\qquad B=\begin{bmatrix}1&0\\0&-1\end{bmatrix}$$

Rotating and then reflecting gives

$$BA=\begin{bmatrix}0&-1\\-1&0\end{bmatrix}$$

which is reflection across the line $y=-x$. Check with $\mathbf{x}=(2,1)$: rotation gives $(-1,2)$, and reflection gives $(-1,-2)$, matching $BA\mathbf{x}$.

Reversing the order gives

$$AB=\begin{bmatrix}0&1\\1&0\end{bmatrix}$$

which is reflection across $y=x$. Composition is generally **not commutative**.

### Problem-Solving Application

**Problem.** A graphics program shears each point using $H$, then stretches it horizontally using $D$:

$$H=\begin{bmatrix}1&2\\0&1\end{bmatrix},\qquad D=\begin{bmatrix}3&0\\0&1\end{bmatrix}$$

A point lands at $(12,1)$. Where did it start?

**Plan.** Undo the operations in reverse order, since $(DH)^{-1}=H^{-1}D^{-1}$.

1. Undo the stretch by dividing the $x$-coordinate by $3$: $(12,1)\mapsto(4,1)$.
2. Undo the shear $(x,y)\mapsto(x+2y,\,y)$ by subtracting $2y$ from $x$: $(4,1)\mapsto(2,1)$.

**Verify.** The single combined matrix is

$$DH=\begin{bmatrix}3&6\\0&1\end{bmatrix}$$

and $DH\,(2,1)^T=(12,1)^T$, as required.

**Why combine?** For a million points, computing $DH$ once and applying it to each point takes about half the arithmetic of applying $H$ and $D$ separately.

**Your turn.** Find the matrix for stretching *first* and then shearing. Which points, if any, end up in the same place under both orders?

---

## Invertible Linear Transformation

A linear transformation $T: V \to W$ is **invertible** if there is a transformation $S: W \to V$ such that

$$S \circ T = I_V \quad \text{and} \quad T \circ S = I_W,$$

where $I_V$ and $I_W$ are identity maps. We call $S$ the **inverse** of $T$ and write it $T^{-1}$. Informally, $T^{-1}$ undoes $T$ without losing any information.

**Theorem.** $T$ is invertible exactly when it is one-to-one and onto, and its inverse is then automatically linear.

*Proof.* A function has a two-sided inverse exactly when it is one-to-one and onto. For linearity, take $w_1, w_2 \in W$ and a scalar $c$, and let $v_i = T^{-1}(w_i)$. Since $T$ is linear, $T(cv_1 + v_2) = cw_1 + w_2$. Applying $T^{-1}$ to both sides gives $T^{-1}(cw_1 + w_2) = cv_1 + v_2 = cT^{-1}(w_1) + T^{-1}(w_2)$. $\blacksquare$

If $T(\mathbf{x}) = A\mathbf{x}$ maps $\mathbb{R}^n \to \mathbb{R}^n$, then $T$ is invertible exactly when $\det A \neq 0$, and $T^{-1}(\mathbf{y}) = A^{-1}\mathbf{y}$.

### Worked Example

Let $T(x, y) = (2x + y,\; 5x + 3y)$. Its matrix is

$$A = \begin{pmatrix} 2 & 1 \\ 5 & 3 \end{pmatrix}, \qquad \det A = (2)(3) - (1)(5) = 1 \neq 0.$$

So $T$ is invertible, with

$$A^{-1} = \begin{pmatrix} 3 & -1 \\ -5 & 2 \end{pmatrix}, \qquad T^{-1}(a, b) = (3a - b,\; -5a + 2b).$$

To check, note that $T(1, 2) = (4, 11)$ and $T^{-1}(4, 11) = (1, 2)$.

### Problem-Solving Application

**Problem.** Find a polynomial $p$ of degree at most 2 satisfying $p + p' = x^2$.

**Strategy.** Define $T(p) = p + p'$ on the space $P_2$ of such polynomials. This map is linear, and we want $T^{-1}(x^2)$.

Write $T = I + D$, where $D$ is differentiation. On $P_2$, three derivatives give zero, so $D^3 = 0$. Therefore

$$(I + D)(I - D + D^2) = I + D^3 = I,$$

and the product in the reverse order also equals $I$. Hence $T$ is invertible, with $T^{-1}(q) = q - q' + q''$.

**Solve.** Setting $q = x^2$ gives

$$p = x^2 - 2x + 2.$$

**Check.** $p + p' = (x^2 - 2x + 2) + (2x - 2) = x^2$.

Because $T$ is invertible, this solution is the *only* one in $P_2$. The same inverse also solves $p + p' = q$ for every other $q \in P_2$, with no new system of equations required.

---

## Composition Of Invertible Transformations

**Definition.** A linear transformation $T: V \to W$ is **invertible** if there is a map $T^{-1}: W \to V$ with $T^{-1}T = I_V$ and $TT^{-1} = I_W$. If $T: U \to V$ and $S: V \to W$ are invertible linear transformations, their composition $ST: U \to W$, meaning "apply $T$, then $S$," is also invertible.

**Theorem.** $(ST)^{-1} = T^{-1}S^{-1}$.

**Proof.** We check both orders, using associativity:

$$(T^{-1}S^{-1})(ST) = T^{-1}(S^{-1}S)T = T^{-1}I_V T = I_U$$

$$(ST)(T^{-1}S^{-1}) = S(TT^{-1})S^{-1} = S I_V S^{-1} = I_W \qquad \blacksquare$$

The order reverses because you undo the most recent step first: if you put on socks and then shoes, you remove the shoes before the socks.

**Worked example.** In $\mathbb{R}^2$, let $T$ rotate by $90^\circ$ counterclockwise and then let $S$ stretch the $x$-coordinate by a factor of $2$:

$$T = \begin{pmatrix}0 & -1\\ 1 & 0\end{pmatrix},\quad S = \begin{pmatrix}2 & 0\\ 0 & 1\end{pmatrix},\quad ST = \begin{pmatrix}0 & -2\\ 1 & 0\end{pmatrix}$$

To invert, first un-stretch, then rotate clockwise:

$$T^{-1}S^{-1} = \begin{pmatrix}0 & 1\\ -1 & 0\end{pmatrix}\begin{pmatrix}\tfrac12 & 0\\ 0 & 1\end{pmatrix} = \begin{pmatrix}0 & 1\\ -\tfrac12 & 0\end{pmatrix}$$

Multiplying this by $ST$ gives $I$. The other order, $S^{-1}T^{-1} = \begin{pmatrix}0 & \tfrac12\\ -1 & 0\end{pmatrix}$, is **not** the inverse.

**Problem-solving application.** A graphics program transforms each point by a shear $A = \begin{pmatrix}1 & 3\\ 0 & 1\end{pmatrix}$ and then a uniform scaling $B = 4I$. A point ends up at $\mathbf{y} = (20, 8)$. Where did it start?

We have $\mathbf{y} = BA\mathbf{x}$, so $\mathbf{x} = A^{-1}B^{-1}\mathbf{y}$. Undo one step at a time, with no need to form $BA$:

1. Undo the scaling: $B^{-1}\mathbf{y} = (5, 2)$.
2. Undo the shear: $A^{-1} = \begin{pmatrix}1 & -3\\ 0 & 1\end{pmatrix}$, so $\mathbf{x} = (5 - 3\cdot 2,\; 2) = (-1, 2)$.

Check: shearing $(-1,2)$ gives $(5,2)$, and scaling gives $(20,8)$.

By induction, the rule extends to any chain of invertible maps:

$$(T_1T_2\cdots T_k)^{-1} = T_k^{-1}\cdots T_2^{-1}T_1^{-1}$$
```
