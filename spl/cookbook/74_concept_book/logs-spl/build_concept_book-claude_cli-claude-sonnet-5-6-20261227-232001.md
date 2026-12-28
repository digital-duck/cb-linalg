# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 40922ms
- **Timestamp:** 2026-12-27 23:20:01

## Output

```output


---

## Linear Equation

A **linear equation** in the unknowns $x_1,\dots,x_n$ is one that can be written as

$$a_1x_1 + a_2x_2 + \cdots + a_nx_n = b,$$

where the **coefficients** $a_i$ and the constant $b$ are fixed numbers. Each variable appears only to the first power, multiplied by a constant. Thus $3x - \sqrt{2}\,y = 7$ is linear, but $xy = 1$, $x^2 + y = 4$, and $\sin x = y$ are not. A **solution** is a list of values that makes the equation true.

**Theorem (structure of solutions).** Over the real numbers, if some $a_k \neq 0$, the solutions form a flat set of dimension $n-1$, called a **hyperplane**.

*Proof.* Because $a_k \neq 0$, we can solve for $x_k$:

$$x_k = \frac{1}{a_k}\Big(b - \sum_{i \neq k} a_i x_i\Big).$$

The other $n-1$ variables may be chosen freely, and each choice determines exactly one solution. $\blacksquare$

So the solutions form a line when $n=2$ and a plane when $n=3$. If every $a_i = 0$, the equation reads $0 = b$: every point is a solution when $b=0$, and none is when $b \neq 0$.

### Worked Example

Describe all solutions of $2x - 3y + z = 6$.

The coefficient of $z$ is $1$, so solve for $z$. Setting $x=s$ and $y=t$ gives $z = 6 - 2s + 3t$, or

$$(x,y,z) = (0,0,6) + s(1,0,-2) + t(0,1,3).$$

The point $(0,0,6)$ lies on the plane, and the two direction vectors show how to move within it. Two free parameters confirm that the dimension is $3-1=2$.

### Problem-Solving Application

A club collects exactly \$61 by selling adult tickets at \$8 and student tickets at \$5. How many of each were sold?

**Model:** $8x + 5y = 61$, where $x$ and $y$ must be nonnegative integers.

**Solve:** Over the reals there are infinitely many solutions, but the context restricts them. We need $61 - 5y$ to be a nonnegative multiple of $8$, so $0 \le y \le 12$. Testing these values, only $y=1$ and $y=9$ work:

$$(x,y) = (7,1) \quad \text{or} \quad (2,9).$$

**Interpret:** One equation cannot settle which sale occurred. An additional fact, such as "11 tickets were sold," supplies a second equation, $x+y=11$, and selects $(2,9)$.

**Strategy:** Define the variables, write the equation, identify which values make sense, and then count the freedom that remains.

---

## System Of Linear Equations

A **system of linear equations** is a collection of $m$ linear equations in the same $n$ variables:

$$a_{i1}x_1 + a_{i2}x_2 + \cdots + a_{in}x_n = b_i, \qquad i = 1,\dots,m$$

In matrix form this is $A\mathbf{x}=\mathbf{b}$, where $A$ is the $m\times n$ matrix of coefficients. A **solution** is a list of values $(x_1,\dots,x_n)$ satisfying *all* $m$ equations simultaneously. A system with at least one solution is **consistent**; otherwise it is **inconsistent**.

**Theorem.** A system with real coefficients has either no solution, exactly one, or infinitely many.

**Proof.** Suppose $\mathbf{u}\neq\mathbf{v}$ are both solutions. For any real $t$,

$$A\big(\mathbf{u}+t(\mathbf{v}-\mathbf{u})\big) = \mathbf{b}+t(\mathbf{b}-\mathbf{b}) = \mathbf{b}.$$

So every point on the line through $\mathbf{u}$ and $\mathbf{v}$ is a solution. Hence having two solutions forces infinitely many. $\blacksquare$

### Worked Example

**Gaussian elimination** solves a system using operations that preserve its solution set: swapping equations, scaling one by a nonzero number, or adding a multiple of one to another.

$$\begin{aligned} x+y+z&=6\\ 2x-y+z&=3\\ x+2y-z&=2 \end{aligned}$$

Eliminate $x$: subtracting twice equation 1 from equation 2 gives $-3y-z=-9$. Subtracting equation 1 from equation 3 gives $y-2z=-4$.

Now substitute $y=2z-4$ into $-3y-z=-9$. This gives $-7z=-21$, so $z=3$. Back-substitution yields $y=2$ and $x=1$. Check in equation 3: $1+2(2)-3=2$ ✓.

### Problem-Solving Application

**Problem.** For which values of $k$ and $c$ does this system have zero, one, or infinitely many solutions?

$$\begin{aligned} x+2y-z&=1\\ 2x+5y+z&=4\\ 3x+7y+kz&=c \end{aligned}$$

**Strategy.** Eliminate first, and divide by an expression containing a parameter only after considering when it is zero.

Removing $x$ from equations 2 and 3 gives

$$y+3z=2, \qquad y+(k+3)z=c-3.$$

Subtracting these leaves one decisive equation: $kz=c-5$.

| Case | Meaning | Number of solutions |
|---|---|---|
| $k\neq 0$ | $z=(c-5)/k$ | Exactly one |
| $k=0,\ c\neq 5$ | $0=\text{nonzero}$ | None |
| $k=0,\ c=5$ | $0=0$ | Infinitely many |

In the last case, $z$ is a **free variable**. Setting $z=t$ gives

$$(x,y,z)=(-3+7t,\; 2-3t,\; t).$$

Geometrically, each equation here is a plane, and in this case all three planes share a line.

**Takeaway.** Counting equations and unknowns is not enough: three equations in three unknowns can produce any of the three outcomes. Elimination reveals whether each equation adds new information, repeats old information, or contradicts it.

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

## Equation Operations

**Definition.** Two linear systems are *equivalent* if they have the same solution set. The three **equation operations** turn a system into an equivalent one:

1. **Swap:** interchange equations $E_i$ and $E_j$.
2. **Scale:** replace $E_i$ with $cE_i$, where $c \neq 0$.
3. **Replace:** replace $E_i$ with $E_i + cE_j$, where $j \neq i$.

**Theorem.** Each equation operation preserves the solution set.

**Proof.** Any solution of the old system satisfies the new one, since reordering, multiplying equal quantities by $c$, and adding equal quantities all preserve equality. Conversely, each operation can be undone by another: swap again, scale by $1/c$, or replace $E_i$ with $E_i + (-c)E_j$. So any solution of the new system also satisfies the old one. $\blacksquare$

The conditions $c \neq 0$ and $j \neq i$ matter. Scaling by $0$ produces $0 = 0$, erasing information. "Adding" $-1$ times an equation to itself does the same.

**Worked example.** Solve

$$\begin{aligned} E_1&: & 2y + z &= 7\\ E_2&: & x + y + z &= 6\\ E_3&: & 2x + 3y + z &= 11 \end{aligned}$$

$E_1$ has no $x$, so **swap** $E_1 \leftrightarrow E_2$:

$$x+y+z=6,\quad 2y+z=7,\quad 2x+3y+z=11$$

**Replace** $E_3$ with $E_3 - 2E_1$, giving $y - z = -1$. Then **replace** $E_2$ with $E_2 - 2E_3$, giving $3z = 9$. **Scale** by $\tfrac13$ to get $z = 3$. Back-substitution into $y - z = -1$ gives $y = 2$, and then $x + 2 + 3 = 6$ gives $x = 1$.

Check in the original third equation: $2(1) + 3(2) + 3 = 11$ ✓.

**Problem-solving application.** For which $k$ does this system have solutions?

$$\begin{aligned} x + 2y &= 3\\ 3x + 6y &= k \end{aligned}$$

Replacing $E_2$ with $E_2 - 3E_1$ gives $0 = k - 9$.

- If $k \neq 9$, the equation is false, so the equivalent original system has **no solution**.
- If $k = 9$, it reads $0 = 0$, leaving only $x + 2y = 3$. There are **infinitely many solutions**: $(x, y) = (3 - 2t,\; t)$ for any real $t$.

**Strategy.** Use a leading variable with coefficient $1$ (swap or scale to get one), eliminate it from the equations below, and repeat with the remaining equations. This procedure is *Gaussian elimination*. Perform operations one at a time, or make sure each uses the *current* equations. Simultaneously replacing $E_1$ with $E_1 - E_2$ and $E_2$ with $E_2 - E_1$ yields two copies of the same information and can enlarge the solution set.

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

## Reduced Row Echelon Form

A matrix is in **reduced row echelon form** (RREF) when:

1. All zero rows are at the bottom.
2. The first nonzero entry of each nonzero row is a $1$, called a **pivot**.
3. Each pivot lies to the right of the pivot in the row above.
4. Each pivot is the only nonzero entry in its column.

**Gauss-Jordan elimination** reaches this form using three row operations: swapping rows, scaling a row by a nonzero number, and adding a multiple of one row to another. None of these changes a linear system's solutions.

**Theorem (uniqueness).** Every matrix $A$ is row-equivalent to exactly one RREF matrix $R$.

*Proof idea.* Elimination shows that $R$ exists. Row operations preserve the solutions of $A\mathbf{x}=\mathbf{0}$, and therefore all linear relations among the columns. Those relations determine $R$: pivot columns are the nonzero columns that are not combinations of earlier columns, the $j$-th pivot column has a $1$ in row $j$ and zeros elsewhere, and every other column's entries are the weights that build it from earlier pivot columns. $\blacksquare$

### Worked Example

Solve $x+2y+z=4$, $2x+4y+3z=11$, $3x+6y+4z=15$.

$$\left[\begin{array}{ccc|c}1&2&1&4\\2&4&3&11\\3&6&4&15\end{array}\right]\xrightarrow[R_3-3R_1]{R_2-2R_1}\left[\begin{array}{ccc|c}1&2&1&4\\0&0&1&3\\0&0&1&3\end{array}\right]\xrightarrow[R_3-R_2]{R_1-R_2}\left[\begin{array}{ccc|c}1&2&0&1\\0&0&1&3\\0&0&0&0\end{array}\right]$$

Columns 1 and 3 contain pivots, so $x$ and $z$ are determined. The variable $y$ is **free**. Setting $y=t$ gives $(x,y,z)=(1-2t,\ t,\ 3)$, a line of solutions.

### Problem-Solving Application

**Problem.** For which $h$ and $k$ does this system have one, none, or infinitely many solutions?

$$x+y+z=2,\quad x+2y+3z=5,\quad 2x+3y+hz=k$$

Eliminate below the first pivot, then below the second:

$$\left[\begin{array}{ccc|c}1&1&1&2\\0&1&2&3\\0&0&h-4&k-7\end{array}\right]$$

Do not divide by $h-4$ until you know it is nonzero.

- **$h\neq 4$:** There are three pivots, so the solution is **unique**.
- **$h=4,\ k\neq 7$:** The last row says $0=k-7\neq 0$, so there is **no solution**.
- **$h=4,\ k=7$:** The last row vanishes. Applying $R_1-R_2$ gives $x-z=-1$ and $y+2z=3$. With $z=t$, there are **infinitely many solutions**: $(-1+t,\ 3-2t,\ t)$.

**Strategy.** A pivot in the constant column means the system is inconsistent. Otherwise, it has a unique solution if every variable column has a pivot, and infinitely many (over $\mathbb{R}$) if any variable is free.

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

## Column Vector

A column vector is an ordered list of $n$ complex numbers arranged vertically:
$$
\mathbf{v} = \begin{pmatrix} v_1 \\ v_2 \\ \vdots \\ v_n \end{pmatrix}, \qquad v_i \in \mathbb{C}.
$$
The vertical arrangement is not cosmetic — it fixes how the vector interacts with matrices under multiplication and how it pairs with its dual, the row vector. Column vectors live in the complex vector space $\mathbb{C}^n$, where addition and scalar multiplication proceed entrywise: $(\mathbf{u}+\mathbf{v})_i = u_i + v_i$ and $(\alpha\mathbf{v})_i = \alpha v_i$ for $\alpha \in \mathbb{C}$.

**Worked example.** Consider the two-component column vector
$$
\mathbf{\psi} = \begin{pmatrix} \frac{1}{\sqrt{2}} \\[4pt] \frac{i}{\sqrt{2}} \end{pmatrix}.
$$
To find its norm, take the conjugate transpose $\mathbf{\psi}^\dagger$ (a row vector with each entry complex-conjugated) and compute
$$
\|\mathbf{\psi}\|^2 = \mathbf{\psi}^\dagger \mathbf{\psi} = \frac{1}{\sqrt{2}}\cdot\frac{1}{\sqrt{2}} + \left(\frac{-i}{\sqrt{2}}\right)\cdot\frac{i}{\sqrt{2}} = \frac{1}{2} + \frac{1}{2} = 1.
$$
Because the squared magnitudes sum to $1$, this vector is normalized — a property essential when $\mathbf{\psi}$ represents a quantum state, where $|v_i|^2$ gives the probability of measuring outcome $i$.

**Problem-solving application.** Given
$$
\mathbf{a} = \begin{pmatrix} 3+i \\ 2-i \end{pmatrix}, \qquad \mathbf{b} = \begin{pmatrix} 1 \\ -i \end{pmatrix},
$$
find $\mathbf{a} + 2\mathbf{b}$ and the inner product $\langle \mathbf{b}, \mathbf{a}\rangle = \mathbf{b}^\dagger\mathbf{a}$. First, $2\mathbf{b} = \begin{pmatrix} 2 \\ -2i \end{pmatrix}$, so $\mathbf{a}+2\mathbf{b} = \begin{pmatrix} 5+i \\ 2-3i \end{pmatrix}$. Second, $\mathbf{b}^\dagger = (1,\ i)$, so
$$
\langle \mathbf{b}, \mathbf{a}\rangle = 1\cdot(3+i) + i\cdot(2-i) = 3+i+2i+1 = 4+3i.
$$
Notice the inner product is generally complex and not symmetric: $\langle \mathbf{a}, \mathbf{b}\rangle = \overline{\langle \mathbf{b}, \mathbf{a}\rangle}$. This conjugate-linearity is what forces the "column vector paired with conjugated row vector" convention, and it is the operation that underlies computing probabilities, projections, and expectation values throughout linear algebra and quantum mechanics.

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

## Vector of Constants

**Definition.** Take a system of $m$ linear equations in $n$ unknowns,

$$a_{i1}x_1 + a_{i2}x_2 + \cdots + a_{in}x_n = b_i, \qquad i = 1,\dots,m.$$

The **vector of constants** is the column vector $\mathbf{b} = (b_1, b_2, \dots, b_m)^{T}$, which collects the right-hand sides in order. It lets us write the whole system as $A\mathbf{x} = \mathbf{b}$, where $A$ is the familiar $m \times n$ coefficient matrix and $\mathbf{x}$ lists the unknowns. Note that $\mathbf{b}$ has one entry per *equation*, not per unknown. If $\mathbf{b} = \mathbf{0}$, setting every unknown to zero always solves the system. For other choices of $\mathbf{b}$, a solution may or may not exist.

**Worked example.** Consider

$$\begin{aligned} 2y + x &= 7 \\ 3x - 4 &= y. \end{aligned}$$

Before reading off $\mathbf{b}$, put each equation in standard form, with variables on the left in the same order and constants on the right:

$$\begin{aligned} x + 2y &= 7 \\ 3x - y &= 4. \end{aligned}$$

Then

$$A = \begin{pmatrix} 1 & 2 \\ 3 & -1 \end{pmatrix}, \quad \mathbf{b} = \begin{pmatrix} 7 \\ 4 \end{pmatrix}.$$

Solving gives $x = 15/7$ and $y = 17/7$. Notice that the $-4$ on the left of the original second equation became $+4$ in $\mathbf{b}$.

**Problem-solving application.** For which vectors $\mathbf{b}$ is the following system solvable?

$$\begin{aligned} x + 2y &= b_1 \\ 2x + 4y &= b_2 \end{aligned}$$

Subtract twice the first equation from the second. The entire left side cancels, leaving

$$0 = b_2 - 2b_1.$$

So the system has a solution only if $b_2 = 2b_1$. When this condition holds, the second equation adds no new information, and we can choose $y = t$ freely.

- $\mathbf{b} = (3, 6)^T$ gives infinitely many solutions: $x = 3 - 2t$, $y = t$.
- $\mathbf{b} = (3, 5)^T$ gives no solution, because elimination produces $0 = -1$.

The coefficient matrix is identical in both cases; only $\mathbf{b}$ changed. You can see why by setting $s = x + 2y$. The left sides are then $s$ and $2s$, so the constants must also be in the ratio $1 : 2$.

**Strategy.** To analyze a system, first standardize the equations, then read off $\mathbf{b}$, watching signs and using one entry for every equation. During elimination, apply each operation to both sides. If a left side cancels completely, check the constant: a nonzero value means there is no solution.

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

## Homogeneous System

**Definition.** A linear system $LS(A, \mathbf{0})$, or $A\mathbf{x} = \mathbf{0}$, is **homogeneous** if every constant term is zero. Here $A$ is an $m \times n$ coefficient matrix and $\mathbf{x}$ holds the $n$ unknowns.

Since $A\mathbf{0} = \mathbf{0}$, the **trivial solution** $\mathbf{x} = \mathbf{0}$ always works, so the system is always consistent. The real question is whether *nontrivial* solutions exist.

**Theorem.** If a homogeneous system has more unknowns than equations ($n > m$), it has infinitely many solutions.

**Proof.** Row-reduce $A$ and let $r$ be the number of pivots. Each row holds at most one pivot, so $r \le m < n$. This leaves $n - r \ge 1$ free variables. The system is consistent, and each real value of a free variable gives a different solution. $\blacksquare$

The converse is false: a system with $n \le m$ can also have nontrivial solutions if $r < n$.

**Worked example.** Solve

$$\begin{aligned} x_1 + 2x_2 - x_3 &= 0 \\ 2x_1 + 4x_2 + x_3 &= 0 \end{aligned}$$

Row operations never change a column of zeros, so we reduce $A$ alone:

$$\begin{bmatrix} 1 & 2 & -1 \\ 2 & 4 & 1 \end{bmatrix} \xrightarrow{R_2 - 2R_1} \begin{bmatrix} 1 & 2 & -1 \\ 0 & 0 & 3 \end{bmatrix} \xrightarrow{\text{RREF}} \begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

The pivot variables are $x_1$ and $x_3$, and $x_2 = t$ is free. Therefore $x_1 = -2t$ and $x_3 = 0$:

$$\mathbf{x} = t\begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix}, \quad t \in \mathbb{R}$$

Geometrically, two planes through the origin intersect in a line through the origin.

**Problem-solving application: balancing a reaction.** Balance $a\,\mathrm{C_3H_8} + b\,\mathrm{O_2} \to c\,\mathrm{CO_2} + d\,\mathrm{H_2O}$.

Conserving each element gives a homogeneous system:

$$\begin{aligned} \text{C:}\quad & 3a - c = 0 \\ \text{H:}\quad & 8a - 2d = 0 \\ \text{O:}\quad & 2b - 2c - d = 0 \end{aligned}$$

With four unknowns and three equations, the theorem guarantees nontrivial solutions before any algebra. Setting $a = t$ gives $c = 3t$, $d = 4t$, and $b = 5t$. The smallest positive integers come from $t = 1$:

$$\mathrm{C_3H_8 + 5\,O_2 \to 3\,CO_2 + 4\,H_2O}$$

The trivial solution $t = 0$ is mathematically valid but chemically meaningless, since it describes no reaction.

**Strategy.** For any homogeneous system, count pivots: $r = n$ means only the trivial solution exists, while $r < n$ means there are $n - r$ independent directions of solutions.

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

## Solution Set

**Definition.** Consider a system of $m$ equations in the variables $x_1, \dots, x_n$. A **solution** is an ordered list $(s_1, \dots, s_n)$ that makes *every* equation true when $x_i = s_i$. The **solution set** is the set of all such lists:

$$S = \{(s_1,\dots,s_n) : \text{every equation is satisfied}\}.$$

Order matters: $(1,2)$ and $(2,1)$ are different candidates. Two systems are **equivalent** if they have the same solution set.

**Key theorem.** A *linear* system with real coefficients has exactly zero, one, or infinitely many solutions.

*Proof.* It suffices to show that two distinct solutions force infinitely many. Write the system as $A\mathbf{x} = \mathbf{b}$, and suppose $A\mathbf{u} = A\mathbf{v} = \mathbf{b}$ with $\mathbf{u} \neq \mathbf{v}$. For any real $t$,

$$A\big(\mathbf{u} + t(\mathbf{v}-\mathbf{u})\big) = \mathbf{b} + t(\mathbf{b}-\mathbf{b}) = \mathbf{b}.$$

Each $t$ gives a different solution, so there are infinitely many. $\blacksquare$

**Worked example.** Solve

$$\begin{aligned} x + y + z &= 6 \\ x - y + z &= 2 \\ 2x + 2z &= 8 \end{aligned}$$

Subtracting the second equation from the first gives $2y = 4$, so $y = 2$. The first equation then becomes $x + z = 4$. The third says $2x + 2z = 8$, which is the same condition. One variable is therefore free: let $z = t$. Then

$$S = \{(4 - t,\; 2,\; t) : t \in \mathbb{R}\}.$$

Geometrically, three planes share a line.

**Problem-solving application.** *For which values of $k$ does the following system have no solution, one solution, or infinitely many?*

$$x + 2y = 3, \qquad 2x + ky = 8$$

*Strategy:* eliminate one variable and examine its coefficient. Subtracting twice the first equation from the second gives

$$(k-4)\,y = 2.$$

- If $k \neq 4$, then $y = \dfrac{2}{k-4}$ and $x = 3 - 2y$, so there is exactly one solution.
- If $k = 4$, the equation reads $0 = 2$, so $S = \varnothing$. The lines are parallel.

No value of $k$ gives infinitely many solutions. That would require $0 = 0$, which happens only if the right side $8$ were replaced by $6$.

**Check your work.** Substitute your answer into *all* the original equations. For a parametric family, substitute the general form so that $t$ cancels. This confirms that your points are solutions, but not that you found all of them. For completeness, make sure each elimination step is reversible.

---

## Trivial Solution

A linear system is **homogeneous** if every constant term is zero. In matrix form it reads $A\mathbf{x} = \mathbf{0}$, where $A$ is an $m \times n$ matrix. The **trivial solution** is $\mathbf{x} = \mathbf{0}$, that is, $x_1 = x_2 = \cdots = x_n = 0$. Any other solution is called **nontrivial**.

The trivial solution always exists, because $A\mathbf{0} = \mathbf{0}$ for every matrix $A$. A homogeneous system is therefore never inconsistent, and the real question is whether $\mathbf{0}$ is the *only* solution.

**Theorem.** $A\mathbf{x} = \mathbf{0}$ has only the trivial solution if and only if $A$ has a pivot in every column, meaning $\operatorname{rank}(A) = n$.

**Proof.** If every column has a pivot, there are no free variables, so the solution is unique and must be $\mathbf{0}$. If some column lacks a pivot, its variable is free. Setting it to $1$ produces a nonzero solution. $\blacksquare$

It follows that if $n > m$ (more unknowns than equations), nontrivial solutions must exist. For a square matrix, only the trivial solution exists exactly when $\det A \neq 0$.

### Worked Example

Solve:

$$\begin{aligned} x + 2y - z &= 0 \\ 2x + 5y + z &= 0 \\ x + 3y + 3z &= 0 \end{aligned}$$

Row-reduce the coefficient matrix. The zero right-hand side never changes, so it can be omitted.

$$\begin{bmatrix} 1 & 2 & -1 \\ 2 & 5 & 1 \\ 1 & 3 & 3 \end{bmatrix} \to \begin{bmatrix} 1 & 2 & -1 \\ 0 & 1 & 3 \\ 0 & 1 & 4 \end{bmatrix} \to \begin{bmatrix} 1 & 2 & -1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix}$$

There are three pivots for three unknowns, so the only solution is $x = y = z = 0$.

### Problem-Solving Application

**Problem.** Replace the third equation with $x + 3y + kz = 0$. For which $k$ does a nontrivial solution exist?

**Strategy.** Find the value of $k$ that eliminates a pivot. The same row operations give a last row of $[\,0 \;\; 0 \;\; k-2\,]$. A pivot is lost exactly when $k = 2$.

**Solve.** With $k = 2$, let $z = t$. The second row gives $y = -3t$, and the first gives $x = t - 2y = 7t$. Hence

$$(x, y, z) = t\,(7, -3, 1).$$

**Check.** At $t = 1$, the third equation gives $7 - 9 + 2 = 0$, as required. Setting $t = 0$ recovers the trivial solution, which is one point on this line of solutions.

**Takeaway.** When a question asks whether a homogeneous system has a "nonzero" solution, don't test for existence of solutions in general. Count pivots, or for square systems, check whether $\det A = 0$. This same test underlies linear independence and the search for eigenvalues.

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

## Determinant Respects Matrix Multiplication

**Theorem.** For any two $n \times n$ matrices $A$ and $B$,
$$\det(AB) = \det(A)\,\det(B).$$

Geometrically, $|\det M|$ is the factor by which $M$ scales $n$-dimensional volume, and the sign records orientation. Applying $AB$ means applying $B$ and then $A$, so the scale factors multiply.

**Proof.** *Case 1: $A$ is invertible.* Then $A = E_1E_2\cdots E_k$, a product of elementary matrices. Each row operation has a known effect on determinants: swapping rows multiplies by $-1$, scaling a row by $c \neq 0$ multiplies by $c$, and adding a multiple of one row to another multiplies by $1$. Hence $\det(EM) = \det(E)\det(M)$ for every elementary $E$ and any $M$. Peeling off one factor at a time gives
$$\det(AB) = \det(E_1)\cdots\det(E_k)\det(B) = \det(A)\det(B).$$

*Case 2: $A$ is singular.* Then $\operatorname{rank}(AB) \le \operatorname{rank}(A) < n$, so $AB$ is singular and both sides equal $0$. $\blacksquare$

### Worked example

Let $A=\begin{pmatrix}2&1\\1&3\end{pmatrix}$ and $B=\begin{pmatrix}1&4\\0&2\end{pmatrix}$, so $\det A = 5$ and $\det B = 2$. Multiplying first,
$$AB=\begin{pmatrix}2&10\\1&10\end{pmatrix}, \qquad \det(AB) = 20-10 = 10 = 5\cdot 2.$$

Note that $BA=\begin{pmatrix}6&13\\2&6\end{pmatrix} \neq AB$, yet $\det(BA)=36-26=10$. Matrices need not commute, but their determinants, being numbers, do.

### Problem-solving application

The theorem lets you find determinants without computing matrix entries.

**Problem.** $A$ and $B$ are $3\times3$ with $\det A = -2$ and $\det B = 5$. Find $\det(A^4B^{-1})$ and $\det(2AB)$.

**Solution.** First, $BB^{-1}=I$ gives $\det B\cdot\det(B^{-1})=1$, so $\det(B^{-1}) = \tfrac15$. Therefore
$$\det(A^4B^{-1}) = (-2)^4\cdot\tfrac15 = \tfrac{16}{5}.$$

For the second, $2AB = (2I)(AB)$ and $\det(2I)=2^3$, so
$$\det(2AB) = 8\cdot(-2)\cdot5 = -80.$$

**Watch out:** the rule covers products, *not* sums. In general $\det(A+B)\neq\det A+\det B$. For $2\times 2$ identity matrices, $\det(I+I)=4$, while $\det I+\det I=2$.

**Try it.** If $M^2 = M$, what can $\det M$ be? Taking determinants gives $d^2=d$, so $d=0$ or $d=1$. Turning a matrix equation into a scalar equation is often the fastest first move.
```
