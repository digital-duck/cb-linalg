# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1029 in / 621 out
- **Latency:** 17790ms
- **Timestamp:** 2026-12-27 21:43:22

## Output

```output


---

## Column Vector

A column vector is an ordered list of $n$ complex numbers arranged vertically:
$$
\mathbf{v} = \begin{pmatrix} v_1 \\ v_2 \\ \vdots \\ v_n \end{pmatrix}, \qquad v_i \in \mathbb{C}.
$$
The vertical arrangement is not cosmetic — it fixes how the vector interacts with matrices under multiplication and how it pairs with its dual, the row vector. Column vectors live in the complex vector space $\mathbb{C}^n$, where addition and scalar multiplication proceed entrywise: $(\mathbf{u}+\mathbf{v})_i = u_i + v_i$ and $(\alpha\mathbf{v})_i = \alpha v_i$ for $\alpha \in \mathbb{C}$.

**Worked example.** Consider the two-component column vector
$$
\mathbf{\psi} = \begin{pmatrix} \frac{1}{\sqrt{2}} \\[4pt] \frac{i}{\sqrt{2}} \end{pmatrix}.
$$
To find its norm, take the conjugate transpose $\mathbf{\psi}^\dagger$ (a row vector with each entry complex-conjugated) and compute
$$
\|\mathbf{\psi}\|^2 = \mathbf{\psi}^\dagger \mathbf{\psi} = \frac{1}{\sqrt{2}}\cdot\frac{1}{\sqrt{2}} + \left(\frac{-i}{\sqrt{2}}\right)\cdot\frac{i}{\sqrt{2}} = \frac{1}{2} + \frac{1}{2} = 1.
$$
Because the squared magnitudes sum to $1$, this vector is normalized — a property essential when $\mathbf{\psi}$ represents a quantum state, where $|v_i|^2$ gives the probability of measuring outcome $i$.

**Problem-solving application.** Given
$$
\mathbf{a} = \begin{pmatrix} 3+i \\ 2-i \end{pmatrix}, \qquad \mathbf{b} = \begin{pmatrix} 1 \\ -i \end{pmatrix},
$$
find $\mathbf{a} + 2\mathbf{b}$ and the inner product $\langle \mathbf{b}, \mathbf{a}\rangle = \mathbf{b}^\dagger\mathbf{a}$. First, $2\mathbf{b} = \begin{pmatrix} 2 \\ -2i \end{pmatrix}$, so $\mathbf{a}+2\mathbf{b} = \begin{pmatrix} 5+i \\ 2-3i \end{pmatrix}$. Second, $\mathbf{b}^\dagger = (1,\ i)$, so
$$
\langle \mathbf{b}, \mathbf{a}\rangle = 1\cdot(3+i) + i\cdot(2-i) = 3+i+2i+1 = 4+3i.
$$
Notice the inner product is generally complex and not symmetric: $\langle \mathbf{a}, \mathbf{b}\rangle = \overline{\langle \mathbf{b}, \mathbf{a}\rangle}$. This conjugate-linearity is what forces the "column vector paired with conjugated row vector" convention, and it is the operation that underlies computing probabilities, projections, and expectation values throughout linear algebra and quantum mechanics.

---

## Complex Number

A complex number is an expression of the form $a + bi$, where $a$ and $b$ are real numbers and $i$ is the imaginary unit, defined by the property $i^2 = -1$. Here $a$ is called the real part and $b$ the imaginary part. Complex numbers form a field — closed under addition, subtraction, multiplication, and division (except by zero) — which is exactly what qualifies them, alongside $\mathbb{R}$, to serve as the scalar field underlying a vector space: any vector space defined "over $\mathbb{C}$" simply means its scalars are drawn from this set, and all vector space axioms (distributivity, associativity, existence of inverses) hold with complex scalars just as they do with real ones.

Arithmetic follows directly from treating $i$ as a symbol satisfying $i^2 = -1$. Addition combines real and imaginary parts separately: $(3 + 2i) + (1 - 5i) = 4 - 3i$. Multiplication uses distribution: $(2 + i)(1 - 3i) = 2 - 6i + i - 3i^2 = 2 - 5i + 3 = 5 - 5i$. Division requires the complex conjugate $\bar{a+bi} = a - bi$, used to clear the imaginary part from the denominator: for example, $\dfrac{1}{2+i} = \dfrac{2-i}{(2+i)(2-i)} = \dfrac{2-i}{5}$.

Consider a vector space over $\mathbb{C}$, such as $\mathbb{C}^2$, whose elements are pairs of complex numbers, e.g. $(3+i,\ 2-4i)$. Scalar multiplication now uses a complex scalar: multiplying $(3+i, 2-4i)$ by the scalar $i$ gives $(i(3+i),\ i(2-4i)) = (3i + i^2,\ 2i - 4i^2) = (-1+3i,\ 4+2i)$. Notice that multiplying by $i$ does not just scale a vector — over $\mathbb{R}^2$ this operation would have no analogue, since $i \notin \mathbb{R}$. This is the essential reason complex scalars matter in applications like quantum mechanics and signal processing: multiplying by $i$ acts as a "quarter-turn" in the complex plane (since $i = 1 \cdot e^{i\pi/2}$), giving vector spaces over $\mathbb{C}$ a built-in rotational structure unavailable over $\mathbb{R}$.

When solving problems in a complex vector space, always verify that scalar operations respect field closure — check that the result of any combination $\alpha v$ or $\alpha v + \beta w$ with $\alpha, \beta \in \mathbb{C}$ stays a valid complex-coordinate vector, and simplify $i^2 = -1$ immediately wherever it appears to avoid arithmetic errors.

---

## Vector Space Cm

**Definition.** $\mathbb{C}^m$ is the set of all column vectors with $m$ complex entries:

$$\mathbb{C}^m=\left\{ \mathbf{v}=\begin{bmatrix}v_1\\ \vdots\\ v_m\end{bmatrix} : v_k\in\mathbb{C}\right\}$$

It carries two operations, performed entry by entry: addition, $(\mathbf{u}+\mathbf{v})_k=u_k+v_k$, and scalar multiplication, $(\alpha\mathbf{v})_k=\alpha v_k$ with $\alpha\in\mathbb{C}$.

With these, $\mathbb{C}^m$ is a **vector space over $\mathbb{C}$**. It is closed under both operations; addition is commutative and associative, with a zero vector and additive inverses; and scalar multiplication satisfies $1\mathbf{v}=\mathbf{v}$, $\alpha(\beta\mathbf{v})=(\alpha\beta)\mathbf{v}$, and both distributive laws. Each axiom follows from the same property of complex numbers, applied to each entry.

The standard basis $\mathbf{e}_1,\dots,\mathbf{e}_m$ (a $1$ in one position, $0$ elsewhere) gives $\mathbf{v}=\sum_k v_k\mathbf{e}_k$ uniquely, so $\dim_{\mathbb{C}}\mathbb{C}^m=m$. The choice of scalars matters: if only real scalars are allowed, the dimension becomes $2m$.

**Worked example.** Let $\mathbf{u}=\begin{bmatrix}1\\ i\end{bmatrix}$ and $\mathbf{v}=\begin{bmatrix}i\\ 1\end{bmatrix}$. Compute $(1+i)\mathbf{u}-\mathbf{v}$:

$$(1+i)\begin{bmatrix}1\\ i\end{bmatrix}-\begin{bmatrix}i\\ 1\end{bmatrix}=\begin{bmatrix}1+i\\ -1+i\end{bmatrix}-\begin{bmatrix}i\\ 1\end{bmatrix}=\begin{bmatrix}1\\ -2+i\end{bmatrix}$$

**Problem-solving application.** Do $\mathbf{u}$ and $\mathbf{v}$ form a basis of $\mathbb{C}^2$? If so, express $\mathbf{w}=\begin{bmatrix}2\\ 0\end{bmatrix}$ in that basis.

*Step 1: Set up the equation* $a\mathbf{u}+b\mathbf{v}=\mathbf{w}$:

$$a+ib=2,\qquad ia+b=0$$

*Step 2: Solve.* The second equation gives $b=-ia$. Substituting, $a+i(-ia)=2a=2$, so $a=1$ and $b=-i$.

*Step 3: Check independence.* Setting $\mathbf{w}=\mathbf{0}$ gives $2a=0$, forcing $a=b=0$. Two independent vectors in a 2-dimensional space form a basis.

*Step 4: Verify.* $\mathbf{u}-i\mathbf{v}=\begin{bmatrix}1-i^2\\ i-i\end{bmatrix}=\begin{bmatrix}2\\ 0\end{bmatrix}$ ✓

**A trap to avoid.** The set $S=\{\mathbf{v}\in\mathbb{C}^2 : v_2=\overline{v_1}\}$ contains $\mathbf{0}$ and is closed under addition. However, $(1,1)^T\in S$ while $i(1,1)^T=(i,i)^T\notin S$, because $\overline{i}=-i$. So $S$ is *not* a subspace of $\mathbb{C}^2$ over $\mathbb{C}$, although it is a real vector space. When testing for a subspace, always try a non-real scalar.
```
