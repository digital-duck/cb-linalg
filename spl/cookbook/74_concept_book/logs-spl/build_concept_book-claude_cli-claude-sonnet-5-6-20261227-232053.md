# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 0 in / 0 out
- **Latency:** 15551ms
- **Timestamp:** 2026-12-27 23:20:53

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

## Diagonal Matrix

A **diagonal matrix** is a square matrix $D=[d_{ij}]$ with $d_{ij}=0$ whenever $i\neq j$. We write it as $D=\operatorname{diag}(d_1,\dots,d_n)$. The diagonal entries may be any numbers, including zero, so both the identity matrix and the zero matrix are diagonal.

Diagonal matrices matter because they act on each coordinate independently: $(D\mathbf{x})_i=d_ix_i$.

**Product rule.** If $D=\operatorname{diag}(d_i)$ and $E=\operatorname{diag}(e_i)$, then $DE=\operatorname{diag}(d_ie_i)$.

*Proof.* $(DE)_{ij}=\sum_k d_{ik}e_{kj}$. Only the $k=i$ term can involve a nonzero $d_{ik}$, so $(DE)_{ij}=d_ie_{ij}$. This equals $d_ie_i$ when $i=j$ and $0$ otherwise. $\blacksquare$

It follows that $D^m=\operatorname{diag}(d_i^m)$ for every positive integer $m$. Also, $\det D=d_1d_2\cdots d_n$, the eigenvalues are the $d_i$, and $D$ is invertible exactly when every $d_i\neq0$, with $D^{-1}=\operatorname{diag}(1/d_i)$.

### Worked Example

Let $D=\operatorname{diag}(2,-1,3)$ and $\mathbf{x}=(4,5,1)^T$.

- $D\mathbf{x}=(8,-5,3)^T$
- $D^4=\operatorname{diag}(16,1,81)$
- $\det D=(2)(-1)(3)=-6$
- $D^{-1}=\operatorname{diag}\left(\tfrac12,-1,\tfrac13\right)$

No row reduction is needed.

### Problem-Solving Application

**Problem.** A system evolves by $\mathbf{x}_{n+1}=A\mathbf{x}_n$, where

$$A=\begin{bmatrix}4&1\\2&3\end{bmatrix},\qquad \mathbf{x}_0=\begin{bmatrix}4\\1\end{bmatrix}.$$

Find a formula for $\mathbf{x}_n$.

**Strategy.** Change coordinates so that $A$ becomes diagonal.

1. Solving $\det(A-\lambda I)=0$ gives eigenvalues $5$ and $2$, with eigenvectors $(1,1)^T$ and $(1,-2)^T$.
2. Put the eigenvectors in the columns of $P$. Then $A=PDP^{-1}$ with $D=\operatorname{diag}(5,2)$.
3. The inner factors $P^{-1}P$ cancel, so $A^n=PD^nP^{-1}$.
4. The new coordinates $\mathbf{c}=P^{-1}\mathbf{x}_0$ satisfy $c_1+c_2=4$ and $c_1-2c_2=1$, so $\mathbf{c}=(3,1)^T$.
5. Therefore

$$\mathbf{x}_n=PD^n\mathbf{c}=3\cdot5^n\begin{bmatrix}1\\1\end{bmatrix}+2^n\begin{bmatrix}1\\-2\end{bmatrix}.$$

**Check.** At $n=1$, the formula gives $(17,11)^T$, which matches $A\mathbf{x}_0$.

**Takeaway.** When a problem involves repeated matrix multiplication, check whether the matrix is *diagonalizable*. Not every matrix is, but when one is, a coupled system splits into independent scalar problems.

---

## Eigenspace

**Definition.** Let $A$ be an $n \times n$ matrix with eigenvalue $\lambda$. The **eigenspace** of $A$ for $\lambda$ is the set of all eigenvectors for $\lambda$, together with the zero vector:

$$E_\lambda = \{\mathbf{x} \in \mathbb{R}^n : A\mathbf{x} = \lambda\mathbf{x}\}$$

The zero vector is included in $E_\lambda$, although it is never itself an eigenvector.

**Theorem.** $E_\lambda = \operatorname{Nul}(A - \lambda I_n)$, so $E_\lambda$ is a subspace of $\mathbb{R}^n$.

**Proof.**

$$A\mathbf{x} = \lambda\mathbf{x} \iff A\mathbf{x} - \lambda I_n\mathbf{x} = \mathbf{0} \iff (A - \lambda I_n)\mathbf{x} = \mathbf{0}$$

