# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1043 in / 618 out
- **Latency:** 20619ms
- **Timestamp:** 2026-12-27 22:12:16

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

## Hermitian Matrix Eigenproperties

A square complex matrix $A$ is **Hermitian** if $A = A^\dagger$, where $A^\dagger$ is the conjugate transpose. Using the inner product $\langle x, y\rangle = x^\dagger y$, this means $\langle x, Ay\rangle = \langle Ax, y\rangle$. Real symmetric matrices are a special case.

**Theorem.** If $A$ is Hermitian, then (1) every eigenvalue is real, and (2) eigenvectors belonging to distinct eigenvalues are orthogonal.

**Proof.** (1) Let $Av=\lambda v$ with $v\neq 0$. Then $v^\dagger A v = \lambda\, v^\dagger v$. Conjugate-transposing the left side gives $v^\dagger A^\dagger v = v^\dagger A v$, so it is real. Since $v^\dagger v>0$ is also real, $\lambda$ is real.

(2) Let $Au=\mu u$ and $Av=\lambda v$ with $\mu\neq\lambda$. Then $u^\dagger A v = \lambda\, u^\dagger v$. But also $u^\dagger A v = (Au)^\dagger v = \mu\, u^\dagger v$, using the fact that $\mu$ is real. Subtracting gives $(\lambda-\mu)\,u^\dagger v=0$, so $u^\dagger v=0$. $\qquad\blacksquare$

### Worked Example

Let
$$A=\begin{pmatrix}2 & 1-i\\ 1+i & 3\end{pmatrix}.$$

The characteristic equation is $\lambda^2-5\lambda+4=0$, so $\lambda_1=1$ and $\lambda_2=4$. Both are real, despite the complex entries. Solving $(A-\lambda I)v=0$ gives

$$v_1=\begin{pmatrix}1-i\\-1\end{pmatrix},\qquad v_2=\begin{pmatrix}1\\1+i\end{pmatrix}.$$

Check orthogonality, remembering to conjugate the first vector:
$$v_1^\dagger v_2=(1+i)(1)+(-1)(1+i)=0.$$

### Problem-Solving Application

**Problem.** A quantum observable is represented by $A$, and the system is in state $\psi=(1,0)^T$. Find the probability of each measurement outcome.

**Strategy.** The possible outcomes are the eigenvalues. Because the eigenvectors are orthogonal, we can normalize them and find each coefficient of $\psi$ by projection, with no simultaneous equations to solve.

Both eigenvectors have length $\sqrt{3}$, so set $e_k=v_k/\sqrt3$. Then $\psi=c_1e_1+c_2e_2$, where $c_k=e_k^\dagger\psi$:

$$c_1=\frac{1+i}{\sqrt3},\qquad c_2=\frac{1}{\sqrt3}.$$

The probabilities are $P(1)=|c_1|^2=\tfrac23$ and $P(4)=|c_2|^2=\tfrac13$. They sum to 1, as they must.

**Check.** The expected value is $\tfrac23(1)+\tfrac13(4)=2$, matching $\psi^\dagger A\psi=A_{11}=2$.

**Takeaway.** Even when eigenvalues repeat, the *spectral theorem* guarantees that a Hermitian matrix has an orthonormal eigenbasis. Within a repeated eigenspace, however, you must choose orthogonal vectors (for example, by Gram–Schmidt).
```
