# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 11571 in / 6473 out
- **Latency:** 166804ms
- **Timestamp:** 2026-12-27 22:06:50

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

## Identity Matrix

**Definition.** The *identity matrix* $I_m$ is the $m \times m$ matrix with entries

$$(I_m)_{ij} = \begin{cases} 1 & i = j \\ 0 & i \neq j \end{cases} \qquad \text{for example, } I_3 = \begin{bmatrix} 1&0&0\\0&1&0\\0&0&1 \end{bmatrix}.$$

It is already in reduced row-echelon form: each row has a leading 1, each leading 1 lies to the right of the one above, and each is the only nonzero entry in its column. So all $m$ columns are pivot columns.

**Key property.** For any $m \times n$ matrix $A$, $I_mA = A = AI_n$.

*Proof.* The $(i,j)$ entry of $I_mA$ is $\sum_{k=1}^{m} (I_m)_{ik}A_{kj}$. Every term vanishes except $k=i$, leaving $A_{ij}$. The argument for $AI_n$ is the same. $\blacksquare$

Thus $I$ plays the role in matrix multiplication that $1$ plays for numbers. In particular, $I\mathbf{x} = \mathbf{x}$.

**Worked example.** Let $A = \begin{bmatrix} 2&1\\5&3 \end{bmatrix}$. To find its inverse, the matrix satisfying $AA^{-1} = I_2$, row-reduce $[A \mid I_2]$:

$$\left[\begin{array}{cc|cc} 2&1&1&0\\5&3&0&1 \end{array}\right] \xrightarrow{R_1/2} \left[\begin{array}{cc|cc} 1&\tfrac12&\tfrac12&0\\5&3&0&1 \end{array}\right] \xrightarrow{R_2-5R_1} \left[\begin{array}{cc|cc} 1&\tfrac12&\tfrac12&0\\0&\tfrac12&-\tfrac52&1 \end{array}\right]$$

$$\xrightarrow{2R_2} \left[\begin{array}{cc|cc} 1&\tfrac12&\tfrac12&0\\0&1&-5&2 \end{array}\right] \xrightarrow{R_1-\frac12R_2} \left[\begin{array}{cc|cc} 1&0&3&-1\\0&1&-5&2 \end{array}\right]$$

The left block is now $I_2$, so the right block is $A^{-1} = \begin{bmatrix} 3&-1\\-5&2 \end{bmatrix}$.

**Problem-solving application.** Solve $2x + y = 4$ and $5x + 3y = 11$.

In matrix form this is $A\mathbf{x} = \mathbf{b}$. Multiply both sides on the left by $A^{-1}$:

$$A^{-1}A\mathbf{x} = A^{-1}\mathbf{b} \;\Rightarrow\; I_2\mathbf{x} = A^{-1}\mathbf{b} \;\Rightarrow\; \mathbf{x} = \begin{bmatrix} 3&-1\\-5&2 \end{bmatrix}\begin{bmatrix}4\\11\end{bmatrix} = \begin{bmatrix}1\\2\end{bmatrix}.$$

Check: $2(1)+2 = 4$ and $5(1)+3(2) = 11$.

**Strategy to remember.** Row-reduce a square matrix $A$. If you reach $I_m$, every column has a pivot, so there are no free variables: $A$ is invertible and $A\mathbf{x}=\mathbf{b}$ has exactly one solution for every $\mathbf{b}$. If you cannot reach $I_m$, then $A$ has no inverse, and the system has either no solution or infinitely many.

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

## Row Operations

An **augmented matrix** stores a linear system compactly: each row is an equation, and each column holds the coefficients of one variable, with the constants last. **Elementary row operations** are the three legal moves on these rows:

| Operation | Notation | Undone by |
|---|---|---|
| Swap two rows | $R_i \leftrightarrow R_j$ | $R_i \leftrightarrow R_j$ |
| Multiply a row by $c \neq 0$ | $R_i \to cR_i$ | $R_i \to \tfrac{1}{c}R_i$ |
| Add a multiple of another row ($i \neq j$) | $R_i \to R_i + cR_j$ | $R_i \to R_i - cR_j$ |

Matrices connected by a sequence of these moves are **row equivalent**.

**Theorem.** Row-equivalent augmented matrices represent systems with the same solution set.

**Proof.** Any solution of the old system still satisfies the new one, since swapping, scaling, or adding true equations yields true equations. Each operation is reversible by another of the same type, so every solution of the new system also satisfies the old one. $\blacksquare$

### Worked Example

Solve $x+y+z=6$, $2x+3y+z=11$, $-x+y+2z=7$.

Use the top-left $1$ (the **pivot**) to clear the entries below it:

$$\left[\begin{array}{ccc|c}1&1&1&6\\2&3&1&11\\-1&1&2&7\end{array}\right] \xrightarrow[R_3 \to R_3+R_1]{R_2 \to R_2-2R_1} \left[\begin{array}{ccc|c}1&1&1&6\\0&1&-1&-1\\0&2&3&13\end{array}\right]$$

Then clear below the second pivot:

$$\xrightarrow{R_3 \to R_3-2R_2} \left[\begin{array}{ccc|c}1&1&1&6\\0&1&-1&-1\\0&0&5&15\end{array}\right]$$

