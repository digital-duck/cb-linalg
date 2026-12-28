# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 6980 in / 4146 out
- **Latency:** 99270ms
- **Timestamp:** 2026-12-27 23:13:26

## Output

```output


---

## Normal Matrix

**Definition.** A matrix $A \in \mathbb{C}^{n\times n}$ is **normal** if it commutes with its conjugate transpose $A^*$:

$$A^*A = AA^*.$$

Hermitian ($A^*=A$), skew-Hermitian ($A^*=-A$), and unitary ($A^*A=I$) matrices are all normal, but these do not exhaust the class.

**Spectral theorem.** $A$ is normal if and only if $A = UDU^*$ for some unitary $U$ and diagonal $D$. Equivalently, $\mathbb{C}^n$ has an orthonormal basis of eigenvectors of $A$.

*Proof.* If $A=UDU^*$, then $A^*A = U\overline{D}DU^* = UD\overline{D}U^* = AA^*$.

Conversely, let $A$ be normal and use induction on $n$; the case $n=1$ is immediate. Take a unit eigenvector $v$ with $Av=\lambda v$, and set $B=A-\lambda I$, which is also normal. Then

$$(B^*v)^*(B^*v)=v^*BB^*v=v^*B^*Bv=(Bv)^*(Bv)=0,$$

so $B^*v=0$, meaning $A^*v=\overline{\lambda}v$. Hence, if $w$ is orthogonal to $v$, both $Aw$ and $A^*w$ are also orthogonal to $v$:

$$v^*Aw=(A^*v)^*w=\lambda v^*w=0,\qquad v^*A^*w=(Av)^*w=\overline{\lambda}v^*w=0.$$

So $A$ remains normal when restricted to the vectors orthogonal to $v$. By induction, those vectors have an orthonormal eigenvector basis, and adding $v$ completes it. $\qquad\blacksquare$

**Worked example.** Let $A=\begin{pmatrix}1&-1\\1&1\end{pmatrix}$. Then

$$A^*A = AA^* = \begin{pmatrix}2&0\\0&2\end{pmatrix},$$

so $A$ is normal, although it is neither Hermitian, skew-Hermitian, nor unitary. Solving $\det(A-\lambda I)=(1-\lambda)^2+1=0$ gives $\lambda = 1\pm i$, with unit eigenvectors

$$u_1=\tfrac{1}{\sqrt2}\begin{pmatrix}1\\-i\end{pmatrix},\qquad u_2=\tfrac{1}{\sqrt2}\begin{pmatrix}1\\i\end{pmatrix}.$$

These are orthogonal: $u_1^*u_2 = \tfrac12(1 + i^2)=0$.

**Problem-solving application.** Compute $A^8$. Since $A=UDU^*$ and $U^*U=I$, we have $A^8=UD^8U^*$. Each eigenvalue satisfies $1\pm i=\sqrt2\,e^{\pm i\pi/4}$, so

$$(1\pm i)^8 = 16\,e^{\pm 2\pi i}=16.$$

Therefore $D^8=16I$, and $A^8 = 16\,UU^* = 16I$.

**Strategy.** When a problem involves high powers of a matrix, test for normality first. If $A$ is normal, you can work with its eigenvalues in an orthonormal basis.

This method can fail for non-normal matrices. The matrix $N=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ has only the eigenvalue $0$. If $N$ equaled $UDU^*$, then $D=0$ would force $N=0$, which is false.

**Check yourself.** For which complex $c$ is $\begin{pmatrix}0&1\\c&0\end{pmatrix}$ normal? Computing both products gives $\operatorname{diag}(|c|^2,1)$ and $\operatorname{diag}(1,|c|^2)$, so the answer is exactly $|c|=1$.

---

## Orthonormal Diagonalization

**Definition.** A matrix $A \in \mathbb{C}^{n\times n}$ is **unitarily (orthonormally) diagonalizable** if $A = UDU^*$, where $D$ is diagonal and $U^*U = I$. Recall that $U^*$ is the conjugate transpose. The columns of $U$ form an orthonormal basis of eigenvectors, and the entries of $D$ are the matching eigenvalues.

**Spectral Theorem.** $A$ is unitarily diagonalizable if and only if it commutes with its conjugate transpose: $A^*A = AA^*$.

**Proof.** ($\Rightarrow$) If $A = UDU^*$, then $A^*A = U\bar{D}DU^*$ and $AA^* = UD\bar{D}U^*$. Diagonal matrices commute, so these are equal.

($\Leftarrow$) Recall Schur's theorem: every square matrix can be written $A = UTU^*$ with $U^*U = I$ and $T$ upper triangular. The condition $A^*A = AA^*$ implies $T^*T = TT^*$. Comparing the $(1,1)$ entries gives

$$|t_{11}|^2 = \sum_{j=1}^{n} |t_{1j}|^2,$$

so $t_{12} = \dots = t_{1n} = 0$. Repeating this for rows $2, \dots, n$ shows that $T$ is diagonal. $\blacksquare$

The condition holds whenever $A^* = A$, $A^* = -A$, or $A^*A = I$. For *real* orthogonal diagonalization $A = QDQ^T$, the condition is that $A$ be symmetric.

**Worked example.** Diagonalize $A = \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$.

1. **Check the condition:** $A^TA = AA^T = 2I$.
2. **Find eigenvalues:** $(1-\lambda)^2 + 1 = 0$, so $\lambda = 1 \pm i$.
3. **Find eigenvectors:** $v_1 = (1, -i)^T$ and $v_2 = (1, i)^T$. Their inner product $v_1^*v_2 = 1 + i^2 = 0$, so they are orthogonal.
4. **Normalize:**

$$U = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ -i & i \end{pmatrix}, \qquad D = \begin{pmatrix} 1+i & 0 \\ 0 & 1-i \end{pmatrix}.$$

Although $A$ is not symmetric, it is unitarily diagonalizable over $\mathbb{C}$.

**Problem-solving application.** Compute $A^{8}$. Since $U^*U = I$, the inner factors cancel:

$$A^8 = UD^8U^*.$$

Because $1 \pm i = \sqrt2\, e^{\pm i\pi/4}$, we have $(1 \pm i)^8 = 16\,e^{\pm 2\pi i} = 16$. Therefore $D^8 = 16I$ and $A^8 = 16I$, with no repeated matrix multiplication.

**Strategy for problems:**

- Test $A^*A = AA^*$ first.
- If this test passes, eigenvectors for distinct eigenvalues are automatically orthogonal.
- Within a repeated eigenvalue's eigenspace, apply Gram–Schmidt.
- For powers and polynomials of $A$, apply the operation to the diagonal entries of $D$, then multiply by $U$ on the left and $U^*$ on the right.

---

## Orthonormal Basis Normal Matrix

**Definition.** A matrix $A \in \mathbb{C}^{n\times n}$ is *normal* if $A^*A = AA^*$, where $A^*$ is the conjugate transpose. For instance, any matrix satisfying $A^* = A$, $A^* = -A$, or $A^*A = I$ is normal.

**Theorem (Spectral Theorem).** $A$ is normal if and only if $\mathbb{C}^n$ has an orthonormal basis of eigenvectors of $A$. Equivalently, $A = U\Lambda U^*$, where $U$ has orthonormal columns and $\Lambda$ is diagonal.

**Proof.** Suppose $A$ is normal, and use induction on $n$ (the case $n=1$ is immediate). Take a unit eigenvector $v$ with $Av = \lambda v$, and let $B = A - \lambda I$. Since $B$ is also normal,

$$\|Bv\|^2 = v^*B^*Bv = v^*BB^*v = \|B^*v\|^2.$$

Thus $B^*v = 0$, so $A^*v = \bar\lambda v$. Now take any $w$ orthogonal to $v$:

$$v^*Aw = (A^*v)^*w = \lambda v^*w = 0, \qquad v^*A^*w = (Av)^*w = \bar\lambda v^*w = 0.$$

So $A$ and $A^*$ both keep the orthogonal complement of $v$ inside itself, and $A$ remains normal there. By induction, that complement has an orthonormal eigenbasis; adding $v$ completes it. Conversely, if $A = U\Lambda U^*$ as above, then $A^*A = U|\Lambda|^2U^* = AA^*$. $\blacksquare$

**Worked example.** Let $A = \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$. Then $A^*A = AA^* = 2I$, so $A$ is normal, although it is not symmetric.

1. Eigenvalues: $(1-\lambda)^2 + 1 = 0$ gives $\lambda = 1 \pm i$.
2. Eigenvectors: for $1+i$, $v_1 = (1, -i)^T$; for $1-i$, $v_2 = (1, i)^T$.
3. Orthogonality: $v_1^*v_2 = 1 + (i)(i) = 0$.
4. Normalize: $u_k = v_k/\sqrt{2}$.

**Problem-solving application.** Compute $A^8x$ for $x = (1, 0)^T$. In an orthonormal eigenbasis, coordinates are just inner products, so no linear system is needed:

$$x = \sum_k (u_k^*x)\,u_k, \qquad A^8x = \sum_k \lambda_k^8 (u_k^*x)\,u_k.$$

Here $u_1^*x = u_2^*x = 1/\sqrt{2}$, and $(1 \pm i)^8 = 16$. Therefore $A^8x = 16x = (16, 0)^T$.

**Strategy.** First test whether $A^*A = AA^*$. If it holds, find an orthonormal basis within each eigenspace (using Gram–Schmidt if an eigenvalue repeats). Eigenvectors from different eigenspaces are automatically orthogonal. If the test fails, no orthonormal eigenbasis exists. For example, $\begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$ is diagonalizable, but its eigenvectors $(1,0)^T$ and $(1,1)^T$ are not orthogonal.

---

## Payoff

Everything in this book leads to one question: when can a matrix be understood one direction at a time? The answer is the spectral theorem.

**Theorem.** For $A\in\mathbb{C}^{n\times n}$, there is an orthonormal basis of eigenvectors of $A$ if and only if $A$ is **normal**: $A^*A=AA^*$.

Equivalently, $A=U\Lambda U^*$ with $U$ unitary and $\Lambda$ diagonal.

**Proof.** If $A=U\Lambda U^*$, then $A$ is normal because diagonal matrices commute. Conversely, Schur's theorem gives $A=UTU^*$ with $T$ upper triangular, and $T$ inherits normality. Comparing the $(1,1)$ entries of $T^*T=TT^*$ gives
$$|t_{11}|^2=\sum_{j=1}^n |t_{1j}|^2,$$
so the rest of the first row vanishes. Repeating this row by row shows that $T$ is diagonal. $\qquad\blacksquare$

This is the natural endpoint because the equivalence runs both ways. A simple algebraic test tells you exactly when you can have coordinates that both decouple the action of $A$ and preserve lengths and angles.

### Worked example

Let $A=\begin{pmatrix}1&1\\-1&1\end{pmatrix}$. It is not symmetric, but $A^TA=AA^T=2I$, so it is normal. Its eigenpairs are
$$\lambda_{1,2}=1\pm i,\qquad q_{1,2}=\tfrac{1}{\sqrt2}\begin{pmatrix}1\\ \pm i\end{pmatrix},\qquad q_1^*q_2=0.$$

To compute $A^8$, raise only the eigenvalues to the eighth power. Since $(1\pm i)^8=16$,
$$A^8=U(16I)U^*=16I.$$

### Where it leads

The same three moves solve many problems: project onto the eigenvectors ($c=U^*x$), scale each coordinate by $f(\lambda_k)$, then reassemble with $U$.

- **Quantum mechanics:** Observables are Hermitian and time evolution is unitary, both normal. The squared coefficients $|c_k|^2$ give measurement probabilities.
- **Signal processing:** Circulant matrices, which describe periodic filtering, are normal. The discrete Fourier basis diagonalizes all of them, turning convolution into multiplication.
- **Data analysis:** A covariance matrix is real symmetric. Its orthonormal eigenvectors are the principal components, and its eigenvalues measure the variance along each.
- **Vibrations and networks:** Symmetric stiffness matrices yield independent vibration modes (for equal masses). Undirected graph Laplacians yield "graph frequencies" used in clustering.

Watch the hypothesis. $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ is not normal, and it does not even have two independent eigenvectors.

### Your turn

Try exploring the Fourier connection. Take the $4\times4$ cyclic shift matrix $S$, show that it is normal, and find its orthonormal eigenvectors. Then use them to solve $(2I-S-S^{-1})x=b$ for $b=(1,0,-1,0)^T$. You will have built a small Fourier-based solver. Which values of $b$ would leave the system with no solution, and what does the zero eigenvalue tell you?
```
