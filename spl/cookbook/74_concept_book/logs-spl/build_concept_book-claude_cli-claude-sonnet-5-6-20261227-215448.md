# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2088 in / 1255 out
- **Latency:** 36659ms
- **Timestamp:** 2026-12-27 21:54:48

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

## Basis Column Space

The **column space** of an $m \times n$ matrix $A$, written $\operatorname{Col}A$, is the set of all linear combinations of its columns. A **basis** for it is a set of vectors that spans $\operatorname{Col}A$ and is linearly independent, so it contains no redundancy.

**Pivot Column Theorem.** The columns of $A$ that correspond to pivot columns of $R = \operatorname{rref}(A)$ form a basis for $\operatorname{Col}A$.

**Proof.** Row operations give $R = EA$ with $E$ invertible, so $A\mathbf{x}=\mathbf{0}$ exactly when $R\mathbf{x}=\mathbf{0}$. Thus the columns of $A$ satisfy the same linear dependence relations as the columns of $R$. In $R$, the pivot columns are independent, and every other column is a combination of them. The same is therefore true of the corresponding columns of $A$. $\blacksquare$

It follows that $\dim(\operatorname{Col}A)$ equals the number of pivots, which is the **rank** of $A$.

### Worked Example

$$A=\begin{bmatrix}1&2&0&3\\2&4&1&8\\3&6&1&11\end{bmatrix}\;\longrightarrow\; R=\begin{bmatrix}1&2&0&3\\0&0&1&2\\0&0&0&0\end{bmatrix}$$

The pivots are in columns 1 and 3, so take those columns **from $A$**:

$$\mathcal{B}=\left\{\begin{bmatrix}1\\2\\3\end{bmatrix},\begin{bmatrix}0\\1\\1\end{bmatrix}\right\}$$

The rank is 2, so $\operatorname{Col}A$ is a plane in $\mathbb{R}^3$. The discarded columns are redundant: $\mathbf{a}_2 = 2\mathbf{a}_1$ and $\mathbf{a}_4 = 3\mathbf{a}_1 + 2\mathbf{a}_3$. You can read these coefficients directly from $R$.

**Common error:** do not use the pivot columns of $R$. Row operations preserve dependence relations but usually change the column space. Here every combination of the columns of $R$ has third entry $0$, yet $\mathbf{a}_1$ does not.

### Problem-Solving Application

**Problem.** Are $\mathbf{b}=(2,7,9)^T$ and $\mathbf{c}=(1,1,1)^T$ in $\operatorname{Col}A$?

**Strategy.** Use only the basis, which leaves two unknowns instead of four. Solve $s\,\mathbf{a}_1+t\,\mathbf{a}_3$ equal to the target vector.

For $\mathbf{b}$, the first entry gives $s=2$. The second gives $2(2)+t=7$, so $t=3$. Check the third: $3(2)+3=9$. ✓ Therefore $\mathbf{b}=2\mathbf{a}_1+3\mathbf{a}_3$ is in $\operatorname{Col}A$, and $A\mathbf{x}=\mathbf{b}$ is consistent, with one solution $\mathbf{x}=(2,0,3,0)^T$.

For $\mathbf{c}$, the first two entries force $s=1$ and $t=-1$. The third entry is then $3(1)+(-1)=2\neq 1$. Therefore $\mathbf{c}$ is not in $\operatorname{Col}A$, and $A\mathbf{x}=\mathbf{c}$ has no solution.

**Your turn.** Change the $(3,4)$ entry of $A$ from $11$ to $12$. Find the new basis and rank, then decide whether $\mathbf{c}$ now lies in the column space.
```
