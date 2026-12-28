# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 4277 in / 2384 out
- **Latency:** 77707ms
- **Timestamp:** 2026-12-27 21:56:42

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

## Extended Echelon Form

**Definition.** Let $A$ be an $m \times n$ matrix of rank $r$. Augment it with the $m \times m$ identity and row-reduce. The result, $N = \text{RREF}([A \mid I_m])$, is the **extended echelon form** of $A$. It partitions as

$$N = [\,B \mid J\,] = \left[\begin{array}{c|c} C & K \\ \hline 0 & L \end{array}\right]$$

Here $B$ (the first $n$ columns) is the RREF of $A$, and $J$ (the last $m$ columns) records the row operations. $C$ is $r \times n$ and holds the nonzero rows of $B$. $K$ is $r \times m$, and $L$ is $(m-r) \times m$.

**Theorem.** $J$ is invertible and $B = JA$. Consequently, $KA = C$ and $LA = 0$. Moreover:

- the null space of $A$ is $\mathcal{N}(C)$,
- the row space of $A$ is the row space of $C$,
- the column space of $A$ is $\mathcal{N}(L)$,
- the left null space of $A$ is the row space of $L$.

*Why:* Row operations amount to left multiplication by an invertible matrix $J$. Applying it gives $J[A \mid I_m] = [JA \mid J]$. So $A\mathbf{x} = \mathbf{b}$ is equivalent to $B\mathbf{x} = J\mathbf{b}$, which splits into $C\mathbf{x} = K\mathbf{b}$ and $\mathbf{0} = L\mathbf{b}$. Since $C$ has a pivot in every row, the first system is solvable whenever $L\mathbf{b} = \mathbf{0}$.

**Worked example.**

$$[A \mid I_3] = \left[\begin{array}{cccc|ccc} 1&2&1&3&1&0&0\\ 2&4&0&2&0&1&0\\ 3&6&1&5&0&0&1 \end{array}\right]$$

Row-reducing all seven columns gives

$$N = \left[\begin{array}{cccc|ccc} 1&2&0&1&0&\tfrac12&0\\ 0&0&1&2&0&-\tfrac32&1\\ \hline 0&0&0&0&1&1&-1 \end{array}\right]$$

So $r = 2$, the top two rows give $C$ and $K$, and $L = [\,1 \;\; 1 \; -1\,]$.

**Problem-solving application.** *For which $\mathbf{b}$ is $A\mathbf{x} = \mathbf{b}$ solvable, and what are the solutions?*

1. **Test consistency** with $L\mathbf{b} = \mathbf{0}$, which here means $b_1 + b_2 - b_3 = 0$.
2. **Try** $\mathbf{b} = (2, 2, 4)^T$. It passes, since $2 + 2 - 4 = 0$.
3. **Compute** $K\mathbf{b} = (1, 1)^T$.
4. **Solve** $C\mathbf{x} = K\mathbf{b}$, with free variables $x_2 = s$ and $x_4 = t$:

$$\mathbf{x} = (1 - 2s - t,\; s,\; 1 - 2t,\; t)^T$$

By contrast, $\mathbf{b} = (1, 0, 0)^T$ gives $L\mathbf{b} = 1 \neq 0$, so no solution exists.

The payoff is that one row reduction handles every right-hand side. For each new $\mathbf{b}$, you only need the products $L\mathbf{b}$ and $K\mathbf{b}$.

**Check yourself:** Is $\mathbf{b} = (1, 4, 5)^T$ in the column space of $A$? If so, find one solution.

---

## Left Null Space

**Definition.** For an $m \times n$ matrix $A$, the **left null space** is the null space of its transpose:

$$N(A^T) = \{\mathbf{y} \in \mathbb{R}^m : A^T\mathbf{y} = \mathbf{0}\}$$

Transposing $A^T\mathbf{y} = \mathbf{0}$ gives $\mathbf{y}^T A = \mathbf{0}^T$, so $\mathbf{y}$ multiplies $A$ from the *left*. The entries of $\mathbf{y}$ are weights that combine the rows of $A$ into the zero row. A nonzero $\mathbf{y}$ therefore records a dependency among the rows.

**Key theorem.** If $\text{rank}(A) = r$, then $\dim N(A^T) = m - r$, and $N(A^T)$ is the orthogonal complement of the column space $C(A)$.

