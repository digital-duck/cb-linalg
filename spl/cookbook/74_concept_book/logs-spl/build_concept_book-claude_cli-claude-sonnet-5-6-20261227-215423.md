# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1066 in / 549 out
- **Latency:** 24512ms
- **Timestamp:** 2026-12-27 21:54:23

## Output

```output


---

## Matrix

**Definition.** A *matrix* is a rectangular array of numbers arranged in $m$ rows and $n$ columns. We say it has size $m \times n$. The entry in row $i$, column $j$ is written $a_{ij}$:

$$A = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix}$$

A linear system of $m$ equations in $n$ unknowns has a **coefficient matrix** $A$ ($m \times n$) and a constant vector $\mathbf{b}$ ($m \times 1$). Joining them gives the **augmented matrix** $[A \mid \mathbf{b}]$, of size $m \times (n+1)$.

Three **elementary row operations** preserve the solution set: swapping two rows, multiplying a row by a nonzero number, and adding a multiple of one row to another. Each is reversible, so no solutions are gained or lost.

**Worked example.** Solve

$$\begin{aligned} x + 2y &= 8 \\ 3x - y &= 3 \end{aligned}$$

Encode the system, then eliminate $x$ from row 2 using $R_2 \to R_2 - 3R_1$:

$$\left[\begin{array}{cc|c} 1 & 2 & 8 \\ 3 & -1 & 3 \end{array}\right] \to \left[\begin{array}{cc|c} 1 & 2 & 8 \\ 0 & -7 & -21 \end{array}\right]$$

Row 2 says $-7y = -21$, so $y = 3$. Row 1 then gives $x = 8 - 2(3) = 2$. Check in the second equation: $3(2) - 3 = 3$. ✓

```mermaid
flowchart LR
    A["Linear system"] --> B["Augmented matrix"]
    B --> C["Row operations"]
    C --> D["Triangular form"]
    D --> E["Back-substitution"]
    E --> F["Solution"]