This triangular form is solved from the bottom up (**back-substitution**): $5z=15$ gives $z=3$; then $y-3=-1$ gives $y=2$; finally $x+2+3=6$ gives $x=1$.

### Problem-Solving Application

**Problem.** For which $h$ and $k$ does the system $x-2y=4$, $-3x+hy=k$ have one solution, none, or infinitely many?

Apply $R_2 \to R_2+3R_1$:

$$\left[\begin{array}{cc|c}1&-2&4\\-3&h&k\end{array}\right] \to \left[\begin{array}{cc|c}1&-2&4\\0&h-6&k+12\end{array}\right]$$

The last row says $(h-6)y = k+12$, so:

- **One solution:** $h \neq 6$, because we can divide by $h-6$.
- **No solution:** $h=6$ and $k \neq -12$, because the row reads $0 = \text{nonzero}$.
- **Infinitely many:** $h=6$ and $k=-12$, because the row reads $0=0$, leaving $y$ free.

**Strategy tip:** Never divide by an expression containing a parameter until you have considered when it equals zero. Scaling by $\frac{1}{h-6}$ is a valid row operation only if $h \neq 6$.

---

## Elementary Matrix

An **elementary matrix** is a square matrix obtained by performing exactly **one** elementary row operation on the identity matrix $I_n$. There are three types, one for each operation:

| Row operation | Example ($2\times 2$) | Inverse operation | $\det E$ |
|---|---|---|---|
| Swap $R_i \leftrightarrow R_j$ $(i \neq j)$ | $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ | Swap again | $-1$ |
| Scale $R_i \to cR_i$ $(c\neq 0)$ | $\begin{bmatrix}1&0\\0&c\end{bmatrix}$ | Scale by $1/c$ | $c$ |
| Replace $R_i \to R_i + kR_j$ $(i\neq j)$ | $\begin{bmatrix}1&0\\k&1\end{bmatrix}$ | Add $-kR_j$ | $1$ |

**Key theorem.** If $E$ comes from applying a row operation to $I_m$, then for any $m \times n$ matrix $A$, the product $EA$ is the result of applying that same operation to $A$.

*Why:* row $i$ of $EA$ is a linear combination of the rows of $A$, with weights taken from row $i$ of $E$. The weights that alter $I$ therefore alter $A$ in the same way.

Because every row operation can be undone, every elementary matrix is invertible, and its inverse is also elementary.

### Worked Example

Reduce $A=\begin{bmatrix}1&2\\3&8\end{bmatrix}$ to $I$, recording each step as a matrix.

| Step | Elementary matrix | Result |
|---|---|---|
| $R_2 \to R_2 - 3R_1$ | $E_1=\begin{bmatrix}1&0\\-3&1\end{bmatrix}$ | $\begin{bmatrix}1&2\\0&2\end{bmatrix}$ |
| $R_2 \to \tfrac12 R_2$ | $E_2=\begin{bmatrix}1&0\\0&\frac12\end{bmatrix}$ | $\begin{bmatrix}1&2\\0&1\end{bmatrix}$ |
| $R_1 \to R_1 - 2R_2$ | $E_3=\begin{bmatrix}1&-2\\0&1\end{bmatrix}$ | $\begin{bmatrix}1&0\\0&1\end{bmatrix}$ |

Thus $E_3E_2E_1A = I$. Order matters: the first operation sits closest to $A$.

### Problem-Solving Application

**Problem.** Find $A^{-1}$, solve $A\mathbf{x}=\begin{bmatrix}5\\19\end{bmatrix}$, and find $\det A$.

**Inverse.** Since $E_3E_2E_1A=I$,

$$A^{-1}=E_3E_2E_1=\begin{bmatrix}4&-1\\-\frac32&\frac12\end{bmatrix}.$$

**Solution.**

$$\mathbf{x}=A^{-1}\begin{bmatrix}5\\19\end{bmatrix}=\begin{bmatrix}1\\2\end{bmatrix}.$$

Check: $1+2(2)=5$ and $3(1)+8(2)=19$.

**Determinant.** Taking determinants of $E_3E_2E_1A=I$ gives $(1)(\tfrac12)(1)\det A = 1$, so $\det A = 2$.

**Takeaway.** A square matrix is invertible exactly when it can be written as a product of elementary matrices. Here, $A=E_1^{-1}E_2^{-1}E_3^{-1}$. Notice that the order reverses when you undo the steps.

---

## Matrix Multiplication

**Definition.** Let $A$ be an $m \times n$ matrix and $B$ an $n \times p$ matrix with columns $\mathbf{b}_1, \dots, \mathbf{b}_p$. The product $AB$ is the $m \times p$ matrix

$$AB = \begin{bmatrix} A\mathbf{b}_1 & A\mathbf{b}_2 & \cdots & A\mathbf{b}_p \end{bmatrix}.$$

The inner dimensions must match, because each $\mathbf{b}_j$ needs one entry for every column of $A$. Reading off row $i$ of column $j$ gives the **row-column rule**:

$$(AB)_{ij} = \sum_{k=1}^{n} a_{ik}b_{kj}.$$

**Theorem.** For every $\mathbf{x} \in \mathbb{R}^p$, $(AB)\mathbf{x} = A(B\mathbf{x})$.

**Proof.** Since $B\mathbf{x} = \sum_j x_j\mathbf{b}_j$, linearity gives $A(B\mathbf{x}) = \sum_j x_j(A\mathbf{b}_j)$. This is the combination of the columns of $AB$ with weights $x_j$, which is $(AB)\mathbf{x}$. $\blacksquare$

