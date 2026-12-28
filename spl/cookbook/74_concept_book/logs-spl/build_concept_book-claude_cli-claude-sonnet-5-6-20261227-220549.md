# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 4140 in / 2217 out
- **Latency:** 60097ms
- **Timestamp:** 2026-12-27 22:05:49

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

## Determinant Expansion About Rows

The determinant of an $n \times n$ matrix $A$ is often defined by expanding along the first row, but **any** row works. The **minor** $M_{ij}$ is the determinant of the submatrix left after deleting row $i$ and column $j$ of $A$. The **cofactor** is $C_{ij} = (-1)^{i+j}M_{ij}$.

**Theorem (Laplace expansion about row $i$).** For any fixed row $i$,

$$\det A = \sum_{j=1}^{n} a_{ij}C_{ij} = \sum_{j=1}^{n} (-1)^{i+j} a_{ij} M_{ij}.$$

**Why it works.** Move row $i$ to the top using $i-1$ swaps of adjacent rows, which preserves the order of the other rows. Each swap flips the sign of the determinant. Expanding the new matrix along its first row uses the same entries $a_{ij}$ and minors $M_{ij}$, so

$$\det A = (-1)^{i-1}\sum_{j=1}^{n} (-1)^{1+j}a_{ij}M_{ij}.$$

The exponents combine to $i+j$, giving the theorem.

The signs form a checkerboard. For a $3\times 3$ matrix:

$$\begin{pmatrix} + & - & + \\ - & + & - \\ + & - & + \end{pmatrix}$$

### Worked Example

Compute $\det A$ for

$$A = \begin{pmatrix} 2 & 1 & 3 \\ 0 & 4 & 0 \\ 5 & 2 & 1 \end{pmatrix}.$$

Row 2 has two zeros, so two terms vanish. The surviving entry, $a_{22}=4$, has sign $(-1)^{2+2}=+1$:

$$\det A = 4\begin{vmatrix} 2 & 3 \\ 5 & 1 \end{vmatrix} = 4(2-15) = -52.$$

Expanding along row 1 gives the same value but requires more work.

### Problem-Solving Application

**Problem.** For which value of $k$ is $B$ *not* invertible?

$$B = \begin{pmatrix} 1 & 2 & k \\ 3 & 0 & 0 \\ k & 1 & 2 \end{pmatrix}$$

**Strategy.** A square matrix is singular exactly when its determinant is zero. Choose the row with the most zeros, here row 2.

**Solution.** Only $a_{21}=3$ contributes, and its sign is $(-1)^{2+1}=-1$:

$$\det B = -3\begin{vmatrix} 2 & k \\ 1 & 2 \end{vmatrix} = -3(4-k) = 3k-12.$$

Setting $3k - 12 = 0$ gives $k = 4$.

**Efficiency tip.** Full cofactor expansion of a general $n\times n$ determinant takes on the order of $n!$ operations. Zeros prune whole branches of this recursion. For large dense matrices, use row reduction instead, which takes on the order of $n^3$ operations.

**Try it.** Evaluate $\det B$ along row 1 and confirm that you again get $3k-12$.

---

## Determinant Of Transpose

The **transpose** $A^T$ of a square matrix $A$ is formed by turning its rows into columns, so that $(A^T)_{ij} = a_{ji}$.

**Theorem.** For every $n \times n$ matrix $A$, $\det(A^T) = \det(A)$.

**Proof.** The Leibniz formula sums over all permutations $\sigma$ of $\{1,\dots,n\}$:

$$\det(A) = \sum_{\sigma} \operatorname{sgn}(\sigma) \prod_{i=1}^{n} a_{i,\sigma(i)}$$

Applying it to $A^T$ gives

$$\det(A^T) = \sum_{\sigma} \operatorname{sgn}(\sigma) \prod_{i=1}^{n} a_{\sigma(i),i}$$

Set $j = \sigma(i)$ and reorder the factors: each product becomes $\prod_{j} a_{j,\sigma^{-1}(j)}$. Since $\operatorname{sgn}(\sigma^{-1}) = \operatorname{sgn}(\sigma)$, and $\sigma^{-1}$ runs over every permutation exactly once as $\sigma$ does, the sum equals $\det(A)$. $\blacksquare$

The key consequence is that **every determinant rule about rows also holds for columns**.

### Worked example

Let

$$A = \begin{pmatrix} 2 & 0 & 0 \\ 7 & 3 & 1 \\ 5 & 4 & 2 \end{pmatrix}, \qquad A^T = \begin{pmatrix} 2 & 7 & 5 \\ 0 & 3 & 4 \\ 0 & 1 & 2 \end{pmatrix}$$

Expanding $A$ along its first **row**:

$$\det(A) = 2(3\cdot 2 - 1\cdot 4) = 4$$

Expanding $A^T$ along its first **column**:

