# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 12582 in / 7100 out
- **Latency:** 156351ms
- **Timestamp:** 2026-12-27 21:37:18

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

## Coefficient Matrix

**Definition.** Consider a system of $m$ linear equations in $n$ unknowns:

$$
\sum_{j=1}^{n} a_{ij}x_j = b_i, \qquad i = 1, \dots, m
$$

The **coefficient matrix** is the $m \times n$ array $A = [a_{ij}]$. Row $i$ corresponds to equation $i$, and column $j$ corresponds to unknown $x_j$. The system can then be written compactly as $A\mathbf{x} = \mathbf{b}$. The constants $b_i$ are *not* part of $A$; appending them as an extra column gives the **augmented matrix** $[A \mid \mathbf{b}]$.

**Worked example.** Find the coefficient matrix of

$$
\begin{aligned}
2x - y + 3z &= 5 \\
4z + x &= -2 \\
3y - z &= 7
\end{aligned}
$$

First, rewrite every equation with the variables in the same order $(x, y, z)$, inserting zeros for missing terms:

$$
\begin{aligned}
2x + (-1)y + 3z &= 5 \\
1x + 0y + 4z &= -2 \\
0x + 3y + (-1)z &= 7
\end{aligned}
$$

Now read off the coefficients:

$$
A = \begin{bmatrix} 2 & -1 & 3 \\ 1 & 0 & 4 \\ 0 & 3 & -1 \end{bmatrix}, \quad \mathbf{b} = \begin{bmatrix} 5 \\ -2 \\ 7 \end{bmatrix}
$$

**Why it matters.** For a square system ($m = n$), there is exactly one solution for every $\mathbf{b}$ if and only if $\det A \neq 0$. If $\det A = 0$, the system has either no solution or infinitely many, depending on $\mathbf{b}$.

**Problem-solving application.** For which values of $k$ does this system have a unique solution?

$$
\begin{aligned}
kx + 2y &= 4 \\
8x + ky &= 8
\end{aligned}
$$

The coefficient matrix is $A = \begin{bmatrix} k & 2 \\ 8 & k \end{bmatrix}$, so

$$
\det A = k^2 - 16.
$$

A unique solution exists exactly when $k \neq \pm 4$. The exceptional values must be checked using $\mathbf{b}$:

- **$k = 4$:** The equations are $4x + 2y = 4$ and $8x + 4y = 8$. The second is twice the first, so there are **infinitely many solutions**.
- **$k = -4$:** The equations are $-4x + 2y = 4$ and $8x - 4y = 8$. Multiplying the first by $-2$ gives $8x - 4y = -8$, which contradicts the second, so there is **no solution**.

**Strategy.** Align the variables, extract $A$, test whether it is singular, and only then use the constants to classify the exceptional cases.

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

## Augmented Matrix

An **augmented matrix** packs an entire linear system into one array. For a system $A\mathbf{x}=\mathbf{b}$ of $m$ equations in $n$ unknowns, it is the $m\times(n+1)$ matrix $[A\mid\mathbf{b}]$, formed by appending the constants $\mathbf{b}$ to the coefficient matrix $A$. Each row is one equation, each column left of the bar belongs to one variable, and the bar marks the equals sign. Keep variables in the same order in every row, and enter $0$ for any missing variable.

Its power comes from three **elementary row operations**: swapping two rows, multiplying a row by a nonzero constant, and adding a multiple of one row to another. Each is reversible, so it **preserves the solution set**. You can therefore simplify the matrix until the answers are easy to read.

### Worked Example

Solve

$$\begin{aligned} x+2y-z&=3\\ 2x+5y+z&=14\\ x+3y+z&=9 \end{aligned}$$

Write the augmented matrix, then eliminate $x$ below the first row using $R_2 \to R_2-2R_1$ and $R_3\to R_3-R_1$:

$$\left[\begin{array}{ccc|c}1&2&-1&3\\2&5&1&14\\1&3&1&9\end{array}\right]\to\left[\begin{array}{ccc|c}1&2&-1&3\\0&1&3&8\\0&1&2&6\end{array}\right]$$

Next, $R_3\to R_3-R_2$ gives

$$\left[\begin{array}{ccc|c}1&2&-1&3\\0&1&3&8\\0&0&-1&-2\end{array}\right]$$

Back-substitute from the bottom: $z=2$, then $y=8-3(2)=2$, then $x=3-2(2)+2=1$. Check the third original equation: $1+3(2)+2=9$. ✓

### Problem-Solving Application

**Problem:** For which values of $h$ and $k$ does the system $x+2y=3,\ 2x+ky=h$ have no solution, one solution, or infinitely many?

Apply $R_2\to R_2-2R_1$:

$$\left[\begin{array}{cc|c}1&2&3\\0&k-4&h-6\end{array}\right]$$

The last row says $(k-4)y=h-6$.

- **One solution:** $k\neq4$, so you can divide by $k-4$.
- **No solution:** $k=4$ and $h\neq6$, giving the contradiction $0=\text{nonzero}$.
- **Infinitely many:** $k=4$ and $h=6$, giving $0=0$, so $y$ is free and $x=3-2y$.

This illustrates the **Rouché–Capelli theorem**: a system is consistent exactly when $\operatorname{rank}(A)=\operatorname{rank}([A\mid\mathbf{b}])$. A consistent system has a unique solution if that rank equals $n$, and infinitely many (over the real numbers) if it is less than $n$.