```
*Solving a linear system with a matrix (here, one with a unique solution).*

**Problem-solving application.** A theater sells adult tickets for \$12 and student tickets for \$8. It sells 200 tickets for \$2,000. How many of each were sold?

Let $a$ and $s$ be the numbers of adult and student tickets. One equation counts tickets and the other counts dollars:

$$\left[\begin{array}{cc|c} 1 & 1 & 200 \\ 12 & 8 & 2000 \end{array}\right] \xrightarrow{R_2 - 12R_1} \left[\begin{array}{cc|c} 1 & 1 & 200 \\ 0 & -4 & -400 \end{array}\right]$$

Thus $s = 100$ and $a = 100$.

**Reading the outcome.** Elimination also reveals when there is no unique answer. A row $[0 \;\cdots\; 0 \mid c]$ with $c \neq 0$ claims $0 = c$, so the system has **no solution**. If no such row appears but there are fewer pivots (leading nonzero entries) than unknowns, there are **infinitely many solutions**.

**Try it:** For what value of $k$ does the system $x + 2y = 4$, $3x + 6y = k$ have solutions? Apply $R_2 - 3R_1$ and interpret the last row. (Answer: $k = 12$, giving infinitely many.)

---

## Complex Conjugate Matrix

**Definition.** Let $A = [a_{jk}]$ be an $m \times n$ matrix with complex entries. Its **complex conjugate matrix** $\overline{A}$ is the $m \times n$ matrix obtained by conjugating every entry:

$$(\overline{A})_{jk} = \overline{a_{jk}}, \qquad \overline{x+iy} = x - iy \quad (x, y \in \mathbb{R}).$$

The shape is unchanged and no entries move. This distinguishes conjugation from transposition, which swaps rows and columns.

**Key properties.** Scalar conjugation respects sums and products, so for compatible matrices and a scalar $c$:

$$\overline{A+B} = \overline{A}+\overline{B}, \quad \overline{cA} = \overline{c}\,\overline{A}, \quad \overline{AB} = \overline{A}\,\overline{B}, \quad \overline{\overline{A}} = A.$$

The product rule follows entrywise:

$$\overline{(AB)_{jk}} = \overline{\sum_r a_{jr}b_{rk}} = \sum_r \overline{a_{jr}}\,\overline{b_{rk}} = (\overline{A}\,\overline{B})_{jk}.$$

Unlike the transpose, conjugation does **not** reverse the order of a product. Also, $A$ is real exactly when $\overline{A} = A$.

**Worked example.** Let

$$A = \begin{bmatrix} 2+i & -3i \\ 4 & 1-2i \end{bmatrix}, \qquad \text{so} \qquad \overline{A} = \begin{bmatrix} 2-i & 3i \\ 4 & 1+2i \end{bmatrix}.$$

Now compare determinants:

$$\det A = (2+i)(1-2i) - (-3i)(4) = (4-3i) + 12i = 4+9i.$$

$$\det \overline{A} = (2-i)(1+2i) - (3i)(4) = (4+3i) - 12i = 4-9i.$$

Thus $\det\overline{A} = \overline{\det A}$. This holds for every square matrix, because a determinant is built only from sums and products of entries.

**Problem-solving application.**

*Problem.* The real matrix $M = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ has eigenvalue $i$ with eigenvector $\mathbf{v} = \begin{bmatrix} 1 \\ -i \end{bmatrix}$. Find its other eigenvalue and a corresponding eigenvector without solving the characteristic equation.

*Solution.* Start from $M\mathbf{v} = i\mathbf{v}$ and conjugate both sides:

$$\overline{M}\,\overline{\mathbf{v}} = \overline{i}\,\overline{\mathbf{v}}.$$

Since $M$ is real, $\overline{M} = M$, so $M\overline{\mathbf{v}} = -i\,\overline{\mathbf{v}}$. The other eigenvalue and its eigenvector are therefore

$$\lambda = -i, \qquad \overline{\mathbf{v}} = \begin{bmatrix} 1 \\ i \end{bmatrix}.$$

*Check:* $M\overline{\mathbf{v}} = \begin{bmatrix} -i \\ 1 \end{bmatrix} = -i\begin{bmatrix} 1 \\ i \end{bmatrix}$, as required.

**Takeaway.** Non-real eigenvalues of a real matrix always occur in conjugate pairs, with conjugate eigenvectors. The argument fails if the matrix has non-real entries, since then $\overline{M} \neq M$. When solving problems, check that the matrix is real before using this shortcut.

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

## Transpose

The **transpose** of an $m \times n$ matrix $A$, written $A^T$, is the $n \times m$ matrix formed by swapping the rows and columns of $A$. Entry by entry,

$$(A^T)_{ij} = A_{ji}.$$

Row $i$ of $A$ becomes column $i$ of $A^T$. For a square matrix, this reflects the entries across the main diagonal. A matrix with $A^T = A$ is called **symmetric**.

The key properties, for matrices of compatible sizes and a scalar $c$, are:

$$(A^T)^T = A, \quad (A+B)^T = A^T + B^T, \quad (cA)^T = cA^T, \quad (AB)^T = B^T A^T.$$

The last rule **reverses the order**. To prove it, let $A$ be $m \times n$ and $B$ be $n \times p$. Then

$$\big((AB)^T\big)_{ij} = (AB)_{ji} = \sum_{k=1}^{n} A_{jk}B_{ki} = \sum_{k=1}^{n} (B^T)_{ik}(A^T)_{kj} = (B^T A^T)_{ij}. \qquad \blacksquare$$

### Worked example

Let

$$A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}, \quad \text{so} \quad A^T = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \end{bmatrix}.$$

Their product is

$$A^T A = \begin{bmatrix} 3 & 3 \\ 3 & 5 \end{bmatrix}.$$

The result is symmetric, and this is no accident: $(A^TA)^T = A^T(A^T)^T = A^TA$ for *every* matrix $A$.

### Problem-solving application: fitting a line

**Problem.** Find the line $y = c + mx$ that best fits the points $(0,1)$, $(1,3)$, and $(2,4)$.

**Set up.** Using the matrix $A$ above, we want $A\mathbf{x} \approx \mathbf{b}$, where $\mathbf{x} = (c, m)^T$ and $\mathbf{b} = (1,3,4)^T$. No exact solution exists because the points are not collinear.

**Key idea.** The least-squares solution makes the error $\mathbf{b} - A\mathbf{x}$ perpendicular to every column of $A$. The transpose expresses all of these dot-product conditions at once:

$$A^T(\mathbf{b} - A\mathbf{x}) = \mathbf{0} \quad \Longrightarrow \quad A^TA\,\mathbf{x} = A^T\mathbf{b}.$$

**Solve.** Since $A^T\mathbf{b} = (8, 11)^T$, we have

$$3c + 3m = 8, \qquad 3c + 5m = 11.$$

Subtracting the equations gives $m = \tfrac{3}{2}$, and then $c = \tfrac{7}{6}$. The best-fit line is

$$y = \tfrac{7}{6} + \tfrac{3}{2}x.$$

**Check.** The errors (observed minus predicted) are $-\tfrac16, \tfrac13, -\tfrac16$. They sum to zero and are also perpendicular to $(0,1,2)^T$, as required.

**Your turn.** Refit the line after changing the third point to $(2,5)$. Which parts of the calculation stay the same?

---

## Adjoint

**Definition.** The **adjoint** (or conjugate transpose) of an $m \times n$ complex matrix $A$ is the $n \times m$ matrix $A^*$ obtained by transposing $A$ and conjugating every entry:

$$(A^*)_{ij} = \overline{A_{ji}}$$

For a real matrix, $A^* = A^T$. This is different from the *adjugate* (sometimes called the "classical adjoint"), which is built from cofactors.

**Why it matters.** Use the inner product $\langle u, v\rangle = v^*u = \sum_k u_k\overline{v_k}$. The adjoint is what lets you move a matrix from one side of an inner product to the other.

**Theorem.** For all $x \in \mathbb{C}^n$ and $y \in \mathbb{C}^m$, $\langle Ax, y\rangle = \langle x, A^*y\rangle$.

**Proof.** Since $(AB)^* = B^*A^*$ and $(A^*)^* = A$,

$$\langle x, A^*y\rangle = (A^*y)^*x = y^*Ax = \langle Ax, y\rangle. \qquad \blacksquare$$

**Worked example.** Let

$$A = \begin{pmatrix} 1+i & 2 \\ 3i & 4-i \end{pmatrix}, \quad\text{so}\quad A^* = \begin{pmatrix} 1-i & -3i \\ 2 & 4+i \end{pmatrix}.$$

Test the theorem with $x = (1,0)^T$ and $y = (0,1)^T$. First, $Ax = (1+i,\ 3i)^T$, so $\langle Ax, y\rangle = 3i$. Next, $A^*y = (-3i,\ 4+i)^T$, so $\langle x, A^*y\rangle = \overline{-3i} = 3i$. The two sides agree.

**Problem-solving application: least squares.** Find the complex number $z$ that minimizes $\|Az - b\|$, where

$$A = \begin{pmatrix}1\\ i\end{pmatrix}, \qquad b = \begin{pmatrix}2\\ 0\end{pmatrix}.$$

*Strategy.* At the best $z$, the residual $r = b - Az$ must be orthogonal to every vector $Aw$ that $A$ can produce. By the theorem, $\langle Aw, r\rangle = \langle w, A^*r\rangle$, which vanishes for every $w$ exactly when $A^*r = 0$. This gives the **normal equations**:

$$A^*Az = A^*b$$

*Solve.* Here $A^* = (1,\ -i)$, so $A^*A = 1 + (-i)(i) = 2$ and $A^*b = 2$. Therefore $z = 1$.

*Check.* The residual is $r = (1,\ -i)^T$, and $A^*r = 1 + (-i)(-i) = 0$, as required. The minimum error is $\|r\| = \sqrt{2}$.

Using $A^T$ instead would give $A^TA = 1 + i^2 = 0$ and $A^Tb = 2$, producing the impossible equation $0 = 2$. For complex problems, the conjugation is essential.

**Try it.** A matrix is *Hermitian* if $A^* = A$. Use the theorem to show that every eigenvalue $\lambda$ of a Hermitian matrix is real. *Hint:* evaluate $\langle Av, v\rangle$ two ways for an eigenvector $v$.

---

## Matrix Addition

Let $A = [a_{ij}]$ and $B = [b_{ij}]$ both be $m \times n$ matrices ($m$ rows, $n$ columns). Their **sum** $A + B$ is the $m \times n$ matrix formed by adding corresponding entries:

$$(A+B)_{ij} = a_{ij} + b_{ij}, \qquad 1 \le i \le m,\; 1 \le j \le n.$$

If the sizes differ, the sum is **undefined**.

Because the operation works entry by entry, it inherits rules from real-number addition. For any $m \times n$ matrices $A, B, C$:

- **Commutativity:** $A + B = B + A$
- **Associativity:** $(A+B)+C = A+(B+C)$

**Proof of commutativity:** Both $A+B$ and $B+A$ are $m \times n$, and for every $i, j$,

$$(A+B)_{ij} = a_{ij} + b_{ij} = b_{ij} + a_{ij} = (B+A)_{ij}. \qquad \blacksquare$$

Associativity follows by the same entrywise method.

### Worked Example

$$\begin{bmatrix} 3 & -1 & 4 \\ 0 & 5 & 2 \end{bmatrix} + \begin{bmatrix} 1 & 6 & -4 \\ 7 & -5 & 3 \end{bmatrix} = \begin{bmatrix} 3+1 & -1+6 & 4-4 \\ 0+7 & 5-5 & 2+3 \end{bmatrix} = \begin{bmatrix} 4 & 5 & 0 \\ 7 & 0 & 5 \end{bmatrix}$$

Both inputs are $2 \times 3$, so the output is also $2 \times 3$.

### Problem-Solving Application

**Problem:** Find $x, y, z$ such that

$$\begin{bmatrix} 2x & y \\ 3 & 4 \end{bmatrix} + \begin{bmatrix} y & 1 \\ z & x \end{bmatrix} = \begin{bmatrix} 11 & 4 \\ 8 & 8 \end{bmatrix}.$$

**Strategy:** Two matrices of the same size are equal only if all corresponding entries are equal, so one matrix equation becomes four scalar equations:

$$2x + y = 11, \quad y + 1 = 4, \quad 3 + z = 8, \quad 4 + x = 8.$$

**Solve:** Start with the equations containing one unknown: $y = 3$, $z = 5$, and $x = 4$.

**Check:** The remaining equation gives $2(4) + 3 = 11$ ✓. This check matters: there are four equations but only three unknowns, so a solution need not exist. If the upper-left target were $12$, the system would be inconsistent.

**Computational cost:** Adding two $m \times n$ matrices takes exactly $mn$ scalar additions, one per entry. The work therefore grows in direct proportion to the number of entries. No method can do asymptotically better when all $mn$ output entries must be written explicitly.

**Try it:** Find the $2 \times 2$ matrix $X$ satisfying

$$\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} + X = \begin{bmatrix} 5 & 5 \\ 5 & 5 \end{bmatrix}.$$

Then explain why only one matrix $X$ works.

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

## Matrix Scalar Multiplication

**Definition.** Let $A$ be an $m \times n$ matrix with entries $a_{ij}$, and let $c$ be a scalar (a real number here). The **scalar multiple** $cA$ is the $m \times n$ matrix defined entrywise by

$$(cA)_{ij} = c\,a_{ij}, \qquad 1 \le i \le m,\; 1 \le j \le n.$$

The shape never changes, and every entry is scaled. Computing $cA$ takes $mn$ multiplications.

Because the operation acts entry by entry, it inherits the rules of real-number arithmetic. For same-sized matrices $A, B$ and scalars $c, d$:

- $c(A+B) = cA + cB$
- $(c+d)A = cA + dA$
- $c(dA) = (cd)A$
- $1A = A$

To prove the first rule, compare the $(i,j)$ entries: $c(a_{ij}+b_{ij}) = ca_{ij}+cb_{ij}$. The other rules follow the same way.

**Worked example.** Compute $-3A$ for

$$A = \begin{bmatrix} 2 & -1 & 0 \\ 4 & \tfrac{1}{3} & -5 \end{bmatrix}.$$

Multiply all six entries by $-3$:

$$-3A = \begin{bmatrix} -6 & 3 & 0 \\ -12 & -1 & 15 \end{bmatrix}.$$

The result is still $2 \times 3$. Every nonzero entry changed sign, and zero stayed zero.

**Problem-solving application.** Scalar multiplication lets you solve matrix equations much like ordinary linear equations.

*Problem:* Find $X$ if $2X + 3B = C$, where

$$B = \begin{bmatrix} 1 & 0 \\ -2 & 4 \end{bmatrix}, \quad C = \begin{bmatrix} 7 & 6 \\ 2 & 8 \end{bmatrix}.$$

*Solve symbolically first.* Subtract $3B$ from both sides, then multiply by $\tfrac12$:

$$X = \tfrac12\,(C - 3B).$$

*Then compute.*

$$C - 3B = \begin{bmatrix} 7-3 & 6-0 \\ 2-(-6) & 8-12 \end{bmatrix} = \begin{bmatrix} 4 & 6 \\ 8 & -4 \end{bmatrix},$$

so

$$X = \begin{bmatrix} 2 & 3 \\ 4 & -2 \end{bmatrix}.$$

*Check:* $2X + 3B = \begin{bmatrix} 4+3 & 6+0 \\ 8-6 & -4+12 \end{bmatrix} = C$. ✓

**Watch for a common trap.** For determinants of an $n \times n$ matrix,

$$\det(cA) = c^n \det(A),$$

not $c\det(A)$. The scalar multiplies all $n$ rows, and each row contributes one factor of $c$. For example, doubling every entry of a $3 \times 3$ matrix multiplies its determinant by $2^3 = 8$.

**Try it.** A store's price matrix $P$ lists several products across several branches. Write the matrix of prices after a 15% discount, then after adding 8% sales tax to the discounted prices. (Answer: $1.08(0.85P) = 0.918P$.)

---

## Zero Matrix

**Definition.** The **zero matrix** $O_{m \times n}$ is the $m \times n$ matrix whose entries are all zero: $(O)_{ij} = 0$ for every $i, j$. There is one for each size, and the subscript is often dropped when the size is clear from context.

Its defining role is as the **additive identity**. For every $m \times n$ matrix $A$,

$$A + O = O + A = A.$$

This holds because addition is entrywise: $(A+O)_{ij} = a_{ij} + 0 = a_{ij}$.

**Uniqueness theorem.** Only one $m \times n$ matrix has this property. *Proof:* Suppose $Z$ is also an additive identity. Then $O + Z = O$ (since $Z$ is an identity) and $O + Z = Z$ (since $O$ is an identity). Hence $Z = O$. $\blacksquare$

The zero matrix also satisfies $A + (-A) = O$ and $0A = O$. In multiplication, $A_{m \times n}\,O_{n \times p} = O_{m \times p}$, so dimensions matter.

**Worked example.** Solve for $X$:

$$X + \begin{pmatrix} 3 & -1 \\ 0 & 5 \end{pmatrix} = O.$$

Add the additive inverse of the known matrix to both sides. The left side becomes $X + O = X$, so

$$X = \begin{pmatrix} -3 & 1 \\ 0 & -5 \end{pmatrix}.$$

Check: each entry of $X$ cancels the corresponding entry of the given matrix.

**Problem-solving application.** For real numbers, $ab = 0$ forces $a = 0$ or $b = 0$. Does $AB = O$ force $A = O$ or $B = O$?

*Problem:* Find a nonzero $B$ such that $AB = O$, where

$$A = \begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}.$$

*Strategy:* Each column $\mathbf{b}$ of $B$ must satisfy $A\mathbf{b} = \mathbf{0}$. With $\mathbf{b} = (x, y)^T$, both rows reduce to $x + 2y = 0$, so $\mathbf{b} = t(-2, 1)^T$. Choosing $t = 1$ and $t = 3$ for the two columns gives

$$B = \begin{pmatrix} -2 & -6 \\ 1 & 3 \end{pmatrix}, \qquad AB = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}.$$

So two nonzero matrices can multiply to the zero matrix. Such matrices are called **zero divisors**.

**Takeaway.** Never cancel a matrix factor automatically. From $AB = AC$ you get $A(B - C) = O$, which implies $B = C$ only under extra conditions, such as $A$ being invertible. In this example, $A$ is not invertible because $\det A = 1(4) - 2(2) = 0$.

---

## Matrix Multiplication Properties

**Definition.** Let $A$ be $m\times n$, let $c$ be a scalar, and let $B, C$ have sizes for which each expression below is defined. The product is $(AB)_{ij}=\sum_{k} A_{ik}B_{kj}$.

**Theorem.**

1. **Zero and identity:** $A0=0$, $0A=0$, and $AI_n=A=I_mA$.
2. **Distributivity:** $A(B+C)=AB+AC$ and $(B+C)D=BD+CD$.
3. **Scalars:** $c(AB)=(cA)B=A(cB)$.
4. **Associativity:** $(AB)C=A(BC)$.
5. **Conjugation and transpose:** $\overline{AB}=\bar A\,\bar B$, $(AB)^T=B^TA^T$, and $(AB)^*=B^*A^*$, where $A^*=\bar A^{\,T}$.
6. **Inner products:** with $\langle u,v\rangle=u^*v$, we have $\langle Au,v\rangle=\langle u,A^*v\rangle$.

**Proof of associativity.** Finite sums may be reordered, so
$$[(AB)C]_{ij}=\sum_l\Big(\sum_k A_{ik}B_{kl}\Big)C_{lj}=\sum_k A_{ik}\Big(\sum_l B_{kl}C_{lj}\Big)=[A(BC)]_{ij}.$$

Property 6 then follows from property 5: $\langle Au,v\rangle=(Au)^*v=u^*(A^*v)$.

Commutativity is **not** on the list: in general $AB\neq BA$. Also, $AB=0$ does not force $A=0$ or $B=0$.

**Worked example.** Let
$$A=\begin{pmatrix}1&i\\0&2\end{pmatrix},\quad u=\begin{pmatrix}1\\1\end{pmatrix},\quad v=\begin{pmatrix}i\\1\end{pmatrix}.$$

Then $Au=(1+i,\;2)^T$, so $\langle Au,v\rangle=(1-i)(i)+(2)(1)=3+i$.

Alternatively, $A^*=\begin{pmatrix}1&0\\-i&2\end{pmatrix}$ and $A^*v=(i,\;3)^T$, so $\langle u,A^*v\rangle=i+3$. The two sides agree.

**Problem-solving application.** Suppose $A$ and $B$ are $n\times n$ and $x$ is in $\mathbb{C}^n$. How should you compute $ABx$?

- $(AB)x$ forms a matrix product first, using $n^3$ scalar multiplications, then $n^2$ more.
- $A(Bx)$ uses two matrix–vector products, for only $2n^2$.

Associativity guarantees identical answers in exact arithmetic. For $n=1000$, the second method needs $2\times10^6$ multiplications instead of about $10^9$, roughly 500 times fewer.

**Try it.** Show that $A^*A$ is Hermitian and that $\langle x,A^*Ax\rangle\ge 0$.

*Solution:* By property 5, $(A^*A)^*=A^*(A^*)^*=A^*A$. By property 6,
$$\langle x,A^*Ax\rangle=\langle Ax,Ax\rangle=\|Ax\|^2\ge0.$$

No entries were needed. This fact underlies least-squares fitting, where $A^*A$ appears in the normal equations $A^*Ax=A^*b$.
```
