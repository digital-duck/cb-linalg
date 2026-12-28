# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1640 in / 1156 out
- **Latency:** 36050ms
- **Timestamp:** 2026-12-27 23:12:49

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

## Money Best Cities Ranking

A **best cities ranking**, like those published by personal-finance media, condenses several statistics about each city into one score. The model below is a simplified illustration, not any publication's actual methodology.

With $m$ cities and $n$ criteria, let $S \in \mathbb{R}^{m \times n}$ be the matrix whose entry $s_{ij}$ is city $i$'s score on criterion $j$. Let $\mathbf{w} \in \mathbb{R}^n$ be a weight vector with $w_j \ge 0$ and $\sum_j w_j = 1$. The ranking scores are the matrix-vector product

$$\mathbf{r} = S\mathbf{w}, \qquad r_i = \sum_{j=1}^{n} s_{ij}w_j .$$

Each $r_i$ is a weighted average of one row. Cities are ranked by sorting $\mathbf{r}$ from largest to smallest.

The criteria must share a scale, with higher always meaning better. For a raw statistic $x_i$ where *lower* is better, such as rent, one common rescaling (assuming the values are not all equal) is

$$s_i = 100 \cdot \frac{x_{\max} - x_i}{x_{\max} - x_{\min}}.$$

### Worked Example

Rows are cities A, B, and C. Columns are affordability, jobs, and schools, weighted $0.5$, $0.3$, and $0.2$.

$$\mathbf{r} = \begin{bmatrix} 80 & 60 & 70 \\ 60 & 90 & 80 \\ 70 & 70 & 90 \end{bmatrix} \begin{bmatrix} 0.5 \\ 0.3 \\ 0.2 \end{bmatrix} = \begin{bmatrix} 72 \\ 73 \\ 74 \end{bmatrix}$$

The ranking is **C, B, A**, even though C leads in only one of the three categories.

### Problem-Solving Application

**Problem:** How sensitive is the winner to the importance of jobs? Keep the schools weight at $0.2$, let the jobs weight be $t$, and give affordability the remaining $0.8 - t$, where $0 \le t \le 0.8$.

**Solution:** Recompute $S\mathbf{w}$ symbolically:

$$\mathbf{r}(t) = \begin{bmatrix} 78 - 20t \\ 64 + 30t \\ 74 \end{bmatrix}$$

City A beats C when $78 - 20t > 74$, so $t < 0.2$. City B beats C when $64 + 30t > 74$, so $t > \tfrac{1}{3}$.

Therefore:

- $0 \le t < 0.2$: A wins.
- $0.2 < t < \tfrac{1}{3}$: C wins.
- $\tfrac{1}{3} < t \le 0.8$: B wins.

At $t = 0.2$, A and C tie; at $t = \tfrac{1}{3}$, B and C tie.

The data never changed, yet each city can finish first. A ranking therefore reflects both measurements and value judgments. When you evaluate one, ask how the weights were chosen and test whether modest changes to them alter the result.

---

## Payoff

A **money best-cities ranking** orders cities by how well they serve a financial goal. It is the natural endpoint because it forces you to combine income, taxes, living costs and growth into one defensible decision.

For city $i$, annual surplus is $D_i = Y_i(1-t_i) - C_i$, where $Y_i$ is gross salary, $t_i$ the effective tax rate and $C_i$ annual living cost. To combine surplus with job growth $g_i$, rescale each to $[0,1]$ using $\tilde{x}_i = (x_i - \min x)/(\max x - \min x)$, then score with a weight $w \in [0,1]$:

$$S_i = w\tilde{D}_i + (1-w)\tilde{g}_i$$

### Worked example

| City | $Y$ | $t$ | $C$ | $D$ | $g$ | $S$ at $w=0.7$ |
|---|---|---|---|---|---|---|
| A | \$90,000 | 25% | \$45,000 | \$22,500 | 3% | 0.66 |
| B | \$72,000 | 20% | \$33,000 | \$24,600 | 1% | 0.70 |
| C | \$105,000 | 30% | \$55,000 | \$18,500 | 4% | 0.30 |

City C pays the most but ranks last. City B pays the least but ranks first.

### How robust is the winner?

Set $S_A = S_B$:

$$\tfrac{40}{61}w + \tfrac{2}{3}(1-w) = w \quad\Longrightarrow\quad w = \tfrac{122}{185} \approx 0.66$$

A modest shift in priorities, from $0.70$ to $0.65$, makes A the winner. A ranking is therefore a conclusion *conditional on its weights*, and should be reported that way.

One guarantee does hold. If city $p$ is at least as good as city $q$ on every criterion, then $S_p \ge S_q$ for any nonnegative weights, because each term of $S_p - S_q$ is nonnegative. Such dominance settles a comparison without any argument about priorities.

### Where it leads

- **Personal relocation:** replace averages with your own salary offer, rent and tax situation.
- **Compensation design:** employers can solve for the salary $Y$ that equalizes $D$ across locations.
- **Public policy:** city planners can test whether lower taxes or cheaper housing would improve their position more.
- **Data science:** with $n$ cities and $m$ criteria, scoring and sorting take $O(nm + n\log n)$ time, so you can rerun the ranking under thousands of weight choices.

### Your turn

Explore relocation in depth. Choose three real cities, gather sourced values for $Y$, $t$, $C$ and $g$, and compute the ranking. Then find the value of $w$ at which your winner changes. If that threshold is close to your own preference, what further evidence would you need before signing a lease?
```