**Strategy:** reduce first, then inspect the rows. A row $[\,0\ \cdots\ 0\mid c\,]$ with $c\neq0$ means stop: the system is inconsistent.

---

## Equivalent Systems

**Definition.** Two systems of linear equations in the same variables are **equivalent** if they have identical solution sets. Every solution of one solves the other, and vice versa. This includes inconsistent systems: any two with the same variables are equivalent, since both have solution set $\varnothing$.

Solving a system means replacing it with simpler equivalent ones. Three **elementary operations** are guaranteed to preserve the solution set:

1. Swap two equations.
2. Multiply an equation by a constant $c \neq 0$.
3. Add a multiple of one equation to a *different* equation.

**Theorem.** Applying an elementary operation produces an equivalent system.

**Proof.** Any solution of the old system satisfies the new one, because each new equation is built from true equalities. Each operation can also be undone by an operation of the same type: swap again, multiply by $1/c$, or subtract the added multiple. So any solution of the new system also satisfies the old one. The two solution sets contain each other, hence are equal. $\blacksquare$

**Worked example.** Solve

$$\begin{cases} x + 2y = 5 \\ 3x - y = 1 \end{cases}$$

Replace the second equation $E_2$ with $E_2 - 3E_1$, giving $-7y = -14$. Multiply by $-\tfrac17$ to get $y = 2$. Then replace $E_1$ with $E_1 - 2E_2$:

$$\begin{cases} x = 1 \\ y = 2 \end{cases}$$

This system is equivalent to the original, so the solution set is exactly $\{(1,2)\}$.

**Problem-solving application.** *For which $k$ are these systems equivalent?*

$$A:\begin{cases} x + y = 4 \\ x - y = 2 \end{cases} \qquad B:\begin{cases} 2x + y = 7 \\ x + ky = 5 \end{cases}$$

*Strategy:* find the solution set of the fully known system, then force the other to match it.

Adding the equations of $A$ gives $2x = 6$, so $A$ has the single solution $(3,1)$. This point satisfies $2x + y = 7$. It satisfies the second equation of $B$ only if $3 + k = 5$, so $k = 2$.

Containing $(3,1)$ is not enough: $B$ must have *no other* solutions. With $k=2$, subtracting twice the second equation from the first gives $-3y = -3$. Thus $y=1$ and $x=3$, so the systems are equivalent.

**Watch out.** Multiplying by $0$ is forbidden because it erases information. Turning $x - y = 2$ into $0 = 0$ in system $A$ leaves only $x + y = 4$, which has infinitely many solutions.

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

## Row Equivalent Matrices

### Definition

Two $m \times n$ matrices $A$ and $B$ are **row equivalent**, written $A \sim B$, if $A$ can be transformed into $B$ by a finite sequence of **elementary row operations**:

1. **Swap** two rows: $R_i \leftrightarrow R_j$
2. **Scale** a row by a nonzero constant: $R_i \to cR_i,\ c \neq 0$
3. **Replace** a row by itself plus a multiple of another: $R_i \to R_i + kR_j,\ i \neq j$

Each operation is reversible by an operation of the same type, so $B \sim A$ as well. Row equivalence is in fact an equivalence relation.

**Theorem.** If two augmented matrices are row equivalent, their linear systems have the same solution set.

**Proof.** Any solution of the original equations still satisfies them after they are swapped, scaled, or added together, so one row operation loses no solutions. Because the operation is reversible, it also creates none. Repeating this for each step completes the proof. $\blacksquare$

Every matrix is row equivalent to exactly one **reduced row echelon form (RREF)**. Therefore, two matrices of the same size are row equivalent exactly when they have the same RREF.

### Worked Example

Solve $x + 2y = 5$ and $3x + 4y = 11$.

$$\left[\begin{array}{cc|c}1&2&5\\3&4&11\end{array}\right] \xrightarrow{R_2 - 3R_1} \left[\begin{array}{cc|c}1&2&5\\0&-2&-4\end{array}\right] \xrightarrow{-\frac12 R_2} \left[\begin{array}{cc|c}1&2&5\\0&1&2\end{array}\right] \xrightarrow{R_1 - 2R_2} \left[\begin{array}{cc|c}1&0&1\\0&1&2\end{array}\right]$$

All four matrices are row equivalent, so the original system has the same solution as the last one: $x = 1,\ y = 2$. Check: $3(1) + 4(2) = 11$.

### Problem-Solving Application

**Problem.** Are $A$ and $B$ row equivalent?

$$A = \begin{bmatrix}1&2&3\\2&4&7\end{bmatrix}, \qquad B = \begin{bmatrix}1&2&0\\0&0&1\end{bmatrix}$$

**Strategy.** Compare RREFs rather than guessing a path from $A$ to $B$.

Apply $R_2 - 2R_1$ to $A$:

$$\begin{bmatrix}1&2&3\\0&0&1\end{bmatrix}$$

Then apply $R_1 - 3R_2$:

$$\begin{bmatrix}1&2&0\\0&0&1\end{bmatrix} = B$$

So $A \sim B$.

**Extension.** Is $C = \begin{bmatrix}1&0&0\\0&1&0\end{bmatrix}$ row equivalent to $A$? Both have two pivots, but $C$ is already in RREF and differs from $B$. Therefore $C \not\sim A$. Equal size and equal rank are necessary for row equivalence, but not sufficient.

**Watch out.** Scaling a row by $0$ is not allowed: it erases an equation and can enlarge the solution set.
```
