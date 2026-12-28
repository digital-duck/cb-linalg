# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 13500ms
- **Timestamp:** 2026-12-27 23:21:32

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

## Eigenvalue Eigenvector

**Definition.** A nonzero vector $\mathbf{x}$ is an **eigenvector** of a square matrix $A$ with **eigenvalue** $\lambda$ if

$$A\mathbf{x} = \lambda\mathbf{x}.$$

Multiplying by $A$ usually changes a vector's direction. An eigenvector stays on the same line through the origin and is only scaled by $\lambda$ (reversed if $\lambda<0$, sent to zero if $\lambda=0$).

**Finding them.** Rewrite the equation as $(A-\lambda I)\mathbf{x}=\mathbf{0}$. A nonzero solution exists exactly when $A-\lambda I$ is not invertible, so the eigenvalues are the roots of the **characteristic equation**

$$\det(A-\lambda I)=0.$$

For each root, solve $(A-\lambda I)\mathbf{x}=\mathbf{0}$ to get its eigenvectors. Any nonzero multiple of an eigenvector is also an eigenvector.

**Worked example.** Let $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$. Then

$$\det(A-\lambda I)=(4-\lambda)(3-\lambda)-2=(\lambda-5)(\lambda-2)=0,$$

so $\lambda_1=5$ and $\lambda_2=2$.

- For $\lambda_1=5$: $-x_1+x_2=0$, giving $\mathbf{v}_1=(1,1)^T$.
- For $\lambda_2=2$: $2x_1+x_2=0$, giving $\mathbf{v}_2=(1,-2)^T$.

Check: $A\mathbf{v}_1=(5,5)^T=5\mathbf{v}_1$.

**Problem-solving application.** Each year, 10% of City A's residents move to City B, and 20% of City B's residents move to City A. City A starts with 300 people and City B with 600. When does City A first exceed 500?

The model is $\mathbf{p}_{k+1}=M\mathbf{p}_k$, where $M=\begin{pmatrix}0.9&0.2\\0.1&0.8\end{pmatrix}$.

1. **Eigenpairs:** $\lambda=1$ with $(2,1)^T$, and $\lambda=0.7$ with $(1,-1)^T$.
2. **Decompose the start:** $\mathbf{p}_0=300(2,1)^T-300(1,-1)^T$.
3. **Evolve each piece:** Applying $M$ repeatedly just multiplies each eigenvector by its eigenvalue:

$$\mathbf{p}_k=300\begin{pmatrix}2\\1\end{pmatrix}-300(0.7)^k\begin{pmatrix}1\\-1\end{pmatrix}.$$

4. **Solve:** City A has $600-300(0.7)^k>500$ when $(0.7)^k<\tfrac13$, or $k>\ln 3/\ln(1/0.7)\approx 3.08$. City A first exceeds 500 after **4 years**.

The formula also reveals the long-term behavior. Since $(0.7)^k\to 0$, the populations approach $(600,300)$. The eigenvector with $\lambda=1$ gives the steady state, while $\lambda=0.7$ controls how quickly the system approaches it.

**Strategy:** For repeated multiplication by $A$, try writing the starting vector as a combination of eigenvectors. This works for every starting vector when an $n\times n$ matrix has $n$ linearly independent eigenvectors, but not every matrix does.

---

## Polynomial Of Matrix

Given a polynomial $p(x) = c_m x^m + \cdots + c_1 x + c_0$ and a square $n \times n$ matrix $A$, the **polynomial of the matrix** is

$$p(A) = c_m A^m + \cdots + c_1 A + c_0 I.$$

Here $A^k$ means repeated *matrix* multiplication, not entrywise powers. The constant term becomes $c_0 I$, where $I$ is the identity matrix, because a scalar cannot be added to a matrix. The result is again $n \times n$.

Polynomial identities carry over: if $p(x) = q(x)r(x)$, then $p(A) = q(A)r(A)$. This works because powers of $A$ commute with one another. Also, if $A\mathbf{v} = \lambda \mathbf{v}$, then $p(A)\mathbf{v} = p(\lambda)\mathbf{v}$, so $p$ maps eigenvalues of $A$ to eigenvalues of $p(A)$.

### Worked Example

Let $p(x) = x^2 - 4x + 3$ and $A = \begin{pmatrix} 1 & 2 \\ 0 & 3 \end{pmatrix}$. Then

$$p(A) = \begin{pmatrix} 1 & 8 \\ 0 & 9 \end{pmatrix} - \begin{pmatrix} 4 & 8 \\ 0 & 12 \end{pmatrix} + \begin{pmatrix} 3 & 0 \\ 0 & 3 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}.$$

You can check this with the factored form $(A - I)(A - 3I)$, which also gives the zero matrix.