*Proof.* $A^T$ has $m$ columns and rank $r$, so rank-nullity gives nullity $m - r$. Also, $A^T\mathbf{y} = \mathbf{0}$ says exactly that $\mathbf{y}$ has zero dot product with every column of $A$. $\blacksquare$

**Worked example.** Find the left null space of

$$A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 1 & 0 & 1 \end{bmatrix}$$

Solve $A^T\mathbf{y} = \mathbf{0}$:

$$\begin{aligned} y_1 + 2y_2 + y_3 &= 0 \\ 2y_1 + 4y_2 &= 0 \\ 3y_1 + 6y_2 + y_3 &= 0 \end{aligned}$$

The second equation gives $y_1 = -2y_2$, and the first then gives $y_3 = 0$. The third is also satisfied. Hence

$$N(A^T) = \text{span}\{(-2, 1, 0)^T\}$$

This says $-2(\text{row 1}) + (\text{row 2}) = \mathbf{0}$. The dimension is $1 = 3 - 2$, as the theorem predicts.

**Problem-solving application: can $A\mathbf{x} = \mathbf{b}$ be solved?** Because $C(A)$ is the orthogonal complement of $N(A^T)$, a solution exists exactly when $\mathbf{y}^T\mathbf{b} = 0$ for every basis vector $\mathbf{y}$ of $N(A^T)$. Here the test is simply $-2b_1 + b_2 = 0$.

- $\mathbf{b} = (3, 6, 5)^T$: $-6 + 6 = 0$, so the system is solvable. One solution is $\mathbf{x} = (5, -1, 0)^T$.
- $\mathbf{b} = (1, 3, 0)^T$: $-2 + 3 = 1 \neq 0$, so no solution exists.

**Practice problem.** For which value of $k$ is $A\mathbf{x} = (2, k, 7)^T$ solvable?

*Solution.* Apply the test: $-2(2) + k = 0$, so $k = 4$. The test reflects the row dependency: since row 2 of $A$ is twice row 1, the second entry of $\mathbf{b}$ must be twice the first. The third entry can be any number, because row 3 takes no part in the dependency.

**Strategy.** When a problem asks about row dependencies or consistency conditions, compute a basis for $N(A^T)$. Each basis vector gives one condition that $\mathbf{b}$ must satisfy.

---

## Row Space

**Definition.** Let $A$ be an $m \times n$ matrix with rows $\mathbf{r}_1, \dots, \mathbf{r}_m$. The **row space** of $A$ is the set of all linear combinations of those rows:

$$\operatorname{Row}(A) = \operatorname{span}\{\mathbf{r}_1, \dots, \mathbf{r}_m\} = \operatorname{Col}(A^T) \subseteq \mathbb{R}^n$$

Its dimension is called the **rank** of $A$.

**Theorem.** Elementary row operations do not change the row space.

*Proof.* Swapping, scaling by a nonzero constant, or adding a multiple of one row to another produces rows that are combinations of the old rows, so the new row space lies inside the old one. Each operation is reversible, so the old row space also lies inside the new one. Hence they are equal. $\blacksquare$

Consequently, the nonzero rows of any row echelon form of $A$ form a basis for $\operatorname{Row}(A)$.

### Worked Example

Find a basis for the row space of

$$A = \begin{bmatrix} 1 & 2 & 0 & 1 \\ 2 & 4 & 1 & 4 \\ 3 & 6 & 1 & 5 \end{bmatrix}$$

Apply $R_2 \to R_2 - 2R_1$ and $R_3 \to R_3 - 3R_1$, followed by $R_3 \to R_3 - R_2$:

$$R = \begin{bmatrix} 1 & 2 & 0 & 1 \\ 0 & 0 & 1 & 2 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

A basis is $\{(1,2,0,1),\ (0,0,1,2)\}$, so the rank is 2. The row space is a plane through the origin in $\mathbb{R}^4$. The zero row reveals a redundancy in the original data: $\mathbf{r}_3 = \mathbf{r}_1 + \mathbf{r}_2$.

### Problem-Solving Application

**Problem.** A lab can blend three stock mixtures, whose contents of four ingredients are the rows of $A$. Negative coefficients are allowed, representing removal of a mixture. Can the lab produce $\mathbf{b} = (2,4,3,8)$? What about $(2,4,3,7)$?

