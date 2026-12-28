# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2100 in / 1147 out
- **Latency:** 35719ms
- **Timestamp:** 2026-12-27 22:18:01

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

## Linear Transformations And Linear Combinations

A function $T: V \to W$ between vector spaces is a **linear transformation** if, for all vectors $\mathbf{u}, \mathbf{v} \in V$ and every scalar $c$:

$$T(\mathbf{u}+\mathbf{v}) = T(\mathbf{u}) + T(\mathbf{v}), \qquad T(c\mathbf{u}) = cT(\mathbf{u}).$$

A **linear combination** is a sum of scaled vectors, $c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k$. The two defining rules together say that linear transformations preserve these combinations.

**Theorem.** If $T$ is linear, then

$$T(c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k) = c_1T(\mathbf{v}_1) + \cdots + c_kT(\mathbf{v}_k).$$

**Proof.** We use induction on $k$. For $k=1$, this is the scaling rule. Assume the statement holds for $k$ terms, and let $\mathbf{s} = c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k$. Then

$$T(\mathbf{s} + c_{k+1}\mathbf{v}_{k+1}) = T(\mathbf{s}) + c_{k+1}T(\mathbf{v}_{k+1}).$$

Expanding $T(\mathbf{s})$ by the induction hypothesis completes the proof. $\blacksquare$

The consequence is powerful: once you know what $T$ does to a basis of a finite-dimensional space, you know what it does to *every* vector.

### Worked Example

Suppose $T$ is linear with $T(\mathbf{u}) = (1,2)$ and $T(\mathbf{v}) = (3,-1)$. Find $T(4\mathbf{u} - 2\mathbf{v})$.

No formula for $T$ is needed:

$$T(4\mathbf{u}-2\mathbf{v}) = 4(1,2) - 2(3,-1) = (-2,10).$$

### Problem-Solving Application

**Problem.** A linear map $T: \mathbb{R}^2 \to \mathbb{R}^2$ satisfies $T(1,1) = (2,0)$ and $T(1,-1) = (4,6)$. Find $T(5,1)$.

**Step 1: Decompose the target.** Write $(5,1) = a(1,1) + b(1,-1)$. This gives $a+b=5$ and $a-b=1$, so $a=3$ and $b=2$.

**Step 2: Transfer the coefficients.**

$$T(5,1) = 3(2,0) + 2(4,6) = (14,12).$$

**Step 3: Generalize.** For any $(x,y)$, the coefficients are $a = \frac{x+y}{2}$ and $b = \frac{x-y}{2}$. Therefore

$$T(x,y) = a(2,0) + b(4,6) = (3x - y,\; 3x - 3y).$$

Checking $(5,1)$ gives $(14,12)$, as before.

**Consistency test.** Could this same $T$ also satisfy $T(2,0) = (5,6)$? Since $(2,0) = (1,1) + (1,-1)$, linearity forces $T(2,0) = (2,0) + (4,6) = (6,6)$. The answer is no. When data about a map violate even one linear-combination relationship, the map cannot be linear.

---

## Linear Transformation Defined On Basis

A linear transformation $T: V \to W$ is completely determined by what it does to a basis of $V$. You may choose those outputs freely, and linearity then fixes every other output.

**Theorem.** Let $\{v_1, \dots, v_n\}$ be a basis of $V$, and let $w_1, \dots, w_n$ be any vectors in $W$. There is exactly one linear transformation $T: V \to W$ with $T(v_i) = w_i$ for all $i$.

**Proof.** Every $v \in V$ can be written uniquely as $v = c_1v_1 + \cdots + c_nv_n$.

* *Existence:* Define $T(v) = c_1w_1 + \cdots + c_nw_n$. This is well defined because the coordinates $c_i$ are unique. Adding vectors adds their coordinates, and scaling a vector scales its coordinates, so $T$ is linear. Also, $T(v_i) = w_i$.
* *Uniqueness:* If $S$ is linear and $S(v_i) = w_i$, then $S(v) = \sum c_i S(v_i) = \sum c_i w_i = T(v)$. $\blacksquare$

### Worked example

Suppose $T: \mathbb{R}^2 \to \mathbb{R}^3$ is linear with

$$T(1,1) = (2,0,1), \qquad T(1,-1) = (0,4,-1).$$

Find a formula for $T(x,y)$.

**Step 1: Find coordinates.** Solving $(x,y) = c_1(1,1) + c_2(1,-1)$ gives $c_1 = \frac{x+y}{2}$ and $c_2 = \frac{x-y}{2}$.

**Step 2: Apply linearity.**

$$T(x,y) = c_1(2,0,1) + c_2(0,4,-1) = (x+y,\; 2x-2y,\; y).$$

**Check:** $T(1,1) = (2,0,1)$ and $T(1,-1) = (0,4,-1)$, as required.

### Problem-solving application

**Problem.** Let $P_2$ be the polynomials of degree at most 2. A linear map $D: P_2 \to P_2$ satisfies $D(1)=0$, $D(x)=1$, and $D(x^2)=2x$. Find $D(4 - 3x + 5x^2)$ and the kernel of $D$.

**Solution.** The coordinates in the basis $\{1, x, x^2\}$ can be read directly from the polynomial:

$$D(a + bx + cx^2) = a(0) + b(1) + c(2x) = b + 2cx.$$

So $D(4-3x+5x^2) = -3 + 10x$. The output is zero exactly when $b = c = 0$, so $\ker D$ consists of the constants. You have reconstructed differentiation from just three values.

**Watch the hypothesis.** The inputs must form a basis:

* **Dependent inputs** may contradict linearity. No linear $T$ satisfies $T(1,2) = (1,0)$ and $T(2,4) = (3,0)$, because linearity forces $T(2,4) = 2T(1,2) = (2,0)$.
* **Inputs that do not span** leave $T$ undetermined. Knowing only $T(1,0)$ tells you nothing about $T(0,1)$.

**Strategy:** confirm that the inputs form a basis, find the coordinates of the target vector, then combine the known outputs using those same coordinates.
```