This is why the definition matters: $AB$ is the single matrix that means "apply $B$, then apply $A$."

**Worked example.** Let

$$A = \begin{bmatrix} 2 & 1 \\ 0 & 3 \\ 1 & -1 \end{bmatrix}, \qquad B = \begin{bmatrix} 1 & 4 \\ 2 & -1 \end{bmatrix}.$$

The sizes are $3 \times 2$ and $2 \times 2$, so $AB$ is $3 \times 2$. Each column of $B$ supplies weights for the columns of $A$:

$$A\mathbf{b}_1 = 1\begin{bmatrix}2\\0\\1\end{bmatrix} + 2\begin{bmatrix}1\\3\\-1\end{bmatrix} = \begin{bmatrix}4\\6\\-1\end{bmatrix}, \quad A\mathbf{b}_2 = 4\begin{bmatrix}2\\0\\1\end{bmatrix} - 1\begin{bmatrix}1\\3\\-1\end{bmatrix} = \begin{bmatrix}7\\-3\\5\end{bmatrix}.$$

Therefore

$$AB = \begin{bmatrix}4 & 7\\6 & -3\\-1 & 5\end{bmatrix}.$$

The product $BA$ is undefined, since $B$ has 2 columns but $A$ has 3 rows.

**Problem-solving application.** A graphics program must rotate points $90^\circ$ counterclockwise, then reflect them across the $x$-axis. Find one matrix that does both.

The rotation and reflection matrices are

$$R = \begin{bmatrix}0&-1\\1&0\end{bmatrix}, \qquad F = \begin{bmatrix}1&0\\0&-1\end{bmatrix}.$$

Because rotation happens first, it sits on the right:

$$FR = \begin{bmatrix}0&-1\\-1&0\end{bmatrix}.$$

Check with the point $(2,1)$: rotating gives $(-1,2)$, and reflecting gives $(-1,-2)$, which matches $FR$ applied to $(2,1)$.

Reversing the order gives

$$RF = \begin{bmatrix}0&1\\1&0\end{bmatrix} \ne FR.$$

Matrix multiplication is generally **not commutative**, so always write transformations from right to left in the order they occur.

**Cost insight.** The row-column rule uses $mnp$ scalar multiplications. For $n \times n$ matrices $A$ and $B$ and a single vector $\mathbf{x}$, computing $A(B\mathbf{x})$ costs $2n^2$, while forming $(AB)\mathbf{x}$ costs $n^3 + n^2$. Parentheses do not change the answer, but they can greatly change the work.

---

## Determinant Of Identity

**Definition.** The $n \times n$ identity matrix $I_n$ has entries $\delta_{ij}$: ones on the main diagonal and zeros elsewhere. Its determinant is

$$\det(I_n) = 1 \quad \text{for every } n \ge 1.$$

In the axiomatic approach, this is the *normalization* property: the determinant is the unique function of the columns that is linear in each column, changes sign when two columns are swapped, and equals $1$ on $I_n$. If you instead define the determinant by cofactor expansion, the value is a theorem.

**Proof (induction on $n$).** For $n=1$, $\det[1] = 1$. Assume $\det(I_{n-1}) = 1$. Expand $\det(I_n)$ along the first row. Only the $(1,1)$ entry is nonzero, and deleting its row and column leaves $I_{n-1}$, so

$$\det(I_n) = (-1)^{1+1}\cdot 1 \cdot \det(I_{n-1}) = 1. \qquad \blacksquare$$

Geometrically, $I_n$ leaves the unit cube unchanged, so volume is scaled by exactly $1$ and orientation is preserved.

**Worked example.** For $n = 3$, expanding along the first row gives

$$\det\begin{pmatrix}1&0&0\\0&1&0\\0&0&1\end{pmatrix} = 1\cdot\det\begin{pmatrix}1&0\\0&1\end{pmatrix} = 1\cdot(1\cdot 1 - 0\cdot 0) = 1.$$

**Problem-solving application.** The identity gives you a known value from which to derive other determinants.

*Problem 1: Inverses.* If $A$ is invertible, find $\det(A^{-1})$. Start from $AA^{-1} = I_n$ and apply the product rule $\det(AB)=\det A \det B$:

$$\det(A)\det(A^{-1}) = \det(I_n) = 1 \;\Rightarrow\; \det(A^{-1}) = \frac{1}{\det A}.$$

This also shows that an invertible matrix cannot have determinant $0$.

*Problem 2: Orthogonal matrices.* If $Q^TQ = I_n$, what can $\det Q$ be? Since $\det(Q^T) = \det Q$,

$$(\det Q)^2 = 1 \;\Rightarrow\; \det Q = \pm 1.$$

Rotations give $+1$; reflections give $-1$.

*Problem 3: A common trap.* Compute $\det(5I_4)$. The answer is not $5$. Each of the four columns carries a factor of $5$, and linearity applies to one column at a time:

$$\det(5I_4) = 5^4 \det(I_4) = 625.$$

In general, $\det(cI_n) = c^n$.

---

## Determinant Row Column Multiple

**Definition.** If $B$ is obtained from an $n \times n$ matrix $A$ by multiplying **one** row or **one** column by a scalar $k$, then

