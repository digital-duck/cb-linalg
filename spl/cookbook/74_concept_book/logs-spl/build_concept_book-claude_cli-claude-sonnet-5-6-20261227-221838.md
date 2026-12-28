# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3144 in / 1736 out
- **Latency:** 51654ms
- **Timestamp:** 2026-12-27 22:18:38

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

## Linear Transformation Addition

Let $V$ and $W$ be vector spaces over the same field, and let $S, T: V \to W$ be linear transformations. Their **sum** $S+T: V \to W$ is defined pointwise:

$$(S+T)(\mathbf{v}) = S(\mathbf{v}) + T(\mathbf{v}) \quad \text{for every } \mathbf{v} \in V.$$

Both maps must share a domain, so they accept the same input, and a codomain, so their outputs can be added.

**Theorem.** $S+T$ is linear.

**Proof.** For any $\mathbf{u}, \mathbf{v} \in V$ and scalar $c$, the linearity of $S$ and $T$ gives

$$\begin{aligned}(S+T)(c\mathbf{u}+\mathbf{v}) &= S(c\mathbf{u}+\mathbf{v}) + T(c\mathbf{u}+\mathbf{v}) \\ &= cS(\mathbf{u}) + S(\mathbf{v}) + cT(\mathbf{u}) + T(\mathbf{v}) \\ &= c(S+T)(\mathbf{u}) + (S+T)(\mathbf{v}). \qquad \blacksquare\end{aligned}$$

If $V$ and $W$ are finite-dimensional, fix a basis for each. If $A$ and $B$ represent $S$ and $T$ in those bases, then $A+B$ represents $S+T$.

### Worked Example

Define $S, T: \mathbb{R}^2 \to \mathbb{R}^2$ by $S(x,y) = (x+2y,\ 3x)$ and $T(x,y) = (y,\ x-y)$. Then

$$(S+T)(x,y) = (x+3y,\ 4x-y).$$

The standard matrices agree:

$$\begin{bmatrix}1&2\\3&0\end{bmatrix} + \begin{bmatrix}0&1\\1&-1\end{bmatrix} = \begin{bmatrix}1&3\\4&-1\end{bmatrix}.$$

As a check, at $(2,1)$ we have $S = (4,6)$ and $T = (1,1)$. Their sum, $(5,7)$, matches the formula.

### Problem-Solving Application

**Problem.** Find a polynomial $p$ of degree at most 2 satisfying $p'(x) + p(x) = x^2$.

**Strategy.** Let $P_2$ be the space of such polynomials. The left side is $(D+I)(p)$, where $D$ is differentiation and $I$ is the identity, both linear maps from $P_2$ to $P_2$. In the basis $\{1, x, x^2\}$,

$$[D+I] = \begin{bmatrix}0&1&0\\0&0&2\\0&0&0\end{bmatrix} + \begin{bmatrix}1&0&0\\0&1&0\\0&0&1\end{bmatrix} = \begin{bmatrix}1&1&0\\0&1&2\\0&0&1\end{bmatrix}.$$

For $p = a_0 + a_1x + a_2x^2$, we solve

$$a_0 + a_1 = 0, \quad a_1 + 2a_2 = 0, \quad a_2 = 1.$$

Back-substitution gives $p(x) = x^2 - 2x + 2$. Indeed, $(2x-2) + (x^2-2x+2) = x^2$.

**Insight.** The matrix has determinant $1$, so this solution is the only one in $P_2$. Note that $D$ alone is *not* invertible, since it sends every constant to zero. Properties such as invertibility, rank, and kernel therefore cannot simply be "added": analyze the matrix of the sum itself. For example, $I$ and $-I$ are both invertible, yet $I + (-I)$ is the zero map.

---

## Linear Transformation Scalar Multiplication

**Definition.** Let $V$ and $W$ be vector spaces over the same field of scalars $F$ (such as $\mathbb{R}$), let $T: V \to W$ be a linear transformation, and let $c \in F$. The **scalar multiple** $cT: V \to W$ is defined pointwise by

$$(cT)(\mathbf{v}) = c\,T(\mathbf{v}) \quad \text{for all } \mathbf{v} \in V.$$

In words, apply $T$ first, then scale the output by $c$.

**Theorem.** $cT$ is linear.

**Proof.** For any $\mathbf{u}, \mathbf{v} \in V$ and $a \in F$,

$$(cT)(a\mathbf{u}+\mathbf{v}) = c\,\big(aT(\mathbf{u}) + T(\mathbf{v})\big) = a\,(cT)(\mathbf{u}) + (cT)(\mathbf{v}).$$

The first equality uses the linearity of $T$. The second uses distributivity and the fact that scalars commute ($ca = ac$). $\blacksquare$

It follows that if $T$ has matrix $A$ in chosen bases, then $cT$ has matrix $cA$ in the same bases: every entry is multiplied by $c$.

**Worked example.** Let $T: \mathbb{R}^2 \to \mathbb{R}^3$ be $T(x,y) = (x+2y,\; 3x,\; -y)$. Find $-2T$ and evaluate it at $(4,1)$.

