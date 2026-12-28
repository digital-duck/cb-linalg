# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2086 in / 1239 out
- **Latency:** 32197ms
- **Timestamp:** 2026-12-27 23:10:08

## Output

```output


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

## Triangular Matrix

A square matrix $A = [a_{ij}]$ is **upper triangular** if $a_{ij} = 0$ whenever $i > j$, and **lower triangular** if $a_{ij} = 0$ whenever $i < j$. Entries on or beyond the other side of the diagonal may take any value, including zero. A diagonal matrix is both upper and lower triangular.

**Theorem.** The determinant of an $n \times n$ triangular matrix is the product of its diagonal entries:

$$\det(A) = \prod_{i=1}^{n} a_{ii}$$

*Proof (upper triangular case).* Use induction on $n$. The case $n=1$ is immediate. For $n>1$, expand along the first column, whose only possible nonzero entry is $a_{11}$. Then $\det(A) = a_{11}\det(M_{11})$, where $M_{11}$ (delete row 1 and column 1) is again upper triangular. By induction, $\det(M_{11}) = a_{22}\cdots a_{nn}$. The lower triangular case follows because $\det(A^T)=\det(A)$. $\blacksquare$

Consequently, a triangular matrix is invertible exactly when every diagonal entry is nonzero.

### Worked Example

Solve $U\mathbf{x} = \mathbf{b}$, where

$$U = \begin{bmatrix} 2 & 1 & -1 \\ 0 & 3 & 2 \\ 0 & 0 & 4 \end{bmatrix}, \quad \mathbf{b} = \begin{bmatrix} -3 \\ 0 \\ 12 \end{bmatrix}$$

Since $\det(U) = 2 \cdot 3 \cdot 4 = 24 \neq 0$, there is a unique solution. Apply **back substitution**, working from the bottom row up:

1. $4x_3 = 12$, so $x_3 = 3$.
2. $3x_2 + 2(3) = 0$, so $x_2 = -2$.
3. $2x_1 + (-2) - 3 = -3$, so $x_1 = 1$.

Lower triangular systems are solved the same way from the top down (**forward substitution**). Either method takes $n^2$ arithmetic operations, or $O(n^2)$, compared with $O(n^3)$ for Gaussian elimination on a general dense matrix.

### Problem-Solving Application

This speed motivates **LU decomposition**: factor $A = LU$, with $L$ lower and $U$ upper triangular. Then $A\mathbf{x}=\mathbf{b}$ becomes two easy systems: $L\mathbf{y}=\mathbf{b}$, then $U\mathbf{x}=\mathbf{y}$.

For example,

$$A = \begin{bmatrix} 2 & 1 \\ 6 & 7 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 3 & 1 \end{bmatrix}\begin{bmatrix} 2 & 1 \\ 0 & 4 \end{bmatrix}, \quad \mathbf{b} = \begin{bmatrix} 5 \\ 23 \end{bmatrix}$$

Forward substitution gives $y_1 = 5$ and $y_2 = 23 - 3(5) = 8$. Back substitution gives $x_2 = 2$ and $x_1 = (5-2)/2 = 1.5$.

The payoff grows when one matrix has many right-hand sides, as when testing different loads on the same structure. You factor once at $O(n^3)$ cost, then solve each new case in only $O(n^2)$. Not every invertible matrix has an LU factorization without row swaps, so numerical software typically computes $PA = LU$, where $P$ is a permutation matrix.

**Try it:** Reuse $L$ and $U$ to solve $A\mathbf{x} = (4, 16)^T$. You should get $\mathbf{x} = (1.5, 1)^T$.

---

## Upper Triangular Matrix Representation

**Definition.** Let $V$ be an $n$-dimensional vector space over $\mathbb{C}$ (or any algebraically closed field) and $T: V \to V$ linear. A basis $\mathcal{B} = (v_1, \dots, v_n)$ gives an **upper triangular representation** if $[T]_{\mathcal{B}}$ has only zeros below the diagonal. Equivalently,

$$T v_k \in \operatorname{span}(v_1, \dots, v_k) \quad \text{for each } k.$$

**Theorem.** Such a basis always exists, and the diagonal entries are the eigenvalues of $T$, repeated according to algebraic multiplicity.

**Proof.** Induct on $n$; the case $n=1$ is immediate. Since $\mathbb{C}$ is algebraically closed, $T$ has an eigenvector $v_1$ with $Tv_1 = \lambda_1 v_1$. Let $U = \operatorname{span}(v_1)$. Then $T$ induces a map on the $(n-1)$-dimensional quotient $V/U$. By induction, that map is upper triangular in some basis $(v_2 + U, \dots, v_n + U)$. Hence $Tv_k \in \operatorname{span}(v_1, \dots, v_k)$. Finally, $\det(T - xI) = \prod_i (a_{ii} - x)$ for a triangular matrix, so the diagonal entries $a_{ii}$ are exactly the eigenvalues. $\blacksquare$

Over $\mathbb{R}$, the theorem requires the characteristic polynomial to split into real linear factors.

**Worked example.** Let $A = \begin{pmatrix} 3 & 1 \\ -1 & 1 \end{pmatrix}$. The characteristic polynomial is $(\lambda - 2)^2$. Solving $(A - 2I)v = 0$ gives only multiples of $v_1 = (1,-1)^T$, so $A$ is *not* diagonalizable. Extend to a basis with $v_2 = (1,0)^T$. Then

$$Av_2 = (3,-1)^T = v_1 + 2v_2.$$

With $P = [v_1 \; v_2]$,

$$P^{-1}AP = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}.$$

**Problem-solving application.** Compute $A^{10}$. Write $P^{-1}AP = 2I + N$, where $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ and $N^2 = 0$. Because $2I$ and $N$ commute, the binomial theorem leaves only two terms:

$$(2I+N)^{10} = 2^{10}I + 10\cdot 2^9 N.$$

Converting back, using $PNP^{-1} = A - 2I$:

$$A^{10} = 2^{10}I + 10 \cdot 2^9 (A - 2I) = \begin{pmatrix} 6144 & 5120 \\ -5120 & -4096 \end{pmatrix}.$$

**Strategy.** When diagonalization fails, triangularize: find an eigenvector, extend to a basis, and repeat on the remaining block. The diagonal immediately gives $\operatorname{tr} T = \sum \lambda_i$ and $\det T = \prod \lambda_i$.
```
