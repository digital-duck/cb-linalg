# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2046 in / 1219 out
- **Latency:** 36411ms
- **Timestamp:** 2026-12-27 21:48:20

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

## Complex Conjugate Vector

For a vector $\mathbf{v} \in \mathbb{C}^n$ with entries $v_k = a_k + b_k i$, the **complex conjugate vector** $\overline{\mathbf{v}}$ is formed by conjugating each entry individually:
$$\overline{\mathbf{v}} = \begin{pmatrix} \overline{v_1} \\ \overline{v_2} \\ \vdots \\ \overline{v_n} \end{pmatrix}, \qquad \overline{v_k} = a_k - b_k i.$$

This operation is entrywise, so it commutes with vector addition and distributes over scalar multiplication with a twist: $\overline{c\mathbf{v}} = \overline{c}\,\overline{\mathbf{v}}$ for any scalar $c \in \mathbb{C}$. The conjugate vector is the algebraic partner that makes the geometry of complex vector spaces work — without it, there is no way to define a length that is guaranteed to be a nonnegative real number.

**Worked example.** Let $\mathbf{v} = \begin{pmatrix} 2 + 3i \\ -1 - i \\ 4i \end{pmatrix}$. Conjugating each entry gives
$$\overline{\mathbf{v}} = \begin{pmatrix} 2 - 3i \\ -1 + i \\ -4i \end{pmatrix}.$$
Notice that real entries (there are none here) would be unchanged, since $\overline{a} = a$ when $b = 0$.

**Why it matters — the inner product.** In $\mathbb{C}^n$, the standard inner product is defined as $\langle \mathbf{u}, \mathbf{v} \rangle = \sum_{k=1}^n u_k \overline{v_k} = \mathbf{u}^T \overline{\mathbf{v}}$, not the naive dot product $\sum u_k v_k$. This conjugation is not a cosmetic choice: it is exactly what forces $\langle \mathbf{v}, \mathbf{v} \rangle = \sum_k v_k \overline{v_k} = \sum_k |v_k|^2 \geq 0$ to be real and nonnegative, so that a norm $\|\mathbf{v}\| = \sqrt{\langle \mathbf{v}, \mathbf{v} \rangle}$ exists. If you instead computed $\sum v_k^2$ without conjugating, the result could be negative or complex — e.g., $(2i)^2 = -4$ — and "length" would be meaningless.

**Problem-solving application.** Given $\mathbf{v} = \begin{pmatrix} 1+i \\ 2-i \end{pmatrix}$, find $\|\mathbf{v}\|$. Compute $\langle \mathbf{v}, \mathbf{v} \rangle = (1+i)\overline{(1+i)} + (2-i)\overline{(2-i)} = (1+i)(1-i) + (2-i)(2+i) = 2 + 5 = 7$, so $\|\mathbf{v}\| = \sqrt{7}$. This same conjugate-and-sum pattern is the computational core of checking orthogonality of complex eigenvectors and of verifying that a matrix is unitary ($A^*A = I$, where $A^* = \overline{A}^T$).

---

## Inner Product

An inner product is a rule that takes two vectors and returns a single scalar, generalizing the familiar dot product to complex vector spaces. For vectors $\mathbf{u} = (u_1, u_2, \ldots, u_n)$ and $\mathbf{v} = (v_1, v_2, \ldots, v_n)$ in $\mathbb{C}^n$, the standard inner product is

$$
\langle \mathbf{u}, \mathbf{v} \rangle = \sum_{i=1}^{n} \overline{u_i}\, v_i
$$

where $\overline{u_i}$ denotes the complex conjugate of $u_i$. Conjugating the first vector is essential, not a formality: it guarantees that $\langle \mathbf{u}, \mathbf{u} \rangle = \sum |u_i|^2$ is always a nonnegative real number, so that $\sqrt{\langle \mathbf{u}, \mathbf{u} \rangle}$ can serve as a genuine length (norm). Without conjugation, a complex vector could have "negative length," which makes no geometric sense. In real vector spaces, conjugation does nothing ($\overline{u_i} = u_i$), so the inner product reduces to the ordinary dot product.

**Worked example.** Let $\mathbf{u} = (1+i,\ 2)$ and $\mathbf{v} = (3,\ 1-i)$ in $\mathbb{C}^2$. Then

$$
\langle \mathbf{u}, \mathbf{v} \rangle = \overline{(1+i)}(3) + \overline{2}(1-i) = (1-i)(3) + 2(1-i) = (3-3i) + (2-2i) = 5 - 5i.
$$