$$\det B = k \det A.$$

**Why it is true.** Suppose row $i$ is scaled. Expand $\det B$ by cofactors along that row. Deleting row $i$ removes the only entries that changed, so each cofactor $C_{ij}$ of $B$ equals the corresponding cofactor of $A$. Therefore

$$\det B = \sum_{j=1}^{n} (k a_{ij}) C_{ij} = k \sum_{j=1}^{n} a_{ij} C_{ij} = k \det A.$$

The same argument, expanding down a column, proves the column case. The result holds for every scalar $k$, including $k = 0$: a matrix with a zero row or column has determinant $0$.

Geometrically, stretching one edge vector of a parallelogram or parallelepiped by $k$ multiplies its signed area or volume by $k$.

**Worked example.** Read the rule backward to factor out a common multiple before expanding:

$$\det\begin{pmatrix} 6 & 12 & 18 \\ 1 & 3 & 2 \\ 2 & 5 & 10 \end{pmatrix} = 6 \det\begin{pmatrix} 1 & 2 & 3 \\ 1 & 3 & 2 \\ 2 & 5 & 10 \end{pmatrix}.$$

Expanding the smaller matrix along its first row gives

$$1(30-10) - 2(10-4) + 3(5-6) = 5,$$

so the original determinant is $6 \cdot 5 = 30$.

**Problem-solving application.** Let $A$ be a $3 \times 3$ matrix with $\det A = 4$.

*Problem 1.* Multiply row 1 by $3$, then column 2 by $-2$, then column 3 by $\tfrac{1}{2}$. Find the new determinant.

Each operation contributes its own factor, even where a row and column overlap:

$$4 \cdot 3 \cdot (-2) \cdot \tfrac{1}{2} = -12.$$

*Problem 2.* Find $\det(5A)$.

The matrix $5A$ has **all three** rows multiplied by $5$, so apply the rule three times:

$$\det(5A) = 5^3 \cdot 4 = 500.$$

In general, $\det(kA) = k^n \det A$. Writing $k \det A$ here is the most common mistake.

*Problem 3.* For which $t$ is $M = \begin{pmatrix} t & 2t \\ 3 & 7 \end{pmatrix}$ invertible?

Factor $t$ from row 1:

$$\det M = t \det\begin{pmatrix} 1 & 2 \\ 3 & 7 \end{pmatrix} = t(7 - 6) = t.$$

A matrix is invertible exactly when its determinant is nonzero, so $M$ is invertible for all $t \neq 0$.

**Strategy.** Before expanding any determinant, scan each row and column for common factors or fractions. Pulling them out keeps the arithmetic small, but remember to keep every extracted factor as a multiplier in your final answer.

---

## Determinant Row Column Multiple And Addition

**Definition.** Adding a multiple of one row of a square matrix to a *different* row leaves its determinant unchanged. If $B$ is obtained from $A$ by $R_i \to R_i + kR_j$ with $i \neq j$, then

$$\det B = \det A.$$

The same holds for columns, $C_i \to C_i + kC_j$.

**Why it is true.** The determinant is *linear* in each row separately, and it equals zero when two rows are identical. Write the rows of $A$ as $r_1, \dots, r_n$ and show only positions $i$ and $j$:

$$\det(\dots, r_i + kr_j, \dots, r_j, \dots) = \det(\dots, r_i, \dots, r_j, \dots) + k\det(\dots, r_j, \dots, r_j, \dots).$$

The first term is $\det A$. The second has a repeated row, so it is zero. The column version follows from $\det A^T = \det A$.

**Worked example.** Use row additions to create zeros below the diagonal.

$$A=\begin{pmatrix}1&2&3\\2&5&8\\3&7&14\end{pmatrix}$$

Apply $R_2 \to R_2 - 2R_1$ and $R_3 \to R_3 - 3R_1$, then $R_3 \to R_3 - R_2$:

$$\begin{pmatrix}1&2&3\\0&1&2\\0&1&5\end{pmatrix} \longrightarrow \begin{pmatrix}1&2&3\\0&1&2\\0&0&3\end{pmatrix}$$

The determinant of a triangular matrix is the product of its diagonal entries, so $\det A = 1 \cdot 1 \cdot 3 = 3$.

**Problem-solving application.** Well-chosen additions can reveal structure without any expansion. Evaluate

$$D=\det\begin{pmatrix}1&a&b+c\\1&b&c+a\\1&c&a+b\end{pmatrix}.$$

Apply $C_3 \to C_3 + C_2$. Every entry in the third column becomes $a+b+c$:

$$D=\det\begin{pmatrix}1&a&a+b+c\\1&b&a+b+c\\1&c&a+b+c\end{pmatrix}.$$

The third column is now $(a+b+c)$ times the first. Applying $C_3 \to C_3 - (a+b+c)C_1$ produces a zero column, so $D = 0$ for all $a, b, c$.

**Common pitfall.** The row being replaced must keep a coefficient of $1$. The operation $R_2 \to 3R_2 - 2R_1$ is really two steps: scaling $R_2$ by $3$, which multiplies the determinant by $3$, followed by a row addition. If you use it to avoid fractions, divide your final determinant by $3$.

