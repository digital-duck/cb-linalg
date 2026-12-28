# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 11404ms
- **Timestamp:** 2026-12-27 23:18:25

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

## Surjective Linear Transformation

A linear transformation $T: V \to W$ is **surjective** (or **onto**) if for every $\mathbf{w} \in W$ there is at least one $\mathbf{v} \in V$ with $T(\mathbf{v}) = \mathbf{w}$. Equivalently, $\operatorname{range}(T) = W$.

**Theorem.** Let $T: \mathbb{R}^n \to \mathbb{R}^m$ be given by $T(\mathbf{x}) = A\mathbf{x}$. The following are equivalent:

1. $T$ is surjective.
2. The columns of $A$ span $\mathbb{R}^m$.
3. $A$ has a pivot in every row, so $\operatorname{rank}(A) = m$.

**Proof.** Since $A\mathbf{x}$ is a linear combination of the columns of $A$, the range of $T$ is the column space of $A$. This gives (1) ⇔ (2). The dimension of the column space is $\operatorname{rank}(A)$, and an $m$-dimensional subspace of $\mathbb{R}^m$ is all of $\mathbb{R}^m$. This gives (2) ⇔ (3). $\blacksquare$

Because $\operatorname{rank}(A) \le n$, surjectivity requires $n \ge m$. A linear map cannot cover a space of larger dimension than its domain. However, $n \ge m$ alone does not guarantee surjectivity.

### Worked Example

Is $T(\mathbf{x}) = A\mathbf{x}$ surjective, where

$$A = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & 3 \end{bmatrix}?$$

Replacing row 2 with $R_2 - 2R_1$ gives

$$\begin{bmatrix} 1 & 2 & 1 \\ 0 & 0 & 1 \end{bmatrix}.$$

Both rows have a pivot, so $T$ is surjective.

To see this concretely, solve $A\mathbf{x} = (b_1, b_2)$. Setting the free variable $x_2 = 0$ gives $x_3 = b_2 - 2b_1$ and $x_1 = 3b_1 - b_2$. Every target therefore has a preimage. It has infinitely many, since $x_2$ could take any value.

### Problem-Solving Application

**Problem.** For which values of $k$ is the transformation with the following matrix onto $\mathbb{R}^3$?

$$B = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 1 \\ 1 & 1 & k \end{bmatrix}$$

**Solution.** Apply $R_3 - R_1 - R_2$, which changes the third row to $(0, 0, k-3)$. A third pivot exists exactly when $k \neq 3$, so $T$ is surjective if and only if $k \neq 3$.

**Find a missed output.** When $k = 3$, row 3 of $B$ equals row 1 plus row 2. Every output $(b_1, b_2, b_3)$ must therefore satisfy $b_3 = b_1 + b_2$. The vector $(0, 0, 1)$ violates this condition, so no input maps to it. The range is only a plane in $\mathbb{R}^3$.

**Strategy.** To test surjectivity, row reduce and count pivot rows. To exhibit an unreachable vector, find the constraint that a zero row imposes on $\mathbf{b}$, then choose a vector that breaks it.

---

## Composition Of Surjective Transformations

A linear transformation $T: U \to V$ is **surjective** (onto) if every $\mathbf{v} \in V$ equals $T(\mathbf{u})$ for at least one $\mathbf{u} \in U$. The **composition** of $T$ with $S: V \to W$ is the map $S \circ T: U \to W$ given by $(S \circ T)(\mathbf{u}) = S(T(\mathbf{u}))$.

**Theorem.** If $T: U \to V$ and $S: V \to W$ are surjective linear transformations, then $S \circ T$ is a surjective linear transformation.

**Proof.** A composition of linear maps is linear, so only surjectivity needs checking. Take any $\mathbf{w} \in W$. Since $S$ is surjective, there is a $\mathbf{v} \in V$ with $S(\mathbf{v}) = \mathbf{w}$. Since $T$ is surjective, there is a $\mathbf{u} \in U$ with $T(\mathbf{u}) = \mathbf{v}$. Therefore $(S \circ T)(\mathbf{u}) = S(\mathbf{v}) = \mathbf{w}$. $\blacksquare$

The proof works **backward**: start at the target, pull it back through $S$, then pull that result back through $T$.

### Worked Example

Let $T: \mathbb{R}^3 \to \mathbb{R}^2$ and $S: \mathbb{R}^2 \to \mathbb{R}$ be

$$T(x,y,z) = (x+z,\; y-z), \qquad S(a,b) = a+2b.$$

Then $(S \circ T)(x,y,z) = x + 2y - z$. To find an input that produces an arbitrary $c \in \mathbb{R}$, work backward:

1. Solve $S(a,b) = c$. One choice is $(a,b) = (c,0)$.
2. Solve $T(x,y,z) = (c,0)$. One choice is $(x,y,z) = (c,0,0)$.

Check: $(S \circ T)(c,0,0) = c$. Since $c$ was arbitrary, $S \circ T$ is surjective.

### Problem-Solving Application

**Problem 1.** Let $A$ be a $3 \times 4$ matrix of rank $3$ and $B$ a $2 \times 3$ matrix of rank $2$. Does $BA\mathbf{x} = \mathbf{w}$ have a solution for every $\mathbf{w} \in \mathbb{R}^2$?

**Solution.** A matrix map is surjective exactly when its rank equals its number of rows. Thus $\mathbf{x} \mapsto A\mathbf{x}$ and $\mathbf{y} \mapsto B\mathbf{y}$ are both surjective. By the theorem, so is $\mathbf{x} \mapsto BA\mathbf{x}$. A solution always exists, and $\operatorname{rank}(BA) = 2$, without computing any entries.

**Problem 2.** If $S \circ T$ is surjective, must both $S$ and $T$ be surjective?

**Solution.** $S$ must be: every $\mathbf{w}$ can be written as $S(T(\mathbf{u}))$, so it is an output of $S$. However, $T$ need not be. Define $T: \mathbb{R} \to \mathbb{R}^2$ by $T(t) = (t,0)$ and $S: \mathbb{R}^2 \to \mathbb{R}$ by $S(a,b) = a$. Then $(S \circ T)(t) = t$ is surjective, but $T$ misses $(0,1)$. The converse of the theorem is therefore false.
```
