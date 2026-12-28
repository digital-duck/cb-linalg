# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1018 in / 628 out
- **Latency:** 18666ms
- **Timestamp:** 2026-12-27 21:53:20

## Output

```output


---

## Transpose

The **transpose** of an $m \times n$ matrix $A$, written $A^T$, is the $n \times m$ matrix formed by swapping the rows and columns of $A$. Entry by entry,

$$(A^T)_{ij} = A_{ji}.$$

Row $i$ of $A$ becomes column $i$ of $A^T$. For a square matrix, this reflects the entries across the main diagonal. A matrix with $A^T = A$ is called **symmetric**.

The key properties, for matrices of compatible sizes and a scalar $c$, are:

$$(A^T)^T = A, \quad (A+B)^T = A^T + B^T, \quad (cA)^T = cA^T, \quad (AB)^T = B^T A^T.$$

The last rule **reverses the order**. To prove it, let $A$ be $m \times n$ and $B$ be $n \times p$. Then

$$\big((AB)^T\big)_{ij} = (AB)_{ji} = \sum_{k=1}^{n} A_{jk}B_{ki} = \sum_{k=1}^{n} (B^T)_{ik}(A^T)_{kj} = (B^T A^T)_{ij}. \qquad \blacksquare$$

### Worked example

Let

$$A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}, \quad \text{so} \quad A^T = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \end{bmatrix}.$$

Their product is

$$A^T A = \begin{bmatrix} 3 & 3 \\ 3 & 5 \end{bmatrix}.$$

The result is symmetric, and this is no accident: $(A^TA)^T = A^T(A^T)^T = A^TA$ for *every* matrix $A$.

### Problem-solving application: fitting a line

**Problem.** Find the line $y = c + mx$ that best fits the points $(0,1)$, $(1,3)$, and $(2,4)$.

**Set up.** Using the matrix $A$ above, we want $A\mathbf{x} \approx \mathbf{b}$, where $\mathbf{x} = (c, m)^T$ and $\mathbf{b} = (1,3,4)^T$. No exact solution exists because the points are not collinear.

**Key idea.** The least-squares solution makes the error $\mathbf{b} - A\mathbf{x}$ perpendicular to every column of $A$. The transpose expresses all of these dot-product conditions at once:

$$A^T(\mathbf{b} - A\mathbf{x}) = \mathbf{0} \quad \Longrightarrow \quad A^TA\,\mathbf{x} = A^T\mathbf{b}.$$

**Solve.** Since $A^T\mathbf{b} = (8, 11)^T$, we have

$$3c + 3m = 8, \qquad 3c + 5m = 11.$$

Subtracting the equations gives $m = \tfrac{3}{2}$, and then $c = \tfrac{7}{6}$. The best-fit line is

$$y = \tfrac{7}{6} + \tfrac{3}{2}x.$$

**Check.** The errors (observed minus predicted) are $-\tfrac16, \tfrac13, -\tfrac16$. They sum to zero and are also perpendicular to $(0,1,2)^T$, as required.

**Your turn.** Refit the line after changing the third point to $(2,5)$. Which parts of the calculation stay the same?

---

## Symmetric Matrix

A square matrix $A$ is **symmetric** if it equals its own transpose:

$$A^T = A, \qquad \text{equivalently} \qquad a_{ij} = a_{ji} \text{ for all } i, j.$$

Entries mirror each other across the main diagonal. An $n \times n$ symmetric matrix therefore has only $n(n+1)/2$ independent entries.

**Spectral theorem.** A real matrix is symmetric if and only if it can be written as $A = Q\Lambda Q^T$, where $Q$ is orthogonal ($Q^TQ = I$) and $\Lambda$ is a real diagonal matrix of eigenvalues. In other words, a real symmetric matrix has real eigenvalues and an orthonormal basis of eigenvectors.

One key step has a short proof. Suppose $A\mathbf{u} = \lambda\mathbf{u}$ and $A\mathbf{v} = \mu\mathbf{v}$ with $\lambda \neq \mu$. Then

$$\lambda(\mathbf{u}^T\mathbf{v}) = (A\mathbf{u})^T\mathbf{v} = \mathbf{u}^TA^T\mathbf{v} = \mathbf{u}^TA\mathbf{v} = \mu(\mathbf{u}^T\mathbf{v}).$$

Hence $(\lambda - \mu)\,\mathbf{u}^T\mathbf{v} = 0$, so $\mathbf{u}^T\mathbf{v} = 0$: the eigenvectors are perpendicular.

### Worked Example

Diagonalize $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$.

1. **Eigenvalues:** $\det(A - \lambda I) = (2-\lambda)^2 - 1 = 0$ gives $\lambda = 3, 1$.
2. **Eigenvectors:** $\lambda = 3$ gives $(1,1)^T$, and $\lambda = 1$ gives $(1,-1)^T$. Their dot product is $0$, as predicted.
3. **Normalize and assemble:**

$$Q = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}, \qquad \Lambda = \begin{pmatrix} 3 & 0 \\ 0 & 1 \end{pmatrix}.$$

### Problem-Solving Application

**Problem:** Find the maximum and minimum of $f(x,y) = 5x^2 + 4xy + 2y^2$ subject to $x^2 + y^2 = 1$.

**Strategy:** Write $f = \mathbf{x}^TA\mathbf{x}$, splitting the cross-term coefficient equally between the two off-diagonal entries:

$$A = \begin{pmatrix} 5 & 2 \\ 2 & 2 \end{pmatrix}.$$

Set $\mathbf{y} = Q^T\mathbf{x}$. Because $Q$ is orthogonal, $\|\mathbf{y}\| = \|\mathbf{x}\| = 1$, and

$$f = \mathbf{y}^T\Lambda\mathbf{y} = \lambda_1 y_1^2 + \lambda_2 y_2^2.$$

This is a weighted average of the eigenvalues, so it lies between the smallest and largest of them.

**Solve:** $\lambda^2 - 7\lambda + 6 = 0$ gives $\lambda = 6, 1$.

- The **maximum is $6$**, attained at $\pm(2,1)/\sqrt5$.
- The **minimum is $1$**, attained at $\pm(1,-2)/\sqrt5$.

**Takeaway:** For optimization on the unit sphere, or to test whether a quadratic form is always positive, build the symmetric matrix and examine its eigenvalues. All eigenvalues positive means $A$ is **positive definite**.
```