The solution set of a homogeneous system is a null space, and every null space is closed under addition and scalar multiplication. $\blacksquare$

Consequently, finding an eigenspace means solving a linear system. Its dimension, called the **geometric multiplicity** of $\lambda$, equals $n - \operatorname{rank}(A - \lambda I_n)$.

**Worked example.** Find a basis for $E_2$, where

$$A = \begin{bmatrix} 4 & -1 & 6 \\ 2 & 1 & 6 \\ 2 & -1 & 8 \end{bmatrix}, \qquad A - 2I = \begin{bmatrix} 2 & -1 & 6 \\ 2 & -1 & 6 \\ 2 & -1 & 6 \end{bmatrix}$$

Row reduction leaves one equation, $2x_1 - x_2 + 6x_3 = 0$. Setting $x_2 = 2x_1 + 6x_3$ with free variables $x_1 = s$ and $x_3 = t$ gives

$$\mathbf{x} = s\begin{bmatrix}1\\2\\0\end{bmatrix} + t\begin{bmatrix}0\\6\\1\end{bmatrix}$$

These two independent vectors form a basis, so $E_2$ is a plane through the origin. $A$ doubles every vector in that plane.

**Problem-solving application.** Compute $A^5\mathbf{w}$ for $\mathbf{w} = (-1, 3, 2)$ without multiplying matrices repeatedly.

*Step 1: Find another eigenspace.* Each row of $A$ sums to $9$, so $\mathbf{u} = (1,1,1)$ satisfies $A\mathbf{u} = 9\mathbf{u}$.

*Step 2: Check for a basis.* Eigenvectors from different eigenvalues are independent. Since $\dim E_2 = 2$ and $\dim E_9 \geq 1$, together they span $\mathbb{R}^3$. Therefore $A$ is diagonalizable.

*Step 3: Decompose $\mathbf{w}$.* Write $\mathbf{w} = \mathbf{v} + \mathbf{u}$, where $\mathbf{v} = \mathbf{w} - \mathbf{u} = (-2, 2, 1)$. Then $\mathbf{v} \in E_2$, because $2(-2) - 2 + 6(1) = 0$.

*Step 4: Apply the eigenvalues.*

$$A^5\mathbf{w} = 2^5\mathbf{v} + 9^5\mathbf{u} = 32\begin{bmatrix}-2\\2\\1\end{bmatrix} + 59049\begin{bmatrix}1\\1\\1\end{bmatrix} = \begin{bmatrix}58985\\59113\\59081\end{bmatrix}$$

**Strategy.** When a problem involves repeated application of $A$, split the input into eigenspace components. Each component then evolves by simple scalar multiplication.

---

## Similar Matrices

**Definition.** Square matrices $A$ and $B$ of the same size are **similar**, written $A \sim B$, if there is a nonsingular matrix $S$ such that $A = S^{-1}BS$. Similar matrices represent the same linear transformation in different bases: $S$ converts coordinates from one basis to the other, $B$ acts, and $S^{-1}$ converts back.

**Theorem.** If $A \sim B$, then $A$ and $B$ have the same characteristic polynomial.

**Proof.** Since $\lambda I = S^{-1}(\lambda I)S$,

$$\det(A-\lambda I)=\det\big(S^{-1}(B-\lambda I)S\big)=\det(S^{-1})\det(B-\lambda I)\det(S)=\det(B-\lambda I),$$

because $\det(S^{-1})\det(S)=1$. $\qquad\blacksquare$

Consequently, similar matrices share eigenvalues (with algebraic multiplicities), trace, and determinant. They also have the same rank.

### Worked Example

Let

$$B=\begin{pmatrix}2&0\\0&3\end{pmatrix},\quad S=\begin{pmatrix}1&1\\1&2\end{pmatrix},\quad S^{-1}=\begin{pmatrix}2&-1\\-1&1\end{pmatrix}.$$

Then

$$A=S^{-1}BS=\begin{pmatrix}2&-1\\-1&1\end{pmatrix}\begin{pmatrix}2&2\\3&6\end{pmatrix}=\begin{pmatrix}1&-2\\1&4\end{pmatrix}.$$

As a check, $\operatorname{tr}A = 5 = \operatorname{tr}B$ and $\det A = 6 = \det B$.

### Problem-Solving Application

**Problem 1: Compute $A^5$.** Adjacent factors $SS^{-1}$ cancel:

$$A^k=(S^{-1}BS)(S^{-1}BS)\cdots(S^{-1}BS)=S^{-1}B^kS.$$

