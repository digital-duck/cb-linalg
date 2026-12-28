# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1687 in / 1257 out
- **Latency:** 42172ms
- **Timestamp:** 2026-12-27 23:11:13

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

## Pre Image

Let $T: V \to W$ be a linear transformation and let $\mathbf{v}$ be a vector in the codomain $W$. The **pre-image** of $\mathbf{v}$ is the set of all domain vectors that $T$ sends to $\mathbf{v}$:

$$T^{-1}(\{\mathbf{v}\}) = \{\mathbf{x} \in V : T(\mathbf{x}) = \mathbf{v}\}$$

The notation $T^{-1}$ here does **not** assume that $T$ is invertible. A pre-image is a set, which may be empty, contain one vector, or (over the real numbers) contain infinitely many.

**Structure theorem.** If $T(\mathbf{x}_p) = \mathbf{v}$ for some particular vector $\mathbf{x}_p$, then

$$T^{-1}(\{\mathbf{v}\}) = \{\mathbf{x}_p + \mathbf{k} : \mathbf{k} \in \ker T\}$$

where the kernel, $\ker T$, is the pre-image of $\mathbf{0}$.

*Proof.* By linearity, $T(\mathbf{x}) = \mathbf{v}$ exactly when $T(\mathbf{x} - \mathbf{x}_p) = \mathbf{v} - \mathbf{v} = \mathbf{0}$, that is, when $\mathbf{x} - \mathbf{x}_p \in \ker T$. $\blacksquare$

### Worked example

Let $T(\mathbf{x}) = A\mathbf{x}$ and find the pre-image of $\mathbf{v}$, where

$$A = \begin{bmatrix} 1 & 2 & -1 \\ 2 & 4 & 0 \end{bmatrix}, \qquad \mathbf{v} = \begin{bmatrix} 3 \\ 8 \end{bmatrix}$$

We solve $A\mathbf{x} = \mathbf{v}$:

$$x + 2y - z = 3, \qquad 2x + 4y = 8$$

The second equation gives $x + 2y = 4$, so the first gives $z = 1$. Setting $y = t$:

$$T^{-1}(\{\mathbf{v}\}) = \left\{ \begin{bmatrix} 4 \\ 0 \\ 1 \end{bmatrix} + t \begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix} : t \in \mathbb{R} \right\}$$

Geometrically, this is a line in $\mathbb{R}^3$ parallel to the kernel. It does not pass through the origin, so it is not a subspace.

### Problem-solving application

**Problem.** Let $S(x, y) = (x + 2y,\; 2x + 4y)$. For which $c$ does $(3, c)$ have a nonempty pre-image? For that $c$, which input in the pre-image is closest to the origin?

**Existence.** Every output of $S$ has a second component equal to twice its first. Therefore the pre-image is empty unless $c = 6$.

**Describe all solutions.** When $c = 6$, we need $x + 2y = 3$, so $(x, y) = (3 - 2t,\; t)$.

**Optimize.** Minimize the squared distance:

$$d(t) = (3 - 2t)^2 + t^2 = 5t^2 - 12t + 9$$

Setting $d'(t) = 10t - 12 = 0$ gives $t = \tfrac{6}{5}$, so the closest input is $\left(\tfrac{3}{5}, \tfrac{6}{5}\right)$.

**Check.** This vector is perpendicular to the kernel direction $(-2, 1)$, as a shortest vector to a line should be.

**Strategy:** first test whether any solution exists, then find one particular solution and add the kernel.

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

## Linear Transformations And Systems Of Equations

**Definition.** Let $A$ be an $m \times n$ real matrix and $T:\mathbb{R}^n \to \mathbb{R}^m$ the linear transformation $T(\mathbf{x}) = A\mathbf{x}$. The solution set of the system $LS(A,\mathbf{b})$ is the **pre-image** of $\mathbf{b}$:

$$T^{-1}(\mathbf{b}) = \{\mathbf{x} \in \mathbb{R}^n : T(\mathbf{x}) = \mathbf{b}\}.$$

Here $T^{-1}$ denotes a set, so $T$ need not be invertible. Two subspaces control this set: the **range** $\mathcal{R}(T)$, all outputs of $T$, and the **kernel** $\mathcal{K}(T)$, all inputs sent to $\mathbf{0}$.

**Theorem.** The system is consistent exactly when $\mathbf{b} \in \mathcal{R}(T)$. If $\mathbf{x}_p$ is any one solution, then

$$T^{-1}(\mathbf{b}) = \mathbf{x}_p + \mathcal{K}(T) = \{\mathbf{x}_p + \mathbf{k} : \mathbf{k} \in \mathcal{K}(T)\}.$$

