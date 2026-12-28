# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1667 in / 1256 out
- **Latency:** 31761ms
- **Timestamp:** 2026-12-27 23:10:41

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

## Linear Programming Application

**Linear programming** finds the maximum or minimum of a linear **objective function** subject to linear **constraints**. In production problems, limited resources give inequalities. Turning pairs of them into equations locates the corners of the set of allowable plans, called the **feasible region**.

**Corner Point Theorem.** If the feasible region is nonempty and bounded, a linear objective attains its maximum and minimum at a corner.

*Why:* Along any line segment, a linear function changes at a constant rate, so one of the two endpoints is at least as large as every point between them. From any interior point, you can therefore move to the boundary without lowering the value, then along an edge to a corner. The same argument applies to minima.

### Worked Example

A shop sells two trail mixes using 300 oz of nuts and 260 oz of dried fruit.

| Per bag | Mix A ($x$ bags) | Mix B ($y$ bags) |
|---|---|---|
| Nuts | 6 oz | 3 oz |
| Fruit | 2 oz | 5 oz |
| Profit | \$4 | \$3 |

Maximize $P = 4x + 3y$ subject to

$$6x + 3y \le 300,\qquad 2x + 5y \le 260,\qquad x, y \ge 0.$$

To find where both ingredients run out, solve the system $6x+3y=300$ and $2x+5y=260$. The solution is $(30, 40)$. The other corners come from intersecting boundary lines with the axes.

| Corner | Profit |
|---|---|
| $(0,0)$ | \$0 |
| $(50,0)$ | \$200 |
| $(30,40)$ | **\$240** |
| $(0,52)$ | \$156 |

The shop should make 30 bags of A and 40 of B. Bag counts must be whole numbers, and this solution already is.

### Problem-Solving Application

**New constraint.** Suppose customers will buy at most 20 bags of Mix A, so $x \le 20$. The point $(30,40)$ is no longer feasible. Setting $x=20$ in the fruit equation gives $y=44$, and nut use is $252 \le 300$. The corners are now $(0,0)$, $(20,0)$, $(20,44)$, and $(0,52)$. The maximum is $P(20,44) = \$212$, with 48 oz of nuts left over.

**Price change.** Return to the original constraints, but raise Mix A's profit to \$7. Now $P(30,40)=\$330$, while $P(50,0)=\$350$. The best plan shifts to making only Mix A.

**Strategy:** define variables, write every constraint, find the feasible corners, and evaluate the objective at each. Always check that an intersection satisfies *all* the inequalities, because two boundary lines can cross outside the feasible region.

**Try it:** With the original constraints, what is the best plan if each mix earns \$5 per bag? Check your corner values: the maximum should be \$350.

---

## Payoff

**Linear programming application** is the skill of turning a messy decision into a model you can solve, certify, and interpret:

$$\max_{x}\; c^{\top}x \quad \text{subject to} \quad Ax \le b,\; x \ge 0.$$

It is the natural endpoint because it uses everything together. Inequalities describe what is allowed, geometry shows that if an optimum exists here, one lies at a vertex, algorithms such as simplex or interior-point methods find it, and duality proves it cannot be beaten. The dual problem is

$$\min_{y}\; b^{\top}y \quad \text{subject to} \quad A^{\top}y \ge c,\; y \ge 0.$$

**Weak duality** gives the certificate. For any feasible $x$ and $y$,

$$c^{\top}x \le (A^{\top}y)^{\top}x = y^{\top}Ax \le b^{\top}y.$$

If the two ends are equal, both solutions are optimal.

**Worked example.** A shop earns \$3 per chair and \$5 per table. A chair uses 1 hour of carpentry and 1 of finishing; a table uses 1 and 3. There are 40 carpentry hours and 90 finishing hours:

$$\max\; 3x_1+5x_2,\quad x_1+x_2\le 40,\;\; x_1+3x_2\le 90,\;\; x\ge 0.$$

The vertices $(0,0), (40,0), (15,25), (0,30)$ give profits $0, 120, 170, 150$. So make 15 chairs and 25 tables. The prices $y=(2,1)$ are dual feasible and cost $40(2)+90(1)=170$, which proves optimality. They also say an extra carpentry hour is worth \$2, as long as the same two constraints stay binding.

**Where it applies.** No specific application domains were listed for this book, but the same structure appears widely:

- **Operations and supply chains:** variables are shipments, and constraints are capacity and demand.
- **Nutrition and planning:** minimize cost while meeting nutrient requirements.
- **Finance:** allocate capital under budget and exposure limits, with linear measures of return and risk.
- **Networks:** route maximum flow, where duality yields the minimum cut.
- **Data science:** fit a line by minimizing total absolute error.
- **Game theory:** compute optimal mixed strategies in zero-sum games.

One caution: if variables must be whole numbers, you have *integer* programming, which is NP-hard in general. Rounding an LP solution may be infeasible or suboptimal.

**Your turn.** Choose one domain to explore in depth. Network flow is an excellent start: draw a small pipeline with five nodes, write one variable per edge, impose capacity and conservation constraints, and solve it. Then find a cut whose capacity equals your flow. When the two numbers match, you will have solved the problem and proved your answer is the best possible.
```