Powers of a diagonal matrix are easy, so

$$A^5=S^{-1}\begin{pmatrix}32&0\\0&243\end{pmatrix}S=\begin{pmatrix}-179&-422\\211&454\end{pmatrix}.$$

This is the key strategy behind **diagonalization**: change to a basis where the problem is simple, solve it, then change back.

**Problem 2: Are these matrices similar?**

$$C=\begin{pmatrix}2&1\\0&2\end{pmatrix},\qquad D=\begin{pmatrix}2&0\\0&2\end{pmatrix}$$

Both have trace $4$, determinant $4$, and characteristic polynomial $(\lambda-2)^2$. However, for *every* invertible $S$,

$$S^{-1}DS=S^{-1}(2I)S=2I=D.$$

Thus $D$ is similar only to itself, and $C \neq D$, so they are **not similar**.

**Strategy.** To disprove similarity, find any invariant that differs. Matching invariants do not prove similarity, as Problem 2 shows. To prove it, produce an invertible $S$; it is often easiest to solve $SA=BS$, which avoids computing an inverse, and then verify that $\det S\neq 0$.

---

## Algebraic Multiplicity

**Definition.** Let $A$ be an $n\times n$ matrix with characteristic polynomial $p_A(x)=\det(xI-A)$. The **algebraic multiplicity** $m_a(\lambda)$ of an eigenvalue $\lambda$ is the largest integer $k$ such that $(x-\lambda)^k$ divides $p_A(x)$. In other words, it counts how many times $\lambda$ occurs as a root.

Over the complex numbers, $p_A$ factors completely, so the multiplicities of the distinct eigenvalues add to $n$:

$$p_A(x)=\prod_{i}(x-\lambda_i)^{m_a(\lambda_i)},\qquad \sum_i m_a(\lambda_i)=n.$$

The **geometric multiplicity** $m_g(\lambda)=\dim\ker(A-\lambda I)$ counts independent eigenvectors instead.

**Theorem.** $1\le m_g(\lambda)\le m_a(\lambda)$.

*Proof.* An eigenvalue has a nonzero eigenvector, so $g=m_g(\lambda)\ge 1$. Extend a basis of the eigenspace to a basis of the whole space. In this basis, $A$ becomes $\begin{pmatrix}\lambda I_g & B\\ 0 & C\end{pmatrix}$, so $p_A(x)=(x-\lambda)^g\,p_C(x)$. Hence $(x-\lambda)^g$ divides $p_A$. $\qquad\blacksquare$

### Worked Example

$$A=\begin{pmatrix}4&1&0\\-1&2&0\\0&0&5\end{pmatrix}$$

The block structure gives

$$p_A(x)=\big[(x-4)(x-2)+1\big](x-5)=(x-3)^2(x-5).$$

So $m_a(3)=2$ and $m_a(5)=1$. However, $A-3I$ has rank $2$, so $m_g(3)=3-2=1$. Because $m_g(3)<m_a(3)$, there are too few eigenvectors for a basis, and $A$ is **not diagonalizable**.

### Problem-Solving Application

**Problem.** A $3\times 3$ matrix $M$ has trace $9$, and $\operatorname{rank}(M-2I)=1$. Find $\det M$ and decide whether $M$ is diagonalizable.

**Solution.**

1. By rank–nullity, $m_g(2)=3-1=2$.
2. By the theorem, $m_a(2)\ge 2$, so the eigenvalues are $2,2,\mu$.
3. The trace is the sum of eigenvalues, counted with algebraic multiplicity: $2+2+\mu=9$, so $\mu=5$.
4. Therefore $m_a(2)=2$ and $m_a(5)=1$.
5. The determinant is the product of eigenvalues: $\det M=2\cdot2\cdot5=20$.
6. Each geometric multiplicity equals the corresponding algebraic one, so $M$ **is diagonalizable**.

**Check your understanding.** If the trace were $6$, then $\mu=2$, giving $m_a(2)=3$ while $m_g(2)=2$. The matrix would not be diagonalizable. A repeated eigenvalue alone does not settle diagonalizability; you must compare both multiplicities.

---

## Diagonalizable Matrix

An $n \times n$ matrix $A$ is **diagonalizable** if there is an invertible matrix $P$ and a diagonal matrix $D$ such that

$$A = PDP^{-1}.$$

**Theorem.** $A$ is diagonalizable if and only if it has $n$ linearly independent eigenvectors.