Scaling each output component gives $(-2T)(x,y) = (-2x-4y,\; -6x,\; 2y)$. In matrix form,

$$-2A = \begin{bmatrix} -2 & -4 \\ -6 & 0 \\ 0 & 2 \end{bmatrix}.$$

Therefore $(-2T)(4,1) = (-12, -24, 2)$. As a check, $T(4,1) = (6, 12, -1)$, and multiplying by $-2$ gives the same result.

**Problem-solving application.** A *projection* is a linear map $P: V \to V$ satisfying $P(P(\mathbf{v})) = P(\mathbf{v})$: projecting twice changes nothing. If $P$ is a nonzero projection, for which scalars $c$ is $cP$ also a projection?

*Strategy:* apply the defining condition to $cP$ and use linearity to pull out the scalars:

$$(cP)\big((cP)(\mathbf{v})\big) = c^2 P(P(\mathbf{v})) = c^2 P(\mathbf{v}).$$

We need this to equal $cP(\mathbf{v})$ for every $\mathbf{v}$, so $(c^2 - c)P(\mathbf{v}) = \mathbf{0}$. Since $P$ is nonzero, some $P(\mathbf{v}) \neq \mathbf{0}$, which forces $c(c-1) = 0$. Thus only $c = 0$ or $c = 1$ works.

The lesson is that scalar multiplication always preserves *linearity*, but not necessarily other properties.

**Try it.** Show that if $c \neq 0$, then $cT$ has the same kernel and image as $T$. What happens to each when $c = 0$?

---

## Vector Space Of Linear Transformations

Let $V$ and $W$ be vector spaces over the same field $F$. The set $\mathcal{L}(V,W)$ of all linear transformations $T:V\to W$ becomes a vector space under the operations

$$(S+T)(v)=S(v)+T(v),\qquad (cT)(v)=c\,T(v),\quad c\in F.$$

Here each "vector" is an entire function.

**Theorem.** $\mathcal{L}(V,W)$ is a vector space. If $\dim V=n$ and $\dim W=m$, then $\dim \mathcal{L}(V,W)=mn$.

**Proof.** For closure, take $S,T\in\mathcal{L}(V,W)$:

$$(S+T)(au+bv)=aS(u)+bS(v)+aT(u)+bT(v)=a(S+T)(u)+b(S+T)(v).$$

A similar calculation shows that $cT$ is linear. The zero vector is the map $v\mapsto 0_W$, the additive inverse of $T$ is $(-1)T$, and the remaining axioms hold pointwise because they hold in $W$.

For the dimension, choose bases $v_1,\dots,v_n$ of $V$ and $w_1,\dots,w_m$ of $W$. Define linear maps $E_{ij}$ by setting $E_{ij}(v_j)=w_i$ and $E_{ij}(v_k)=0$ for $k\neq j$. If $T(v_j)=\sum_i a_{ij}w_i$, then $T=\sum_{i,j}a_{ij}E_{ij}$, since both sides agree on every basis vector. So the $E_{ij}$ span. If $\sum a_{ij}E_{ij}=0$, applying it to $v_j$ gives $\sum_i a_{ij}w_i=0$, so every $a_{ij}=0$. Thus the $mn$ maps form a basis. $\blacksquare$

### Worked Example

Define $S,T:\mathbb{R}^2\to\mathbb{R}^2$ by $S(x,y)=(x+y,\;y)$ and $T(x,y)=(x,\;x-y)$. Then

$$(2S-3T)(x,y)=(-x+2y,\;-3x+5y).$$

Matrices give the same result:

$$2\begin{pmatrix}1&1\\0&1\end{pmatrix}-3\begin{pmatrix}1&0\\1&-1\end{pmatrix}=\begin{pmatrix}-1&2\\-3&5\end{pmatrix}.$$

Once bases are fixed, adding and scaling maps corresponds exactly to adding and scaling their matrices.

### Problem-Solving Application

**Problem.** Find the dimension of $U=\{T\in\mathcal{L}(\mathbb{R}^3,\mathbb{R}^2): T(1,1,1)=0\}$.

**Solution.** First, $U$ is a subspace: it contains the zero map, and if $S,T\in U$, then $(aS+bT)(1,1,1)=0$.

Next, extend $u_1=(1,1,1)$ to a basis using $u_2=(0,1,0)$ and $u_3=(0,0,1)$. A map in $U$ must send $u_1$ to $0$, but $T(u_2)$ and $T(u_3)$ can be any vectors in $\mathbb{R}^2$. Each contributes two free coordinates, so $\dim U=4$.

**Check.** The evaluation map $T\mapsto T(u_1)$ is linear from a $6$-dimensional space onto $\mathbb{R}^2$, and its kernel is $U$. By rank–nullity, $\dim U=6-2=4$.

**Watch out:** the condition $T(1,1,1)=(1,0)$ does *not* define a subspace, because the zero map fails it.
```
