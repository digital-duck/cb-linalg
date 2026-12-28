# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2084 in / 1207 out
- **Latency:** 35452ms
- **Timestamp:** 2026-12-27 23:01:15

## Output

```output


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

## Range Of Linear Transformation

Let $T: V \to W$ be a linear transformation. The **range** (or **image**) of $T$ is the set of all outputs it produces:

$$\operatorname{range}(T) = \{T(\mathbf{v}) : \mathbf{v} \in V\} \subseteq W$$

The range answers a practical question: for which targets $\mathbf{b}$ does $T(\mathbf{x}) = \mathbf{b}$ have a solution?

**Theorem.** $\operatorname{range}(T)$ is a subspace of $W$.

*Proof.* It contains $\mathbf{0}$, since $T(\mathbf{0}) = \mathbf{0}$. If $\mathbf{y}_1 = T(\mathbf{v}_1)$ and $\mathbf{y}_2 = T(\mathbf{v}_2)$, then for any scalars $c, d$, linearity gives $c\mathbf{y}_1 + d\mathbf{y}_2 = T(c\mathbf{v}_1 + d\mathbf{v}_2)$, which is also an output. $\blacksquare$

When $T(\mathbf{x}) = A\mathbf{x}$, the output $A\mathbf{x}$ is a linear combination of the columns of $A$, so the range is the **column space** of $A$. Its dimension is the **rank** of $T$.

### Worked Example

Find the range of $T: \mathbb{R}^3 \to \mathbb{R}^3$ given by

$$A = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 1 & 3 & 4 \end{bmatrix}$$

The third column is the sum of the first two, so it adds no new directions. The first two columns are not multiples of each other, so they form a basis:

$$\operatorname{range}(T) = \operatorname{span}\{(1,0,1),\ (2,1,3)\}$$

The range is a plane through the origin, and the rank is $2$. Both basis vectors satisfy $b_3 = b_1 + b_2$, so this is the equation of the plane.

### Problem-Solving Application

**Problem.** Can $T$ produce $(4,1,5)$? What about $(4,1,6)$? Is $T$ onto?

**Step 1: Test membership.** Since $5 = 4 + 1$, the vector $(4,1,5)$ is in the range. Since $6 \neq 4 + 1$, the vector $(4,1,6)$ is not, so no input can produce it.

**Step 2: Find the inputs.** For $(4,1,5)$, solve $x_1 + 2x_2 + 3x_3 = 4$ and $x_2 + x_3 = 1$. Setting $x_3 = t$ gives

$$\mathbf{x} = (2,1,0) + t(-1,-1,1)$$

**Step 3: Check onto.** $T$ is onto only if its range equals all of $W$. Here the rank is $2 < 3$, so $T$ is not onto.

**Step 4: Verify with Rank-Nullity.** For finite-dimensional $V$,

$$\dim(\operatorname{range} T) + \dim(\ker T) = \dim V$$

Step 2 shows that the kernel is the line spanned by $(-1,-1,1)$, and indeed $2 + 1 = 3$. One input direction is collapsed to zero, leaving only two independent output directions.

**Strategy:** row-reduce $A$, then take the columns of the *original* matrix corresponding to pivot positions. These form a basis for the range.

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

## Range Of Surjective Transformation

**Definition.** Let $T: V \to W$ be a linear transformation. Its **range** is the set of all outputs:

$$\operatorname{range}(T) = \{T(\mathbf{v}) : \mathbf{v} \in V\} \subseteq W$$

$T$ is **surjective** (onto) if every $\mathbf{w} \in W$ equals $T(\mathbf{v})$ for at least one $\mathbf{v} \in V$.

**Theorem.** $T$ is surjective if and only if $\operatorname{range}(T) = W$. If $W$ is finite-dimensional, this is equivalent to $\operatorname{rank}(T) = \dim W$.

**Proof.** The inclusion $\operatorname{range}(T) \subseteq W$ always holds. Surjectivity says exactly that $W \subseteq \operatorname{range}(T)$, so it is equivalent to equality. For the second claim, $\operatorname{range}(T)$ is a subspace of $W$, and a subspace of a finite-dimensional space equals the whole space precisely when their dimensions match. $\blacksquare$

**Worked example.** Define $T: \mathbb{R}^3 \to \mathbb{R}^2$ by $T(\mathbf{x}) = A\mathbf{x}$, where

$$A = \begin{pmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \end{pmatrix}$$

The range is the column space of $A$. There is a pivot in each of the two rows, so $\operatorname{rank}(A) = 2 = \dim \mathbb{R}^2$. Hence $\operatorname{range}(T) = \mathbb{R}^2$, and $T$ is surjective.

We can also solve $A\mathbf{x} = (a, b)^T$ explicitly. Setting $x_3 = 0$ gives $x_2 = b$ and $x_1 = a - 2b$. Every target is therefore reached.

**Problem-solving application.** For which values of $k$ is $S(\mathbf{x}) = B\mathbf{x}$ surjective onto $\mathbb{R}^2$, where

$$B = \begin{pmatrix} 1 & 2 & -1 \\ 3 & 6 & k \end{pmatrix}?$$

Subtracting three times row 1 from row 2 gives

$$\begin{pmatrix} 1 & 2 & -1 \\ 0 & 0 & k+3 \end{pmatrix}$$

- If $k \neq -3$, there are two pivots, so $\operatorname{range}(S) = \mathbb{R}^2$ and $S$ is surjective.
- If $k = -3$, the rank is $1$. The range is the line $\operatorname{span}\{(1, 3)^T\}$, so $S$ is not surjective. For instance, $(0, 1)^T$ is never an output.

**A quick dimension test.** By the Rank–Nullity Theorem, for finite-dimensional $V$,

$$\dim V = \operatorname{rank}(T) + \dim \ker(T)$$

so $\operatorname{rank}(T) \le \dim V$. If $\dim V < \dim W$, then $T$ **cannot** be surjective. For example, no linear map $\mathbb{R}^2 \to \mathbb{R}^3$ covers all of $\mathbb{R}^3$. The converse fails: $\dim V \ge \dim W$ permits surjectivity but does not guarantee it, as the case $k = -3$ shows.
```
