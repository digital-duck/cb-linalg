# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 10078 in / 6219 out
- **Latency:** 152811ms
- **Timestamp:** 2026-12-27 21:49:26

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

## Unitary Matrix

A square complex matrix $U \in \mathbb{C}^{n\times n}$ is **unitary** if

$$U^*U = I,$$

where $U^*$ is the **conjugate transpose**: transpose $U$, then replace every $i$ with $-i$. For square matrices this also implies $UU^* = I$, so $U^{-1} = U^*$. Equivalently, the columns of $U$ are **orthonormal**: each has length 1, and any two have inner product $\mathbf{u}^*\mathbf{v} = 0$. A real unitary matrix is called **orthogonal**.

**Theorem.** A unitary matrix preserves inner products and therefore lengths.

*Proof.* $(U\mathbf{x})^*(U\mathbf{y}) = \mathbf{x}^*U^*U\mathbf{y} = \mathbf{x}^*\mathbf{y}$. Setting $\mathbf{y}=\mathbf{x}$ gives $\|U\mathbf{x}\| = \|\mathbf{x}\|$. $\blacksquare$

It follows that every eigenvalue satisfies $|\lambda| = 1$: if $U\mathbf{v}=\lambda\mathbf{v}$ with $\mathbf{v}\neq 0$, then $\|\mathbf{v}\| = \|U\mathbf{v}\| = |\lambda|\,\|\mathbf{v}\|$.

### Worked Example

Verify that $U = \frac{1}{\sqrt2}\begin{pmatrix}1 & i\\ i & 1\end{pmatrix}$ is unitary.

$$U^*U = \frac12\begin{pmatrix}1 & -i\\ -i & 1\end{pmatrix}\begin{pmatrix}1 & i\\ i & 1\end{pmatrix} = \frac12\begin{pmatrix}2 & 0\\ 0 & 2\end{pmatrix} = I$$

Note that using the plain transpose $U^T$ would give off-diagonal entries of $i$, not $0$. Conjugation is essential.

### Problem-Solving Application

**Problem 1: Solve $U\mathbf{x}=\mathbf{b}$** for the matrix above and $\mathbf{b} = (1, i)^T$.

No row reduction is needed, because the inverse is just $U^*$:

$$\mathbf{x} = U^*\mathbf{b} = \frac{1}{\sqrt2}\begin{pmatrix}1 & -i\\ -i & 1\end{pmatrix}\begin{pmatrix}1\\ i\end{pmatrix} = \begin{pmatrix}\sqrt2\\ 0\end{pmatrix}$$

*Check:* $\|\mathbf{x}\|^2 = 2$ and $\|\mathbf{b}\|^2 = |1|^2+|i|^2 = 2$, as the theorem requires.

**Problem 2: Find $c$** so that $V=\begin{pmatrix}3/5 & 4i/5\\ 4i/5 & c\end{pmatrix}$ is unitary.

The columns must be orthogonal. Conjugating the first column gives

$$\tfrac35\cdot\tfrac{4i}{5} + \left(-\tfrac{4i}{5}\right)c = 0 \quad\Longrightarrow\quad c = \tfrac35.$$

The second column then has squared length $\frac{16}{25}+\frac{9}{25}=1$, so $V$ is unitary.

**Why it matters:** In quantum computing, every gate is a unitary matrix. Norm preservation guarantees that measurement probabilities still sum to 1, and $U^{-1}=U^*$ means every gate is reversible.

---

## Orthogonal Matrix

A real $n \times n$ matrix $Q$ is **orthogonal** if

$$Q^{T}Q = I.$$

It is the real-entry case of a unitary matrix. Entry $(i,j)$ of $Q^TQ$ is the dot product $\mathbf{q}_i \cdot \mathbf{q}_j$ of columns $i$ and $j$, so the condition says the columns are **orthonormal**: each has length 1, and different columns are perpendicular. Since $Q$ is square, it follows that $Q^{-1} = Q^T$ and $QQ^T = I$, so the rows are orthonormal too.

**Theorem.** An orthogonal matrix preserves dot products, and therefore lengths and angles.