*Proof.* Since $P$ is invertible, $A = PDP^{-1}$ is equivalent to $AP = PD$. If $P$ has columns $\mathbf{v}_i$ and $D$ has diagonal entries $\lambda_i$, then comparing columns of $AP = PD$ gives $A\mathbf{v}_i = \lambda_i\mathbf{v}_i$. A square matrix $P$ is invertible exactly when its columns are linearly independent, so such a $P$ exists precisely when $A$ has $n$ independent eigenvectors. $\blacksquare$

Because eigenvectors belonging to distinct eigenvalues are independent, $n$ distinct eigenvalues *guarantee* diagonalizability. Repeated eigenvalues require a closer check.

### Worked Example

Diagonalize $A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$.

1. **Find eigenvalues.** $\det(A - \lambda I) = \lambda^2 - 7\lambda + 10 = 0$, so $\lambda = 5, 2$.
2. **Find eigenvectors.** Solving $(A - \lambda I)\mathbf{v} = \mathbf{0}$ gives $\mathbf{v}_1 = (1,1)^T$ for $\lambda=5$ and $\mathbf{v}_2 = (1,-2)^T$ for $\lambda = 2$.
3. **Assemble**, keeping the same order in $P$ and $D$:

$$P = \begin{pmatrix} 1 & 1 \\ 1 & -2 \end{pmatrix}, \quad D = \begin{pmatrix} 5 & 0 \\ 0 & 2 \end{pmatrix}, \quad P^{-1} = \frac{1}{3}\begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix}.$$

### Problem-Solving Application

**Problem:** Find a formula for $A^k$.

In the product $(PDP^{-1})(PDP^{-1})\cdots(PDP^{-1})$, every inner $P^{-1}P$ cancels, leaving $A^k = PD^kP^{-1}$. Powering a diagonal matrix only requires powering its entries, so

$$A^k = \frac{1}{3}\begin{pmatrix} 2\cdot 5^k + 2^k & 5^k - 2^k \\ 2\cdot 5^k - 2^{k+1} & 5^k + 2^{k+1} \end{pmatrix}.$$

Check $k=1$: the formula returns $A$. This technique solves linear recurrences $\mathbf{x}_{k+1} = A\mathbf{x}_k$, including population models and Markov chains with diagonalizable transition matrices.

**Watch for failure.** $B = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ has the repeated eigenvalue $\lambda = 2$. However, $(B - 2I)\mathbf{v} = \mathbf{0}$ forces $v_2 = 0$, giving only one independent eigenvector. Therefore $B$ is **not** diagonalizable. In general, each eigenvalue's number of independent eigenvectors (*geometric multiplicity*) must equal its number of appearances as a root (*algebraic multiplicity*), with all eigenvalues lying in the number system you are using.

---

## Geometric Multiplicity

Let $A$ be an $n \times n$ matrix with eigenvalue $\lambda$. The **eigenspace** $E_A(\lambda) = \text{Nul}(A - \lambda I)$ contains all eigenvectors for $\lambda$, plus the zero vector. The **geometric multiplicity** of $\lambda$ is the dimension of this space. By the rank–nullity theorem,

$$g(\lambda) = \dim E_A(\lambda) = n - \text{rank}(A - \lambda I).$$

It counts the linearly independent eigenvectors available for $\lambda$. The **algebraic multiplicity** $a(\lambda)$ is the number of times $\lambda$ occurs as a root of $p(t) = \det(A - tI)$.

**Theorem.** $1 \le g(\lambda) \le a(\lambda)$.

*Proof.* Since $\lambda$ is an eigenvalue, $E_A(\lambda)$ contains a nonzero vector, so $g = g(\lambda) \ge 1$. Extend a basis of $E_A(\lambda)$ to a basis of the whole space. In this basis, $A$ is similar to

$$\begin{pmatrix} \lambda I_g & B \\ 0 & C \end{pmatrix}.$$

Therefore $p(t) = (\lambda - t)^g \det(C - tI)$, so $\lambda$ is a root at least $g$ times. $\blacksquare$

### Worked Example

$$A = \begin{pmatrix} 4 & 1 & 0 \\ 0 & 4 & 0 \\ 0 & 0 & 4 \end{pmatrix}$$

Because $A$ is triangular, $p(t) = (4-t)^3$, so $a(4) = 3$. The matrix $A - 4I$ has a single nonzero entry, so its rank is $1$ and $g(4) = 3 - 1 = 2$. Solving $(A - 4I)\mathbf{x} = \mathbf{0}$ forces $x_2 = 0$, giving