This is no accident. The **characteristic polynomial** of $A$ is $\chi_A(x) = \det(xI - A)$, which here equals $p(x)$.

**Cayley–Hamilton theorem.** Every square matrix satisfies $\chi_A(A) = 0$.

*Proof for diagonalizable $A$:* For each eigenvector $\mathbf{v}$, $\chi_A(A)\mathbf{v} = \chi_A(\lambda)\mathbf{v} = \mathbf{0}$. The eigenvectors form a basis, so $\chi_A(A)$ sends every vector to zero. (The theorem also holds for non-diagonalizable matrices.)

### Problem-Solving Application

**Problem:** Find $A^5$ without multiplying $A$ by itself repeatedly.

**Strategy:** Divide $x^5$ by $\chi_A(x)$:

$$x^5 = q(x)\,\chi_A(x) + ax + b.$$

Since $\chi_A(A) = 0$, this gives $A^5 = aA + bI$. We don't need $q(x)$. Substituting the roots $x = 1$ and $x = 3$ gives

$$a + b = 1, \qquad 3a + b = 243.$$

So $a = 121$ and $b = -120$, and therefore

$$A^5 = 121A - 120I = \begin{pmatrix} 1 & 242 \\ 0 & 243 \end{pmatrix}.$$

The same method reduces *any* polynomial in an $n \times n$ matrix to degree at most $n-1$. If $\chi_A$ has a repeated root, substituting it gives only one equation, so differentiate the division identity to obtain the additional equations.

---

## Eigenvalue Transformations

An **eigenpair** $(\lambda, \mathbf{v})$ of a square matrix $A$ satisfies $A\mathbf{v} = \lambda\mathbf{v}$ with $\mathbf{v} \neq \mathbf{0}$. When you build a new matrix from $A$, you can often read off its eigenvalues without computing a new characteristic polynomial.

| New matrix | Eigenvalue | Eigenvector |
|---|---|---|
| $cA$ | $c\lambda$ | $\mathbf{v}$ |
| $A^k$ ($k$ a positive integer) | $\lambda^k$ | $\mathbf{v}$ |
| $p(A)$ ($p$ a polynomial) | $p(\lambda)$ | $\mathbf{v}$ |
| $A^{-1}$ ($A$ invertible) | $1/\lambda$ | $\mathbf{v}$ |
| $A^T$ | $\lambda$ | generally different |

**Theorem.** If $A\mathbf{v}=\lambda\mathbf{v}$, then $p(A)\mathbf{v}=p(\lambda)\mathbf{v}$.

**Proof.** Repeated multiplication gives $A^k\mathbf{v}=\lambda^k\mathbf{v}$. For $p(x)=\sum_k a_kx^k$, linearity gives $p(A)\mathbf{v}=\sum_k a_k\lambda^k\mathbf{v}=p(\lambda)\mathbf{v}$, where $A^0=I$. $\blacksquare$

In fact, triangularizing $A$ over $\mathbb{C}$ shows that the eigenvalues of $p(A)$ are exactly $p(\lambda_1),\dots,p(\lambda_n)$, counted with multiplicity.

For the inverse, multiply $A\mathbf{v}=\lambda\mathbf{v}$ by $A^{-1}$ and divide by $\lambda$, which is nonzero because $A$ is invertible. For the transpose, $\det(A^T-\lambda I)=\det(A-\lambda I)$.

### Worked Example

Let $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$, with eigenpairs $\left(5,(1,1)^T\right)$ and $\left(2,(1,-2)^T\right)$.

- For $B=A^2-3A+I$, use $p(x)=x^2-3x+1$. The eigenvalues are $p(5)=11$ and $p(2)=-1$.
- For $A^{-1}$, the eigenvalues are $1/5$ and $1/2$.
- For $A^T$, the eigenvalues are still $5$ and $2$, but the eigenvector for $5$ is $(2,1)^T$, not $(1,1)^T$.

### Problem-Solving Application

**Problem.** A $3\times3$ matrix $M$ has eigenvalues $1, -1, 2$. Find the trace and determinant of $N=M^3-2M^{-1}$.

**Strategy.** Transform the eigenvalues, then use the facts that trace is their sum and determinant is their product.

**Solution.** $M$ is invertible since no eigenvalue is zero. Each eigenvector of $M$ is shared by $M^3$ and $M^{-1}$, so apply $f(\lambda)=\lambda^3-2/\lambda$:

$$f(1)=-1,\qquad f(-1)=1,\qquad f(2)=7$$

Therefore $\operatorname{tr}N=7$ and $\det N=-7$. We never needed the entries of $M$.

**Caution.** These rules work because every expression involves a *single* matrix. For two different matrices, eigenvalues of $A+B$ or $AB$ are generally *not* sums or products of their eigenvalues, since $A$ and $B$ need not share eigenvectors.
```