**Strategy.** Look for a pivot equal to $\pm 1$, clear the rest of its column (or row), and then expand along it. Each such step reduces an $n \times n$ determinant to a single $(n-1) \times (n-1)$ determinant. For large matrices, this elimination approach takes on the order of $n^3$ arithmetic operations, compared with order $n!$ for full cofactor expansion.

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

## Elementary Matrices Effect Row Operations

An **elementary matrix** $E$ is a matrix obtained by performing exactly one elementary row operation on the identity matrix $I_m$. The key result is that for any $m \times n$ matrix $A$, the product $EA$ equals the matrix you get by performing that same operation on $A$.

| Row operation | How to build $E$ from $I_m$ | Reverse operation (builds $E^{-1}$) |
|---|---|---|
| $R_i \leftrightarrow R_j$ | swap rows $i, j$ | swap them again |
| $R_i \to cR_i,\ c \neq 0$ | scale row $i$ by $c$ | scale row $i$ by $1/c$ |
| $R_i \to R_i + kR_j,\ i \neq j$ | put $k$ in entry $(i,j)$ | $R_i \to R_i - kR_j$ |

**Theorem.** If $e$ is an elementary row operation, then $e(A) = e(I_m)\,A$.

**Proof.** Row $i$ of $EA$ is $\sum_{p} E_{ip}\,\text{row}_p(A)$, so the rows of $E$ are instructions for combining the rows of $A$. For row addition, row $i$ of $E$ has a $1$ in position $i$ and $k$ in position $j$, giving $\text{row}_i(A) + k\,\text{row}_j(A)$. Every other row of $E$ matches $I_m$ and leaves that row of $A$ unchanged. Swapping and scaling follow the same way. $\blacksquare$

### Worked example

Let $A = \begin{bmatrix} 1 & 2 \\ 3 & 7 \end{bmatrix}$. To eliminate the $3$, apply $R_2 \to R_2 - 3R_1$:

$$E_1 A = \begin{bmatrix} 1 & 0 \\ -3 & 1 \end{bmatrix}\begin{bmatrix} 1 & 2 \\ 3 & 7 \end{bmatrix} = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}$$

The elementary matrix must be on the **left**. Reversing the order gives a different product, $AE_1 = \begin{bmatrix} -5 & 2 \\ -18 & 7 \end{bmatrix}$, which is not the result of the intended row operation.

### Problem-solving application

**Problem.** Write $A$ as a product of elementary matrices.

**Step 1: Finish reducing.** Apply $R_1 \to R_1 - 2R_2$, represented by $E_2 = \begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix}$. This gives $E_2E_1A = I$.

**Step 2: Undo the operations.** Multiply by the inverses, each of which is the elementary matrix of the reverse operation. The order reverses, because the last operation applied must be undone first:

$$A = E_1^{-1}E_2^{-1} = \begin{bmatrix} 1 & 0 \\ 3 & 1 \end{bmatrix}\begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}$$

**Step 3: Check.** The product is $\begin{bmatrix} 1 & 2 \\ 3 & 7 \end{bmatrix} = A$.

**Payoff.** Since $E_2E_1A = I$, we also get $A^{-1} = E_2E_1 = \begin{bmatrix} 7 & -2 \\ -3 & 1 \end{bmatrix}$. This explains why row-reducing $[A \mid I]$ to $[I \mid A^{-1}]$ works: every row operation applied to the right block records another elementary matrix.

---

## Determinant Of Elementary Matrices

An **elementary matrix** $E$ is obtained by performing exactly one elementary row operation on the identity matrix $I_n$. Its determinant depends only on which operation was used.

**Theorem.**

| Row operation on $I_n$ | $\det E$ |
|---|---|
| Swap two rows ($R_i \leftrightarrow R_j$, $i \ne j$) | $-1$ |
| Scale a row ($R_i \to \alpha R_i$, $\alpha \ne 0$) | $\alpha$ |
| Add a multiple of one row to another ($R_i \to R_i + cR_j$, $i \ne j$) | $1$ |

**Proof.** We start from $\det I_n = 1$ and use properties of the determinant.

* **Swap:** Exchanging two rows reverses the sign, so $\det E = -1$.
* **Scale:** The determinant is linear in each row, so the factor $\alpha$ pulls out: $\det E = \alpha$.
* **Row addition:** By linearity in row $i$, $\det E = \det I_n + c\det B$, where $B$ is $I_n$ with row $i$ replaced by row $j$. Since $B$ has two identical rows, $\det B = 0$, so $\det E = 1$. $\qquad\blacksquare$

### Worked example

$$E_1=\begin{bmatrix}0&1&0\\1&0&0\\0&0&1\end{bmatrix},\quad E_2=\begin{bmatrix}1&0&0\\0&5&0\\0&0&1\end{bmatrix},\quad E_3=\begin{bmatrix}1&0&0\\0&1&0\\-7&0&1\end{bmatrix}$$

$E_1$ swaps rows 1 and 2, so $\det E_1=-1$. $E_2$ scales row 2 by 5, so $\det E_2=5$. $E_3$ adds $-7$ times row 1 to row 3, so $\det E_3=1$.

### Problem-solving application

Left-multiplying by $E$ performs its row operation on $A$, and $\det(EA)=\det(E)\det(A)$. This lets us track how row reduction changes a determinant.

**Problem.** Find $\det A$ for

$$A=\begin{bmatrix}0&2&4\\1&3&5\\2&8&9\end{bmatrix}.$$

