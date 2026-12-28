# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 9510ms
- **Timestamp:** 2026-12-27 23:19:31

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

## Characteristic Polynomial

For an $n \times n$ matrix $A$, the **characteristic polynomial** is

$$p_A(x) = \det(A - xI_n).$$

**Theorem.** A scalar $\lambda$ is an eigenvalue of $A$ if and only if $p_A(\lambda) = 0$.

**Proof.** $\lambda$ is an eigenvalue exactly when $Av = \lambda v$ for some $v \neq 0$, that is, $(A - \lambda I_n)v = 0$. A square system has a nonzero solution exactly when its matrix is singular, which means $\det(A - \lambda I_n) = 0$. $\blacksquare$

The polynomial has degree $n$, so $A$ has exactly $n$ eigenvalues over $\mathbb{C}$, counted with multiplicity. For $n = 2$,

$$p_A(x) = x^2 - (\operatorname{tr}A)\,x + \det A,$$

where the trace $\operatorname{tr}A$ is the sum of the diagonal entries.

### Worked Example

Let $A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$. Then

$$p_A(x) = (4-x)(3-x) - 2 = x^2 - 7x + 10 = (x-5)(x-2).$$

The eigenvalues are $5$ and $2$. To find eigenvectors, solve $(A - \lambda I)v = 0$:

- $\lambda = 5$: $-v_1 + v_2 = 0$, so $v = (1, 1)^T$.
- $\lambda = 2$: $2v_1 + v_2 = 0$, so $v = (1, -2)^T$.

**Check:** the eigenvalues sum to $7 = \operatorname{tr}A$ and multiply to $10 = \det A$.

### Problem-Solving Application

**Problem.** For which real $k$ does $B = \begin{pmatrix} 1 & k \\ -1 & 3 \end{pmatrix}$ have a repeated eigenvalue? Is $B$ then diagonalizable?

**Solution.** Since $\operatorname{tr}B = 4$ and $\det B = 3 + k$,

$$p_B(x) = x^2 - 4x + (3+k).$$

A quadratic has a repeated root when its discriminant vanishes:

$$16 - 4(3+k) = 4 - 4k = 0 \quad\Longrightarrow\quad k = 1.$$

The repeated eigenvalue is $\lambda = 2$. Now

$$B - 2I = \begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix}$$

has rank 1, so there is only one independent eigenvector, $(1,1)^T$. Therefore $B$ is **not** diagonalizable. A repeated root signals that you must check the eigenvectors; it does not settle the question by itself. For comparison, $2I$ has the repeated eigenvalue $2$ and is already diagonal.

**Your turn.** The Cayley–Hamilton theorem states that $p_A(A) = 0$. Apply it to the worked example, where $A^2 - 7A + 10I = 0$, to find $A^{-1}$ without row reduction. (Answer: $A^{-1} = \tfrac{1}{10}(7I - A)$.)

---

## Degree Of Characteristic Polynomial

For an $n\times n$ matrix $A$, the **characteristic polynomial** is $p_A(\lambda)=\det(\lambda I-A)$. Its roots are the eigenvalues of $A$.

**Theorem.** $p_A$ has degree exactly $n$ and leading coefficient $1$. More precisely,

$$p_A(\lambda)=\lambda^n-\operatorname{tr}(A)\,\lambda^{n-1}+\cdots+(-1)^n\det A.$$

**Proof.** Let $M=\lambda I-A$. The Leibniz formula gives

$$\det M=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\prod_{i=1}^n M_{i,\sigma(i)}.$$

Only diagonal entries of $M$ contain $\lambda$. The identity permutation contributes $\prod_i(\lambda-a_{ii})$, which has leading term $\lambda^n$. Any other permutation moves at least two indices, so its product contains at most $n-2$ diagonal entries and has degree at most $n-2$. Nothing can cancel $\lambda^n$, and the $\lambda^{n-1}$ term comes only from the diagonal product. Finally, setting $\lambda=0$ gives the constant term $\det(-A)=(-1)^n\det A$. $\blacksquare$

Some books use $\det(A-\lambda I)$ instead. This equals $(-1)^np_A(\lambda)$, so the degree and roots are unchanged.

### Worked example

Let

$$A=\begin{pmatrix}2&1&0\\1&2&0\\5&7&4\end{pmatrix}.$$

Expanding $\det(\lambda I-A)$ along the third column gives

$$p_A(\lambda)=(\lambda-4)\big[(\lambda-2)^2-1\big]=\lambda^3-8\lambda^2+19\lambda-12.$$

The degree is $3$, as predicted. Two quick checks catch arithmetic errors: $\operatorname{tr}A=8$ matches the $\lambda^2$ coefficient $-8$, and $\det A=12$ matches the constant term $-12$. The eigenvalues are $1, 3, 4$.

### Problem-solving application

The degree tells you what is possible before you compute anything. By the Fundamental Theorem of Algebra, $p_A$ has exactly $n$ complex roots, counted with multiplicity.

**Problem 1.** Can a $4\times4$ matrix have eigenvalues $1,2,3,4,5$?

No. A nonzero degree-4 polynomial has at most four roots.

**Problem 2.** Must every real $5\times5$ matrix have a real eigenvalue?

Yes. $p_A$ has real coefficients and odd degree, so $p_A(\lambda)\to-\infty$ as $\lambda\to-\infty$ and $p_A(\lambda)\to\infty$ as $\lambda\to\infty$. The Intermediate Value Theorem guarantees a real root.

**Problem 3.** A real $3\times3$ matrix has trace $6$ and eigenvalues $2$ and $1+i$. Is this possible?

Complex roots of real polynomials occur in conjugate pairs, so the third eigenvalue must be $1-i$. The sum is then $2+(1+i)+(1-i)=4\neq6$. No such matrix exists.
```