Note the order matters: $\langle \mathbf{v}, \mathbf{u} \rangle = \overline{\langle \mathbf{u}, \mathbf{v} \rangle} = 5+5i$. This conjugate-symmetry property, $\langle \mathbf{v}, \mathbf{u} \rangle = \overline{\langle \mathbf{u}, \mathbf{v} \rangle}$, along with linearity in the second argument and positive-definiteness ($\langle \mathbf{u},\mathbf{u}\rangle \geq 0$, with equality only if $\mathbf{u} = \mathbf{0}$), defines what it means for any such rule to qualify as an inner product on a general vector space.

**Problem-solving application.** Inner products let us test orthogonality and compute projections, both essential in signal processing and quantum mechanics. To check whether $\mathbf{u} = (1, i)$ and $\mathbf{w} = (i, 1)$ are orthogonal, compute $\langle \mathbf{u}, \mathbf{w} \rangle = \overline{1}(i) + \overline{i}(1) = i + (-i)(1) = i - i = 0$. Since the inner product vanishes, the vectors are orthogonal. This same computation underlies the projection formula $\text{proj}_{\mathbf{w}} \mathbf{u} = \dfrac{\langle \mathbf{w}, \mathbf{u} \rangle}{\langle \mathbf{w}, \mathbf{w} \rangle}\, \mathbf{w}$, used to decompose signals into orthogonal components — for instance, extracting Fourier coefficients by projecting a function onto complex exponential basis vectors.

---

## Orthogonal Vectors

Two vectors $\mathbf{u}$ and $\mathbf{v}$ in $\mathbb{R}^n$ are **orthogonal** if their inner product vanishes:
$$\mathbf{u} \cdot \mathbf{v} = \sum_{i=1}^n u_i v_i = 0.$$

Geometrically, this generalizes the notion of perpendicularity. Recall that $\mathbf{u} \cdot \mathbf{v} = \|\mathbf{u}\|\|\mathbf{v}\|\cos\theta$, where $\theta$ is the angle between the vectors. Since $\|\mathbf{u}\|, \|\mathbf{v}\| > 0$ for nonzero vectors, the dot product is zero exactly when $\cos\theta = 0$, i.e., $\theta = 90°$. Orthogonality is what makes the dot product test purely algebraic: no need to compute an angle at all.

**Worked example.** Let $\mathbf{u} = (2, -1, 3)$ and $\mathbf{v} = (1, 5, 1)$. Their dot product is
$$\mathbf{u} \cdot \mathbf{v} = (2)(1) + (-1)(5) + (3)(1) = 2 - 5 + 3 = 0.$$
Since the dot product is zero, $\mathbf{u}$ and $\mathbf{v}$ are orthogonal — even though nothing about their coordinates looks "perpendicular" at a glance. This is the power of the algebraic definition: it applies uniformly in any dimension, where a visual check is impossible.

**Problem-solving application.** Orthogonality is the engine behind projections, least-squares fitting, and orthogonal bases (like the standard basis $\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n$, where every pair satisfies $\mathbf{e}_i \cdot \mathbf{e}_j = 0$ for $i \neq j$). A common task: given a vector $\mathbf{w}$, find a vector orthogonal to it. If $\mathbf{w} = (a, b)$ in $\mathbb{R}^2$, then $\mathbf{w}^\perp = (-b, a)$ always satisfies $\mathbf{w} \cdot \mathbf{w}^\perp = -ab + ba = 0$ — a construction used constantly in computer graphics (surface normals), physics (decomposing forces into perpendicular components), and statistics (orthogonal regression residuals). In higher dimensions, orthogonality is verified the same way: compute the dot product and check it equals zero, regardless of how large $n$ is.

```mermaid
graph LR
    A["Vector u"] -->|dot product = 0| B["Vector v"]
    A -.angle θ = 90°.-> B
```

*The dot product test for orthogonality: zero inner product corresponds to a 90° angle between vectors.*

---

## Norm

The **norm** (also called the Euclidean norm or 2-norm) of a vector $\mathbf{v} = (v_1, \dots, v_n) \in \mathbb{C}^n$ measures its length. It is the square root of the sum of the squared moduli of its entries:

$$\|\mathbf{v}\| = \sqrt{\sum_{k=1}^{n} |v_k|^2} = \sqrt{\mathbf{v}^\dagger \mathbf{v}}$$

