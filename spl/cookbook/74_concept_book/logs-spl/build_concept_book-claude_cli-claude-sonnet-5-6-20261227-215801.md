# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3325 in / 2004 out
- **Latency:** 57839ms
- **Timestamp:** 2026-12-27 21:58:01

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

## Column Space

**Definition.** Let $A$ be an $m \times n$ matrix with columns $\mathbf{a}_1, \dots, \mathbf{a}_n \in \mathbb{R}^m$. The **column space** of $A$ is the set of all linear combinations of those columns:

$$C(A) = \operatorname{span}\{\mathbf{a}_1, \dots, \mathbf{a}_n\} = \{A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n\}$$

It is a subspace of $\mathbb{R}^m$, and its dimension is the **rank** of $A$.

**Theorem (consistency).** The system $A\mathbf{x} = \mathbf{b}$ has a solution if and only if $\mathbf{b} \in C(A)$.

*Proof.* By the definition of matrix multiplication, $A\mathbf{x} = x_1\mathbf{a}_1 + \cdots + x_n\mathbf{a}_n$. So a solution $\mathbf{x}$ is exactly a set of weights that builds $\mathbf{b}$ from the columns. Such weights exist precisely when $\mathbf{b} \in C(A)$. $\blacksquare$

### Worked Example

Describe $C(A)$ for

$$A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 7 \\ 3 & 6 & 10 \end{bmatrix}$$

Row-reduce the augmented matrix $[A \mid \mathbf{b}]$ with a general right-hand side:

$$\left[\begin{array}{ccc|c} 1 & 2 & 3 & b_1 \\ 0 & 0 & 1 & b_2 - 2b_1 \\ 0 & 0 & 0 & b_3 - b_1 - b_2 \end{array}\right]$$

The system is consistent exactly when $b_3 = b_1 + b_2$, so $C(A)$ is a plane through the origin in $\mathbb{R}^3$.

The pivots are in columns 1 and 3, so a basis for $C(A)$ is $\{(1,2,3),\ (3,7,10)\}$, and the rank is 2. Column 2 adds nothing new because it equals twice column 1.

**Caution:** take basis vectors from the pivot columns of the *original* matrix. Row operations preserve dependence relations among columns but generally change the column space.

### Problem-Solving Application

**Problem.** For which $k$ can $\mathbf{b} = (1, 1, k)$ be produced as $A\mathbf{x}$? Find one such $\mathbf{x}$.

**Step 1: Test membership.** The condition $b_3 = b_1 + b_2$ gives $k = 2$. For any other $k$, no solution exists.

**Step 2: Solve.** The second reduced row gives $x_3 = 1 - 2(1) = -1$. The first row gives $x_1 + 2x_2 + 3x_3 = 1$, so $x_1 + 2x_2 = 4$. Choosing the free variable $x_2 = 0$ gives $\mathbf{x} = (4, 0, -1)$.

**Step 3: Verify.** $4\mathbf{a}_1 - \mathbf{a}_3 = (4,8,12) - (3,7,10) = (1,1,2)$, as required.

**Strategy.** To decide whether a target is reachable, ask whether it lies in the column space. Row reduction answers this and also produces the weights when they exist.

---

## Nonsingular Invertible Equivalence

**Definition.** Let $A$ be an $n\times n$ matrix. Two notions describe a "well-behaved" $A$:

- $A$ is **nonsingular** if $A\mathbf{x}=\mathbf{0}$ has only the solution $\mathbf{x}=\mathbf{0}$.
- $A$ is **invertible** if some $n\times n$ matrix $B$ satisfies $AB=BA=I_n$.

The first is about solutions of a system, the second about undoing multiplication.

**Theorem.** A square matrix is nonsingular if and only if it is invertible.

**Proof.** ($\Leftarrow$) Suppose $A^{-1}$ exists and $A\mathbf{x}=\mathbf{0}$. Then $\mathbf{x}=A^{-1}A\mathbf{x}=A^{-1}\mathbf{0}=\mathbf{0}$.

($\Rightarrow$) Suppose $A$ is nonsingular. Row reduction preserves solutions, and there are no free variables, so all $n$ columns have pivots. Hence $A$ reduces to $I_n$. Therefore each system $A\mathbf{b}_j=\mathbf{e}_j$ has a solution, and $B=[\mathbf{b}_1\cdots\mathbf{b}_n]$ satisfies $AB=I_n$. Next, if $B\mathbf{y}=\mathbf{0}$, then $\mathbf{y}=AB\mathbf{y}=\mathbf{0}$, so $B$ is also nonsingular. By the same argument, $BC=I_n$ for some $C$. Then $C=(AB)C=A(BC)=A$, so $BA=I_n$. $\qquad\blacksquare$

