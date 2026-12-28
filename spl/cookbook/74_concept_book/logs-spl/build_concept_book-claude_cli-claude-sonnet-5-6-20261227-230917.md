# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3163 in / 1827 out
- **Latency:** 50750ms
- **Timestamp:** 2026-12-27 23:09:17

## Output

```output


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

## Change Of Basis Matrix

**Definition.** Let $B=\{\mathbf b_1,\dots,\mathbf b_n\}$ and $C=\{\mathbf c_1,\dots,\mathbf c_n\}$ be ordered bases of a vector space $V$. The **change of basis matrix** from $B$ to $C$ is the matrix of the identity map $I:V\to V$, using $B$ for inputs and $C$ for outputs:

$$P_{C\leftarrow B}=[I]_B^C=\big[\,[\mathbf b_1]_C\;\cdots\;[\mathbf b_n]_C\,\big]$$

Each column is an *old* basis vector written in *new* coordinates.

**Theorem.** For every $\mathbf v\in V$, $[\mathbf v]_C=P_{C\leftarrow B}[\mathbf v]_B$.

*Proof.* Write $\mathbf v=\sum_j x_j\mathbf b_j$. Taking coordinates is linear, so $[\mathbf v]_C=\sum_j x_j[\mathbf b_j]_C$, which is exactly the matrix above times $(x_1,\dots,x_n)^T$. $\qquad\blacksquare$

Since converting from $B$ to $C$ and back changes nothing, $P_{C\leftarrow B}$ is invertible, with inverse $P_{B\leftarrow C}$.

### Worked example

In $\mathbb R^2$, let $B=\{(1,1),(1,-1)\}$ and $C=\{(1,0),(1,1)\}$. Express each vector of $B$ in terms of $C$:

$$(1,1)=0(1,0)+1(1,1),\qquad (1,-1)=2(1,0)-1(1,1)$$

Therefore

$$P_{C\leftarrow B}=\begin{bmatrix}0&2\\1&-1\end{bmatrix}$$

If $[\mathbf v]_B=(3,1)^T$, then $[\mathbf v]_C=P_{C\leftarrow B}(3,1)^T=(2,2)^T$.

**Check:** $3(1,1)+1(1,-1)=(4,2)$, and $2(1,0)+2(1,1)=(4,2)$.

### Problem-solving application

**Problem.** Rewrite $p(t)=3+5t+4t^2$ in powers of $(1+t)$.

**Strategy.** Let $E=\{1,t,t^2\}$ and $C=\{1,\,1+t,\,(1+t)^2\}$. The easy matrix to write down is $P_{E\leftarrow C}$, because the vectors of $C$ expand directly into $E$. We need the reverse direction, so we solve $P_{E\leftarrow C}\,\mathbf x=[p]_E$:

$$\begin{bmatrix}1&1&1\\0&1&2\\0&0&1\end{bmatrix}\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}3\\5\\4\end{bmatrix}$$

Back-substitution gives $x_3=4$, $x_2=-3$, and $x_1=2$. Hence

$$p(t)=2-3(1+t)+4(1+t)^2$$

Solving the system is more efficient than computing the full inverse when you only need to convert one vector.

**General tip.** When neither basis is standard, route through a standard basis $E$:

$$P_{C\leftarrow B}=(P_{E\leftarrow C})^{-1}P_{E\leftarrow B}$$

In practice, row-reduce $[\,P_{E\leftarrow C}\mid P_{E\leftarrow B}\,]$ to $[\,I\mid P_{C\leftarrow B}\,]$.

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

## Eigenvalue Eigenvector Linear Transformation

**Definition.** Let $T: V \to V$ be a linear transformation on a vector space $V$. A nonzero vector $v \in V$ is an **eigenvector** of $T$ if there exists a scalar $\lambda$ such that
$$
T(v) = \lambda v.
$$
The scalar $\lambda$ is the corresponding **eigenvalue**. Geometrically, $T$ does not rotate or distort $v$ — it only stretches, shrinks, or flips it along the same line. For a matrix representation $A$ of $T$ (relative to some basis), the condition becomes $Av = \lambda v$, equivalently $(A - \lambda I)v = 0$. Since $v \neq 0$, this forces $A - \lambda I$ to be singular, so eigenvalues are exactly the roots of the **characteristic polynomial**
$$
\det(A - \lambda I) = 0.
$$

**Worked example.** Let $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$. The characteristic equation is
$$
\det\begin{pmatrix} 2-\lambda & 1 \\ 1 & 2-\lambda \end{pmatrix} = (2-\lambda)^2 - 1 = \lambda^2 - 4\lambda + 3 = 0,
$$
giving $\lambda_1 = 1$, $\lambda_2 = 3$. For $\lambda_1 = 1$: solve $(A - I)v = 0$, i.e. $\begin{pmatrix}1 & 1\\ 1 & 1\end{pmatrix}v = 0$, yielding $v_1 = (1, -1)$. For $\lambda_2 = 3$: $\begin{pmatrix}-1 & 1\\ 1 & -1\end{pmatrix}v = 0$, yielding $v_2 = (1, 1)$. Check: $Av_2 = (2+1, 1+2) = (3,3) = 3v_2$. ✓

**Problem-solving application.** Eigenvalues/eigenvectors let you decouple a coupled system into independent scalar behaviors. If $A$ is diagonalizable, write $A = PDP^{-1}$ where columns of $P$ are eigenvectors and $D = \text{diag}(\lambda_1, \lambda_2, \dots)$. Then $A^n = PD^nP^{-1}$, turning an otherwise expensive repeated matrix multiplication into raising scalars to a power — essential for solving systems of linear differential equations, analyzing long-run behavior of Markov chains, and computing population or financial growth models iterated many steps into the future. The key diagnostic skill: once you find $\lambda$, finding $v$ is just solving a homogeneous linear system $(A-\lambda I)v=0$, which you already know how to do via row reduction.

```mermaid
flowchart LR
    A["Matrix A"] --> B["Characteristic polynomial: det(A - λI) = 0"]
    B --> C["Solve for eigenvalues λ"]
    C --> D["For each λ, solve (A - λI)v = 0"]
    D --> E["Eigenvectors v"]
    E --> F["Diagonalization A = PDP^-1"]
    F --> G["Fast computation of A^n, dynamics, stability"]