**Strategy.** The question is whether each target lies in $\operatorname{Row}(A)$. Use the simpler basis from $R$:

$$\mathbf{b} = c_1(1,2,0,1) + c_2(0,0,1,2)$$

The pivot positions (components 1 and 3) force $c_1 = 2$ and $c_2 = 3$. Then check the remaining components:

$$2(1,2,0,1) + 3(0,0,1,2) = (2,4,3,8)$$

So $(2,4,3,8)$ **is** achievable. For instance, it equals $-4\mathbf{r}_1 + 3\mathbf{r}_2$. The target $(2,4,3,7)$ forces the same $c_1$ and $c_2$, but the fourth component does not match, so it is **impossible**.

**Check using orthogonality.** Every vector in $\operatorname{Row}(A)$ is orthogonal to every solution of $A\mathbf{x} = \mathbf{0}$. One such solution is $\mathbf{x} = (-1,0,-2,1)$. Indeed, $(2,4,3,8)\cdot\mathbf{x} = 0$, while $(2,4,3,7)\cdot\mathbf{x} = -1 \neq 0$. A single nonzero dot product is enough to rule a vector out of the row space.

---

## Four Subsets Theorem

**Definition.** Let $A$ be an $m \times n$ matrix of rank $r$. Row-reduce the augmented matrix $[A \mid I_m]$ to reduced row echelon form. The result is the **extended echelon form**

$$N = [B \mid J] = \left[\begin{array}{c|c} C & K \\ 0 & L \end{array}\right],$$

where $C$ is $r \times n$, $K$ is $r \times m$, and $L$ is $(m-r) \times m$.

**Theorem (Four Subsets).** Writing $\mathcal{N}$ for null space, $\mathcal{R}$ for row space, and $\mathcal{C}$ for column space:

1. $\mathcal{N}(A) = \mathcal{N}(C)$
2. $\mathcal{R}(A) = \mathcal{R}(C)$
3. $\mathcal{C}(A) = \mathcal{N}(L)$
4. Left null space: $\mathcal{N}(A^T) = \mathcal{R}(L)$

**Proof.** Row operations give $JA = B$ with $J$ invertible, so $A$ and $B$ have the same null space and row space. Zero rows affect neither, which proves (1) and (2). For (3), $Ax = y$ is equivalent to $Bx = Jy$, that is, $Cx = Ky$ and $0 = Ly$. Every row of $C$ has a pivot, so a solution exists exactly when $Ly = 0$. For (4), $JA = B$ gives $LA = 0$, so the rows of $L$ lie in $\mathcal{N}(A^T)$. They are $m-r$ linearly independent rows, matching $\dim \mathcal{N}(A^T) = m - r$. $\blacksquare$

**Worked example.**

$$A = \begin{bmatrix} 1&2&1\\2&4&3\\3&6&4 \end{bmatrix}, \qquad N = \left[\begin{array}{ccc|ccc} 1&2&0&0&-4&3\\0&0&1&0&3&-2\\ \hline 0&0&0&1&1&-1 \end{array}\right]$$

Here $r = 2$, and we can read off all four sets:

- $\mathcal{N}(A)$: solving $Cx = 0$ gives $\text{span}\{(-2,1,0)\}$.
- $\mathcal{R}(A)$: the rows of $C$ give the basis $\{(1,2,0), (0,0,1)\}$.
- $\mathcal{C}(A)$: solving $Ly = 0$, or $y_1 + y_2 - y_3 = 0$, gives the basis $\{(-1,1,0), (1,0,1)\}$.
- $\mathcal{N}(A^T)$: the row of $L$ gives the basis $\{(1,1,-1)\}$.

**Problem-solving application.** For which $k$ does $Ax = (2,5,k)$ have a solution, and what are the solutions?

*Step 1: test consistency.* The right side must lie in $\mathcal{C}(A) = \mathcal{N}(L)$, so $2 + 5 - k = 0$, giving $k = 7$.

*Step 2: solve.* Use $Cx = Ky$ with $y = (2,5,7)$. Since $Ky = (1,1)$, we have $x_1 + 2x_2 = 1$ and $x_3 = 1$. Therefore

$$x = (1,0,1) + t(-2,1,0), \quad t \in \mathbb{R}.$$

One row reduction answers both questions. It also handles any new right-hand side: check $Ly = 0$, then solve $Cx = Ky$, with no further elimination on $A$.
```
