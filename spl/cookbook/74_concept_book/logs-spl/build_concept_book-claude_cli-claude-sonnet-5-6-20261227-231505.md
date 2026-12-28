# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 3865 in / 2655 out
- **Latency:** 77755ms
- **Timestamp:** 2026-12-27 23:15:05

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

## Systems As Matrix Multiplication

A linear system of $m$ equations in $n$ unknowns can be compressed into one equation, $A\mathbf{x} = \mathbf{b}$, where $A$ is the $m \times n$ coefficient matrix, $\mathbf{x} \in \mathbb{C}^n$ is the vector of unknowns, and $\mathbf{b} \in \mathbb{C}^m$ is the vector of constants.

**Definition.** If $A$ has columns $\mathbf{A}_1, \dots, \mathbf{A}_n$, then the matrix-vector product is the linear combination

$$A\mathbf{x} = x_1\mathbf{A}_1 + x_2\mathbf{A}_2 + \cdots + x_n\mathbf{A}_n.$$

**Theorem.** The set of solutions to the linear system $\mathcal{LS}(A,\mathbf{b})$ equals the set of solutions to $A\mathbf{x} = \mathbf{b}$.

**Proof.** Let $a_{ij}$ denote the entry of $A$ in row $i$, column $j$. By the definition above, entry $i$ of $A\mathbf{x}$ is

$$[A\mathbf{x}]_i = a_{i1}x_1 + a_{i2}x_2 + \cdots + a_{in}x_n.$$

A vector $\mathbf{x}$ solves $\mathcal{LS}(A,\mathbf{b})$ exactly when this expression equals $b_i$ for every $i = 1, \dots, m$. That is precisely the condition that $A\mathbf{x}$ and $\mathbf{b}$ agree in every entry, meaning $A\mathbf{x} = \mathbf{b}$. Each step is an equivalence, so the two solution sets are identical. $\blacksquare$

**Worked example.** The system

$$\begin{aligned} x_1 + 2x_2 &= 5 \\ 3x_1 - x_2 &= 1 \end{aligned}$$

becomes

$$\begin{bmatrix} 1 & 2 \\ 3 & -1 \end{bmatrix}\begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 5 \\ 1 \end{bmatrix}.$$

To test $\mathbf{x} = (1, 2)$, combine the columns:

$$1\begin{bmatrix}1\\3\end{bmatrix} + 2\begin{bmatrix}2\\-1\end{bmatrix} = \begin{bmatrix}5\\1\end{bmatrix} = \mathbf{b}.$$

So $(1,2)$ solves the system.

**Problem-solving application.** Suppose $\mathbf{u}$ and $\mathbf{v}$ both solve $A\mathbf{x} = \mathbf{b}$, with $\mathbf{u} \neq \mathbf{v}$. Can the system have exactly two solutions?

The matrix form lets us answer with algebra instead of manipulating $m$ separate equations. For any scalar $t$, let $\mathbf{w} = \mathbf{u} + t(\mathbf{v} - \mathbf{u})$. Matrix-vector multiplication distributes over addition and respects scalar multiples, so

$$A\mathbf{w} = A\mathbf{u} + t(A\mathbf{v} - A\mathbf{u}) = \mathbf{b} + t(\mathbf{b} - \mathbf{b}) = \mathbf{b}.$$

Every value of $t$ gives a different solution, so there are infinitely many. A linear system therefore has no solutions, exactly one, or infinitely many, never exactly two.

**Try it.** For the system $x_1 + x_2 + x_3 = 4$, verify that $\mathbf{u} = (4,0,0)$ and $\mathbf{v} = (1,2,1)$ are solutions. Then use $t = 2$ to produce a third. You should get $(-2, 4, 2)$, whose entries still sum to $4$.

---

## Solving Systems Via Inverse

A square matrix $A \in \mathbb{R}^{n \times n}$ is **invertible** if there is a matrix $A^{-1}$, called its inverse, with $A^{-1}A = AA^{-1} = I$. In that case, the system $A\mathbf{x} = \mathbf{b}$ can be solved by multiplying by the inverse.

**Theorem.** If $A$ is invertible, then for every $\mathbf{b} \in \mathbb{R}^n$, the system $A\mathbf{x} = \mathbf{b}$ has exactly one solution, $\mathbf{x} = A^{-1}\mathbf{b}$.

**Proof.** *Existence:* $A(A^{-1}\mathbf{b}) = (AA^{-1})\mathbf{b} = I\mathbf{b} = \mathbf{b}$. *Uniqueness:* if $A\mathbf{y} = \mathbf{b}$, multiply both sides **on the left** by $A^{-1}$ to get $\mathbf{y} = A^{-1}\mathbf{b}$. $\blacksquare$

Order matters: matrix multiplication is not commutative, and $\mathbf{b}A^{-1}$ is not even defined for a column vector $\mathbf{b}$ when $n > 1$.

### Worked Example

Solve $2x + y = 4$ and $5x + 3y = 11$.

Here $A = \begin{pmatrix} 2 & 1 \\ 5 & 3 \end{pmatrix}$ and $\mathbf{b} = \begin{pmatrix} 4 \\ 11 \end{pmatrix}$. For a $2 \times 2$ matrix,