$$\det(A^T) = 2(3\cdot 2 - 4\cdot 1) = 4$$

The two calculations use the same numbers, mirrored across the diagonal.

### Problem-solving application

**Problem.** A matrix $K$ is *skew-symmetric* if $K^T = -K$. Show that every skew-symmetric matrix of odd size is singular.

**Strategy.** We know nothing about individual entries, so relate $\det(K)$ to itself using the transpose.

**Solution.**

$$\det(K) = \det(K^T) = \det(-K) = (-1)^n \det(K)$$

The last step factors $-1$ out of each of the $n$ rows. If $n$ is odd, then $\det(K) = -\det(K)$, so $\det(K) = 0$. Therefore $K$ has no inverse.

For even $n$, the equation reduces to $\det(K) = \det(K)$ and tells us nothing. For example, $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ has determinant $1$.

**Your turn.** A real matrix $Q$ satisfies $Q^TQ = I$. Use the theorem and the product rule $\det(AB) = \det(A)\det(B)$ to find the possible values of $\det(Q)$. *(Check: $(\det Q)^2 = 1$, so $\det Q = \pm 1$.)*

---

## Determinant Expansion About Columns

**Definition.** Let $A=[a_{ij}]$ be an $n\times n$ matrix with $n\ge 2$, and let $M_{ij}$ be the determinant of the submatrix left after deleting row $i$ and column $j$. The **cofactor** of $a_{ij}$ is $C_{ij}=(-1)^{i+j}M_{ij}$. For any fixed column $j$,

$$\det A=\sum_{i=1}^{n} a_{ij}C_{ij}.$$

**Theorem.** Expansion about any column gives $\det A$.

**Proof.** We use two facts: row expansion is valid along any row, and $\det(A^T)=\det A$. Let $B=A^T$, so $b_{ji}=a_{ij}$. Deleting row $j$ and column $i$ of $B$ gives the transpose of $A$ with row $i$ and column $j$ deleted. Hence the minor of $b_{ji}$ equals $M_{ij}$, and the sign $(-1)^{j+i}$ is unchanged. Expanding $B$ along row $j$ gives

$$\det A=\det B=\sum_{i=1}^n b_{ji}(-1)^{j+i}M_{ij}=\sum_{i=1}^n a_{ij}C_{ij}.\qquad\blacksquare$$

**Worked example.** Compute $\det A$ for

$$A=\begin{bmatrix}2&0&1\\3&4&5\\1&0&6\end{bmatrix}.$$

Column 2 has two zeros, so expand there. Only $a_{22}=4$ contributes:

$$\det A = 4(-1)^{2+2}\det\begin{bmatrix}2&1\\1&6\end{bmatrix}=4(12-1)=44.$$

**Problem-solving application.** *For which values of $k$ is the following matrix singular (non-invertible)?*

$$B=\begin{bmatrix}k&2&0\\1&k&0\\5&7&k-3\end{bmatrix}$$

*Strategy:* $B$ is singular exactly when $\det B=0$. Column 3 has only one nonzero entry, in position $(3,3)$, so

$$\det B=(k-3)(-1)^{3+3}\det\begin{bmatrix}k&2\\1&k\end{bmatrix}=(k-3)(k^2-2).$$

Therefore $B$ is singular when $k=3$ or $k=\pm\sqrt2$. Keeping the result factored makes the roots immediate.

**Choosing a method.** Before computing, scan both rows and columns for the most zeros. Full cofactor expansion requires on the order of $n!$ operations. For large matrices without special structure, row reduction, at about $n^3$ operations, is far more efficient. You can also combine the two: use row operations to create zeros in one column, then expand about it. Adding a multiple of one row to another leaves the determinant unchanged, but swapping or scaling rows does not.

---

## Determinant Row Column Swap

**Property.** Let $A$ be an $n\times n$ matrix with $n\ge 2$, and let $B$ be obtained from $A$ by interchanging two rows or two columns. Then
$$\det B=-\det A.$$

**Why it is true.** The Leibniz formula defines the determinant as
$$\det A=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\prod_{i=1}^{n}a_{i,\sigma(i)},$$
where $S_n$ is the set of all permutations of $\{1,\dots,n\}$, and $\operatorname{sgn}(\sigma)=\pm1$ records whether $\sigma$ is even or odd.

*Proof.* Swap rows $r$ and $s$, and let $\tau$ be the transposition exchanging $r$ and $s$. Then $b_{i,j}=a_{\tau(i),j}$, so each product for $B$ is $\prod_i a_{\tau(i),\sigma(i)}$. Reindexing with $k=\tau(i)$ gives $\prod_k a_{k,\pi(k)}$, where $\pi=\sigma\circ\tau$. As $\sigma$ runs over $S_n$, so does $\pi$, and $\operatorname{sgn}(\sigma)=-\operatorname{sgn}(\pi)$. Every term therefore changes sign. Since $\det A^T=\det A$, the result also holds for columns. $\blacksquare$

