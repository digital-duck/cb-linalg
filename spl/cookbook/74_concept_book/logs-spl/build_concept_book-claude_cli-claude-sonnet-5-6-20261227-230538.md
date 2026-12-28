# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3099 in / 1797 out
- **Latency:** 48767ms
- **Timestamp:** 2026-12-27 23:05:38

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

## Kernel Of Linear Transformation

**Definition.** Let $T: V \to W$ be a linear transformation between vector spaces. The **kernel** (or null space) of $T$ is

$$\ker(T) = \{\mathbf{v} \in V : T(\mathbf{v}) = \mathbf{0}_W\}.$$

It is the set of inputs that $T$ sends to zero. It lives in the **domain** $V$, not the codomain.

**Theorem.** $\ker(T)$ is a subspace of $V$.

*Proof.* Linearity gives $T(\mathbf{0}_V) = \mathbf{0}_W$, so $\mathbf{0}_V \in \ker(T)$. If $\mathbf{u}, \mathbf{v} \in \ker(T)$ and $c$ is a scalar, then $T(c\mathbf{u} + \mathbf{v}) = cT(\mathbf{u}) + T(\mathbf{v}) = \mathbf{0}_W$, so $c\mathbf{u} + \mathbf{v} \in \ker(T)$. $\blacksquare$

Two facts make the kernel useful:

- $T$ is one-to-one exactly when $\ker(T) = \{\mathbf{0}_V\}$, because $T(\mathbf{u}) = T(\mathbf{v})$ means $\mathbf{u} - \mathbf{v} \in \ker(T)$.
- **Rank–nullity:** if $V$ is finite-dimensional, $\dim V = \dim \ker(T) + \dim \operatorname{range}(T)$.

**Worked example.** Find the kernel of $T: \mathbb{R}^3 \to \mathbb{R}^2$, $T(\mathbf{x}) = A\mathbf{x}$, where

$$A = \begin{pmatrix} 1 & 2 & -1 \\ 2 & 4 & 1 \end{pmatrix}.$$

Solve $A\mathbf{x} = \mathbf{0}$. Subtracting twice row 1 from row 2 gives $(0, 0, 3)$, so $x_3 = 0$. Row 1 then gives $x_1 = -2x_2$. With $x_2 = t$ free,

$$\ker(T) = \operatorname{span}\{(-2, 1, 0)\}.$$

This is a line through the origin. The nullity is 1, so the rank is $3 - 1 = 2$, and $T$ covers all of $\mathbb{R}^2$ but is not one-to-one.

**Problem-solving application.** Let $D: P_2 \to P_2$ be differentiation on polynomials of degree at most 2. Find all solutions of $D(p) = 2x + 3$.

1. **Find the kernel.** $D(p) = 0$ exactly when $p$ is constant, so $\ker(D) = \operatorname{span}\{1\}$.
2. **Find one particular solution.** $p_0 = x^2 + 3x$ works.
3. **Combine.** Every solution is $p = x^2 + 3x + C$.

This method works for any linear equation $T(\mathbf{v}) = \mathbf{b}$. If $\mathbf{v}_p$ is one solution, the full solution set is

$$\{\mathbf{v}_p + \mathbf{k} : \mathbf{k} \in \ker(T)\},$$

since $T(\mathbf{v}) = \mathbf{b}$ if and only if $T(\mathbf{v} - \mathbf{v}_p) = \mathbf{0}$. The familiar "$+C$" from calculus is a kernel. The same structure appears in linear differential equations and underdetermined linear systems: the kernel measures precisely how much freedom remains after one solution is found.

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

## Nullity Of Linear Transformation

Let $T: V \to W$ be a linear transformation. Its **kernel** is the set of inputs that $T$ sends to zero:

$$\ker T = \{\mathbf{v} \in V : T(\mathbf{v}) = \mathbf{0}_W\}$$

The kernel is a subspace of $V$, and its dimension is the **nullity** of $T$:

$$\operatorname{nullity}(T) = \dim(\ker T)$$

Nullity counts the independent directions that $T$ collapses to zero. It is $0$ exactly when $T$ is one-to-one.

**Rank–Nullity Theorem.** If $V$ is finite-dimensional, then

$$\operatorname{rank}(T) + \operatorname{nullity}(T) = \dim V,$$

where $\operatorname{rank}(T) = \dim(\operatorname{im} T)$.

