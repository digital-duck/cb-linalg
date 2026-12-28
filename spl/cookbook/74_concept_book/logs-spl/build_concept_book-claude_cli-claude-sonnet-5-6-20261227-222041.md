# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2082 in / 1310 out
- **Latency:** 33772ms
- **Timestamp:** 2026-12-27 22:20:41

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

## Kernel Of Injective Transformation

Let $T: V \to W$ be a linear transformation. Its **kernel** is the set of inputs sent to zero:

$$\ker T = \{\mathbf{v} \in V : T(\mathbf{v}) = \mathbf{0}_W\}.$$

$T$ is **injective** (one-to-one) if $T(\mathbf{u}) = T(\mathbf{v})$ implies $\mathbf{u} = \mathbf{v}$.

**Theorem.** $T$ is injective if and only if $\ker T = \{\mathbf{0}_V\}$.

**Proof.** ($\Rightarrow$) Suppose $T$ is injective and $\mathbf{v} \in \ker T$. Linearity gives $T(\mathbf{0}_V) = \mathbf{0}_W$, so $T(\mathbf{v}) = T(\mathbf{0}_V)$. Injectivity then forces $\mathbf{v} = \mathbf{0}_V$.

($\Leftarrow$) Suppose the kernel is trivial and $T(\mathbf{u}) = T(\mathbf{v})$. By linearity, $T(\mathbf{u} - \mathbf{v}) = \mathbf{0}_W$, so $\mathbf{u} - \mathbf{v} \in \ker T$. Hence $\mathbf{u} - \mathbf{v} = \mathbf{0}_V$, and $\mathbf{u} = \mathbf{v}$. $\blacksquare$

The power of this result is that instead of comparing every pair of inputs, you only need to solve one homogeneous equation, $T(\mathbf{v}) = \mathbf{0}$.

### Worked example

Is $T: \mathbb{R}^2 \to \mathbb{R}^3$, defined by $T(x, y) = (x+y,\; x-y,\; 2x)$, injective?

Set the output equal to zero:

$$x + y = 0, \qquad x - y = 0, \qquad 2x = 0.$$

The third equation gives $x = 0$, and the first then gives $y = 0$. So $\ker T = \{(0,0)\}$, and $T$ is injective.

By contrast, $S(x,y) = (x+y,\; 2x+2y)$ satisfies $S(1,-1) = (0,0)$. Its kernel is nontrivial, so $S$ is not injective. For instance, $S(2,0) = S(1,1)$.

### Problem-solving application

**Problem.** Show that for any values $a, b, c$, exactly one polynomial $p$ of degree at most 2 satisfies $p(0)=a$, $p(1)=b$, and $p(2)=c$.

**Strategy.** Define $E: P_2 \to \mathbb{R}^3$ by $E(p) = (p(0), p(1), p(2))$. This map is linear. "At most one solution" means $E$ is injective, and "at least one solution" means $E$ is surjective.

**Solution.** If $p \in \ker E$, then $p$ has three distinct roots. A nonzero polynomial of degree at most 2 has at most two roots, so $p = 0$. Therefore $E$ is injective.

The rank–nullity theorem now gives

$$\dim(\operatorname{im} E) = \dim P_2 - \dim(\ker E) = 3 - 0 = 3.$$

So the image is all of $\mathbb{R}^3$, and $E$ is also surjective. The interpolating polynomial therefore exists and is unique, and we proved this without solving for its coefficients.

**Takeaway.** To prove uniqueness in a linear problem, show that the zero output can only come from the zero input. When domain and codomain have the same finite dimension, this also proves existence.
```