**Corollary.** If two rows of $A$ are identical, swapping them leaves $A$ unchanged, so $\det A=-\det A$, which gives $\det A=0$ (for real or complex entries).

**Worked example.** Compute
$$\det A,\qquad A=\begin{pmatrix}0&0&3\\0&2&5\\4&1&7\end{pmatrix}.$$

Swapping rows 1 and 3 produces an upper triangular matrix:
$$B=\begin{pmatrix}4&1&7\\0&2&5\\0&0&3\end{pmatrix},\qquad \det B=4\cdot2\cdot3=24.$$

One swap was used, so $\det A=-24$.

**Problem-solving application.** Gaussian elimination often requires swaps to place a nonzero pivot. If you use $k$ swaps, along with row replacements (which do not change the determinant), to reach an upper triangular matrix $U$, then
$$\det A=(-1)^k\prod_{i=1}^n u_{ii}.$$

*Problem.* Evaluate $\det M$ for
$$M=\begin{pmatrix}0&1&2\\1&0&3\\2&3&4\end{pmatrix}.$$

*Solution.* The top-left entry is $0$, so swap rows 1 and 2:
$$\begin{pmatrix}1&0&3\\0&1&2\\2&3&4\end{pmatrix}.$$

Apply $R_3\to R_3-2R_1$, then $R_3\to R_3-3R_2$:
$$U=\begin{pmatrix}1&0&3\\0&1&2\\0&0&-8\end{pmatrix}.$$

With $k=1$, $\det M=(-1)^1(1)(1)(-8)=8$.

**Watch for this.** Count *interchanges*, not rows moved. Cycling three rows, $(R_1,R_2,R_3)\to(R_2,R_3,R_1)$, moves every row but equals two swaps, so the determinant is unchanged. Also, swapping one pair of rows *and* one pair of columns gives $(-1)^2=1$ times the original determinant.

---

## Determinant Equal Rows Columns

**Theorem.** Let $A$ be an $n \times n$ matrix with real entries and $n \ge 2$. If two rows of $A$ are identical, or two columns are identical, then $\det(A) = 0$.

**Proof.** Suppose rows $i$ and $j$ are equal, and let $B$ be the matrix obtained by swapping them. Swapping two rows reverses the sign of a determinant, so $\det(B) = -\det(A)$. But swapping identical rows changes nothing, so $B = A$. Therefore

$$\det(A) = -\det(A) \implies 2\det(A) = 0 \implies \det(A) = 0.$$

For equal columns, note that the columns of $A$ are the rows of $A^T$, and $\det(A^T) = \det(A)$. $\blacksquare$

Geometrically, $|\det(A)|$ is the volume of the box spanned by the rows. If two edges coincide, the box is flat and has zero volume.

### Worked Example

$$A = \begin{pmatrix} 2 & 5 & -1 \\ 4 & 0 & 3 \\ 2 & 5 & -1 \end{pmatrix}$$

Rows 1 and 3 match, so $\det(A) = 0$ with no computation. Expanding along row 2 confirms this:

$$\det(A) = -4\begin{vmatrix} 5 & -1 \\ 5 & -1 \end{vmatrix} + 0 - 3\begin{vmatrix} 2 & 5 \\ 2 & 5 \end{vmatrix} = 0.$$

### Problem-Solving Application

**Problem 1.** Solve for $x$:

$$D(x) = \begin{vmatrix} 1 & x & x^2 \\ 1 & 2 & 4 \\ 1 & 3 & 9 \end{vmatrix} = 0$$

Instead of expanding immediately, look for values of $x$ that duplicate a row. Setting $x = 2$ makes rows 1 and 2 equal, and $x = 3$ makes rows 1 and 3 equal. So both are roots. Since $D(x)$ has degree 2, there are no others: $x = 2$ or $x = 3$.

The coefficient of $x^2$ is $\begin{vmatrix} 1 & 2 \\ 1 & 3 \end{vmatrix} = 1$, so we also get the factorization $D(x) = (x-2)(x-3)$.

**Problem 2.** Evaluate

$$\begin{vmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{vmatrix}.$$

No two rows match yet. However, adding a multiple of one row to another preserves the determinant. Replace $R_3$ with $R_3 - R_2$, then $R_2$ with $R_2 - R_1$:

$$\begin{vmatrix} 1 & 2 & 3 \\ 3 & 3 & 3 \\ 3 & 3 & 3 \end{vmatrix} = 0.$$

**Strategy:** before expanding, check for repeated rows or columns, including ones that row or column operations can create. Be careful with the converse: $\det(A) = 0$ does *not* imply that two rows or columns are equal. The matrix in Problem 2 is a counterexample. A zero determinant means the rows are linearly dependent, and duplication is only the simplest form of dependence.
```
