# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1019 in / 635 out
- **Latency:** 21087ms
- **Timestamp:** 2026-12-27 21:53:39

## Output

```output


---

## Complex Conjugate Matrix

**Definition.** Let $A = [a_{jk}]$ be an $m \times n$ matrix with complex entries. Its **complex conjugate matrix** $\overline{A}$ is the $m \times n$ matrix obtained by conjugating every entry:

$$(\overline{A})_{jk} = \overline{a_{jk}}, \qquad \overline{x+iy} = x - iy \quad (x, y \in \mathbb{R}).$$

The shape is unchanged and no entries move. This distinguishes conjugation from transposition, which swaps rows and columns.

**Key properties.** Scalar conjugation respects sums and products, so for compatible matrices and a scalar $c$:

$$\overline{A+B} = \overline{A}+\overline{B}, \quad \overline{cA} = \overline{c}\,\overline{A}, \quad \overline{AB} = \overline{A}\,\overline{B}, \quad \overline{\overline{A}} = A.$$

The product rule follows entrywise:

$$\overline{(AB)_{jk}} = \overline{\sum_r a_{jr}b_{rk}} = \sum_r \overline{a_{jr}}\,\overline{b_{rk}} = (\overline{A}\,\overline{B})_{jk}.$$

Unlike the transpose, conjugation does **not** reverse the order of a product. Also, $A$ is real exactly when $\overline{A} = A$.

**Worked example.** Let

$$A = \begin{bmatrix} 2+i & -3i \\ 4 & 1-2i \end{bmatrix}, \qquad \text{so} \qquad \overline{A} = \begin{bmatrix} 2-i & 3i \\ 4 & 1+2i \end{bmatrix}.$$

Now compare determinants:

$$\det A = (2+i)(1-2i) - (-3i)(4) = (4-3i) + 12i = 4+9i.$$

$$\det \overline{A} = (2-i)(1+2i) - (3i)(4) = (4+3i) - 12i = 4-9i.$$

Thus $\det\overline{A} = \overline{\det A}$. This holds for every square matrix, because a determinant is built only from sums and products of entries.

**Problem-solving application.**

*Problem.* The real matrix $M = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ has eigenvalue $i$ with eigenvector $\mathbf{v} = \begin{bmatrix} 1 \\ -i \end{bmatrix}$. Find its other eigenvalue and a corresponding eigenvector without solving the characteristic equation.

*Solution.* Start from $M\mathbf{v} = i\mathbf{v}$ and conjugate both sides:

$$\overline{M}\,\overline{\mathbf{v}} = \overline{i}\,\overline{\mathbf{v}}.$$

Since $M$ is real, $\overline{M} = M$, so $M\overline{\mathbf{v}} = -i\,\overline{\mathbf{v}}$. The other eigenvalue and its eigenvector are therefore

$$\lambda = -i, \qquad \overline{\mathbf{v}} = \begin{bmatrix} 1 \\ i \end{bmatrix}.$$

*Check:* $M\overline{\mathbf{v}} = \begin{bmatrix} -i \\ 1 \end{bmatrix} = -i\begin{bmatrix} 1 \\ i \end{bmatrix}$, as required.

**Takeaway.** Non-real eigenvalues of a real matrix always occur in conjugate pairs, with conjugate eigenvectors. The argument fails if the matrix has non-real entries, since then $\overline{M} \neq M$. When solving problems, check that the matrix is real before using this shortcut.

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

## Adjoint

**Definition.** The **adjoint** (or conjugate transpose) of an $m \times n$ complex matrix $A$ is the $n \times m$ matrix $A^*$ obtained by transposing $A$ and conjugating every entry:

$$(A^*)_{ij} = \overline{A_{ji}}$$

For a real matrix, $A^* = A^T$. This is different from the *adjugate* (sometimes called the "classical adjoint"), which is built from cofactors.

**Why it matters.** Use the inner product $\langle u, v\rangle = v^*u = \sum_k u_k\overline{v_k}$. The adjoint is what lets you move a matrix from one side of an inner product to the other.

**Theorem.** For all $x \in \mathbb{C}^n$ and $y \in \mathbb{C}^m$, $\langle Ax, y\rangle = \langle x, A^*y\rangle$.

**Proof.** Since $(AB)^* = B^*A^*$ and $(A^*)^* = A$,

$$\langle x, A^*y\rangle = (A^*y)^*x = y^*Ax = \langle Ax, y\rangle. \qquad \blacksquare$$

**Worked example.** Let

$$A = \begin{pmatrix} 1+i & 2 \\ 3i & 4-i \end{pmatrix}, \quad\text{so}\quad A^* = \begin{pmatrix} 1-i & -3i \\ 2 & 4+i \end{pmatrix}.$$

Test the theorem with $x = (1,0)^T$ and $y = (0,1)^T$. First, $Ax = (1+i,\ 3i)^T$, so $\langle Ax, y\rangle = 3i$. Next, $A^*y = (-3i,\ 4+i)^T$, so $\langle x, A^*y\rangle = \overline{-3i} = 3i$. The two sides agree.

**Problem-solving application: least squares.** Find the complex number $z$ that minimizes $\|Az - b\|$, where

$$A = \begin{pmatrix}1\\ i\end{pmatrix}, \qquad b = \begin{pmatrix}2\\ 0\end{pmatrix}.$$

*Strategy.* At the best $z$, the residual $r = b - Az$ must be orthogonal to every vector $Aw$ that $A$ can produce. By the theorem, $\langle Aw, r\rangle = \langle w, A^*r\rangle$, which vanishes for every $w$ exactly when $A^*r = 0$. This gives the **normal equations**:

$$A^*Az = A^*b$$

*Solve.* Here $A^* = (1,\ -i)$, so $A^*A = 1 + (-i)(i) = 2$ and $A^*b = 2$. Therefore $z = 1$.

*Check.* The residual is $r = (1,\ -i)^T$, and $A^*r = 1 + (-i)(-i) = 0$, as required. The minimum error is $\|r\| = \sqrt{2}$.

Using $A^T$ instead would give $A^TA = 1 + i^2 = 0$ and $A^Tb = 2$, producing the impossible equation $0 = 2$. For complex problems, the conjugation is essential.

**Try it.** A matrix is *Hermitian* if $A^* = A$. Use the theorem to show that every eigenvalue $\lambda$ of a Hermitian matrix is real. *Hint:* evaluate $\langle Av, v\rangle$ two ways for an eigenvector $v$.

---

## Hermitian Matrix

**Definition.** A square complex matrix $A$ is **Hermitian** if it equals its adjoint (conjugate transpose):

$$A = A^\dagger, \quad \text{that is,} \quad a_{ij} = \overline{a_{ji}}.$$

The diagonal entries must therefore be real, and entries mirrored across the diagonal must be complex conjugates. A real Hermitian matrix is simply a symmetric matrix.

**Theorem.** A Hermitian matrix has real eigenvalues, and eigenvectors belonging to distinct eigenvalues are orthogonal.

*Proof.* Let $Av = \lambda v$ with $v \neq 0$. Then $v^\dagger A v = \lambda\, v^\dagger v$. Taking the adjoint of the left side gives $v^\dagger A^\dagger v = v^\dagger A v$, so this number is real. Since $v^\dagger v > 0$, $\lambda$ is real. Now let $Aw = \mu w$ with $\mu \neq \lambda$. Evaluating $w^\dagger A v$ in two ways gives $\lambda\, w^\dagger v = \mu\, w^\dagger v$, so $w^\dagger v = 0$. $\qquad \blacksquare$

More generally, the **spectral theorem** states that every Hermitian matrix can be written as $A = U\Lambda U^\dagger$, where $U$ is unitary and $\Lambda$ is real and diagonal.

**Worked example.** Diagonalize

$$A = \begin{pmatrix} 2 & 1-i \\ 1+i & 3 \end{pmatrix}.$$

The characteristic equation is

$$(2-\lambda)(3-\lambda) - (1-i)(1+i) = \lambda^2 - 5\lambda + 4 = 0,$$

so $\lambda_1 = 1$ and $\lambda_2 = 4$, both real. Solving $(A - \lambda I)v = 0$ gives

$$v_1 = \begin{pmatrix} 1-i \\ -1 \end{pmatrix}, \qquad v_2 = \begin{pmatrix} 1-i \\ 2 \end{pmatrix}.$$

Check orthogonality, remembering to conjugate the first vector:

$$v_1^\dagger v_2 = (1+i)(1-i) + (-1)(2) = 0.$$

**Problem-solving application.** In quantum mechanics, measurable quantities are represented by Hermitian matrices, and the eigenvalues are the possible measurement results. Suppose $A$ is measured on the state $\psi = (1, 0)^T$. What are the outcome probabilities?

*Strategy:* project $\psi$ onto each normalized eigenvector:

$$P(\lambda_k) = \frac{|v_k^\dagger \psi|^2}{v_k^\dagger v_k}.$$

This gives $P(1) = 2/3$ and $P(4) = |1+i|^2/6 = 1/3$. The probabilities sum to 1 because the eigenvectors form an orthogonal basis.

*Verify:* the expected value from the probabilities is $1\cdot\frac{2}{3} + 4\cdot\frac{1}{3} = 2$. Computing it directly, $\psi^\dagger A \psi = a_{11} = 2$. The results agree.

**Problem-solving habit:** before computing, check whether a matrix is Hermitian. If it is, any complex eigenvalue signals an arithmetic error. The trace and determinant provide further checks: here $1+4 = 5$ and $1 \cdot 4 = 4$.
```
