# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1048 in / 638 out
- **Latency:** 19638ms
- **Timestamp:** 2026-12-27 23:08:38

## Output

```output


---

## Vector Representation

Every vector space $V$ of dimension $n$ over a field $\mathbb{C}$ becomes concrete once we fix an ordered basis $B = (b_1, b_2, \dots, b_n)$. Because $B$ spans $V$ and its vectors are linearly independent, any $w \in V$ can be written as a *unique* linear combination
$$
w = c_1 b_1 + c_2 b_2 + \cdots + c_n b_n.
$$
The coordinate map $\rho_B : V \to \mathbb{C}^n$ sends $w$ to the column vector of these coefficients:
$$
\rho_B(w) = \begin{pmatrix} c_1 \\ c_2 \\ \vdots \\ c_n \end{pmatrix}.
$$
Uniqueness of the coefficients is what makes $\rho_B$ a well-defined function, and it follows directly from linear independence of $B$: if $w$ had two different coordinate representations, subtracting them would produce a nontrivial linear combination of the $b_i$ equal to zero, contradicting independence. Because $\rho_B$ is linear and bijective, it is a **linear isomorphism** — it lets us translate every question about an abstract vector space into a question about ordinary column vectors in $\mathbb{C}^n$, where we already know how to compute.

**Worked example.** Let $V = \mathbb{R}^2$ with the basis $B = (b_1, b_2) = \big((1,1), (1,-1)\big)$. Take $w = (4, 2)$. We solve $c_1(1,1) + c_2(1,-1) = (4,2)$, giving $c_1 + c_2 = 4$ and $c_1 - c_2 = 2$, so $c_1 = 3$, $c_2 = 1$. Thus $\rho_B(w) = (3, 1)^T$. Note that this differs from the standard-basis coordinates $(4,2)$ — the numbers describing $w$ depend entirely on which basis you choose, even though $w$ itself never changes.

**Problem-solving application.** Coordinate maps are the workhorse behind representing linear operators as matrices, changing basis, and computing in coordinate systems adapted to a problem (e.g., eigenbases, which turn a general linear transformation into simple scaling). To find $\rho_B(w)$ for any $w$, solve the linear system $Bc = w$, where $B$ is the matrix whose columns are the basis vectors — equivalently, $c = B^{-1}w$. This single computation — inverting the basis matrix — is the practical core of every basis-change technique you will use later, including diagonalization and change-of-basis matrices between two representations $\rho_B$ and $\rho_{B'}$.

---

## Matrix Representation

Every linear transformation $T: \mathbb{R}^n \to \mathbb{R}^m$ can be encoded as a single $m \times n$ matrix $A$, so that computing $T(\mathbf{x})$ reduces to the matrix-vector product $A\mathbf{x}$. The construction relies on a key fact: a linear transformation is completely determined by what it does to a basis. If $\{\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n\}$ is the standard basis of $\mathbb{R}^n$, then any vector $\mathbf{x} = x_1\mathbf{e}_1 + x_2\mathbf{e}_2 + \cdots + x_n\mathbf{e}_n$, and linearity gives

$$T(\mathbf{x}) = x_1 T(\mathbf{e}_1) + x_2 T(\mathbf{e}_2) + \cdots + x_n T(\mathbf{e}_n).$$

This says $T(\mathbf{x})$ is always a linear combination of the vectors $T(\mathbf{e}_1), \dots, T(\mathbf{e}_n)$, with the entries of $\mathbf{x}$ as coefficients. If we place these image vectors as the columns of a matrix,

$$A = \big[\, T(\mathbf{e}_1) \ \ T(\mathbf{e}_2) \ \ \cdots \ \ T(\mathbf{e}_n) \,\big],$$

then $A\mathbf{x}$ computes exactly the sum above — so $T(\mathbf{x}) = A\mathbf{x}$ for every $\mathbf{x}$. The matrix $A$ *is* the transformation, expressed in coordinates.

**Worked example.** Let $T: \mathbb{R}^2 \to \mathbb{R}^2$ rotate every vector counterclockwise by $90^\circ$. Apply $T$ to the standard basis: $T(\mathbf{e}_1) = T(1,0) = (0,1)$, and $T(\mathbf{e}_2) = T(0,1) = (-1,0)$. Stacking these as columns gives

$$A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}.$$

Check it on $\mathbf{x} = (3, 2)$: $A\mathbf{x} = (0\cdot3 + (-1)\cdot2,\ 1\cdot3 + 0\cdot2) = (-2, 3)$, which is indeed $(3,2)$ rotated $90^\circ$ counterclockwise.

**Problem-solving application.** This construction turns geometric or verbal descriptions of a transformation into a computational object you can manipulate — invert, multiply, diagonalize, or feed into software. To find the matrix of *any* linear transformation, you only ever need to do two things: (1) identify what it does to each basis vector, and (2) write those images as columns, in order. This is the standard first move whenever a problem gives you a transformation defined by a rule (rotation, projection, reflection, differentiation on polynomials) and asks you to compute it repeatedly, compose it with another transformation, or analyze its long-term behavior.

---

## Vector Representation Is Linear Transformation

Let $V$ be a vector space over $\mathbb{C}$ with basis $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$. Every $\mathbf{u}\in V$ can be written in exactly one way as $\mathbf{u}=a_1\mathbf{v}_1+\cdots+a_n\mathbf{v}_n$. The **vector representation** function $\rho_B:V\to\mathbb{C}^n$ records those coefficients:

$$\rho_B(\mathbf{u})=\begin{bmatrix}a_1\\ \vdots\\ a_n\end{bmatrix}$$

**Theorem.** $\rho_B$ is a linear transformation.

**Proof.** Take $\mathbf{u}=\sum a_i\mathbf{v}_i$, $\mathbf{w}=\sum b_i\mathbf{v}_i$, and $c\in\mathbb{C}$. Then

$$\mathbf{u}+\mathbf{w}=\sum (a_i+b_i)\mathbf{v}_i,\qquad c\,\mathbf{u}=\sum (ca_i)\mathbf{v}_i.$$

Because coordinates relative to a basis are unique, these *are* the coordinates of $\mathbf{u}+\mathbf{w}$ and $c\mathbf{u}$. Reading them off gives $\rho_B(\mathbf{u}+\mathbf{w})=\rho_B(\mathbf{u})+\rho_B(\mathbf{w})$ and $\rho_B(c\mathbf{u})=c\,\rho_B(\mathbf{u})$. $\blacksquare$

The payoff is that questions about abstract vectors (polynomials, matrices, functions) can be translated into column vectors, where row reduction works.

### Worked example

In $P_2$, the polynomials of degree at most 2, let $B=\{1,\;1+x,\;1+x+x^2\}$ and $p=4+3x+2x^2$. Solving $a_1(1)+a_2(1+x)+a_3(1+x+x^2)=p$ by matching powers gives $a_3=2$, $a_2=1$, $a_1=1$. So $\rho_B(p)=(1,1,2)^T$.

For $q=1+x^2$, the same method gives $\rho_B(q)=(1,-1,1)^T$. Linearity then yields, with no new system to solve,

$$\rho_B(2p-3q)=2\begin{bmatrix}1\\1\\2\end{bmatrix}-3\begin{bmatrix}1\\-1\\1\end{bmatrix}=\begin{bmatrix}-1\\5\\1\end{bmatrix}.$$

Check: $-1+5(1+x)+(1+x+x^2)=5+6x+x^2=2p-3q$.

### Problem-solving application

**Problem.** Is $S=\{1+x,\;x+x^2,\;1+2x+x^2\}$ linearly independent in $P_2$?

**Strategy.** $\rho_B$ is linear and also one-to-one (only $\mathbf{0}$ has all-zero coordinates). Therefore a dependence relation holds among vectors in $V$ exactly when the same relation holds among their coordinate vectors. We may use any basis, so choose the easiest, $C=\{1,x,x^2\}$:

$$\begin{bmatrix}1&0&1\\1&1&2\\0&1&1\end{bmatrix}\xrightarrow{\text{RREF}}\begin{bmatrix}1&0&1\\0&1&1\\0&0&0\end{bmatrix}$$

The third column has no pivot, so $S$ is **dependent**. The column entries reveal the relation: $1+2x+x^2=(1+x)+(x+x^2)$.

**Your turn.** Use $\rho_C$ to decide whether $3+x^2$ lies in the span of $S$. (Set up an augmented matrix and test for consistency.)

---

## Fundamental Theorem Matrix Representation

Let $T: V \to W$ be a linear transformation between finite-dimensional vector spaces, with ordered bases $B = \{v_1, \dots, v_n\}$ for $V$ and $C = \{w_1, \dots, w_m\}$ for $W$. Every vector $v \in V$ has a unique coordinate representation $[v]_B \in \mathbb{R}^n$, and every $T$ has a unique matrix representation $[T]_C^B$, an $m \times n$ matrix whose $j$-th column is $[T(v_j)]_C$. The Fundamental Theorem of Matrix Representation states:
$$[T(v)]_C = [T]_C^B \, [v]_B.$$

In words: to compute $T(v)$, you may instead coordinatize $v$ into a column vector, multiply by the matrix $[T]_C^B$, and interpret the resulting column vector as coordinates in $C$. This converts an abstract linear map — which might act on polynomials, functions, or matrices — into ordinary matrix-vector multiplication.

**Worked example.** Let $T: P_2 \to P_1$ be differentiation, $T(p) = p'$, with basis $B = \{1, x, x^2\}$ for $P_2$ and $C = \{1, x\}$ for $P_1$. Compute $T(1) = 0$, $T(x) = 1$, $T(x^2) = 2x$, and coordinatize each in $C$: $[0]_C = \binom{0}{0}$, $[1]_C = \binom{1}{0}$, $[2x]_C = \binom{0}{2}$. Stack these as columns:
$$[T]_C^B = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}.$$
Now take $p(x) = 3 + 2x - x^2$, so $[p]_B = (3, 2, -1)^T$. Then
$$[T]_C^B [p]_B = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}\begin{pmatrix} 3 \\ 2 \\ -1 \end{pmatrix} = \begin{pmatrix} 2 \\ -2 \end{pmatrix},$$
which un-coordinatizes to $2(1) + (-2)(x) = 2 - 2x$ — exactly $p'(x)$, confirming the theorem.

**Problem-solving application.** This theorem is what makes computing with linear transformations tractable: once you know $[T]_C^B$, applying $T$ to *any* vector reduces to a single matrix multiplication, without recomputing $T$ from its definition each time. It also explains why composition of linear maps corresponds to matrix multiplication ($[S \circ T] = [S][T]$) and why invertibility of $T$ corresponds to invertibility of $[T]_C^B$. In practice, when solving problems involving differential operators, rotations, or projections, the standard strategy is: build the matrix once from the basis vectors' images, then let matrix algebra — powers, inverses, eigenvalues — do the rest of the work.

---

## Vector Representation Invertible

Let $V$ be a vector space over a field $F$ with ordered basis $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$. Every $\mathbf{v}\in V$ can be written as $\mathbf{v}=a_1\mathbf{v}_1+\cdots+a_n\mathbf{v}_n$. The **vector representation** $\rho_B:V\to F^n$ records these coefficients:

$$\rho_B(\mathbf{v})=(a_1,\dots,a_n)^T$$

**Theorem.** $\rho_B$ is an invertible linear transformation, that is, an isomorphism from $V$ to $F^n$.

**Proof.** *Linearity:* adding two vectors, or scaling one, adds or scales their coefficients in the same way.

*Injective:* if $\rho_B(\mathbf{v})=\mathbf{0}$, then $\mathbf{v}=0\mathbf{v}_1+\cdots+0\mathbf{v}_n=\mathbf{0}$. The kernel is trivial.

*Surjective:* given any $(c_1,\dots,c_n)^T\in F^n$, the vector $c_1\mathbf{v}_1+\cdots+c_n\mathbf{v}_n$ lies in $V$ and has exactly those coordinates.

Therefore $\rho_B$ is invertible, with

$$\rho_B^{-1}\big((c_1,\dots,c_n)^T\big)=c_1\mathbf{v}_1+\cdots+c_n\mathbf{v}_n.\qquad\blacksquare$$

The consequence is that any $n$-dimensional space over $F$ behaves exactly like $F^n$. You can translate a problem into column vectors, solve it, and translate the answer back.

### Worked Example

Let $B=\{1,\;1+x,\;1+x+x^2\}$ be a basis of $P_2$, the polynomials of degree at most 2. Find $\rho_B(3+5x+2x^2)$.

We need

$$c_1(1)+c_2(1+x)+c_3(1+x+x^2)=3+5x+2x^2.$$

Matching coefficients gives $c_1+c_2+c_3=3$, $c_2+c_3=5$, and $c_3=2$. Back-substitution yields $\rho_B(3+5x+2x^2)=(-2,3,2)^T$.

Check with the inverse: $-2+3(1+x)+2(1+x+x^2)=3+5x+2x^2$. ✓

### Problem-Solving Application

**Problem.** Is $\{1+x,\;x+x^2,\;1+2x+x^2\}$ linearly independent in $P_2$?

**Strategy.** Since $\rho_C$ is linear,

$$\rho_C\Big(\sum k_i p_i\Big)=\sum k_i\,\rho_C(p_i).$$

Since it is injective, the left side is zero exactly when $\sum k_ip_i=0$. So the polynomials and their coordinate vectors satisfy the *same* linear relations.

**Solution.** Choose the convenient basis $C=\{1,x,x^2\}$. The coordinate vectors are

$$(1,1,0)^T,\quad(0,1,1)^T,\quad(1,2,1)^T.$$

The third is the sum of the first two, so the set is **dependent**. Translating back with $\rho_C^{-1}$:

$$1+2x+x^2=(1+x)+(x+x^2).$$

**Your turn.** Do these three polynomials span $P_2$? Decide using the rank of the matrix whose columns are their coordinate vectors, and explain why surjectivity of $\rho_C$ justifies your conclusion.

---

## Range Column Space Isomorphism

**Definition.** Let $T: V \to W$ be a linear transformation between finite-dimensional vector spaces over a field $F$, with ordered bases $\beta = \{v_1,\dots,v_n\}$ for $V$ and $\gamma$ for $W$ (where $\dim W = m$). Let $A = [T]_\beta^\gamma$ be the $m \times n$ matrix of $T$, and let $\phi_\gamma(w) = [w]_\gamma$ be the coordinate map.

**Theorem.** The restriction of $\phi_\gamma$ to the range $R(T)$ is an isomorphism onto the column space $\operatorname{Col}(A)$. Hence $R(T) \cong \operatorname{Col}(A)$.

**Proof.** The map $\phi_\gamma: W \to F^m$ is linear and injective, so its restriction to $R(T)$ is too. We need only show that $\phi_\gamma(R(T)) = \operatorname{Col}(A)$. Every $v \in V$ satisfies $[T(v)]_\gamma = A[v]_\beta$. As $v$ ranges over $V$, $x = [v]_\beta$ ranges over all of $F^n$. Therefore

$$\phi_\gamma(R(T)) = \{Ax : x \in F^n\} = \operatorname{Col}(A). \qquad \blacksquare$$

Consequently, $\operatorname{rank}(T) = \operatorname{rank}(A)$. Moreover, applying $\phi_\gamma^{-1}$ to a basis of $\operatorname{Col}(A)$ gives a basis of $R(T)$.

**Worked example.** Define $T: P_2 \to P_2$ by $T(p) = p' + p''$. With $\beta = \gamma = \{1, x, x^2\}$, we have $T(1)=0$, $T(x)=1$, and $T(x^2)=2x+2$. These coordinate vectors form the columns:

$$A = \begin{pmatrix} 0 & 1 & 2 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{pmatrix}$$

The pivots are in columns 2 and 3, so $\{(1,0,0)^T, (2,2,0)^T\}$ is a basis of $\operatorname{Col}(A)$. Translating back into polynomials, $\{1,\ 2+2x\}$ is a basis of $R(T)$. Thus $R(T) = P_1$ and $\operatorname{rank}(T)=2$.

```mermaid
flowchart LR
    V["v in V"] -->|T| R["T(v) in R(T)"]
    V -->|"coordinates in β"| X["x in F^n"]
    X -->|"multiply by A"| C["Ax in Col(A)"]
    R -->|"coordinates in γ"| C
```
*Both paths from $v$ give the same coordinate vector.*

**Problem-solving application.** Is $q(x) = 3 + 4x$ in $R(T)$? Is $x^2$?

Translate each question into a linear system. For $q$, solve $Ax = (3,4,0)^T$. The second row gives $2x_3 = 4$, so $x_3 = 2$. The first row gives $x_2 + 4 = 3$, so $x_2 = -1$. A preimage is therefore $p = -x + 2x^2$. Check: $p' + p'' = (-1+4x) + 4 = 3+4x$.

For $x^2$, the system $Ax = (0,0,1)^T$ has third row $0 = 1$. It is inconsistent, so $x^2 \notin R(T)$.

**Caution.** $\operatorname{Col}(A)$ lives in $F^m$, while $R(T)$ lives in $W$. They are isomorphic, but generally not equal. Also, row reduction changes the column space, so take basis vectors from the pivot columns of the *original* $A$, not its reduced form.
```