**Solution.** Reduce to upper triangular form, recording each factor.

| Step | Factor |
|---|---|
| $R_1 \leftrightarrow R_2$ | $-1$ |
| $R_3 \to R_3-2R_1$ | $1$ |
| $R_2 \to \tfrac12 R_2$ | $\tfrac12$ |
| $R_3 \to R_3-2R_2$ | $1$ |

The result is

$$U=\begin{bmatrix}1&3&5\\0&1&2\\0&0&-5\end{bmatrix}.$$

A triangular determinant is the product of the diagonal entries, so $\det U=-5$. Therefore

$$\det U = (-1)(1)\left(\tfrac12\right)(1)\det A \;\Longrightarrow\; -5=-\tfrac12\det A \;\Longrightarrow\; \det A = 10.$$

**Common pitfall:** $\det U$ is not automatically $\det A$. You must undo the effect of every swap and scaling. Only row additions leave the determinant unchanged.

---

## Nonsingular Matrix

**Definition.** A *square* $n \times n$ matrix $A$ is **nonsingular** if the homogeneous system $LS(A,\mathbf{0})$, that is, $A\mathbf{x}=\mathbf{0}$, has only the trivial solution $\mathbf{x}=\mathbf{0}$. Otherwise, $A$ is **singular**.

**Theorem.** The following are equivalent:

1. $A$ is nonsingular.
2. $A$ row-reduces to the identity matrix $I_n$.
3. The null space is trivial: $\mathcal{N}(A)=\{\mathbf{0}\}$.
4. $LS(A,\mathbf{b})$ has a unique solution for every $\mathbf{b}$.

*Proof.* (1) and (3) say the same thing by the definition of null space. For (1) ⇒ (2): if the reduced form had fewer than $n$ pivots, there would be a free variable and hence a nontrivial solution. So there are $n$ pivots, giving $I_n$. For (2) ⇒ (4): row-reducing $[A \mid \mathbf{b}]$ yields $[I_n \mid \mathbf{c}]$, so $\mathbf{x}=\mathbf{c}$ is the only solution. For (4) ⇒ (1): take $\mathbf{b}=\mathbf{0}$. $\blacksquare$

**Worked example.** Solve $A\mathbf{x}=\mathbf{b}$ and classify $A$:

$$[A\mid\mathbf{b}]=\left[\begin{array}{ccc|c}1&2&1&1\\2&5&3&3\\1&3&3&4\end{array}\right]$$

Apply $R_2-2R_1$ and $R_3-R_1$, then subtract the new $R_2$ from the new $R_3$:

$$\left[\begin{array}{ccc|c}1&2&1&1\\0&1&1&1\\0&0&1&2\end{array}\right]$$

There are three pivots, so $A$ is nonsingular. Back-substitution gives $x_3=2$, $x_2=-1$, $x_1=1$.

**Problem-solving application.** *For which $k$ is the matrix below singular, and what happens to $B\mathbf{x}=(1,3,c)^T$ then?*

$$B=\begin{bmatrix}1&2&1\\2&5&3\\1&3&k\end{bmatrix}$$

The same row operations turn the last augmented row into

$$[\,0\;\;0\;\;k-2\mid c-2\,].$$

- If $k\neq 2$, there are three pivots: $B$ is nonsingular and every $c$ gives exactly one solution.
- If $k=2$, $B$ is singular. Setting $x_3=t$ in $B\mathbf{x}=\mathbf{0}$ gives $\mathbf{x}=t(1,-1,1)^T$, a nontrivial null space.
  - When $c=2$, the system has infinitely many solutions.
  - When $c\neq 2$, the last row reads $0=c-2$, so there are none.

**Strategy.** To test for nonsingularity, row-reduce $A$ alone and count pivots. No particular $\mathbf{b}$ is needed. Be careful with the converse direction: a singular matrix does not mean "no solution." It means that, depending on $\mathbf{b}$, there are either none or many (over the real numbers, infinitely many).

---

## Determinant Elementary Matrix Multiplication

An **elementary matrix** $E$ is obtained by performing one row operation on the identity matrix $I$. Multiplying $EA$ performs that same operation on $A$.

**Theorem.** If $E$ is an $n \times n$ elementary matrix and $A$ is any $n \times n$ matrix, then

$$\det(EA) = \det(E)\det(A).$$

**Proof.** Recall how each type of row operation affects a determinant.

| Row operation performed by $E$ | Effect on the determinant of $A$ |
|---|---|
| Swap two rows | $\det(EA) = -\det(A)$ |
| Multiply a row by $c \neq 0$ | $\det(EA) = c\,\det(A)$ |
| Add a multiple of one row to another | $\det(EA) = \det(A)$ |

So in every case $\det(EA) = k\det(A)$, where $k$ is $-1$, $c$, or $1$. Setting $A = I$ gives $\det(E) = k\det(I) = k$. Substituting $k = \det(E)$ proves the theorem. $\blacksquare$

### Worked Example

Find $\det(A)$ by row reduction:

$$A=\begin{bmatrix}0&2&4\\1&3&5\\2&6&13\end{bmatrix}$$

Swap rows 1 and 2 (matrix $E_1$), then replace $R_3$ with $R_3 - 2R_1$ (matrix $E_2$):

$$E_2E_1A=\begin{bmatrix}1&3&5\\0&2&4\\0&0&3\end{bmatrix}$$

