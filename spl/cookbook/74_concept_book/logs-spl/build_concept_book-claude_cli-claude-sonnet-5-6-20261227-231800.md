# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 11018ms
- **Timestamp:** 2026-12-27 23:18:00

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

## Injective Linear Transformation

**Definition.** A linear transformation $T: V \to W$ is **injective** (one-to-one) if equal outputs can only come from equal inputs:

$$T(\mathbf{u}) = T(\mathbf{v}) \implies \mathbf{u} = \mathbf{v}.$$

Linearity gives a much easier test. The **kernel** of $T$ is $\ker T = \{\mathbf{v} \in V : T(\mathbf{v}) = \mathbf{0}\}$.

**Theorem.** $T$ is injective if and only if $\ker T = \{\mathbf{0}\}$.

**Proof.** ($\Rightarrow$) Linearity gives $T(\mathbf{0}) = \mathbf{0}$. If $T(\mathbf{v}) = \mathbf{0} = T(\mathbf{0})$, injectivity forces $\mathbf{v} = \mathbf{0}$.
($\Leftarrow$) If $T(\mathbf{u}) = T(\mathbf{v})$, then $T(\mathbf{u} - \mathbf{v}) = \mathbf{0}$. So $\mathbf{u} - \mathbf{v} \in \ker T = \{\mathbf{0}\}$, giving $\mathbf{u} = \mathbf{v}$. $\blacksquare$

For a matrix map $T(\mathbf{x}) = A\mathbf{x}$ with $A$ of size $m \times n$, injectivity means $A\mathbf{x} = \mathbf{0}$ has only the trivial solution. Equivalently, the columns of $A$ are linearly independent, or $\operatorname{rank}(A) = n$ (a pivot in every column).

**Worked example.** Is $T: \mathbb{R}^2 \to \mathbb{R}^3$, $T(x, y) = (x + y,\; x - y,\; 2x)$, injective?

Set $T(x,y) = \mathbf{0}$:

$$x + y = 0, \quad x - y = 0, \quad 2x = 0.$$

The third equation gives $x = 0$, and then the first gives $y = 0$. The kernel is $\{\mathbf{0}\}$, so $T$ **is injective**. Its outputs fill only a plane in $\mathbb{R}^3$, so injectivity does not require reaching every vector in the codomain.

**Problem-solving application.** A sensor system converts three unknown signals $\mathbf{x}$ into readings $A\mathbf{x}$, where

$$A = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 1 & 1 & k \end{pmatrix}.$$

For which $k$ can every signal be uniquely recovered from its readings?

Unique recovery is exactly injectivity. Subtract rows 1 and 2 from row 3:

$$\begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & k-2 \end{pmatrix}.$$

There are three pivots precisely when $k \neq 2$, so those values work.

When $k = 2$, solving $A\mathbf{x} = \mathbf{0}$ gives $\mathbf{x} = t(-1, -1, 1)$. Signals differing by any such vector produce identical readings. For instance, $(1,1,0)$ and $(0,0,1)$ both yield $(1,1,2)$.

**Quick dimension check.** By rank–nullity, $\dim V = \dim(\ker T) + \operatorname{rank} T$. An injective map has $\dim(\ker T) = 0$, so for finite-dimensional spaces $\dim V = \operatorname{rank} T \le \dim W$. Therefore no linear map $\mathbb{R}^3 \to \mathbb{R}^2$ can be injective: you can rule it out without any row reduction. The converse fails, since having $\dim V \le \dim W$ does not guarantee injectivity (the zero map is a counterexample when $V \neq \{\mathbf{0}\}$).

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

## Composition Of Injective Transformations

A transformation $T$ is **injective** (one-to-one) if $T(\mathbf{u}) = T(\mathbf{v})$ implies $\mathbf{u} = \mathbf{v}$: distinct inputs never collide. For a linear transformation, this is equivalent to $\ker T = \{\mathbf{0}\}$. Composing transformations chains them together, and chaining collision-free steps cannot create a collision.

**Theorem.** Let $S: U \to V$ and $T: V \to W$ be injective linear transformations. Then $T \circ S: U \to W$ is injective.

**Proof.** Suppose $\mathbf{u} \in \ker(T \circ S)$, so $T(S(\mathbf{u})) = \mathbf{0}$. Since $T$ is injective, $S(\mathbf{u}) = \mathbf{0}$. Since $S$ is injective, $\mathbf{u} = \mathbf{0}$. Hence $\ker(T \circ S) = \{\mathbf{0}\}$. $\blacksquare$

In matrix terms, if the columns of $B$ are linearly independent and the columns of $A$ are linearly independent, then so are the columns of $AB$ (when the product is defined).

### Worked Example

Let $S(x,y) = (x,\, y,\, x+y)$ and $T(a,b,c) = (a+b,\, b+c,\, a+c)$.

- $S$ is injective because its first two outputs recover $x$ and $y$.
- $T$ is injective because its standard matrix has determinant $2 \neq 0$.

The theorem guarantees that $T \circ S$ is injective. To confirm this directly, compute

$$(T \circ S)(x,y) = (x+y,\; x+2y,\; 2x+y).$$

Setting the first two components to zero gives $x+y=0$ and $x+2y=0$, so $x=y=0$.

### Problem-Solving Application

**Problem.** Keep $S$, but let $T_k(a,b,c) = (a+b,\, b+c,\, a+kc)$. For which $k$ is $T_k \circ S$ injective?

**Tempting approach.** $\det T_k = k+1$, so $T_k$ is injective exactly when $k \neq -1$. The theorem then settles every $k \neq -1$. It says nothing about $k=-1$, because its hypothesis fails.

**Finish the job.** The composition is

$$(T_k \circ S)(x,y) = (x+y,\; x+2y,\; (1+k)x + ky).$$

The first two components already force $x=y=0$, so $T_k \circ S$ is injective for **every** $k$.

**Why?** At $k=-1$, $\ker T_{-1}$ is spanned by $(1,-1,1)$. This vector is not in the range of $S$, whose vectors satisfy $c = a+b$. The collapsed direction is never fed into $T_{-1}$.

**Takeaway.** The theorem gives a sufficient condition, not a necessary one. The exact test is that $T \circ S$ is injective if and only if $S$ is injective and

$$\operatorname{range}(S) \cap \ker(T) = \{\mathbf{0}\}.$$

So if $T \circ S$ is injective, $S$ must be injective, but $T$ need not be.
```