*Proof.* Take a basis $\mathbf{u}_1,\dots,\mathbf{u}_k$ of $\ker T$ and extend it to a basis of $V$ by adding $\mathbf{v}_1,\dots,\mathbf{v}_r$. Since $T(\mathbf{u}_i)=\mathbf{0}$, the vectors $T(\mathbf{v}_j)$ span the image. If $\sum c_j T(\mathbf{v}_j)=\mathbf{0}$, then $\sum c_j\mathbf{v}_j \in \ker T$, so it is a combination of the $\mathbf{u}_i$. Independence of the full basis forces every $c_j=0$. Hence $\operatorname{rank}(T)=r$ and $\dim V = k+r$. $\blacksquare$

### Worked Example

Let $T:\mathbb{R}^4\to\mathbb{R}^3$ be $T(\mathbf{x})=A\mathbf{x}$, where

$$A=\begin{bmatrix}1&2&0&1\\0&0&1&1\\1&2&1&2\end{bmatrix} \;\longrightarrow\; \begin{bmatrix}1&2&0&1\\0&0&1&1\\0&0&0&0\end{bmatrix}$$

There are two pivots, so the rank is $2$. The free variables are $x_2=s$ and $x_4=t$, giving $x_1=-2s-t$ and $x_3=-t$:

$$\mathbf{x}=s(-2,1,0,0)+t(-1,0,-1,1)$$

These two vectors form a basis for $\ker T$, so the nullity is $2$. Check: $2+2=4$.

### Problem-Solving Application

**Problem.** Let $P_3$ be the polynomials of degree at most $3$. How many independent polynomials in $P_3$ have both value and slope zero at $x=1$?

