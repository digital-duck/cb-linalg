# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3158 in / 1782 out
- **Latency:** 50396ms
- **Timestamp:** 2026-12-27 22:01:04

## Output

```output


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

## Linear Combination

A **linear combination** of vectors $\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_n$ is any vector formed by scaling each one and adding the results:

$$
\mathbf{w} = c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_n\mathbf{v}_n
$$

where $c_1, \dots, c_n$ are scalars. This single operation — scale, then add — underlies almost all of linear algebra: it is how we describe coordinates, solve systems of equations, and build the notion of span.

**Worked example.** Let $\mathbf{v}_1 = (1, 0)$ and $\mathbf{v}_2 = (0, 1)$ in $\mathbb{R}^2$. Any vector $\mathbf{w} = (3, -2)$ is the linear combination

$$
\mathbf{w} = 3\mathbf{v}_1 + (-2)\mathbf{v}_2 = 3(1,0) - 2(0,1) = (3, -2).
$$

Here $c_1 = 3$ and $c_2 = -2$ are the coordinates of $\mathbf{w}$ relative to $\mathbf{v}_1, \mathbf{v}_2$. This is why "coordinates" and "linear combination coefficients" are really the same idea viewed from different angles.

**Problem-solving application.** Given a target vector, finding the scalars that produce it as a linear combination of given vectors is equivalent to solving a linear system. Suppose we want $\mathbf{w} = (5, 1)$ from $\mathbf{v}_1 = (1, 2)$ and $\mathbf{v}_2 = (3, -1)$. We need $c_1, c_2$ satisfying

$$
c_1(1,2) + c_2(3,-1) = (5,1) \quad\Longrightarrow\quad
\begin{cases} c_1 + 3c_2 = 5 \\ 2c_1 - c_2 = 1 \end{cases}
$$

Solving gives $c_1 = 2$, $c_2 = 1$, so $\mathbf{w} = 2\mathbf{v}_1 + \mathbf{v}_2$. If no solution exists, $\mathbf{w}$ cannot be reached by combining $\mathbf{v}_1$ and $\mathbf{v}_2$ — it lies outside their span. This test (does a solution to the resulting linear system exist?) is exactly how you determine, in general, whether one vector lies in the span of a set of others.

```mermaid
graph TD
    v1["v1"] -->|scale by c1| cv1["c1 * v1"]
    v2["v2"] -->|scale by c2| cv2["c2 * v2"]
    cv1 --> w["w = c1*v1 + c2*v2"]
    cv2 --> w