$$E_A(4) = \text{span}\{(1,0,0),\ (0,0,1)\}.$$

### Problem-Solving Application

A matrix is **diagonalizable** (over $\mathbb{C}$) exactly when $g(\lambda) = a(\lambda)$ for every eigenvalue.

**Problem.** For which $k$ is $M$ diagonalizable?

$$M = \begin{pmatrix} 2 & k & 1 \\ 0 & 2 & 0 \\ 0 & 0 & 5 \end{pmatrix}$$

**Solution.** The eigenvalues are $2$ (with $a = 2$) and $5$ (with $a = 1$). The theorem guarantees $g(5) = 1$, so only $\lambda = 2$ needs checking:

$$M - 2I = \begin{pmatrix} 0 & k & 1 \\ 0 & 0 & 0 \\ 0 & 0 & 3 \end{pmatrix}.$$

- If $k = 0$, the rank is $1$, so $g(2) = 2 = a(2)$ and $M$ is diagonalizable.
- If $k \ne 0$, the rank is $2$, so $g(2) = 1 < 2$ and $M$ is **not** diagonalizable.

**Strategy:** Check only repeated eigenvalues, row-reduce $A - \lambda I$, and count the free variables. That count is $g(\lambda)$.

---

## Diagonalizable Full Eigenspaces

An $n \times n$ matrix $A$ is **diagonalizable** if $A = PDP^{-1}$ for some invertible $P$ and diagonal $D$. The columns of $P$ are eigenvectors, so we need $n$ linearly independent ones.

For each eigenvalue $\lambda$:

- The **algebraic multiplicity** $a_\lambda$ is the number of times $\lambda$ occurs as a root of $\det(A - tI)$.
- The **geometric multiplicity** $g_\lambda = \dim \ker(A - \lambda I) = n - \operatorname{rank}(A - \lambda I)$ is the number of independent eigenvectors for $\lambda$.

An eigenspace is **full** when $g_\lambda = a_\lambda$.

**Theorem.** Suppose the characteristic polynomial of $A$ factors completely over the scalar field. Then $A$ is diagonalizable if and only if every eigenspace is full.

**Proof.** Eigenvectors from different eigenvalues are linearly independent, so combining bases of all eigenspaces gives a largest possible independent set of eigenvectors, of size $\sum g_\lambda$. Thus $A$ is diagonalizable exactly when $\sum g_\lambda = n$. We know that $1 \le g_\lambda \le a_\lambda$ and $\sum a_\lambda = n$. Therefore $\sum g_\lambda = n$ precisely when $g_\lambda = a_\lambda$ for every $\lambda$. $\blacksquare$

### Worked Example

$$A=\begin{pmatrix}4&1&-1\\2&5&-2\\1&1&2\end{pmatrix},\qquad \det(A-tI)=-(t-3)^2(t-5)$$

Only $\lambda=3$ needs testing, because a simple eigenvalue automatically has $g=a=1$. Every row of $A-3I$ is a multiple of $(1,1,-1)$, so its rank is $1$ and $g_3 = 3-1 = 2 = a_3$. The matrix is diagonalizable.

Solving $x+y-z=0$ gives eigenvectors $(1,-1,0)$ and $(1,0,1)$. For $\lambda=5$, an eigenvector is $(1,2,1)$. Hence

$$P=\begin{pmatrix}1&1&1\\-1&0&2\\0&1&1\end{pmatrix},\qquad D=\operatorname{diag}(3,3,5).$$

### Problem-Solving Application

**Problem.** For which $a,b,c$ is $B$ diagonalizable?

$$B=\begin{pmatrix}1&a&b\\0&1&c\\0&0&2\end{pmatrix}$$

**Solution.** Since $B$ is triangular, its eigenvalues are on the diagonal: $1$ (with $a_1=2$) and $2$ (with $a_2=1$). We only need $g_1=2$, which means $\operatorname{rank}(B-I)=1$:

$$B-I=\begin{pmatrix}0&a&b\\0&0&c\\0&0&1\end{pmatrix}$$

The third column is nonzero. The second column, $(a,0,0)^T$, is a multiple of the third only if $a=0$. So $B$ is diagonalizable **if and only if $a=0$**, for any $b$ and $c$.

**Strategy.** Find the eigenvalues, test only the repeated ones, and compare $n-\operatorname{rank}(A-\lambda I)$ with $a_\lambda$. A repeated eigenvalue does not by itself rule out diagonalization; a *deficient* eigenspace does.
```
