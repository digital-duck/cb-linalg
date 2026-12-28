# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1025 in / 564 out
- **Latency:** 17386ms
- **Timestamp:** 2026-12-27 21:43:40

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

## Vector Equality

Two vectors $\mathbf{u}, \mathbf{v} \in \mathbb{R}^n$ are **equal**, written $\mathbf{u} = \mathbf{v}$, exactly when their corresponding entries are equal:

$$\mathbf{u} = \mathbf{v} \iff u_i = v_i \quad \text{for every } i = 1, 2, \dots, n.$$

Both vectors must have the same number of entries. Order also matters: $(1, 2) \neq (2, 1)$, and $(1, 2) \neq (1, 2, 0)$.

The practical power of this definition is that **one vector equation in $\mathbb{R}^n$ is equivalent to $n$ scalar equations holding simultaneously**. To prove two vectors are equal, you must check every entry. To prove they are unequal, one mismatch is enough.

### Worked Example

Find all values of $x$, $y$, and $z$ such that

$$\begin{bmatrix} 2x + y \\ x - y \\ z^2 \end{bmatrix} = \begin{bmatrix} 7 \\ 2 \\ 9 \end{bmatrix}.$$

Match corresponding entries:

$$2x + y = 7, \qquad x - y = 2, \qquad z^2 = 9.$$

Adding the first two equations gives $3x = 9$, so $x = 3$ and therefore $y = 1$. The third equation gives $z = \pm 3$. There are two solutions, $(x, y, z) = (3, 1, 3)$ and $(3, 1, -3)$. Each makes all three entries agree.

### Problem-Solving Application

A game character can repeat two moves, $\mathbf{p} = (2, 1)$ and $\mathbf{q} = (-1, 3)$. How many times $a$ and $b$ should each be used to travel from the origin to $(4, 9)$?

**Translate** the goal into a vector equation:

$$a\begin{bmatrix} 2 \\ 1 \end{bmatrix} + b\begin{bmatrix} -1 \\ 3 \end{bmatrix} = \begin{bmatrix} 4 \\ 9 \end{bmatrix}.$$

**Split** it by entries:

$$2a - b = 4, \qquad a + 3b = 9.$$

**Solve:** The first equation gives $b = 2a - 4$. Substituting into the second gives $7a - 12 = 9$, so $a = 3$ and $b = 2$.

**Verify:** $3(2, 1) + 2(-1, 3) = (4, 9)$. ✓

Now suppose each move also changes altitude: $\mathbf{p} = (2, 1, 1)$, $\mathbf{q} = (-1, 3, 1)$, and the target is $(4, 9, 6)$. The first two entries still force $a = 3$ and $b = 2$, but the third requires $a + b = 6$. Since $3 + 2 = 5$, **no solution exists**: the target cannot be reached with these moves.

**Strategy:** Convert the vector equation into scalar equations, solve them, and confirm that the solution satisfies *every* entry. This method underlies the study of linear systems and linear combinations.
```