**Solution.** Define $T:P_3\to\mathbb{R}^2$ by $T(p)=(p(1),p'(1))$; we need its nullity. Since $T(1)=(1,0)$ and $T(x-1)=(0,1)$, $T$ is onto and has rank $2$. Therefore

$$\operatorname{nullity}(T)=\dim P_3-2=4-2=2.$$

The polynomials $(x-1)^2$ and $(x-1)^3$ lie in the kernel and are independent, so they form a basis.

**Strategy.** Find whichever of rank or nullity is easier, then subtract from the dimension of the **domain**, not the codomain.

**Try it.** Can a linear map $T:\mathbb{R}^5\to\mathbb{R}^3$ be one-to-one? Since $\operatorname{rank}(T)\le 3$, its nullity is at least $2$, so it cannot.

---

## Rank Of Linear Transformation

**Definition.** Let $T: V \to W$ be a linear transformation between vector spaces. The **range** (or image) of $T$ is

$$\operatorname{range}(T) = \{T(\mathbf{v}) : \mathbf{v} \in V\},$$

a subspace of $W$. The **rank** of $T$ is its dimension:

$$\operatorname{rank}(T) = \dim(\operatorname{range}(T)).$$

Rank counts the independent output directions that survive the transformation.

**Rank–Nullity Theorem.** If $V$ is finite-dimensional, then $\operatorname{rank}(T) + \operatorname{nullity}(T) = \dim V$, where $\operatorname{nullity}(T) = \dim(\ker T)$.

*Proof.* Take a basis $\mathbf{u}_1,\dots,\mathbf{u}_k$ of $\ker T$ and extend it to a basis of $V$ by adding $\mathbf{v}_1,\dots,\mathbf{v}_r$. Since each $T(\mathbf{u}_i)=\mathbf{0}$, the vectors $T(\mathbf{v}_j)$ span the range. They are also independent: if $\sum c_j T(\mathbf{v}_j)=\mathbf{0}$, then $\sum c_j\mathbf{v}_j \in \ker T$. It is therefore a combination of the $\mathbf{u}_i$, and independence of the full basis forces every $c_j=0$. So $\operatorname{rank}(T)=r=\dim V-k$. $\blacksquare$

**Worked example.** Define $T:\mathbb{R}^3\to\mathbb{R}^3$ by $T(\mathbf{x})=A\mathbf{x}$, where

$$A=\begin{pmatrix}1&2&3\\2&4&6\\1&0&1\end{pmatrix}.$$

The range is the column space of $A$. Row reduction gives

$$A \sim \begin{pmatrix}1&0&1\\0&1&1\\0&0&0\end{pmatrix}.$$

There are two pivots, so $\operatorname{rank}(T)=2$. The pivot columns of the **original** matrix, $(1,2,1)^T$ and $(2,4,0)^T$, form a basis for the range, which is a plane in $\mathbb{R}^3$. The nullity is $3-2=1$, with $\ker T=\operatorname{span}\{(-1,-1,1)^T\}$.

**Problem-solving application.** Rank answers questions about injectivity and surjectivity, often without any matrix.

*Problem:* Let $D:P_3\to P_3$ be differentiation, $D(p)=p'$, on polynomials of degree at most 3. Find its rank. Is $D(p)=x^3$ solvable in $P_3$?

*Solution:* The kernel consists of the constants, so the nullity is $1$. Since $\dim P_3=4$, the rank is $4-1=3$. The range is $P_2$, which does not contain $x^3$, so there is no solution in $P_3$.

**Strategy.** For $T:V\to W$ with finite dimensions:

- $\operatorname{rank}(T)\le\min(\dim V,\dim W)$.
- $T$ is surjective exactly when $\operatorname{rank}(T)=\dim W$.
- $T$ is injective exactly when $\operatorname{rank}(T)=\dim V$.

**Try it:** Can a linear map $T:\mathbb{R}^5\to\mathbb{R}^3$ be injective? Since $\operatorname{rank}(T)\le 3$, the nullity is at least $2$, so it cannot.

---

## Rank Plus Nullity Is Domain Dimension

Let $T: V \to W$ be a linear transformation with $V$ finite-dimensional. The **kernel** $\ker T = \{v \in V : T(v) = 0\}$ collects the inputs that $T$ sends to zero, and its dimension is the **nullity**. The **image** $\operatorname{im} T = \{T(v) : v \in V\}$ collects the outputs, and its dimension is the **rank**.

**Rank–Nullity Theorem.**
$$\operatorname{rank}(T) + \operatorname{nullity}(T) = \dim V$$

**Proof.** Take a basis $u_1,\dots,u_k$ of $\ker T$ and extend it to a basis $u_1,\dots,u_k,v_1,\dots,v_r$ of $V$. It suffices to show that $T(v_1),\dots,T(v_r)$ is a basis of $\operatorname{im} T$.

- **Spanning:** For $x = \sum a_i u_i + \sum b_j v_j$, linearity and $T(u_i)=0$ give $T(x) = \sum b_j T(v_j)$.
- **Independence:** If $\sum c_j T(v_j) = 0$, then $\sum c_j v_j \in \ker T$, so $\sum c_j v_j = \sum d_i u_i$. Independence of the basis of $V$ forces every $c_j = 0$.

Hence $\dim V = k + r$. $\blacksquare$

Intuitively, each input dimension is either collapsed to zero or survives in the output.

### Worked example

Let $T(x) = Ax$, where

$$A=\begin{pmatrix}1&2&0&1\\0&0&1&1\\1&2&1&2\end{pmatrix} \;\longrightarrow\; \begin{pmatrix}1&2&0&1\\0&0&1&1\\0&0&0&0\end{pmatrix}$$

There are two pivot columns, so the rank is $2$. The domain is $\mathbb{R}^4$, so the nullity must be $4-2=2$. To confirm, set $x_2=s$ and $x_4=t$:

$$x = s(-2,1,0,0) + t(-1,0,-1,1)$$

Note that the sum is $4$ (the number of columns), not $3$ (the number of rows).

### Problem-solving application

**Problem.** Let $P_3$ be the polynomials of degree at most $3$, and define $T:P_3\to\mathbb{R}^2$ by $T(p)=(p(0),p(1))$. Find a basis for all $p$ that vanish at both $0$ and $1$.

**Strategy.** Use the theorem to learn how many basis vectors you need before looking for them.

1. $\dim P_3 = 4$.
2. $T$ is surjective, since $p(x)=a+(b-a)x$ maps to $(a,b)$. So the rank is $2$.
3. The nullity is therefore $4-2=2$.

We need only two independent polynomials in the kernel. The choices $x(x-1)$ and $x^2(x-1)$ both vanish at $0$ and $1$, and their different degrees make them independent. They therefore form a basis.

**Quick test for impossibility.** A linear map $\mathbb{R}^5\to\mathbb{R}^3$ has rank at most $3$, so its nullity is at least $2$. It can never be one-to-one.
```
