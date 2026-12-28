# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 4168 in / 2337 out
- **Latency:** 64863ms
- **Timestamp:** 2026-12-27 22:14:09

## Output

```output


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

## Multiplicity Bounds

Let $A$ be an $n \times n$ matrix with eigenvalue $\lambda$. The **algebraic multiplicity** $a(\lambda)$ is the number of times $\lambda$ occurs as a root of $p(t)=\det(A-tI)$. The **geometric multiplicity** $g(\lambda)=\dim\ker(A-\lambda I)$ is the number of linearly independent eigenvectors for $\lambda$.

**Theorem.** For every eigenvalue $\lambda$,

$$1 \le g(\lambda) \le a(\lambda) \le n.$$

Over $\mathbb{C}$, the algebraic multiplicities of the distinct eigenvalues sum to $n$, so there are at most $n$ distinct eigenvalues.

**Proof.** An eigenvalue has a nonzero eigenvector, so $g \ge 1$. Extend a basis of the eigenspace (with $g$ vectors) to a basis of $\mathbb{C}^n$. In this basis, $A$ is similar to

$$\begin{pmatrix} \lambda I_g & B \\ 0 & C \end{pmatrix},$$

so $p(t)=(\lambda-t)^g\det(C-tI)$. Hence $\lambda$ is a root at least $g$ times, giving $g\le a$. Finally, $p$ has degree $n$ and, by the Fundamental Theorem of Algebra, exactly $n$ complex roots counted with multiplicity. $\blacksquare$

### Worked Example

$$A=\begin{pmatrix}2&1&0\\0&2&0\\0&0&5\end{pmatrix}$$

Since $A$ is triangular, $p(t)=(2-t)^2(5-t)$, so $a(2)=2$ and $a(5)=1$. These sum to $3=n$.

The matrix $A-2I$ has rank $2$, so $g(2)=3-2=1$. For $\lambda=5$, the bounds $1\le g(5)\le a(5)=1$ force $g(5)=1$ with no computation.

There are only $1+1=2$ independent eigenvectors, so $A$ is **not diagonalizable**. Diagonalization requires $g(\lambda)=a(\lambda)$ for every eigenvalue.

### Problem-Solving Application

**Problem.** A $5\times5$ matrix $M$ has $p(t)=-(t-4)^3(t+1)^2$ and $\operatorname{rank}(M-4I)=3$. What can you conclude?

1. **Compute what is determined.** By rank–nullity, $g(4)=5-3=2$.
2. **Bound what is not.** Since $a(-1)=2$, we know $g(-1)\in\{1,2\}$.
3. **Count eigenvectors.** $M$ has either $3$ or $4$ independent eigenvectors.
4. **Decide.** Because $g(4)=2<3=a(4)$, $M$ is not diagonalizable, whatever the value of $g(-1)$.

**Sanity check.** A claim that $\operatorname{rank}(M-4I)=1$ would imply $g(4)=4>a(4)=3$, which is impossible. The bounds therefore tell you that $2\le\operatorname{rank}(M-4I)\le 4$ before you do any row reduction.

**Strategy:** find algebraic multiplicities first. Any eigenvalue with $a=1$ automatically has $g=1$, so only repeated roots need a rank calculation to test diagonalizability.
```