Recall that a triangular matrix's determinant is the product of its diagonal entries, here $6$. Applying the theorem twice,

$$6=\det(E_2)\det(E_1)\det(A)=(1)(-1)\det(A),$$

so $\det(A)=-6$.

### Problem-Solving Application

**Problem.** Let $A$ be $3\times 3$ with $\det(A)=5$. Matrix $B$ is produced by swapping two rows of $A$, then multiplying one row by $3$, then adding $4$ times one row to another. Find $\det(B)$ and $\det(2A)$.

**Solution.** Write $B = E_3E_2E_1A$, where $E_1$ is the swap, $E_2$ the scaling, and $E_3$ the row addition. Applying the theorem once per matrix,

$$\det(B)=\det(E_3)\det(E_2)\det(E_1)\det(A)=(1)(3)(-1)(5)=-15.$$

For $2A$, note that *every* row is doubled. This takes three elementary matrices, one per row, each with determinant $2$:

$$\det(2A)=(2)(2)(2)\det(A)=40.$$

A common mistake is to answer $10$, which accounts for doubling only one row.

**Why it matters.** Every elementary matrix has a nonzero determinant ($-1$, $c \neq 0$, or $1$). The theorem therefore guarantees that row operations can never turn a nonzero determinant into zero, or the reverse. When you row reduce, you can track each factor and recover the original determinant, as in the worked example.

---

## Nonsingular As Product Of Elementary Matrices

An **elementary matrix** is obtained by performing exactly one row operation on the identity $I$: swapping two rows, scaling a row by $c \neq 0$, or adding a multiple of one row to another. Multiplying $A$ on the left by an elementary matrix $E$ performs that same operation on $A$. Every $E$ is invertible, and $E^{-1}$ is the elementary matrix that undoes the operation.

**Theorem.** A square matrix $A$ is nonsingular if and only if it is a product of elementary matrices.

**Proof.** ($\Rightarrow$) If $A$ is nonsingular, then $A\mathbf{x}=\mathbf{0}$ has only the solution $\mathbf{x}=\mathbf{0}$. So there are no free variables, and the reduced row echelon form of $A$ is $I$. Hence some sequence of row operations gives $E_k\cdots E_2E_1A = I$. Undoing them in reverse order yields

$$A = E_1^{-1}E_2^{-1}\cdots E_k^{-1},$$

and each factor is elementary.

($\Leftarrow$) A product of invertible matrices is invertible. $\blacksquare$

### Worked Example

Factor $A=\begin{bmatrix}2&1\\4&3\end{bmatrix}$ by reducing it to $I$, recording each step.

| Operation | Result | Inverse of the elementary matrix |
|---|---|---|
| $R_2 - 2R_1$ | $\begin{bmatrix}2&1\\0&1\end{bmatrix}$ | $E_1^{-1}=\begin{bmatrix}1&0\\2&1\end{bmatrix}$ |
| $R_1 - R_2$ | $\begin{bmatrix}2&0\\0&1\end{bmatrix}$ | $E_2^{-1}=\begin{bmatrix}1&1\\0&1\end{bmatrix}$ |
| $\tfrac12 R_1$ | $I$ | $E_3^{-1}=\begin{bmatrix}2&0\\0&1\end{bmatrix}$ |

Therefore

$$A=\begin{bmatrix}1&0\\2&1\end{bmatrix}\begin{bmatrix}1&1\\0&1\end{bmatrix}\begin{bmatrix}2&0\\0&1\end{bmatrix}.$$

The factorization is not unique, since a different order of row operations can produce different factors.

### Problem-Solving Application

**Problem.** Use the row operations above to find $\det A$ and solve $A\mathbf{x}=\begin{bmatrix}3\\7\end{bmatrix}$.

**Determinant.** Determinants multiply across products. A row-addition matrix has determinant $1$, a scaling matrix has determinant equal to its scale factor, and a swap has determinant $-1$. Thus $\det A = (1)(1)(2) = 2$.

**Solution.** Since $\mathbf{x}=A^{-1}\mathbf{b}=E_3E_2E_1\mathbf{b}$, apply the original operations to $\mathbf{b}$ in order:

$$\begin{bmatrix}3\\7\end{bmatrix}\to\begin{bmatrix}3\\1\end{bmatrix}\to\begin{bmatrix}2\\1\end{bmatrix}\to\begin{bmatrix}1\\1\end{bmatrix}$$

So $\mathbf{x}=(1,1)$. No explicit inverse was needed.

**Check your understanding.** Try this method on $\begin{bmatrix}2&1\\4&2\end{bmatrix}$. The operation $R_2-2R_1$ produces a zero row, so the matrix cannot be reduced to $I$. It is singular and has no elementary factorization.

---

## Singular Matrix Zero Determinant

A square matrix $A \in \mathbb{R}^{n\times n}$ is **singular** if it has no inverse, meaning there is no matrix $B$ with $AB = BA = I$. The central test is:

$$\textbf{Theorem:}\quad A \text{ is singular} \iff \det(A) = 0.$$

**Proof.** ($\Rightarrow$, by contrapositive) If $\det(A) \neq 0$ were false there would be nothing to contradict, so we prove each direction through its opposite. First, suppose $A$ is invertible. Then $\det(A)\det(A^{-1}) = \det(I) = 1$, so $\det(A) \neq 0$. Hence $\det(A)=0$ forces $A$ to be singular.

