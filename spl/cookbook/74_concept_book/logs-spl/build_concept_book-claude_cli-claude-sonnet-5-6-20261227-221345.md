# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1057 in / 628 out
- **Latency:** 23101ms
- **Timestamp:** 2026-12-27 22:13:45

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

## Similar Matrices Equal Eigenvalues

**Definition.** Square $n \times n$ matrices $A$ and $B$ are **similar** if $B = P^{-1}AP$ for some invertible matrix $P$. Similar matrices represent the same linear transformation in different bases.

**Theorem.** If $A$ and $B$ are similar, they have the same characteristic polynomial, and therefore the same eigenvalues with the same algebraic multiplicities.

**Proof.** Write $\lambda I = P^{-1}(\lambda I)P$. Then

$$\det(B - \lambda I) = \det\big(P^{-1}(A - \lambda I)P\big) = \det(P^{-1})\det(A-\lambda I)\det(P) = \det(A - \lambda I),$$

since $\det(P^{-1})\det(P) = 1$. $\blacksquare$

It follows that similar matrices also share their **trace** (sum of eigenvalues) and **determinant** (product of eigenvalues), counting multiplicity over $\mathbb{C}$.

**Worked example.** Let

$$A=\begin{pmatrix}4&1\\2&3\end{pmatrix},\quad P=\begin{pmatrix}1&1\\0&1\end{pmatrix},\quad B=P^{-1}AP=\begin{pmatrix}2&0\\2&5\end{pmatrix}.$$

Both have characteristic polynomial $\lambda^2 - 7\lambda + 10 = (\lambda-5)(\lambda-2)$, so both have eigenvalues $5$ and $2$.

Eigen*vectors* usually differ. If $A\mathbf{v} = \lambda\mathbf{v}$, then $B(P^{-1}\mathbf{v}) = \lambda(P^{-1}\mathbf{v})$. For $\lambda = 5$, the eigenvector $\mathbf{v}=(1,1)^T$ of $A$ becomes $P^{-1}\mathbf{v} = (0,1)^T$ for $B$.

**Problem-solving application.** Find $x$ and $y$ such that these matrices are similar:

$$C=\begin{pmatrix}1&2\\3&x\end{pmatrix},\qquad D=\begin{pmatrix}-1&0\\0&y\end{pmatrix}.$$

*Strategy:* Use invariants instead of searching for $P$.

- Equal traces: $1 + x = -1 + y$
- Equal determinants: $x - 6 = -y$

Solving gives $x = 2$ and $y = 4$. These conditions are necessary, so we check sufficiency: $C$ and $D$ both have the distinct eigenvalues $-1$ and $4$. Each is therefore diagonalizable to the same diagonal matrix, so they are similar.

**Warning: the converse is false.** Consider

$$I=\begin{pmatrix}1&0\\0&1\end{pmatrix},\qquad J=\begin{pmatrix}1&1\\0&1\end{pmatrix}.$$

Both have characteristic polynomial $(\lambda-1)^2$. However, $P^{-1}IP = I$ for every invertible $P$, so the only matrix similar to $I$ is $I$ itself. Hence $J$ is not similar to $I$.

**Working rule:** *different* eigenvalues prove that matrices are not similar, but *matching* eigenvalues alone do not prove that they are. When eigenvalues repeat, compare further invariants, such as $\operatorname{rank}(A-\lambda I)$. Here, $\operatorname{rank}(I-I)=0$, while $\operatorname{rank}(J-I)=1$.
```
