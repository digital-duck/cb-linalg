# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1034 in / 580 out
- **Latency:** 18312ms
- **Timestamp:** 2026-12-27 22:04:56

## Output

```output


---

## Square Matrix

**Definition.** A matrix $A$ is **square** if it has the same number of rows and columns, $A \in \mathbb{R}^{n \times n}$; we say it has *order* $n$. Its entries $a_{ij}$ with $i = j$ form the **main diagonal**, and their sum is the **trace**, $\operatorname{tr}(A) = \sum_{i=1}^{n} a_{ii}$.

Squareness matters because $A$ maps $\mathbb{R}^n$ back into $\mathbb{R}^n$. This makes powers $A^k$ defined, and it is why determinants, eigenvalues, and two-sided inverses are defined for square matrices. $A$ is **invertible** if some $B$ satisfies $AB = BA = I_n$, where $I_n$ has 1s on the diagonal and 0s elsewhere.

**Theorem ($2 \times 2$ inverse).** Let $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ and $\det A = ad - bc$. Then $A$ is invertible exactly when $\det A \neq 0$.

*Proof.* Let $C = \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$. Direct multiplication gives $AC = CA = (\det A)I_2$. If $\det A \neq 0$, then $C/\det A$ is the inverse. If $\det A = 0$ and an inverse $B$ existed, then $C = (BA)C = B(AC) = 0$. That forces $a=b=c=d=0$, so $A = 0$, which cannot satisfy $BA = I_2$. $\blacksquare$

**Worked example.** Let $A = \begin{pmatrix} 3 & 1 \\ 4 & 2 \end{pmatrix}$.

- Order: $2$
- Trace: $3 + 2 = 5$
- Determinant: $(3)(2) - (1)(4) = 2 \neq 0$
- Inverse: $A^{-1} = \tfrac12\begin{pmatrix} 2 & -1 \\ -4 & 3 \end{pmatrix}$

Check the first row of $AA^{-1}$: $\tfrac12(6-4,\ -3+3) = (1, 0)$, as required.

**Problem-solving application.** A café sells small and large coffee blends. A small bag uses 3 units of arabica and a large bag uses 1. For robusta, the amounts are 4 and 2. If exactly 90 units of arabica and 140 of robusta are used, how many bags of each were made?

With $x$ small and $y$ large bags, the system is $A\mathbf{x} = \mathbf{b}$:

$$\begin{pmatrix} 3 & 1 \\ 4 & 2 \end{pmatrix}\begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 90 \\ 140 \end{pmatrix}$$

There are two unknowns and two constraints, so the coefficient matrix is square. Since $\det A \neq 0$, there is exactly one solution:

$$\mathbf{x} = A^{-1}\mathbf{b} = \tfrac12\begin{pmatrix} 2(90) - 140 \\ -4(90) + 3(140) \end{pmatrix} = \begin{pmatrix} 20 \\ 30 \end{pmatrix}$$

The café made **20 small and 30 large bags**.

**Strategy.** Being square does not guarantee a unique solution. Check the determinant first. If it is zero, the system has either no solution or infinitely many, and row reduction will tell you which.

---

## Submatrix

**Definition.** A *submatrix* of an $m \times n$ matrix $A$ is any matrix obtained by deleting some (possibly none) of the rows and columns of $A$, keeping the remaining entries in their original order. One especially important case is $A(i|j)$, the $(m-1)\times(n-1)$ matrix left after deleting row $i$ and column $j$ (for $m, n \ge 2$). Its entries are

$$
[A(i|j)]_{rs} = a_{r's'}, \quad r' = \begin{cases} r & r<i \\ r+1 & r\ge i\end{cases}, \quad s' = \begin{cases} s & s<j \\ s+1 & s \ge j. \end{cases}
$$

When $A$ is square, $\det A(i|j)$ is the **minor** of $a_{ij}$, and $C_{ij} = (-1)^{i+j}\det A(i|j)$ is its **cofactor**. These give the **Laplace expansion** along any row $i$ of an $n\times n$ matrix:

$$
\det A = \sum_{j=1}^{n} (-1)^{i+j} a_{ij} \det A(i|j).
$$

The formula also holds down any column. It reduces one $n \times n$ determinant to at most $n$ determinants of size $n-1$.

**Worked example.** Let

$$
A=\begin{pmatrix}2&1&3\\0&4&0\\5&2&1\end{pmatrix}.
$$

To form $A(2|3)$, cross out row 2 and column 3:

$$
A(2|3)=\begin{pmatrix}2&1\\5&2\end{pmatrix}, \qquad \det A(2|3) = 4-5=-1.
$$

The cofactor is $C_{23} = (-1)^{5}(-1) = 1$. Note that $a_{23}=0$: the entry's value has no effect on its own submatrix.

**Problem-solving application.** *Find $\det A$ with as little work as possible.*

Strategy: expand along the row or column with the most zeros. Row 2 is $(0,4,0)$, so only the $j=2$ term survives:

$$
\det A = (-1)^{2+2}(4)\det\begin{pmatrix}2&3\\5&1\end{pmatrix} = 4(2-15) = -52.
$$

**Cost check.** If $T(n)$ counts the multiplications in a full recursive expansion, then $T(n)=nT(n-1)+n$ with $T(1)=0$, so $T(n)$ grows like $n!$. Zeros prune whole branches. For large dense matrices, use row reduction instead, which takes $O(n^3)$ operations.

**Try it.** For which $k$ is $B=\begin{pmatrix}1&k&0\\2&3&0\\4&5&6\end{pmatrix}$ singular? Expanding down column 3 gives $\det B = 6\det B(3|3) = 6(3-2k)$. Therefore $B$ is singular exactly when $k = \tfrac{3}{2}$.

---

## Determinant Definition

The **determinant** is a function that assigns a single scalar, written $\det A$ or $|A|$, to each square $n\times n$ matrix $A=(a_{ij})$. It is defined recursively on the size $n$.

**Base case** ($n=1$): $\det[a_{11}] = a_{11}$.

**Recursive step** ($n\ge 2$): let $M_{1j}$ be the $(n-1)\times(n-1)$ submatrix obtained by deleting row $1$ and column $j$ of $A$. Then

$$\det A=\sum_{j=1}^{n}(-1)^{1+j}\,a_{1j}\,\det M_{1j}.$$

The number $C_{1j}=(-1)^{1+j}\det M_{1j}$ is called the **cofactor** of $a_{1j}$, and the formula is the **cofactor expansion** along row 1. For $n=2$ it gives

$$\det\begin{bmatrix}a&b\\c&d\end{bmatrix}=ad-bc.$$

A fundamental theorem (Laplace expansion) states that expanding along *any* row or column gives the same value, using the sign $(-1)^{i+j}$ for entry $a_{ij}$.

### Worked Example

Compute $\det A$ for

$$A=\begin{bmatrix}2&1&3\\0&-1&4\\5&2&1\end{bmatrix}.$$

Expanding along row 1, with signs $+,-,+$:

$$\det A = 2\begin{vmatrix}-1&4\\2&1\end{vmatrix}-1\begin{vmatrix}0&4\\5&1\end{vmatrix}+3\begin{vmatrix}0&-1\\5&2\end{vmatrix}$$

$$=2(-9)-1(-20)+3(5)=17.$$

### Problem-Solving Application

**Problem.** For which values of $k$ is $B$ *not* invertible?

$$B=\begin{bmatrix}k&2&0\\3&k&0\\7&1&4\end{bmatrix}$$

**Strategy.** A square matrix is invertible exactly when its determinant is nonzero, so solve $\det B=0$. Column 3 has two zeros, so expand along it. Only the entry $4$, in position $(3,3)$, contributes:

$$\det B = (-1)^{3+3}\,(4)\begin{vmatrix}k&2\\3&k\end{vmatrix}=4(k^2-6).$$

Therefore $B$ is singular precisely when $k=\pm\sqrt{6}$.

**Cost check.** Cofactor expansion of an $n\times n$ determinant requires $n$ determinants of size $n-1$. Its running time therefore satisfies $T(n)=n\,T(n-1)+O(n)$, which grows on the order of $n!$. Use it for small or sparse matrices. For large dense ones, row reduction to triangular form takes only $O(n^3)$ arithmetic operations: the determinant is then the product of the diagonal entries, adjusted for any row swaps or scalings.

---

## Minor And Cofactor

**Definition.** Let $A=[a_{ij}]$ be an $n\times n$ matrix with $n\ge 2$. The **minor** $M_{ij}$ is the determinant of the $(n-1)\times(n-1)$ submatrix left after deleting row $i$ and column $j$. The **cofactor** attaches a position-dependent sign:

$$C_{ij}=(-1)^{i+j}M_{ij}$$

The signs form a checkerboard, starting with $+$ in the top-left corner:

$$\begin{bmatrix}+&-&+\\-&+&-\\+&-&+\end{bmatrix}$$

**Why they matter (Laplace expansion).** For any fixed row $i$,

$$\det A=\sum_{j=1}^{n}a_{ij}C_{ij},$$

and the analogous sum down any column gives the same value. This reduces one $n\times n$ determinant to $n$ smaller ones.

**Worked example.** Find $C_{12}$ and $C_{22}$ for

$$A=\begin{bmatrix}2&1&3\\4&0&-1\\5&0&6\end{bmatrix}$$

Delete row 1 and column 2:

$$M_{12}=\det\begin{bmatrix}4&-1\\5&6\end{bmatrix}=24-(-5)=29,\qquad C_{12}=(-1)^{3}(29)=-29$$

Delete row 2 and column 2:

$$M_{22}=\det\begin{bmatrix}2&3\\5&6\end{bmatrix}=12-15=-3,\qquad C_{22}=(-1)^{4}(-3)=-3$$

Note that a cofactor's sign depends on both the checkerboard *and* the minor's own sign.

**Problem-solving application.**

*Problem 1: Compute $\det A$ efficiently.* Column 2 contains two zeros, so expand along it:

$$\det A = a_{12}C_{12}+a_{22}C_{22}+a_{32}C_{32}=(1)(-29)+0+0=-29$$

Only one minor was needed. **Strategy:** choose the row or column with the most zeros.

*Problem 2: For which $k$ is $B$ singular (non-invertible)?*

$$B=\begin{bmatrix}k&2&1\\0&3&0\\4&5&k\end{bmatrix}$$

Expand along row 2, whose only nonzero entry is $b_{22}=3$:

$$\det B=3\,C_{22}=3\det\begin{bmatrix}k&1\\4&k\end{bmatrix}=3(k^2-4)$$

A matrix is singular exactly when its determinant is zero, so $k=\pm 2$.

**Beyond determinants.** Collecting all cofactors into a matrix and transposing it gives the **adjugate**. When $\det A\neq 0$,

$$A^{-1}=\frac{1}{\det A}\operatorname{adj}(A)$$

For the matrix $A$ above, $(A^{-1})_{21}=C_{12}/\det A=1$. Notice the swapped indices caused by the transpose.

**Cost check.** Full recursive expansion satisfies $T(n)=n\,T(n-1)+\Theta(n)$ (counting only the work to combine terms beyond the recursive calls), so $T(n)=\Theta(n!)$. Cofactors are excellent for small, sparse, or symbolic matrices. For large numerical ones, use row reduction, which takes $O(n^3)$ arithmetic operations.
```