Second, suppose $\det(A) \neq 0$. The adjugate identity $A\,\operatorname{adj}(A) = \operatorname{adj}(A)\,A = \det(A)\,I$ lets us define $A^{-1} = \operatorname{adj}(A)/\det(A)$. So $A$ is invertible. Hence a singular $A$ must have $\det(A)=0$. $\blacksquare$

Geometrically, $|\det(A)|$ is the factor by which $A$ scales area or volume. A zero determinant means space is flattened into a lower dimension, so distinct inputs collide and the map cannot be undone. Equivalently, the columns are linearly dependent, and $A\mathbf{x}=\mathbf{0}$ has a nonzero solution.

### Worked Example

Let $A = \begin{pmatrix} 2 & 6 \\ 1 & 3 \end{pmatrix}$. Then $\det(A) = (2)(3) - (6)(1) = 0$, so $A$ is singular. The second column is $3$ times the first, and $A(3,-1)^T = \mathbf{0}$.

### Problem-Solving Application

**Problem.** For which values of $k$ does the system below fail to have a unique solution? What happens at each such value?

$$kx + 2y = 4, \qquad 8x + ky = 8$$

**Step 1: Apply the test.** A unique solution exists exactly when the coefficient matrix is nonsingular:

$$\det\begin{pmatrix} k & 2 \\ 8 & k \end{pmatrix} = k^2 - 16 = 0 \implies k = \pm 4.$$

**Step 2: Classify each case.** A zero determinant rules out a unique solution but does not say whether there are none or infinitely many. You must check the equations.

- $k=4$: $4x+2y=4$ and $8x+4y=8$. The second is twice the first, so there are **infinitely many solutions**.
- $k=-4$: $-4x+2y=4$ and $8x-4y=8$. Multiplying the first by $-2$ gives $8x-4y=-8$, which contradicts the second. There are **no solutions**.

**Takeaway.** Use $\det = 0$ to locate the exceptional parameter values, then substitute each one back to classify it. In numerical work, note that a small determinant does not by itself mean a matrix is nearly singular: $0.001 I$ has a tiny determinant but is perfectly easy to invert.

---

## Nonsingular Matrix Equivalences Round7

An $n \times n$ matrix $A$ is **nonsingular** (invertible) if there is a matrix $A^{-1}$ with $AA^{-1} = A^{-1}A = I_n$. The determinant adds a single-number test to the list of equivalent characterizations.

**Theorem.** For a square matrix $A$, the following are equivalent:

1. $A$ is nonsingular.
2. $A\mathbf{x} = \mathbf{0}$ has only the solution $\mathbf{x} = \mathbf{0}$.
3. $A\mathbf{x} = \mathbf{b}$ has exactly one solution for every $\mathbf{b} \in \mathbb{R}^n$.
4. The reduced row echelon form of $A$ is $I_n$.
5. $A$ is a product of elementary matrices.
6. $\det A \neq 0$.

**Proof that (4) ⇔ (6).** Let $R$ be the reduced row echelon form of $A$. Each elementary row operation multiplies the determinant by a nonzero factor: $-1$ for a swap, $c \neq 0$ for a scaling, and $1$ for a row replacement. Hence $\det R = \alpha \det A$ with $\alpha \neq 0$. Since $R$ is square, either $R = I_n$, giving $\det R = 1$, or $R$ has a zero row, giving $\det R = 0$. Therefore $\det A \neq 0$ exactly when $R = I_n$. $\blacksquare$

### Worked Example

For which $k$ is the following matrix singular?

$$A = \begin{pmatrix} 1 & 2 & 1 \\ 0 & 1 & 3 \\ 2 & 5 & k \end{pmatrix}$$

Expanding along the first row,

$$\det A = 1(k - 15) - 2(0 - 6) + 1(0 - 2) = k - 5.$$

Thus $A$ is singular precisely when $k = 5$. For every other $k$, all six statements hold.

### Problem-Solving Application

**Problem.** With $k = 5$, solve $A\mathbf{x} = \mathbf{b}$ for $\mathbf{b} = (1, 2, 4)^T$.

Because $\det A = 0$, we cannot use $A^{-1}$. The theorem says that *not every* $\mathbf{b}$ yields exactly one solution, but it does not say whether this particular $\mathbf{b}$ yields none or infinitely many. We must check.

Row 3 of $A$ equals $2(\text{row }1) + (\text{row }2)$, so consistency requires $b_3 = 2b_1 + b_2$. Here $4 = 2(1) + 2$, so solutions exist. Setting $z = t$ and back-substituting gives

$$\mathbf{x} = \begin{pmatrix} -3 \\ 2 \\ 0 \end{pmatrix} + t \begin{pmatrix} 5 \\ -3 \\ 1 \end{pmatrix}, \quad t \in \mathbb{R}.$$

The direction vector $(5, -3, 1)^T$ is a nonzero solution of $A\mathbf{x} = \mathbf{0}$, confirming that statement (2) fails.

**Strategy.** Use the determinant for small or parameter-dependent matrices, and row reduction when you need actual solutions or when $n$ is large. In numerical work, a small determinant alone does not mean "nearly singular": $\det(0.1 I_{10}) = 10^{-10}$, yet this matrix is easy to invert.
```