Here $\mathbf{v}^\dagger$ is the conjugate transpose. The modulus matters: for $z = a+bi$, $|z|^2 = a^2+b^2$, which is never negative, whereas $z^2$ can be negative or non-real.

### Key properties

For all vectors $\mathbf{u}, \mathbf{v}$ and every scalar $c \in \mathbb{C}$:

1. **Positivity:** $\|\mathbf{v}\| \ge 0$, with equality only when $\mathbf{v} = \mathbf{0}$.
2. **Scaling:** $\|c\mathbf{v}\| = |c|\,\|\mathbf{v}\|$.
3. **Triangle inequality:** $\|\mathbf{u}+\mathbf{v}\| \le \|\mathbf{u}\| + \|\mathbf{v}\|$.

**Proof of property 3.** Expanding the square gives

$$\|\mathbf{u}+\mathbf{v}\|^2 = \|\mathbf{u}\|^2 + 2\,\mathrm{Re}(\mathbf{u}^\dagger\mathbf{v}) + \|\mathbf{v}\|^2.$$

The Cauchy–Schwarz inequality states that $|\mathbf{u}^\dagger\mathbf{v}| \le \|\mathbf{u}\|\,\|\mathbf{v}\|$. Since $\mathrm{Re}(z) \le |z|$, the right side is at most $(\|\mathbf{u}\|+\|\mathbf{v}\|)^2$. Taking square roots finishes the proof. $\qquad\blacksquare$

### Worked example

Find the norm of $\mathbf{v} = (1+2i,\; -2,\; 4i)$, then **normalize** it.

The squared moduli are $1^2+2^2 = 5$, $(-2)^2 = 4$, and $4^2 = 16$. Therefore

$$\|\mathbf{v}\| = \sqrt{5+4+16} = 5.$$

A **unit vector** has norm 1. By the scaling property, dividing any nonzero vector by its norm produces one:

$$\hat{\mathbf{v}} = \tfrac{1}{5}(1+2i,\; -2,\; 4i).$$

### Problem-solving application

**Problem.** Which multiple of $\mathbf{b} = (1,1)$ is closest to $\mathbf{a} = (3,1)$?

**Strategy.** The distance between two vectors is the norm of their difference, so we minimize $\|\mathbf{a} - t\mathbf{b}\|$ over real $t$. (For these real vectors, a non-real $t$ would only add to the distance.) Minimizing the *square* of the norm gives the same $t$ and avoids the square root:

$$f(t) = (3-t)^2 + (1-t)^2 = 2(t-2)^2 + 2.$$

The minimum occurs at $t = 2$, so the closest point is $(2,2)$, at distance $\sqrt{2}$.

**Check.** The error vector $\mathbf{a} - 2\mathbf{b} = (1,-1)$ satisfies $\mathbf{b}^\dagger(1,-1) = 0$: it is perpendicular to $\mathbf{b}$. This is the geometric idea behind projection and least-squares fitting.

**Try it.** Find every $c \in \mathbb{C}$ such that $(c,\; ic,\; c)$ is a unit vector. (Answer: all $c$ with $|c| = 1/\sqrt{3}$, a whole circle of solutions in the complex plane.)

---

## Orthogonal Set

A set of vectors $\{v_1, v_2, \dots, v_k\}$ in $\mathbb{R}^n$ is an **orthogonal set** if every pair of distinct vectors in the set is orthogonal — that is,

$$
v_i \cdot v_j = 0 \quad \text{whenever } i \neq j.
$$

No condition is placed on the vectors' lengths; they need not be unit vectors (a set that is orthogonal *and* consists of unit vectors is called **orthonormal**). Orthogonal sets matter because, provided none of the vectors is the zero vector, they are automatically **linearly independent** — a fact that follows directly from the definition. Suppose $c_1 v_1 + c_2 v_2 + \cdots + c_k v_k = 0$. Taking the dot product of both sides with $v_i$ eliminates every term except the $i$-th, since $v_i \cdot v_j = 0$ for $j \neq i$:

$$
c_i (v_i \cdot v_i) = 0.
$$

Since $v_i \neq 0$, $v_i \cdot v_i > 0$, forcing $c_i = 0$ for every $i$. Hence the only linear combination equal to zero is the trivial one, and the set is independent. A nonzero orthogonal set of $n$ vectors in $\mathbb{R}^n$ therefore automatically forms a basis, called an **orthogonal basis**.