```
*How eigenvalues and eigenvectors are computed from a matrix and then used to simplify repeated transformations.*

---

## Matrix Representation And Similarity

Let $T: V \to V$ be a linear map and $\mathcal{B} = \{b_1, \dots, b_n\}$ a basis of $V$. The **matrix representation** $[T]_{\mathcal{B}}$ is the $n \times n$ matrix whose $j$-th column is the coordinate vector $[T(b_j)]_{\mathcal{B}}$. It satisfies $[T(v)]_{\mathcal{B}} = [T]_{\mathcal{B}}[v]_{\mathcal{B}}$.

Matrices $A$ and $C$ are **similar** if $C = P^{-1}AP$ for some invertible $P$.

**Theorem.** If $\mathcal{B}$ and $\mathcal{C}$ are bases of $V$, and $P$ has columns $[c_j]_{\mathcal{B}}$, then $[T]_{\mathcal{C}} = P^{-1}[T]_{\mathcal{B}}P$.

**Proof.** $P$ converts $\mathcal{C}$-coordinates to $\mathcal{B}$-coordinates: $[v]_{\mathcal{B}} = P[v]_{\mathcal{C}}$. Therefore, for every $v$,

$$P^{-1}[T]_{\mathcal{B}}P[v]_{\mathcal{C}} = P^{-1}[T]_{\mathcal{B}}[v]_{\mathcal{B}} = P^{-1}[T(v)]_{\mathcal{B}} = [T(v)]_{\mathcal{C}}.$$

This is exactly the defining property of $[T]_{\mathcal{C}}$. $\blacksquare$

### Worked Example

Let $T(x,y) = (4x-2y,\; x+y)$. In the standard basis,

$$A = \begin{pmatrix} 4 & -2 \\ 1 & 1 \end{pmatrix}.$$

Choose the new basis $c_1 = (1,1)$, $c_2 = (2,1)$. Then

$$P = \begin{pmatrix} 1 & 2 \\ 1 & 1 \end{pmatrix}, \qquad P^{-1} = \begin{pmatrix} -1 & 2 \\ 1 & -1 \end{pmatrix},$$

and

$$D = P^{-1}AP = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}.$$

The new matrix is diagonal because $T(c_1) = 2c_1$ and $T(c_2) = 3c_2$: these basis vectors are **eigenvectors**. In this basis, $T$ simply stretches two directions.

### Problem-Solving Application

**Problem 1: Compute $A^5$.** Since $A = PDP^{-1}$, the inner factors $P^{-1}P$ cancel in the product, giving $A^5 = PD^5P^{-1}$:

$$A^5 = \begin{pmatrix} 1 & 2 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 32 & 0 \\ 0 & 243 \end{pmatrix}\begin{pmatrix} -1 & 2 \\ 1 & -1 \end{pmatrix} = \begin{pmatrix} 454 & -422 \\ 211 & -179 \end{pmatrix}.$$

**Problem 2: Could $M = \begin{pmatrix} 1 & 0 \\ 0 & 4 \end{pmatrix}$ also represent $T$?** Similar matrices share determinant, trace, and characteristic polynomial. For instance,

$$\det(P^{-1}AP) = \det(P^{-1})\det(A)\det(P) = \det(A).$$

Here $\operatorname{tr}(M) = 5 = \operatorname{tr}(A)$, but $\det(M) = 4 \neq 6 = \det(A)$. So $M$ cannot represent $T$ in any basis.

**Caution:** matching invariants do not guarantee similarity. $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ and $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ have the same characteristic polynomial, yet they are not similar, since $P^{-1}IP = I$ for every invertible $P$.

---

## Eigenvalues Eigenvectors Representations

**Definition.** Let $V$ be an $n$-dimensional vector space over a field $F$, and let $T: V \to V$ be linear. A nonzero $v \in V$ is an **eigenvector** of $T$ with **eigenvalue** $\lambda \in F$ if $T(v) = \lambda v$. No basis appears in this definition.

To compute, choose an ordered basis $B$. The coordinate map $\rho_B: V \to F^n$ sends $v$ to its coordinate vector, and the representation $A = [T]_B$ satisfies $\rho_B(T(v)) = A\,\rho_B(v)$.

**Theorem.** $T(v) = \lambda v$ with $v \neq 0$ if and only if $A\rho_B(v) = \lambda \rho_B(v)$ with $\rho_B(v) \neq 0$.

**Proof.** Since $\rho_B$ is linear and one-to-one,

$$T(v) = \lambda v \iff \rho_B(T(v)) = \lambda\rho_B(v) \iff A\rho_B(v) = \lambda\rho_B(v),$$

and $v \neq 0 \iff \rho_B(v) \neq 0$. $\qquad\blacksquare$

Thus every representation of $T$ has the same eigenvalues. The eigenvectors' coordinates change with $B$, but they describe the same vectors in $V$.

**Worked example.** On polynomials of degree at most 1, let $T(a+bx) = b + ax$. With $B = (1, x)$,

$$A = \begin{pmatrix}0&1\\1&0\end{pmatrix}, \qquad \det(A-\lambda I) = \lambda^2 - 1,$$

so $\lambda = \pm 1$. The eigenvectors of $A$ are nonzero multiples of $(1,1)^T$ and $(1,-1)^T$. Applying $\rho_B^{-1}$ gives the eigenvectors of $T$: multiples of $1+x$ and $1-x$.

Now take $C = (1+x,\ 1-x)$. Since $T(1+x) = 1+x$ and $T(1-x) = -(1-x)$,

$$[T]_C = \begin{pmatrix}1&0\\0&-1\end{pmatrix}.$$

The eigenvalues are unchanged, while the eigenvectors now have coordinates along $(1,0)^T$ and $(0,1)^T$.

**Problem-solving application.** Compute $T^{101}(3+x)$.

*Strategy:* use coordinates in an eigenvector basis, where applying $T$ only scales each component.

1. Decompose: $3 + x = 2(1+x) + 1(1-x)$.
2. Apply eigenvalues: $T^{101}(3+x) = 2(1)^{101}(1+x) + (-1)^{101}(1-x)$.
3. Simplify: $2(1+x) - (1-x) = 1 + 3x$.

In general, if $V$ has a basis of eigenvectors $v_i$ and $v = \sum c_i v_i$, then $T^k(v) = \sum c_i \lambda_i^k v_i$. Such a basis need not exist: $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ has only one independent eigenvector. Also, over $\mathbb{R}$, a plane rotation by $90^\circ$ has none.

```mermaid
flowchart LR
    v["Eigenvector v in V"] -->|"apply T"| Tv["λv in V"]
    v -->|"coordinates in basis B"| x["Eigenvector x in Fⁿ"]
    Tv -->|"coordinates in basis B"| Ax["λx in Fⁿ"]
    x -->|"multiply by A"| Ax
```

*Both routes from $v$ give the same coordinate vector, so eigenvectors of $T$ correspond to eigenvectors of $A$ with the same eigenvalue.*
```