**Worked example.** Let $A=\begin{bmatrix}1&2\\3&7\end{bmatrix}$. Row reduce $[A\mid I]$:

$$\left[\begin{array}{cc|cc}1&2&1&0\\3&7&0&1\end{array}\right]\to\left[\begin{array}{cc|cc}1&2&1&0\\0&1&-3&1\end{array}\right]\to\left[\begin{array}{cc|cc}1&0&7&-2\\0&1&-3&1\end{array}\right]$$

The left side became $I_2$, so $A$ is nonsingular, and the right side is $A^{-1}=\begin{bmatrix}7&-2\\-3&1\end{bmatrix}$.

```mermaid
flowchart LR
    N["Only the zero solution"] --> P["A pivot in every column"]
    P --> R["A row reduces to I"]
    R --> V["A is invertible"]
    V --> N
```
*The cycle of implications linking nonsingularity and invertibility.*

**Problem-solving application.** *For which $k$ does $M\mathbf{x}=\mathbf{b}$ have a unique solution for every $\mathbf{b}$, where $M=\begin{bmatrix}1&k\\k&9\end{bmatrix}$?*

**Strategy.** Invertibility guarantees the unique solution $\mathbf{x}=M^{-1}\mathbf{b}$. By the theorem, we only need to test nonsingularity. Subtracting $k$ times row 1 from row 2 gives

$$\begin{bmatrix}1&k\\0&9-k^2\end{bmatrix}.$$

There are two pivots exactly when $k\neq\pm3$. For $k=\pm3$, $M$ is singular: for instance, when $k=3$, $\mathbf{x}=(-3,1)^T$ solves $M\mathbf{x}=\mathbf{0}$. Solutions then either do not exist or are not unique, depending on $\mathbf{b}$.

**Takeaway.** To show a square matrix is invertible, you need not construct the inverse. Show that $A\mathbf{x}=\mathbf{0}$ forces $\mathbf{x}=\mathbf{0}$. To disprove invertibility, exhibit one nonzero solution.

---

## Null Space

**Definition.** For an $m \times n$ matrix $A$, the **null space** $N(A)$ is the set of all solutions of the homogeneous system $LS(A, \mathbf{0})$:

$$N(A) = \{\mathbf{x} \in \mathbb{C}^n : A\mathbf{x} = \mathbf{0}\}$$

It is a property of the coefficient matrix alone. Its vectors have $n$ entries, one per *column* of $A$. To test whether a vector belongs to $N(A)$, multiply it by $A$ and check for $\mathbf{0}$.

**Theorem.** $N(A)$ is a subspace of $\mathbb{C}^n$.

*Proof.* It is nonempty, since $A\mathbf{0} = \mathbf{0}$. If $\mathbf{u}, \mathbf{v} \in N(A)$ and $\alpha$ is a scalar, then $A(\mathbf{u}+\mathbf{v}) = A\mathbf{u} + A\mathbf{v} = \mathbf{0}$ and $A(\alpha\mathbf{u}) = \alpha A\mathbf{u} = \mathbf{0}$. $\blacksquare$

**Worked example.** Find $N(A)$ by row-reducing $A$:

$$A = \begin{bmatrix} 1 & 2 & 0 & 3 \\ 2 & 4 & 1 & 4 \\ 3 & 6 & 1 & 7 \end{bmatrix} \xrightarrow{\text{RREF}} \begin{bmatrix} 1 & 2 & 0 & 3 \\ 0 & 0 & 1 & -2 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

The pivot columns are 1 and 3, so $x_2 = s$ and $x_4 = t$ are free. The nonzero rows give $x_1 = -2s - 3t$ and $x_3 = 2t$. Therefore

$$N(A) = \left\{ s\begin{bmatrix}-2\\1\\0\\0\end{bmatrix} + t\begin{bmatrix}-3\\0\\2\\1\end{bmatrix} : s, t \in \mathbb{C} \right\}$$

These two vectors span $N(A)$ and are linearly independent, so they form a basis. The dimension of $N(A)$, called the **nullity**, equals the number of free variables: here, 2.

**Problem-solving application.** *Solve $A\mathbf{x} = \mathbf{b}$ for $\mathbf{b} = (1, 3, 4)^T$, then find a solution with $x_1 = x_2 = 0$.*