**Proof.** The first claim is the definition of range. For the second, linearity gives $T(\mathbf{x}_p + \mathbf{k}) = \mathbf{b} + \mathbf{0} = \mathbf{b}$. Conversely, if $T(\mathbf{x}) = \mathbf{b}$, then $T(\mathbf{x} - \mathbf{x}_p) = \mathbf{0}$, so $\mathbf{x} - \mathbf{x}_p \in \mathcal{K}(T)$. $\blacksquare$

So a consistent system has a unique solution when $\mathcal{K}(T) = \{\mathbf{0}\}$, and infinitely many otherwise.

**Worked example.** Solve $A\mathbf{x} = \mathbf{b}$ where

$$A = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & 3 \end{bmatrix}, \quad \mathbf{b} = \begin{bmatrix} 4 \\ 11 \end{bmatrix}.$$

Subtracting twice row 1 from row 2 gives $x_3 = 3$, and then $x_1 = 1 - 2x_2$. Setting the free variable $x_2 = t$:

$$\mathbf{x} = \begin{bmatrix} 1 \\ 0 \\ 3 \end{bmatrix} + t\begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix}, \quad t \in \mathbb{R}.$$

The first vector is $\mathbf{x}_p$; the second spans $\mathcal{K}(T)$. Geometrically, the pre-image is a line that misses the origin, parallel to the kernel.

**Problem-solving application.** For which $\mathbf{b}$ is $B\mathbf{x} = \mathbf{b}$ consistent, and how many solutions are there, if

$$B = \begin{bmatrix} 1 & 2 \\ 2 & 4 \\ 0 & 1 \end{bmatrix}?$$

*Range:* $B\mathbf{x} = (x_1 + 2x_2,\; 2x_1 + 4x_2,\; x_2)$. The second output is always twice the first, while the first and third can be chosen freely. Hence the system is consistent exactly when $b_2 = 2b_1$.

*Kernel:* $B\mathbf{x} = \mathbf{0}$ forces $x_2 = 0$, then $x_1 = 0$. So every consistent system has exactly one solution.

The rank-nullity theorem checks this: $\dim \mathcal{K}(T) + \dim \mathcal{R}(T) = 0 + 2 = n$. Note that $T$ is injective but not surjective: uniqueness is guaranteed, existence is not.

---

## Payoff

A system of linear equations and a linear transformation are the same object seen from two sides. Writing the system as $A\mathbf{x}=\mathbf{b}$, where $T(\mathbf{x})=A\mathbf{x}$ maps $\mathbb{R}^n$ to $\mathbb{R}^m$, turns "solve these equations" into "which inputs does $T$ send to $\mathbf{b}$?" This is the natural endpoint because vectors, matrices, span, and independence all meet in that one question.

**Theorem.** If $A\mathbf{x}_p=\mathbf{b}$, then the full solution set is $\mathbf{x}_p+\ker A$.

**Proof.** By linearity, $A\mathbf{x}=\mathbf{b}$ exactly when $A(\mathbf{x}-\mathbf{x}_p)=\mathbf{0}$, which means $\mathbf{x}-\mathbf{x}_p\in\ker A$. $\blacksquare$

So a solution *exists* when $\mathbf{b}$ lies in the image of $T$, and it is *unique* when $\ker A=\{\mathbf{0}\}$. The rank-nullity theorem, $\operatorname{rank}A+\dim\ker A=n$, counts the free directions.

**Worked example.** Solve

$$x+y+2z=5,\quad y+z=2,\quad x+2y+3z=7.$$

The third equation is the sum of the first two, so it adds no information. Setting $z=t$ gives

$$(x,y,z)=(3,2,0)+t(-1,-1,1).$$

The rank is 2 and the kernel is a line: $2+1=3$.

**Where this leads.** The same framework drives problems that look unrelated:

- **Computer graphics:** Matrices rotate, scale, and project models. Recovering an original point means solving $A\mathbf{x}=\mathbf{b}$, and a projection's nontrivial kernel explains why depth is lost.
- **Electrical circuits:** Kirchhoff's laws and Ohm's law give linear equations for the unknown currents in a resistor network.
- **Data fitting:** Noisy data usually put $\mathbf{b}$ outside the image of $A$. Least squares finds the closest reachable output by solving $A^{\mathsf T}A\hat{\mathbf{x}}=A^{\mathsf T}\mathbf{b}$.
- **Network ranking:** PageRank seeks a steady state $P\mathbf{r}=\mathbf{r}$, which means finding a nonzero vector in $\ker(P-I)$ whose entries sum to 1.

**Your turn: explore data fitting.** Try to fit a line $y=c+mx$ through $(0,1)$, $(1,2)$, and $(2,4)$. Write the three equations as $A\mathbf{x}=\mathbf{b}$ and show that no exact solution exists. Then solve the normal equations for $c$ and $m$, compute the error vector $\mathbf{b}-A\hat{\mathbf{x}}$, and check that it is orthogonal to both columns of $A$. Why should the closest point have that property? Answering that question takes you from solving equations to the geometry of projection, the foundation of regression.
```
