# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1053 in / 597 out
- **Latency:** 26860ms
- **Timestamp:** 2026-12-27 23:04:01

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

## Invertible Transformations Are Injective And Surjective

A linear transformation $T: V \to W$ is **invertible** if there is a map $S: W \to V$ with $S \circ T = I_V$ and $T \circ S = I_W$. We call $S$ the inverse and write it $T^{-1}$.

Two other properties describe how $T$ pairs inputs with outputs:

- **Injective:** $T(u) = T(v)$ implies $u = v$. For linear maps, this is equivalent to $\ker T = \{0\}$.
- **Surjective:** every $w \in W$ equals $T(v)$ for some $v \in V$.

**Theorem.** $T$ is invertible if and only if it is injective and surjective.

**Proof.** ($\Rightarrow$) Suppose $T^{-1}$ exists. If $T(u) = T(v)$, applying $T^{-1}$ gives $u = v$. For any $w \in W$, we have $T(T^{-1}w) = w$, so $w$ is an output of $T$.

($\Leftarrow$) Suppose $T$ is bijective. Each $w$ has at least one preimage (surjectivity) and at most one (injectivity), so we can define $S(w)$ as that unique preimage. To show $S$ is linear, note that

$$T\big(aS(w_1) + bS(w_2)\big) = aw_1 + bw_2.$$

Therefore $S(aw_1 + bw_2) = aS(w_1) + bS(w_2)$. $\qquad\blacksquare$

### Worked Example

Let $T(x,y) = (2x+y,\; x+y)$. To test both properties at once, solve $T(x,y) = (p,q)$:

$$2x + y = p, \qquad x + y = q.$$

Subtracting gives $x = p - q$, and then $y = 2q - p$. A solution exists for every $(p,q)$, so $T$ is surjective. It is the only solution, so $T$ is injective. Hence $T^{-1}(p,q) = (p-q,\; 2q-p)$.

### Problem-Solving Application

**Problem.** Is there exactly one polynomial of degree at most 2 passing through $(0,1)$, $(1,3)$, and $(2,7)$?

Define $T: P_2 \to \mathbb{R}^3$ by $T(p) = (p(0), p(1), p(2))$. If $T(p) = 0$, then $p$ has three roots. A nonzero polynomial of degree at most 2 has at most two, so $p = 0$ and $T$ is injective.

By the rank–nullity theorem,

$$\dim(\operatorname{range} T) = \dim P_2 - \dim(\ker T) = 3 - 0 = 3,$$

so $T$ is also surjective, and therefore invertible. **Every** choice of three values has exactly one interpolating polynomial.

To find ours, write $p(x) = a + bx + cx^2$. The conditions give $a = 1$, $b + c = 2$, and $2b + 4c = 6$. Thus $p(x) = 1 + x + x^2$.

**Strategy tip:** When $\dim V = \dim W$ is finite, injectivity and surjectivity imply each other, so checking one is enough. This shortcut fails for unequal dimensions. For example, differentiation $D: P_2 \to P_1$ is surjective but not injective, because all constants map to $0$.
```
