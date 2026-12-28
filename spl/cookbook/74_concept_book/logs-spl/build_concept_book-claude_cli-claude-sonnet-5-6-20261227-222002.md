# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2068 in / 1228 out
- **Latency:** 38246ms
- **Timestamp:** 2026-12-27 22:20:02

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

## Kernel And Preimage

Let $T: V \to W$ be a linear map. The **kernel** of $T$ is the set of inputs sent to zero:

$$\ker T = \{\mathbf{x} \in V : T(\mathbf{x}) = \mathbf{0}\}$$

The **preimage** of a vector $\mathbf{b} \in W$ is the set of all inputs sent to $\mathbf{b}$:

$$T^{-1}(\mathbf{b}) = \{\mathbf{x} \in V : T(\mathbf{x}) = \mathbf{b}\}$$

This notation does not require $T$ to be invertible. The preimage may be empty.

**Theorem.** If $T(\mathbf{x}_p) = \mathbf{b}$, then $T^{-1}(\mathbf{b}) = \{\mathbf{x}_p + \mathbf{k} : \mathbf{k} \in \ker T\}$.

**Proof.** If $\mathbf{k} \in \ker T$, then $T(\mathbf{x}_p + \mathbf{k}) = \mathbf{b} + \mathbf{0} = \mathbf{b}$. Conversely, if $T(\mathbf{x}) = \mathbf{b}$, then $T(\mathbf{x} - \mathbf{x}_p) = \mathbf{b} - \mathbf{b} = \mathbf{0}$, so $\mathbf{x} - \mathbf{x}_p \in \ker T$. $\blacksquare$

So one particular solution plus the kernel gives *every* solution. A nonempty preimage contains exactly one vector precisely when $\ker T = \{\mathbf{0}\}$.

### Worked Example

Find the preimage of $\mathbf{b} = (4, 11)$ under $T(\mathbf{x}) = A\mathbf{x}$, where

$$A = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & 3 \end{bmatrix}$$

Row reduce the augmented matrix:

$$\left[\begin{array}{ccc|c} 1 & 2 & 1 & 4 \\ 2 & 4 & 3 & 11 \end{array}\right] \to \left[\begin{array}{ccc|c} 1 & 2 & 0 & 1 \\ 0 & 0 & 1 & 3 \end{array}\right]$$

The free variable is $x_2 = t$. Setting $t = 0$ gives $\mathbf{x}_p = (1, 0, 3)$. Solving $A\mathbf{x} = \mathbf{0}$ gives $\ker T = \operatorname{span}\{(-2, 1, 0)\}$. Therefore

$$T^{-1}(\mathbf{b}) = \{(1, 0, 3) + t(-2, 1, 0) : t \in \mathbb{R}\}$$

Geometrically, this is a line parallel to the kernel, shifted away from the origin.

### Problem-Solving Application

**Problem:** Which solution above is closest to the origin?

The theorem reduces a search through $\mathbb{R}^3$ to a single parameter. Minimize

$$f(t) = \|(1-2t,\ t,\ 3)\|^2 = (1-2t)^2 + t^2 + 9$$

Setting $f'(t) = 10t - 4 = 0$ gives $t = \tfrac{2}{5}$, so the closest solution is $\mathbf{x}^* = (\tfrac15, \tfrac25, 3)$. As a check, $\mathbf{x}^* \cdot (-2, 1, 0) = 0$: the shortest solution is orthogonal to the kernel.

**Try it:** Let $D = d/dx$ act on polynomials. Find $D^{-1}(6x^2)$. One particular solution is $2x^3$, and $\ker D$ consists of the constants, so $D^{-1}(6x^2) = \{2x^3 + C : C \in \mathbb{R}\}$. The familiar "$+C$" from calculus is the kernel.
```