**Proof.** $(Q\mathbf{x})\cdot(Q\mathbf{y}) = (Q\mathbf{x})^T(Q\mathbf{y}) = \mathbf{x}^TQ^TQ\mathbf{y} = \mathbf{x}\cdot\mathbf{y}$. Setting $\mathbf{y}=\mathbf{x}$ gives $\|Q\mathbf{x}\| = \|\mathbf{x}\|$. $\blacksquare$

Also, $1 = \det(Q^TQ) = (\det Q)^2$, so $\det Q = \pm 1$. A value of $+1$ indicates a rotation, while $-1$ indicates an orientation-reversing map, such as a reflection. The converse fails: a determinant of $\pm1$ does not guarantee orthogonality.

### Worked Example

Is this matrix orthogonal?

$$Q = \frac13\begin{pmatrix}2&-2&1\\1&2&2\\2&1&-2\end{pmatrix}$$

Each column has length $\frac13\sqrt{9}=1$. The column dot products are

$$\mathbf{q}_1\cdot\mathbf{q}_2=\tfrac19(-4+2+2)=0,\quad \mathbf{q}_1\cdot\mathbf{q}_3=\tfrac19(2+2-4)=0,$$

$$\mathbf{q}_2\cdot\mathbf{q}_3=\tfrac19(-2+4-2)=0.$$

So $Q$ is orthogonal. Expanding the determinant gives $\det Q=-1$, so $Q$ is not a pure rotation.

### Problem-Solving Application

**Problem 1.** Solve $Q\mathbf{x}=\mathbf{b}$ for $\mathbf{b}=(3,6,9)^T$.

No row reduction is needed. Multiply both sides by $Q^T$:

$$\mathbf{x}=Q^T\mathbf{b}=\frac13\begin{pmatrix}2&1&2\\-2&2&1\\1&2&-2\end{pmatrix}\begin{pmatrix}3\\6\\9\end{pmatrix}=\begin{pmatrix}10\\5\\-1\end{pmatrix}$$

**Check:** $\|\mathbf{x}\|^2=126=\|\mathbf{b}\|^2$, as the theorem requires.

For a general dense matrix, solving by elimination costs $O(n^3)$ operations. With a known orthogonal matrix, computing $Q^T\mathbf{b}$ costs only $O(n^2)$.

**Problem 2.** Find all $(a,b)$ that make $M=\begin{pmatrix}0.6&a\\0.8&b\end{pmatrix}$ orthogonal.

The first column already has length 1. Perpendicularity requires $0.6a+0.8b=0$, so $(a,b)=t(-0.8,\,0.6)$. Unit length forces $t=\pm1$:

- $(a,b)=(-0.8,\,0.6)$ gives $\det M=+1$, a rotation.
- $(a,b)=(0.8,\,-0.6)$ gives $\det M=-1$, a reflection.

**Strategy:** impose perpendicularity first, then normalize, and use the determinant to classify the result.

---

## Unitary Transformations Application

A square complex matrix $U$ is **unitary** if $U^*U = I$, where $U^*$ is the conjugate transpose. A real unitary matrix $Q$ is called **orthogonal** and satisfies $Q^TQ = I$. Its columns are perpendicular unit vectors, and its inverse is simply $Q^T$.

**Theorem.** A unitary transformation preserves inner products, and therefore lengths and angles.

**Proof.** For any vectors $\mathbf{x}$ and $\mathbf{y}$,

$$(U\mathbf{x})^*(U\mathbf{y}) = \mathbf{x}^*U^*U\mathbf{y} = \mathbf{x}^*\mathbf{y}.$$

Setting $\mathbf{y}=\mathbf{x}$ gives $\|U\mathbf{x}\| = \|\mathbf{x}\|$. Since real angles depend only on inner products and lengths, orthogonal matrices preserve angles too. $\blacksquare$

This is why rotations in graphics and simulations move objects without stretching or shearing them. Orthogonal matrices with $\det Q = 1$ are rotations, while those with $\det Q=-1$, such as reflections, reverse orientation.

### Worked Example

Rotate $\mathbf{u}=(5,0)$ and $\mathbf{v}=(5,5)$ using

$$Q=\begin{pmatrix}0.6 & -0.8\\ 0.8 & 0.6\end{pmatrix}.$$