The key fact is that if $A\mathbf{x}_p = \mathbf{b}$, then every solution has the form $\mathbf{x}_p + \mathbf{z}$ with $\mathbf{z} \in N(A)$. This works because $A\mathbf{x} = \mathbf{b}$ exactly when $A(\mathbf{x} - \mathbf{x}_p) = \mathbf{0}$.

1. **Find one solution.** By inspection, $\mathbf{x}_p = (1, 0, 1, 0)^T$ works.
2. **Add the null space.** The general solution is $\mathbf{x} = (1 - 2s - 3t,\; s,\; 1 + 2t,\; t)^T$.
3. **Impose the conditions.** Setting $x_2 = 0$ gives $s = 0$. Then $x_1 = 1 - 3t = 0$ gives $t = \tfrac{1}{3}$, so $\mathbf{x} = (0, 0, \tfrac{5}{3}, \tfrac{1}{3})^T$.

**Takeaway.** The null space measures the freedom in a linear system. If $N(A) = \{\mathbf{0}\}$, a consistent system $A\mathbf{x} = \mathbf{b}$ has exactly one solution. Otherwise, it has infinitely many.

---

## Nonsingular Matrix Equivalences

**Definition.** An $n \times n$ matrix $A$ is **nonsingular** if $A\mathbf{x}=\mathbf{0}$ has only the solution $\mathbf{x}=\mathbf{0}$.

**Theorem.** For a square matrix $A$, the following are equivalent (all true or all false):

1. $A$ is nonsingular.
2. The columns of $A$ are linearly independent.
3. $A$ row-reduces to $I_n$.
4. $A$ is invertible.
5. $A\mathbf{x}=\mathbf{b}$ has a unique solution for every $\mathbf{b}\in\mathbb{R}^n$.
6. The columns of $A$ span $\mathbb{R}^n$.

**Proof.** Statements 1 and 2 say the same thing, since $A\mathbf{x}$ is a linear combination of the columns with weights $x_i$. We close the loop:

- $(1\Rightarrow3)$ No nonzero solutions means no free variables, so there are $n$ pivots and the reduced form is $I_n$.
- $(3\Rightarrow4)$ Each row operation is multiplication by an invertible matrix $E_i$. Thus $E_k\cdots E_1A=I_n$, so $A=E_1^{-1}\cdots E_k^{-1}$ is invertible.
- $(4\Rightarrow5)$ The unique solution is $\mathbf{x}=A^{-1}\mathbf{b}$.
- $(5\Rightarrow6)$ Every $\mathbf{b}$ is a combination of the columns.
- $(6\Rightarrow1)$ Consistency for every $\mathbf{b}$ requires a pivot in each of the $n$ rows. That gives a pivot in each of the $n$ columns, so there are no free variables. $\blacksquare$

**Worked example.** Test

$$A=\begin{bmatrix}1&2&1\\0&1&1\\2&3&1\end{bmatrix}.$$

The operation $R_3-2R_1$ gives $(0,-1,-1)$, and adding $R_2$ produces a zero row. So $A$ is singular (not nonsingular), and *every* statement above fails. Back-substitution gives the solution $\mathbf{x}=(1,-1,1)$ to $A\mathbf{x}=\mathbf{0}$. Thus $\mathbf{c}_1-\mathbf{c}_2+\mathbf{c}_3=\mathbf{0}$, where $\mathbf{c}_i$ are the columns. Also, $A$ has no inverse, and some choices of $\mathbf{b}$ have no solution.

**Problem-solving application.** *For which $k$ does $B\mathbf{x}=\mathbf{b}$ have a unique solution for every $\mathbf{b}$?*

$$B=\begin{bmatrix}1&1&0\\0&1&1\\k&0&1\end{bmatrix}$$

Choose the easiest equivalent test: count pivots. The operation $R_3-kR_1+kR_2$ turns the last row into $(0,0,1+k)$. So the answer is $k\neq-1$.

When $k=-1$, the same operation shows that solutions exist only if $b_1-b_2+b_3=0$, and then there are infinitely many.

**Strategy.** To prove a matrix is nonsingular, pick whichever condition is easiest to check. For example, suppose $A$ and $B$ are square and $AB$ is nonsingular. To show $B$ is nonsingular, start with $B\mathbf{x}=\mathbf{0}$. Then $AB\mathbf{x}=\mathbf{0}$, which forces $\mathbf{x}=\mathbf{0}$. No inverses or row operations are needed.

**Caution:** the theorem applies only to square matrices. A $3\times2$ matrix can have independent columns without spanning $\mathbb{R}^3$.
```
