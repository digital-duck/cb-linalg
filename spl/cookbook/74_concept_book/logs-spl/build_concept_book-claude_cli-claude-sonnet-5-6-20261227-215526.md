# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2072 in / 1312 out
- **Latency:** 37235ms
- **Timestamp:** 2026-12-27 21:55:26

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

## Matrix Inverse

A square $n \times n$ matrix $A$ is **invertible** (or *nonsingular*) if there is a matrix $A^{-1}$ such that

$$AA^{-1} = A^{-1}A = I_n,$$

where $I_n$ is the identity matrix. The inverse undoes $A$: if $A\mathbf{x} = \mathbf{b}$, then $\mathbf{x} = A^{-1}\mathbf{b}$.

An inverse, if it exists, is **unique**. If $B$ and $C$ are both inverses of $A$, then $B = B(AC) = (BA)C = C$.

**Theorem.** $A$ is invertible if and only if $\det A \neq 0$.

*Proof.* If $A^{-1}$ exists, then $\det(A)\det(A^{-1}) = \det(I_n) = 1$, so $\det A \neq 0$. Conversely, the adjugate identity $A\,\operatorname{adj}(A) = \operatorname{adj}(A)\,A = (\det A)I_n$ shows that if $\det A \neq 0$, then $A^{-1} = \operatorname{adj}(A)/\det A$. $\blacksquare$

For a $2 \times 2$ matrix, this gives

$$\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \frac{1}{ad-bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}.$$

### Worked Example

Invert $A = \begin{pmatrix} 2 & 1 \\ 5 & 3 \end{pmatrix}$.

First, $\det A = (2)(3) - (1)(5) = 1 \neq 0$, so the inverse exists:

$$A^{-1} = \begin{pmatrix} 3 & -1 \\ -5 & 2 \end{pmatrix}.$$

Check:

$$AA^{-1} = \begin{pmatrix} 6-5 & -2+2 \\ 15-15 & -5+6 \end{pmatrix} = I_2.$$

For larger matrices, use **Gauss–Jordan elimination**: row-reduce $[A \mid I_n]$ until it becomes $[I_n \mid A^{-1}]$. If the left block cannot be turned into $I_n$, then $A$ is singular. This takes $O(n^3)$ arithmetic operations.

### Problem-Solving Application

**Problem.** Using the same $A$, solve $A\mathbf{x} = \mathbf{x} + \mathbf{c}$, where $\mathbf{c} = \begin{pmatrix} 3 \\ 6 \end{pmatrix}$.

**Strategy.** Collect the unknowns before inverting:

$$(A - I)\mathbf{x} = \mathbf{c}.$$

Note that we write $A - I$, not $A - 1$, since a scalar cannot be subtracted from a matrix in this way.

**Solve.** We have $A - I = \begin{pmatrix} 1 & 1 \\ 5 & 2 \end{pmatrix}$, with determinant $-3$. Therefore

$$\mathbf{x} = (A-I)^{-1}\mathbf{c} = -\frac{1}{3}\begin{pmatrix} 2 & -1 \\ -5 & 1 \end{pmatrix}\begin{pmatrix} 3 \\ 6 \end{pmatrix} = \begin{pmatrix} 0 \\ 3 \end{pmatrix}.$$

**Verify.** Both $A\mathbf{x}$ and $\mathbf{x} + \mathbf{c}$ equal $\begin{pmatrix} 3 \\ 9 \end{pmatrix}$.

**Watch the order.** Matrix multiplication is not commutative, so multiply by the inverse on the same side of both members. For invertible $A$ and $B$, $AX = C$ gives $X = A^{-1}C$, while $XA = C$ gives $X = CA^{-1}$. Similarly, $(AB)^{-1} = B^{-1}A^{-1}$: undo the last operation first.

In numerical computing, to solve $A\mathbf{x} = \mathbf{b}$, prefer elimination (such as LU factorization) to forming $A^{-1}$ explicitly. It is faster and usually more accurate.

---

## Computing Matrix Inverse

**Definition.** For a nonsingular $n \times n$ matrix $A$, the inverse $A^{-1}$ is the unique matrix satisfying $AA^{-1} = A^{-1}A = I$. To compute it, form the augmented matrix $[\,A \mid I\,]$ and apply elementary row operations (swap rows, scale a row by a nonzero constant, add a multiple of one row to another) until the left block becomes $I$:

$$[\,A \mid I\,] \longrightarrow [\,I \mid A^{-1}\,]$$

**Why it works.** Each row operation is left-multiplication by an elementary matrix $E_i$. If $E_k \cdots E_1 A = I$, then $E_k \cdots E_1 = A^{-1}$. The same operations turn the right block into $E_k \cdots E_1 I = A^{-1}$. If the left block ever acquires a zero row, $A$ is singular and has no inverse.

```mermaid
flowchart TD
    S["Form augmented matrix A | I"] --> P{"Nonzero pivot available in current column?"}
    P -- No --> X["Stop: A is singular"]
    P -- Yes --> R["Swap if needed, scale pivot to 1"]
    R --> C["Clear all other entries in the column"]
    C --> M{"More columns?"}
    M -- Yes --> P
    M -- No --> D["Right block is the inverse"]
```
*Gauss–Jordan procedure for computing an inverse or detecting singularity.*

**Worked example.** Invert $A = \begin{bmatrix} 1 & 2 \\ 3 & 7 \end{bmatrix}$.

$$\left[\begin{array}{cc|cc} 1 & 2 & 1 & 0 \\ 3 & 7 & 0 & 1 \end{array}\right] \xrightarrow{R_2 - 3R_1} \left[\begin{array}{cc|cc} 1 & 2 & 1 & 0 \\ 0 & 1 & -3 & 1 \end{array}\right] \xrightarrow{R_1 - 2R_2} \left[\begin{array}{cc|cc} 1 & 0 & 7 & -2 \\ 0 & 1 & -3 & 1 \end{array}\right]$$

So $A^{-1} = \begin{bmatrix} 7 & -2 \\ -3 & 1 \end{bmatrix}$. Check: $AA^{-1} = I$.

**Problem-solving application.** A workshop makes two products. One unit of product 1 needs 1 machine-hour and 3 labor-hours; one unit of product 2 needs 2 and 7. Daily output $\mathbf{x}$ satisfies $A\mathbf{x} = \mathbf{b}$, where $\mathbf{b}$ lists the available hours. Since $\mathbf{x} = A^{-1}\mathbf{b}$, one inverse handles every day's schedule:

$$\mathbf{b} = \begin{bmatrix} 20 \\ 65 \end{bmatrix} \Rightarrow \mathbf{x} = \begin{bmatrix} 7(20) - 2(65) \\ -3(20) + 65 \end{bmatrix} = \begin{bmatrix} 10 \\ 5 \end{bmatrix}$$

**Cost.** The procedure takes $O(n^3)$ arithmetic operations. For a single system, row-reducing $[\,A \mid \mathbf{b}\,]$ is cheaper. In floating-point work, choose the largest-magnitude available pivot (partial pivoting) to limit round-off error.

**Try it.** Apply the procedure to $\begin{bmatrix} 2 & 4 \\ 1 & 2 \end{bmatrix}$. What appears in the left block, and what does it tell you about the columns?
```