$$\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \frac{1}{ad-bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}, \quad ad - bc \neq 0.$$

Since $ad - bc = 6 - 5 = 1$,

$$\mathbf{x} = A^{-1}\mathbf{b} = \begin{pmatrix} 3 & -1 \\ -5 & 2 \end{pmatrix}\begin{pmatrix} 4 \\ 11 \end{pmatrix} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}.$$

Check: $2(1) + 2 = 4$ and $5(1) + 3(2) = 11$.

### Problem-Solving Application

A workshop builds $c$ chairs and $t$ tables per week. A chair needs 1 hour of cutting and 2 of finishing; a table needs 3 and 8. Thus

$$A = \begin{pmatrix} 1 & 3 \\ 2 & 8 \end{pmatrix}, \qquad A^{-1} = \frac{1}{2}\begin{pmatrix} 8 & -3 \\ -2 & 1 \end{pmatrix}.$$

Which production plans use all available hours? Each right-hand side $\mathbf{b}$ lists the cutting and finishing hours.

- **Week 1**, $\mathbf{b} = (90, 220)^T$: $A^{-1}\mathbf{b} = (30, 20)^T$, so build 30 chairs and 20 tables.
- **Week 2**, $\mathbf{b} = (75, 190)^T$: $A^{-1}\mathbf{b} = (15, 20)^T$, so build 15 chairs and 20 tables.

One inverse handles both weeks. It also shows how the plan responds to changes: the first column of $A^{-1}$, $(4, -1)^T$, says that one extra cutting hour (with finishing hours fixed) means 4 more chairs and 1 fewer table, if all hours are still used.

In real problems, also check that the answer makes sense: negative or fractional furniture would mean no feasible plan uses every hour exactly.

**Computational note.** For large $n$, software usually avoids forming $A^{-1}$. Computing it takes about $2n^3$ arithmetic operations, compared with about $\tfrac{2}{3}n^3$ for solving by Gaussian elimination. The elimination steps can also be saved and reused for new right-hand sides, and this approach is generally more accurate.

---

## Payoff

**Solving a system via the inverse** means rewriting $n$ linear equations in $n$ unknowns as $A\mathbf{x}=\mathbf{b}$ and, when $A$ is invertible, computing $\mathbf{x}=A^{-1}\mathbf{b}$. It is a natural endpoint because it brings together matrix multiplication, the identity matrix, determinants, and inverses to answer the question linear algebra began with: which inputs produce a given output?

**Theorem.** If $A$ is an invertible $n\times n$ matrix, then $A\mathbf{x}=\mathbf{b}$ has exactly one solution, $\mathbf{x}=A^{-1}\mathbf{b}$, for every $\mathbf{b}\in\mathbb{R}^n$.

**Proof.** *Existence:* $A(A^{-1}\mathbf{b})=I\mathbf{b}=\mathbf{b}$. *Uniqueness:* if $A\mathbf{x}=\mathbf{b}$, multiplying on the left by $A^{-1}$ gives $\mathbf{x}=A^{-1}\mathbf{b}$. $\blacksquare$

**Worked example.** A workshop makes two products. Each unit of the first needs 2 machine hours and 5 labor hours; each unit of the second needs 1 and 3. With 4 machine hours and 11 labor hours, all fully used:

$$A=\begin{pmatrix}2&1\\5&3\end{pmatrix},\quad \det A=1,\quad A^{-1}=\begin{pmatrix}3&-1\\-5&2\end{pmatrix}$$

$$\mathbf{x}=A^{-1}\begin{pmatrix}4\\11\end{pmatrix}=\begin{pmatrix}1\\2\end{pmatrix}$$

So make 1 unit of the first and 2 of the second. If tomorrow's hours are $(7,18)$, reuse the same inverse to get $\mathbf{x}=(3,1)$.

**Where it leads.** The same structure appears in many fields:

- **Circuits:** Kirchhoff's laws give $R\mathbf{i}=\mathbf{v}$, linking unknown loop currents to source voltages.
- **Computer graphics:** if $M$ transforms an object's coordinates to screen space, $M^{-1}$ maps a selected point back (for square, invertible $M$).
- **Economics:** the Leontief model $(I-C)\mathbf{x}=\mathbf{d}$ finds the production $\mathbf{x}$ that covers both industries' consumption $C\mathbf{x}$ and outside demand $\mathbf{d}$.

**A practical caution.** For large systems, software usually factors $A$ (for example, $PA=LU$) rather than forming $A^{-1}$. Factoring costs $O(n^3)$ once, and each new $\mathbf{b}$ then costs $O(n^2)$, with less arithmetic and generally better numerical reliability. A nearly singular matrix may also be *ill-conditioned*, so that small measurement errors cause large changes in $\mathbf{x}$.

**Your next step.** Explore the Leontief model. Build a two-industry economy, choose a consumption matrix $C$, and solve for $\mathbf{x}$. Then raise one industry's demand by a single unit. The corresponding column of $(I-C)^{-1}$ tells you how much *every* industry must expand. Can you explain why an industry whose demand never changed still has to produce more?
```