```
*Scaling $\mathbf{v}_1$ and $\mathbf{v}_2$ by $c_1$ and $c_2$ and adding the results produces $\mathbf{w}$, which lies in the span of $\mathbf{v}_1$ and $\mathbf{v}_2$.*

---

## Subspace

**Definition.** Let $V$ be a vector space over a field of scalars $F$ (think $F=\mathbb{R}$). A subset $W \subseteq V$ is a **subspace** of $V$ if $W$ is itself a vector space under the addition and scalar multiplication of $V$.

Checking every vector space axiom would be tedious. Most of them, such as commutativity and distributivity, are automatically inherited from $V$, which leaves a short test.

**Theorem TSS (Testing Subsets for Subspaces).** $W \subseteq V$ is a subspace if and only if:

1. $W \neq \varnothing$,
2. $\mathbf{u},\mathbf{v}\in W \implies \mathbf{u}+\mathbf{v}\in W$,
3. $\alpha\in F,\ \mathbf{u}\in W \implies \alpha\mathbf{u}\in W$.

*Proof.* A subspace satisfies all three by definition. Conversely, assume all three and pick $\mathbf{u}\in W$. By (3), $0\mathbf{u}=\mathbf{0}\in W$ and $(-1)\mathbf{u}=-\mathbf{u}\in W$. So $W$ has a zero vector and additive inverses, (2) and (3) give closure, and the remaining axioms are inherited from $V$. $\blacksquare$

**Worked example.** Is $W=\{(x,y,z)\in\mathbb{R}^3 : x-2y+z=0\}$ a subspace?

- **Nonempty:** $(0,0,0)$ satisfies the equation.
- **Addition:** Take $\mathbf{u}=(x_1,y_1,z_1)$ and $\mathbf{v}=(x_2,y_2,z_2)$ in $W$. Then
$$(x_1+x_2)-2(y_1+y_2)+(z_1+z_2) = (x_1-2y_1+z_1)+(x_2-2y_2+z_2)=0.$$
- **Scaling:** $\alpha x_1-2\alpha y_1+\alpha z_1=\alpha(x_1-2y_1+z_1)=0$.

So $W$ is a subspace: a plane through the origin.

**Problem-solving application.** To disprove that a set is a subspace, one concrete failure is enough. Check $\mathbf{0}$ first, then look for a closure counterexample.

| Set | Verdict | Reason |
|---|---|---|
| $\{(x,y): y=x+1\}$ | No | Misses $(0,0)$ |
| $\{(x,y): x\ge 0,\ y\ge 0\}$ | No | $(-1)(1,1)$ leaves the set |
| $\{(x,y): xy=0\}$ | No | $(1,0)+(0,1)=(1,1)$ leaves the set |

The last two contain $\mathbf{0}$, so passing that check alone proves nothing.

A powerful shortcut is to recognize a set as the solution set of a **homogeneous** system $A\mathbf{x}=\mathbf{0}$. It is always a subspace of $\mathbb{R}^n$, where $n$ is the number of columns of $A$, because $A\mathbf{0}=\mathbf{0}$ and $A(\alpha\mathbf{u}+\mathbf{v})=\alpha A\mathbf{u}+A\mathbf{v}=\mathbf{0}$.

**Try it:** Is the set of polynomials $p$ of degree at most 2 with $p(1)=0$ a subspace of $P_2$? (Yes: the zero polynomial qualifies, and $(\alpha p+q)(1)=\alpha p(1)+q(1)=0$.) What if the condition is $p(1)=3$? (No: the zero polynomial fails.)

---

## Linear Dependence Relation

A **linear dependence relation** among vectors $\mathbf{v}_1,\dots,\mathbf{v}_p$ is an equation

$$c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_p\mathbf{v}_p = \mathbf{0}.$$

Choosing every $c_i = 0$ always works, so this **trivial** relation tells us nothing. The important question is whether a **nontrivial** relation exists, with at least one $c_i \neq 0$. If one does, the set is **linearly dependent**. If only the trivial relation exists, the set is **linearly independent**.

A nontrivial relation reveals redundancy. If $c_k \neq 0$, we can solve for $\mathbf{v}_k$:

$$\mathbf{v}_k = -\frac{1}{c_k}\sum_{i\neq k} c_i\mathbf{v}_i.$$

Conversely, if one vector is a combination of the others, moving it to the other side gives a relation in which its coefficient is $-1$. So a set is dependent exactly when at least one of its vectors is a combination of the others.

### Worked Example

Find a dependence relation for $\mathbf{v}_1=(1,2,1)$, $\mathbf{v}_2=(2,1,-1)$, and $\mathbf{v}_3=(4,5,1)$.

Place the vectors in the columns of a matrix $A$ and solve $A\mathbf{c}=\mathbf{0}$ by row reduction:

$$\begin{bmatrix}1&2&4\\2&1&5\\1&-1&1\end{bmatrix} \sim \begin{bmatrix}1&0&2\\0&1&1\\0&0&0\end{bmatrix}$$

The third column has no pivot, so $c_3$ is free. The rows give $c_1=-2c_3$ and $c_2=-c_3$. Choosing $c_3=-1$ yields

$$2\mathbf{v}_1+\mathbf{v}_2-\mathbf{v}_3=\mathbf{0}.$$

Therefore $\mathbf{v}_3 = 2\mathbf{v}_1+\mathbf{v}_2$. Any nonzero multiple of this relation is also valid.

### Problem-Solving Application: Balancing a Reaction

Balance the combustion of propane: $\text{C}_3\text{H}_8 + \text{O}_2 \to \text{CO}_2 + \text{H}_2\text{O}$.

Record each molecule as a vector of (C, H, O) atom counts. Conservation of atoms requires a dependence relation:

$$c_1\begin{bmatrix}3\\8\\0\end{bmatrix}+c_2\begin{bmatrix}0\\0\\2\end{bmatrix}+c_3\begin{bmatrix}1\\0\\2\end{bmatrix}+c_4\begin{bmatrix}0\\2\\1\end{bmatrix}=\mathbf{0}$$

The three rows give

$$3c_1+c_3=0,\quad 8c_1+2c_4=0,\quad 2c_2+2c_3+c_4=0.$$

There are four unknowns and only three equations, so a nontrivial solution must exist. Setting $c_1=1$ gives $c_3=-3$, $c_4=-4$, and $c_2=5$. Negative coefficients belong on the product side:

$$\text{C}_3\text{H}_8 + 5\,\text{O}_2 \to 3\,\text{CO}_2 + 4\,\text{H}_2\text{O}$$

**Strategy:** translate the objects into vectors, solve $A\mathbf{c}=\mathbf{0}$, then interpret the coefficients. The same counting argument shows that any set of more than $n$ vectors in $\mathbb{R}^n$ is automatically dependent.

---

## Span

**Definition.** The **span** of vectors $\mathbf{v}_1, \dots, \mathbf{v}_k$ in $\mathbb{R}^n$ is the set of all their linear combinations:

$$\operatorname{span}\{\mathbf{v}_1,\dots,\mathbf{v}_k\} = \{c_1\mathbf{v}_1 + \cdots + c_k\mathbf{v}_k : c_1,\dots,c_k \in \mathbb{R}\}.$$

Geometrically, the span of one nonzero vector is a line through the origin. Two non-parallel vectors span a plane through the origin. A parallel second vector adds nothing new.

Every span is a **subspace**. It contains $\mathbf{0}$ (set every $c_i = 0$). It is also closed under addition and scalar multiplication, because adding or rescaling linear combinations of the $\mathbf{v}_i$ produces another linear combination of them.

The key computational fact is that $\mathbf{b}$ is in the span exactly when $A\mathbf{x} = \mathbf{b}$ has at least one solution, where the columns of $A$ are $\mathbf{v}_1, \dots, \mathbf{v}_k$. A question about span is therefore a question about solving a linear system.

**Worked example.** Let $\mathbf{v}_1 = (1,0,1)$ and $\mathbf{v}_2 = (0,1,1)$. Is $\mathbf{b} = (2,3,5)$ in their span?

We need $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 = \mathbf{b}$, or

$$c_1 = 2, \qquad c_2 = 3, \qquad c_1 + c_2 = 5.$$

The first two equations determine $c_1$ and $c_2$, and the third checks out. So $\mathbf{b} = 2\mathbf{v}_1 + 3\mathbf{v}_2$ is in the span.

By contrast, $(2,3,4)$ is not, since $2 + 3 \neq 4$. The span is the plane $z = x + y$, and this point lies off it.

**Problem-solving application.** For which value of $k$ does $\mathbf{b} = (1,2,k)$ lie in the span of $\mathbf{u} = (1,1,2)$ and $\mathbf{w} = (2,3,5)$?

*Step 1: Translate into equations.*

$$c_1 + 2c_2 = 1, \qquad c_1 + 3c_2 = 2, \qquad 2c_1 + 5c_2 = k.$$

*Step 2: Solve the equations without the unknown.* Subtracting the first from the second gives $c_2 = 1$, so $c_1 = -1$.

*Step 3: Enforce consistency.* The third equation requires $k = 2(-1) + 5(1) = 3$.

So $\mathbf{b}$ is in the span only when $k = 3$. For any other $k$, the system has no solution.

**Takeaway.** To test membership, row-reduce $[A \mid \mathbf{b}]$ and look for a contradictory row. To test whether vectors span *all* of $\mathbb{R}^n$, check that $A$ has a pivot in every row. This requires at least $n$ vectors, so the two vectors above could never fill $\mathbb{R}^3$. Having enough vectors is not sufficient, however: three vectors lying in one plane still span only that plane.

---

## Linear Independence

A set of vectors $\{v_1, v_2, \dots, v_n\}$ in a vector space $V$ is **linearly independent** if the only scalars $c_1, c_2, \dots, c_n$ satisfying

$$c_1 v_1 + c_2 v_2 + \cdots + c_n v_n = 0$$

are $c_1 = c_2 = \cdots = c_n = 0$ — the *trivial* solution. If some other combination of scalars, not all zero, also produces the zero vector, the set is **linearly dependent**: at least one vector can be written as a combination of the others, so it carries no new directional information.

**Worked example.** Consider $v_1 = (1, 2, 3)$, $v_2 = (0, 1, 4)$, $v_3 = (2, 1, -2)$ in $\mathbb{R}^3$. Set up $c_1 v_1 + c_2 v_2 + c_3 v_3 = 0$ and solve:

$$
\begin{aligned}
c_1 + 2c_3 &= 0 \\
2c_1 + c_2 + c_3 &= 0 \\
3c_1 + 4c_2 - 2c_3 &= 0
\end{aligned}
$$

Row-reducing the coefficient matrix $\begin{bmatrix} 1 & 0 & 2 \\ 2 & 1 & 1 \\ 3 & 4 & -2 \end{bmatrix}$ yields a unique solution $c_1 = c_2 = c_3 = 0$ (the matrix has full rank 3, hence nonzero determinant). Since no nontrivial combination vanishes, the three vectors are linearly independent — and because there are exactly three of them in $\mathbb{R}^3$, they form a basis.

**Why this matters — the practical test.** For $n$ vectors in $\mathbb{R}^n$, linear independence is equivalent to the matrix formed from them (as columns) having a nonzero determinant, or equivalently, having rank $n$. This equivalence is the workhorse test used throughout linear algebra: checking independence reduces to Gaussian elimination or determinant computation, both of which are algorithmic and machine-checkable.

**Problem-solving application.** Linear independence determines whether a spanning set is "wasteful." Given vectors that span a subspace, discarding any that are linear combinations of the others (i.e., removing dependencies) yields a minimal spanning set — a basis. This is exactly the procedure behind dimensionality reduction: identifying and eliminating redundant directions in a dataset, retaining only the independent ones needed to reconstruct all the information.

```mermaid
flowchart LR
    A["Set of vectors"] --> B{"Only trivial<br/>combination = 0?"}
    B -->|Yes| C["Linearly independent"]
    B -->|No| D["Linearly dependent"]
    C --> E["Candidate for a basis"]
    D --> F["At least one vector<br/>is redundant"]
