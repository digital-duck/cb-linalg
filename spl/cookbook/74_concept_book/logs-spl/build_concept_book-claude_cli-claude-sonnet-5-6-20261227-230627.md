# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3130 in / 1817 out
- **Latency:** 47645ms
- **Timestamp:** 2026-12-27 23:06:27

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

## Characterization Finite Dim Vector Spaces

**Definition.** An **isomorphism** $T: V \to W$ is a linear map that is bijective. If one exists, we write $V \cong W$, meaning the two spaces have identical linear structure.

**Theorem.** If $V$ is a vector space over $\mathbb{C}$ with $\dim V = n$, then $V \cong \mathbb{C}^n$.

**Proof.** Choose a basis $B = (v_1, \dots, v_n)$ of $V$ and define $T: \mathbb{C}^n \to V$ by

$$T(c_1, \dots, c_n) = c_1v_1 + \cdots + c_nv_n.$$

$T$ is linear by the vector space axioms. It is surjective because $B$ spans $V$. It is injective because $B$ is linearly independent, so $T(c) = 0$ forces $c = 0$. Hence $T$ is an isomorphism. $\blacksquare$

The inverse map $v \mapsto [v]_B$ sends a vector to its **coordinates**. It follows that two finite-dimensional complex spaces are isomorphic exactly when they have the same dimension. The isomorphism depends on the chosen basis, so there is usually no single preferred one.

**Worked example.** Let $\mathcal{P}_2$ be the complex polynomials of degree at most 2. Is $\{1+x,\; x+x^2,\; 1+x^2\}$ a basis?

Using the basis $(1, x, x^2)$, we have $\mathcal{P}_2 \cong \mathbb{C}^3$. Place the coordinate vectors in the columns of a matrix:

$$A = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}, \qquad \det A = 2 \neq 0.$$

The columns form a basis of $\mathbb{C}^3$, so the three polynomials form a basis of $\mathcal{P}_2$.

**Problem-solving application.** Isomorphisms also turn operator equations into matrix equations. Solve $p + p' = x^2$ for $p \in \mathcal{P}_2$.

1. **Translate the operator.** For $p = a + bx + cx^2$, we get $p + p' = (a+b) + (b+2c)x + cx^2$.
2. **Write the system in coordinates.**
$$\begin{pmatrix} 1 & 1 & 0 \\ 0 & 1 & 2 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} a \\ b \\ c \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}$$
3. **Solve by back-substitution.** $c = 1$, $b = -2$, $a = 2$.
4. **Translate back.** $p = 2 - 2x + x^2$.

The matrix has determinant 1, so this solution is unique. In fact, $p + p' = q$ has exactly one solution in $\mathcal{P}_2$ for every $q \in \mathcal{P}_2$.

**Strategy.** Choose a convenient basis, convert to $\mathbb{C}^n$, compute, and convert back. This works for independence, spanning, and linear equations. It does not extend directly to infinite-dimensional spaces, such as the space of all polynomials, which is not isomorphic to any $\mathbb{C}^n$.

---

## Isomorphic Vector Spaces

**Definition.** Let $V$ and $W$ be vector spaces over the same field $F$. A map $T: V \to W$ is **linear** if $T(a\mathbf{u} + b\mathbf{v}) = aT(\mathbf{u}) + bT(\mathbf{v})$ for all $\mathbf{u},\mathbf{v} \in V$ and $a,b \in F$. A linear map that is also bijective is an **isomorphism**. If one exists, $V$ and $W$ are **isomorphic**, written $V \cong W$. An isomorphism relabels vectors while preserving addition and scalar multiplication, so linear independence, spanning, and dimension carry over.

**Theorem.** Finite-dimensional vector spaces over $F$ are isomorphic if and only if $\dim V = \dim W$.

**Proof.** ($\Rightarrow$) Let $T$ be an isomorphism and $\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$ a basis of $V$. The images $T\mathbf{v}_i$ span $W$ because $T$ is surjective. If $\sum c_i T\mathbf{v}_i = \mathbf{0}$, then $T(\sum c_i\mathbf{v}_i) = \mathbf{0}$. Injectivity gives $\sum c_i\mathbf{v}_i = \mathbf{0}$, so every $c_i = 0$. Thus the images form a basis of $W$.

($\Leftarrow$) If both spaces have dimension $n$, sending each vector to its coordinates in a chosen basis gives $V \cong F^n$ and $W \cong F^n$. Composing one isomorphism with the inverse of the other gives $V \cong W$. $\blacksquare$

**Worked example.** Let $P_2$ be the real polynomials of degree at most 2. Define $T: P_2 \to \mathbb{R}^3$ by

$$T(a + bx + cx^2) = (a,b,c).$$

$T$ preserves sums and scalar multiples. It is injective, since $T(p) = \mathbf{0}$ forces $p = 0$, and surjective, since every triple comes from a polynomial. Hence $P_2 \cong \mathbb{R}^3$.

**Problem-solving application.** Are $p_1 = 1+x$, $p_2 = x+x^2$, and $p_3 = 1+2x+x^2$ linearly independent?

Translate them into $\mathbb{R}^3$ and place the coordinate vectors in columns:

$$A = \begin{pmatrix}1&0&1\\1&1&2\\0&1&1\end{pmatrix}$$

Row reduction gives rank 2, so the vectors are dependent. The third column is the sum of the first two, and applying $T^{-1}$ yields $p_3 = p_1 + p_2$. Their span therefore has dimension 2.

**Strategy.** To solve a problem in an unfamiliar $n$-dimensional space, choose a basis, convert to coordinates in $F^n$, compute with matrices, and translate the answer back. To show two spaces are *not* isomorphic, compare dimensions: the space $M_{2\times 2}$ of real $2 \times 2$ matrices has dimension 4, so it cannot be isomorphic to $\mathbb{R}^3$.
```