This gives $Q\mathbf{u}=(3,4)$ and $Q\mathbf{v}=(-1,7)$. The lengths remain $5$ and $\sqrt{50}$. The dot product is $25$ both before and after, so the angle between the vectors stays $45^\circ$.

### Problem-Solving Application

**Problem 1.** A game rotates a point $\mathbf{p}=(1,2,3)$ by $90^\circ$ about the $z$-axis, then $90^\circ$ about the $x$-axis. Find the new position and a matrix that undoes the motion.

**Solution.** The first rotation is applied first, so it sits on the right:

$$M=R_xR_z=\begin{pmatrix}0&-1&0\\0&0&-1\\1&0&0\end{pmatrix},\qquad \mathbf{q}=M\mathbf{p}=(-2,-3,1).$$

A product of orthogonal matrices is orthogonal, so the undo matrix is $M^T$, with no row reduction needed. Check: $M^T\mathbf{q}=(1,2,3)$.

**Problem 2.** To save computation, a simulation approximates a small rotation by

$$A=\begin{pmatrix}1&-h\\h&1\end{pmatrix},\quad h=0.01.$$

What happens to an object after $10{,}000$ frames?

**Solution.** Test orthogonality: $A^TA=(1+h^2)I\neq I$. Each frame therefore multiplies every length by $\sqrt{1+h^2}$. After $10{,}000$ frames, the factor is

$$(1.0001)^{5000}\approx 1.65.$$

The object has grown by about $65\%$. To repair this, use $Q=A/\sqrt{1+h^2}$, which is exactly orthogonal. Its rotation angle is $\arctan h$, very close to $h$. In floating-point code, small rounding errors can still accumulate, so programs periodically re-orthonormalize the columns (for example, with the Gram–Schmidt process).

---

## Payoff

A matrix $U$ is **unitary** when $U^\dagger U = I$. Applying unitary transformations means changing how a problem is described without distorting what it contains. This is the natural endpoint of the subject because vector spaces, inner products, adjoints, and eigenvalues all meet in one guarantee:

$$\langle Ux, Uy\rangle = x^\dagger U^\dagger U y = \langle x, y\rangle.$$

Lengths, angles, and orthogonality survive. You are therefore free to choose whichever orthonormal basis makes a problem easiest.

**Worked example.** A qubit has state $\psi = \tfrac{1}{5}(3,4)^T$. Apply the Hadamard gate:

$$H=\frac{1}{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix},\qquad H\psi=\frac{1}{5\sqrt2}\begin{pmatrix}7\\-1\end{pmatrix}.$$

The measurement probabilities change from $\left(\tfrac{9}{25},\tfrac{16}{25}\right)$ to $\left(\tfrac{49}{50},\tfrac{1}{50}\right)$, yet each pair sums to $1$. The information has been redistributed, not lost, and $H^\dagger = H$ recovers it exactly.

**Where this takes you**

- **Quantum computing:** Every gate on an isolated system is unitary. Algorithms arrange interference so that useful answers gain probability.
- **Quantum dynamics:** For a time-independent Hamiltonian $\hat H$, evolution is $U(t)=e^{-i\hat Ht/\hbar}$. In the energy eigenbasis, each component simply acquires a phase.
- **Signal processing:** The normalized discrete Fourier transform, $F_{jk}=e^{-2\pi ijk/N}/\sqrt N$, is unitary. Hence $\|Fx\|=\|x\|$ (Parseval's theorem): signal energy is the same in time and frequency.
- **Numerical computation:** In a least-squares problem, factor $A=QR$ with $Q$ square and unitary. Then $\|Ax-b\|=\|Rx-Q^\dagger b\|$, giving a triangular problem without amplifying the size of errors already in $b$.

The same strategy solves all four: **transform, simplify, and, when needed, transform back**. When you meet a new problem, ask which quantity must be preserved and which basis exposes the structure.

**Your invitation: explore quantum computing.** Let $Z=\operatorname{diag}(1,-1)$, a gate that flips the sign of the second amplitude. Starting from $(1,0)^T$, apply $H$, then $Z$, then $H$, tracking the state after each step. Why does a sign change, invisible to an immediate measurement, completely change the final outcome? Then prove that $HZH$ is the NOT gate. You will have built a small interference circuit and seen the central idea behind much larger quantum algorithms.
```