```

*Decision flow for testing and interpreting linear independence.*

---

## Spanning Set

**Definition.** Let $V$ be a vector space over a field $F$. A subset $S \subseteq V$ is a **spanning set** for $V$ if $\operatorname{span}(S) = V$. Here $\operatorname{span}(S)$ is the set of all *finite* linear combinations

$$c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots + c_k\mathbf{v}_k, \qquad c_i \in F,\ \mathbf{v}_i \in S,$$

with $\operatorname{span}(\varnothing) = \{\mathbf{0}\}$. Because $V$ is closed under addition and scalar multiplication, $\operatorname{span}(S) \subseteq V$ automatically. The real test is whether **every** $\mathbf{b} \in V$ can be built from $S$. The coefficients need not be unique.

For $S = \{\mathbf{v}_1, \dots, \mathbf{v}_k\} \subset \mathbb{R}^m$, place the vectors in the columns of an $m \times k$ matrix $A$.

**Theorem.** $S$ spans $\mathbb{R}^m$ if and only if $A$ has a pivot in every row, that is, $\operatorname{rank}(A) = m$.

*Proof.* Spanning means $A\mathbf{c} = \mathbf{b}$ is solvable for every $\mathbf{b}$. Row-reduce $A$ to echelon form $U$. If every row of $U$ has a pivot, no equation can read $0 = \text{nonzero}$, so a solution always exists. If the last row of $U$ is zero, choose a right-hand side with last entry $1$ and reverse the row operations. This produces a $\mathbf{b}$ with no solution. $\blacksquare$

It follows that fewer than $m$ vectors can never span $\mathbb{R}^m$.

**Worked example.** Does $S = \{(1,2), (2,4), (1,3)\}$ span $\mathbb{R}^2$?

$$A = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & 3 \end{bmatrix} \xrightarrow{R_2 - 2R_1} \begin{bmatrix} 1 & 2 & 1 \\ 0 & 0 & 1 \end{bmatrix}$$

Both rows have pivots, so $S$ spans $\mathbb{R}^2$. To write $\mathbf{b} = (x, y)$ explicitly, note that $(2,4)$ is redundant and set its coefficient to $0$. Solving $c_1(1,2) + c_3(1,3) = (x,y)$ gives $c_1 = 3x - y$ and $c_3 = y - 2x$.

**Problem-solving application.** For which values of $t$ does $\{1 + x,\ x + x^2,\ 1 + tx^2\}$ span $P_2$, the polynomials of degree at most $2$?

*Strategy:* convert each polynomial to its coordinate vector in the basis $\{1, x, x^2\}$. This turns the question into one about $\mathbb{R}^3$:

$$A = \begin{bmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & t \end{bmatrix}, \qquad \det A = 1(t) + 1(1) = t + 1.$$

A square matrix has a pivot in every row exactly when $\det A \neq 0$. So the set spans $P_2$ if and only if $t \neq -1$.

*Check the failure case:* when $t = -1$, the third polynomial is $1 - x^2 = (1+x) - (x + x^2)$. It contributes nothing new, leaving only a two-dimensional span.

**Takeaway.** To test spanning, translate to a matrix and count pivot rows. A spanning set with no redundant vectors is a **basis**.

---

## Basis

**Definition.** Let $V$ be a vector space over a field $F$ (here usually $\mathbb{R}$). A set $B = \{\mathbf{b}_1, \dots, \mathbf{b}_n\} \subset V$ is a **basis** if:

1. **It is linearly independent:** $c_1\mathbf{b}_1 + \cdots + c_n\mathbf{b}_n = \mathbf{0}$ forces every $c_i = 0$.
2. **It spans $V$:** every $\mathbf{v} \in V$ can be written as $\mathbf{v} = c_1\mathbf{b}_1 + \cdots + c_n\mathbf{b}_n$.

Spanning means you have *enough* raw materials; independence means none are *redundant*.

**Unique Representation Theorem.** If $B$ is a basis, each $\mathbf{v} \in V$ has exactly one set of coefficients.

*Proof.* Spanning gives existence. If $\mathbf{v} = \sum c_i\mathbf{b}_i = \sum d_i\mathbf{b}_i$, then $\sum (c_i - d_i)\mathbf{b}_i = \mathbf{0}$. Independence forces $c_i = d_i$. $\blacksquare$

These coefficients are the **coordinates** $[\mathbf{v}]_B$. Every basis of a finite-dimensional space has the same number of vectors, called its **dimension**.

**Worked example.** Is $B = \{(1,1), (1,-1)\}$ a basis of $\mathbb{R}^2$? Find the coordinates of $\mathbf{v} = (5,1)$.

Solve $c_1(1,1) + c_2(1,-1) = (x,y)$:

$$c_1 + c_2 = x, \qquad c_1 - c_2 = y \;\;\Rightarrow\;\; c_1 = \tfrac{x+y}{2},\; c_2 = \tfrac{x-y}{2}.$$

A solution exists for every $(x,y)$, so $B$ spans. Setting $x=y=0$ gives only $c_1=c_2=0$, so $B$ is independent. Thus $B$ is a basis, and $[\mathbf{v}]_B = (3,2)$. Check: $3(1,1) + 2(1,-1) = (5,1)$.

**Problem-solving application.** *Find a basis for the solution space of $x + 2y - z = 0$ in $\mathbb{R}^3$.*

*Step 1: Parametrize.* Solve for $x = -2y + z$, with $y = s$ and $z = t$ free.

*Step 2: Separate the parameters.*
$$(x,y,z) = s(-2,1,0) + t(1,0,1).$$

*Step 3: Verify.* The two vectors span the solution space by construction. They are independent because $s(-2,1,0) + t(1,0,1) = \mathbf{0}$ forces $s=0$ (second entry) and $t=0$ (third entry).

So $\{(-2,1,0), (1,0,1)\}$ is a basis, and the solution space is a plane of dimension 2.

**Strategy to remember.** For $n$ vectors in $\mathbb{R}^n$, place them as columns of a matrix $A$. They form a basis exactly when $\det A \neq 0$. In the worked example, $\det A = -2 \neq 0$. If the number of vectors is not $n$, they cannot be a basis of $\mathbb{R}^n$: too few cannot span, and too many cannot be independent.

---

## Bases Have Identical Sizes

**Theorem (Dimension Theorem).** If $B=\{v_1,\dots,v_m\}$ and $C=\{w_1,\dots,w_n\}$ are both bases of a vector space $V$, then $m=n$. This common number is called $\dim V$.

A **basis** is a set that is linearly independent *and* spans $V$. The theorem rests on the tension between these two properties.

**Exchange Lemma.** If $u_1,\dots,u_k$ are linearly independent and $w_1,\dots,w_n$ span $V$, then $k\le n$.

**Proof.** Suppose $k>n$. Write each $u_j=\sum_{i=1}^{n} a_{ij}w_i$. The system $\sum_{j=1}^{k} a_{ij}x_j=0$ $(i=1,\dots,n)$ is homogeneous, with more unknowns than equations, so it has a nonzero solution $x$. Then

$$\sum_{j=1}^k x_ju_j=\sum_{i=1}^n\Big(\sum_{j=1}^k a_{ij}x_j\Big)w_i=0,$$

contradicting independence. $\blacksquare$

**Proof of the theorem.** $B$ is independent and $C$ spans, so $m\le n$. Swapping roles gives $n\le m$. Hence $m=n$. $\blacksquare$

### Worked Example

Let $V=\{(x,y,z)\in\mathbb{R}^3 : x+y+z=0\}$. Solving $x=-y-z$ gives

$$(x,y,z)=y(-1,1,0)+z(-1,0,1).$$

These two vectors span $V$ and are not multiples of each other, so they form a basis and $\dim V=2$.

Now consider $\{(1,-1,0),\,(1,1,-2)\}$. Both vectors lie in $V$ and are independent. Could a third independent vector exist in $V$? No: the lemma caps independent sets at the size of any spanning set, here 2. This set also spans $V$, because if some vector of $V$ lay outside its span, adding it would create three independent vectors.

### Problem-Solving Application

Once $\dim V=d$ is known, you can answer many questions by counting:

- More than $d$ vectors must be dependent.
- Fewer than $d$ vectors cannot span.
- Exactly $d$ vectors need only **one** check: independence or spanning implies the other.

**Problem.** Do $p_1=1$, $p_2=1+t$, $p_3=(1+t)^2$ form a basis for $P_2$, the polynomials of degree at most 2?

**Solution.** The standard basis $\{1,t,t^2\}$ shows $\dim P_2=3$. We have three vectors, so we only test independence. Suppose

$$a+b(1+t)+c(1+2t+t^2)=0.$$

The $t^2$ coefficient gives $c=0$, then the $t$ coefficient gives $b=0$, and finally $a=0$. The set is therefore a basis, with no separate spanning proof needed.

**Try it.** Can four $2\times 2$ symmetric matrices be linearly independent? Find the dimension of that space first. (It is 3, so they cannot.)

---

## Dimension

**Definition.** Let $V$ be a vector space over a field $F$. A **basis** is a linearly independent set that spans $V$. The **dimension** of $V$, written $\dim V$, is the number of vectors in a basis. If $V$ has no finite basis, it is **infinite-dimensional**. By convention, $\dim\{\mathbf{0}\} = 0$, since the empty set is its basis.

This definition makes sense only if all bases have the same size.

**Theorem.** Any two bases of a finitely spanned vector space have the same number of elements.

**Proof.** The Steinitz exchange lemma states that if $m$ vectors are linearly independent and $n$ vectors span $V$, then $m \le n$. Let $B_1$ and $B_2$ be bases with sizes $m$ and $n$. Since $B_1$ is independent and $B_2$ spans, $m \le n$. Swapping their roles gives $n \le m$. Hence $m = n$. $\blacksquare$

Familiar cases include $\dim \mathbb{R}^n = n$ and $\dim P_n = n+1$, where $P_n$ is the space of polynomials of degree at most $n$, with basis $1, x, \dots, x^n$. The space of *all* polynomials is infinite-dimensional.

**Worked example.** Find the dimension of
$$W = \{(x,y,z,w) \in \mathbb{R}^4 : x+y-z=0,\; w=2x\}.$$

Solve the constraints: $z = x+y$ and $w = 2x$, with $x$ and $y$ free. Then
$$(x,y,z,w) = x(1,0,1,2) + y(0,1,1,0).$$

These two vectors span $W$. Neither is a multiple of the other, so they are independent. Therefore $\dim W = 2$: a plane inside four-dimensional space.

**Problem-solving application.** Dimension often replaces half the work. If $\dim V = n$, then any $n$ linearly independent vectors automatically form a basis, as do any $n$ spanning vectors.

*Problem:* Is $\{1,\; 1+x,\; (1+x)^2\}$ a basis of $P_2$?

*Solution:* There are 3 vectors and $\dim P_2 = 3$, so checking independence is enough. Suppose
$$a + b(1+x) + c(1+x)^2 = 0.$$
The $x^2$ coefficient gives $c=0$. The $x$ coefficient, $b+2c$, then gives $b=0$, and the constant term gives $a=0$. The set is therefore a basis.

The same counting gives quick impossibility results: 4 vectors in $P_2$ must be dependent, and 2 vectors can never span it.

For an $m \times n$ matrix $A$, the **rank–nullity theorem** states
$$\operatorname{rank}A + \dim(\operatorname{Null}A) = n.$$
Thus a $3 \times 5$ system $A\mathbf{x}=\mathbf{0}$ has $\operatorname{rank}A \le 3$, so its solution space has dimension at least $2$. You know nonzero solutions exist before doing any row reduction.

---

## Goldilocks Theorem

A basis must be large enough to span a space, yet small enough to remain linearly independent. In a vector space $V$ with $\dim V = t$, more than $t$ vectors are always dependent ("too big"), and fewer than $t$ can never span ("too small"). A set of exactly $t$ vectors has the right size, but it still might not be a basis. The theorem says you only need to check **one** of the two basis conditions.

**Theorem.** Let $\dim V = t$ and let $S \subseteq V$ contain exactly $t$ vectors. Then

$$S \text{ is linearly independent} \iff S \text{ spans } V \iff S \text{ is a basis of } V.$$

**Proof.** Suppose $S$ is independent. If it did not span $V$, some $\mathbf{w} \in V$ would lie outside $\text{span}(S)$. Then $S \cup \{\mathbf{w}\}$ would be an independent set of $t+1$ vectors, which is impossible.

Now suppose $S$ spans $V$. If it were dependent, one vector would be a combination of the others. Removing it would leave $t-1$ vectors that still span $V$, which is also impossible. $\blacksquare$

### Worked Example

Is $\{(1,0,1), (1,1,0), (0,1,1)\}$ a basis of $\mathbb{R}^3$?

There are three vectors and $\dim \mathbb{R}^3 = 3$, so testing independence is enough. Setting $a(1,0,1) + b(1,1,0) + c(0,1,1) = \mathbf{0}$ gives

$$a+b=0, \quad b+c=0, \quad a+c=0.$$

The only solution is $a=b=c=0$. The set is therefore a basis, and we know *without further work* that every vector in $\mathbb{R}^3$ is a combination of these three.

### Problem-Solving Application

**Problem.** For which values of $k$ does $\{1+x,\; x+x^2,\; k+x^2\}$ span $P_2$, the polynomials of degree at most 2?

**Strategy.** Proving spanning directly means solving for an arbitrary polynomial. Since there are three vectors and $\dim P_2 = 3$, we can test independence instead.

Set $a(1+x) + b(x+x^2) + c(k+x^2) = 0$ and match coefficients:

$$a + ck = 0, \quad a + b = 0, \quad b + c = 0.$$

The last two equations give $b=-a$ and $c=a$. The first then becomes $a(1+k)=0$.

- If $k \neq -1$, then $a=b=c=0$, so the set is independent and therefore spans $P_2$.
- If $k = -1$, then $a$ can be nonzero, so the set is dependent and does **not** span $P_2$.

**Answer:** all $k \neq -1$.

**Checklist for your own problems:** first find $\dim V$, then count the vectors. Only if the two numbers match, test whichever condition is easier. Matching the count alone proves nothing, as the case $k=-1$ shows.
```