**Worked example.** Consider $v_1 = (1, 1, 0)$, $v_2 = (1, -1, 1)$, $v_3 = (-1, 1, 2)$ in $\mathbb{R}^3$. Check pairwise dot products: $v_1 \cdot v_2 = 1 - 1 + 0 = 0$; $v_1 \cdot v_3 = -1 + 1 + 0 = 0$; $v_2 \cdot v_3 = -1 - 1 + 2 = 0$. All three vanish, so $\{v_1, v_2, v_3\}$ is an orthogonal set, and since none is zero, it is a basis for $\mathbb{R}^3$.

**Problem-solving application.** Orthogonal bases make coordinate computation dramatically easier than general bases. To write a vector $y$ as $y = c_1 v_1 + \cdots + c_k v_k$, an arbitrary basis requires solving a linear system. With an orthogonal basis, dot both sides with $v_i$ and use orthogonality to isolate

$$
c_i = \frac{y \cdot v_i}{v_i \cdot v_i}.
$$

For instance, to express $y = (2, 3, 4)$ in the basis above: $c_1 = \frac{(2)(1)+(3)(1)}{2} = 2.5$, $c_2 = \frac{2-3+4}{3} = 1$, $c_3 = \frac{-2+3+8}{6} = 1.5$ — no matrix inversion needed. This projection formula is the computational engine behind least-squares approximation and the Gram–Schmidt process.

---

## Orthonormal Set

**Definition.** Let $V$ be an inner product space with norm $\|v\| = \sqrt{\langle v, v\rangle}$. A set $\{e_1, \dots, e_k\} \subset V$ is **orthonormal** if

$$\langle e_i, e_j\rangle = \delta_{ij} = \begin{cases}1 & i=j\\ 0 & i\neq j\end{cases}$$

The case $i \neq j$ says the vectors are mutually orthogonal. The case $i=j$ says each has unit length. In $\mathbb{R}^n$, $\langle u, v\rangle = u\cdot v$.

**Key theorem.** If $v = \sum_{i=1}^k c_i e_i$, then $c_j = \langle v, e_j\rangle$ and $\|v\|^2 = \sum_i c_i^2$ (real case).

*Proof.* Take the inner product with $e_j$: $\langle v, e_j\rangle = \sum_i c_i \delta_{ij} = c_j$. Similarly, $\langle v, v\rangle = \sum_i\sum_j c_i c_j \delta_{ij} = \sum_i c_i^2$. $\qquad\blacksquare$

Setting $v = 0$ forces every $c_j = 0$, so orthonormal sets are automatically linearly independent. Thus $n$ orthonormal vectors in an $n$-dimensional space form a basis.

**Worked example.** Turn the orthogonal set $u_1 = (3,4)$, $u_2 = (-4,3)$ into an orthonormal set, then express $v = (10,5)$ in it.

1. Check orthogonality: $u_1\cdot u_2 = -12+12 = 0$.
2. Normalize, using $\|u_1\| = \|u_2\| = 5$: $e_1 = (\tfrac35, \tfrac45)$, $e_2 = (-\tfrac45, \tfrac35)$.
3. Find coordinates with dot products: $c_1 = v\cdot e_1 = 10$, $c_2 = v\cdot e_2 = -5$.

So $v = 10e_1 - 5e_2$. As a check, $10^2 + (-5)^2 = 125 = 10^2 + 5^2$. No system of equations was needed.

**Problem-solving application: closest point.** For a subspace $W$ with orthonormal basis $\{e_i\}$, the point of $W$ closest to $v$ is the projection

$$\hat v = \sum_i \langle v, e_i\rangle e_i.$$

*Problem:* Find the distance from $v = (1,2,3)$ to the plane spanned by $e_1 = \tfrac{1}{\sqrt2}(1,1,0)$ and $e_2 = (0,0,1)$.

*Solution:* These vectors are orthonormal. The coefficients are $\langle v,e_1\rangle = \tfrac{3}{\sqrt2}$ and $\langle v,e_2\rangle = 3$, so $\hat v = (1.5, 1.5, 3)$. The residual is $v - \hat v = (-0.5, 0.5, 0)$, which is orthogonal to both $e_1$ and $e_2$. The distance is $\|v-\hat v\| = \tfrac{1}{\sqrt2}$.

**Watch out:** the projection formula requires orthonormality. If the vectors are orthogonal but not unit length, divide each term by $\|u_i\|^2$. If they are not orthogonal, first apply the Gram–Schmidt process.
```
