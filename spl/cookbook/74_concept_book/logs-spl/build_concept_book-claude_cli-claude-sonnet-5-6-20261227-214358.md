# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1033 in / 626 out
- **Latency:** 22241ms
- **Timestamp:** 2026-12-27 21:43:58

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

## Scalar Multiplication

Scalar multiplication takes a vector $\mathbf{v} = (v_1, v_2, \ldots, v_n)$ and a scalar $c \in \mathbb{R}$, producing a new vector $c\mathbf{v} = (cv_1, cv_2, \ldots, cv_n)$ — every entry scaled by the same factor. Geometrically, this stretches or shrinks the vector's length by $|c|$; if $c < 0$, the vector also reverses direction. If $c = 0$, the result is the zero vector regardless of the original.

**Worked example.** Let $\mathbf{v} = (3, -2, 1)$. Then:
$$2\mathbf{v} = (6, -4, 2), \qquad -1\mathbf{v} = (-3, 2, -1), \qquad 0.5\mathbf{v} = (1.5, -1, 0.5)$$
Notice that $2\mathbf{v}$ points the same direction as $\mathbf{v}$ but is twice as long, while $-\mathbf{v}$ points exactly opposite, same length. This is the defining geometric signature of scalar multiplication: it never rotates a vector off its original line, only rescales and possibly flips it.

**Why this matters — formal structure.** Scalar multiplication is one of the two operations (along with vector addition) that make $\mathbb{R}^n$ a *vector space*. It must satisfy specific axioms for every scalars $a, b$ and vectors $\mathbf{u}, \mathbf{v}$:
$$a(\mathbf{u} + \mathbf{v}) = a\mathbf{u} + a\mathbf{v}, \qquad (a+b)\mathbf{v} = a\mathbf{v} + b\mathbf{v}, \qquad a(b\mathbf{v}) = (ab)\mathbf{v}, \qquad 1\mathbf{v} = \mathbf{v}$$
These axioms are not arbitrary bookkeeping — they guarantee that *linear combinations* $c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \cdots$ behave predictably, which underlies span, linear independence, and every later concept built from combining vectors.

**Problem-solving application.** Given $\mathbf{v} = (4, 6)$, find the unit vector in the same direction. Compute $\|\mathbf{v}\| = \sqrt{4^2+6^2} = \sqrt{52}$, then scale: $\hat{\mathbf{v}} = \frac{1}{\sqrt{52}}(4,6) \approx (0.555, 0.832)$. This "normalize by scalar multiplication with $c = 1/\|\mathbf{v}\|$" technique is used constantly — in computer graphics to get surface normals, in physics to isolate direction from magnitude, and in machine learning to normalize feature vectors before computing cosine similarity.

```mermaid
graph LR
    A["v = (3, -2, 1)"] -->|"c = 2"| B["2v = (6, -4, 2)<br/>same direction, longer"]
    A -->|"c = -1"| C["-v = (-3, 2, -1)<br/>opposite direction"]
    A -->|"c = 0.5"| D["0.5v = (1.5, -1, 0.5)<br/>same direction, shorter"]
```
*Scalar multiplication rescales a vector along its original line; the sign of the scalar determines whether direction is preserved or reversed.*

---

## Vector Addition

Vector addition combines two vectors by adding their corresponding components. For vectors $\mathbf{v} = (v_1, v_2, \dots, v_n)$ and $\mathbf{w} = (w_1, w_2, \dots, w_n)$ in $\mathbb{R}^n$, the sum is

$$\mathbf{v} + \mathbf{w} = (v_1 + w_1,\ v_2 + w_2,\ \dots,\ v_n + w_n).$$

This operation is only defined when both vectors have the same dimension — you cannot add a vector in $\mathbb{R}^2$ to one in $\mathbb{R}^3$. Geometrically, addition has two equivalent interpretations. In the **parallelogram rule**, $\mathbf{v}$ and $\mathbf{w}$ are drawn tail-to-tail, and their sum is the diagonal of the parallelogram they span. In the **tip-to-tail rule**, $\mathbf{w}$ is redrawn starting at the tip of $\mathbf{v}$; the sum is the vector from the tail of $\mathbf{v}$ to the new tip of $\mathbf{w}$. Both constructions produce the same resultant vector, which is why physicists use vector addition to combine forces, velocities, or displacements acting on an object.

**Worked example.** Let $\mathbf{v} = (3, 1)$ and $\mathbf{w} = (-1, 2)$. Adding componentwise:

$$\mathbf{v} + \mathbf{w} = (3 + (-1),\ 1 + 2) = (2, 3).$$

Plotted on a grid, this matches the parallelogram rule: starting at the origin, tracing $\mathbf{v}$ then $\mathbf{w}$ (tip-to-tail) lands at the point $(2,3)$, the same endpoint as tracing $\mathbf{w}$ then $\mathbf{v}$ — vector addition is commutative, $\mathbf{v} + \mathbf{w} = \mathbf{w} + \mathbf{v}$.

**Problem-solving application.** Suppose a boat's engine produces a velocity vector $\mathbf{b} = (4, 0)$ km/h (due east) and a river current adds $\mathbf{c} = (0, -3)$ km/h (due south). The boat's actual velocity relative to the shore is $\mathbf{b} + \mathbf{c} = (4, -3)$ km/h. Its speed is $|\mathbf{b}+\mathbf{c}| = \sqrt{4^2+3^2} = 5$ km/h. This illustrates the general strategy for physics and engineering problems: decompose every influence into vector components, add componentwise, then extract magnitude and direction from the resultant.

```mermaid
flowchart LR
    A["Tail of v"] -->|"v"| B["Tip of v = Tail of w"]
    B -->|"w"| C["Tip of w"]
    A -->|"v + w (diagonal)"| C
```
*Tip-to-tail construction: placing $\mathbf{w}$ at the tip of $\mathbf{v}$ produces the same resultant $\mathbf{v}+\mathbf{w}$ as the parallelogram diagonal from the shared tail.*

---

## Vector Space Properties

A **vector space** is a set $V$, with operations of addition and scalar multiplication, that satisfies ten properties (axioms) for all $\mathbf{u},\mathbf{v},\mathbf{w}\in V$ and all real scalars $c,d$.

| Addition | Scalar multiplication |
|---|---|
| 1. $\mathbf{u}+\mathbf{v}\in V$ | 6. $c\mathbf{u}\in V$ |
| 2. $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ | 7. $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ |
| 3. $(\mathbf{u}+\mathbf{v})+\mathbf{w}=\mathbf{u}+(\mathbf{v}+\mathbf{w})$ | 8. $(c+d)\mathbf{u}=c\mathbf{u}+d\mathbf{u}$ |
| 4. There is $\mathbf{0}\in V$ with $\mathbf{u}+\mathbf{0}=\mathbf{u}$ | 9. $c(d\mathbf{u})=(cd)\mathbf{u}$ |
| 5. There is $-\mathbf{u}\in V$ with $\mathbf{u}+(-\mathbf{u})=\mathbf{0}$ | 10. $1\mathbf{u}=\mathbf{u}$ |

The objects need not be arrows: polynomials, matrices, and functions can all be vectors. Anything proved from the axioms applies to every such space.

**Theorem.** $0\mathbf{u}=\mathbf{0}$.

**Proof.** By axiom 8, $0\mathbf{u}=(0+0)\mathbf{u}=0\mathbf{u}+0\mathbf{u}$. Add $-(0\mathbf{u})$ to both sides and use axioms 3, 5, and 4 to get $\mathbf{0}=0\mathbf{u}$. $\blacksquare$

### Worked Example

Let $V$ be the positive real numbers, with "addition" $x\oplus y=xy$ and "scalar multiplication" $c\odot x=x^c$. Is this a vector space?

- **Closure (1, 6):** $xy$ and $x^c$ are positive.
- **Zero vector (4):** We need $x\oplus z=x$, so $xz=x$ and $z=1$.
- **Negatives (5):** $x\oplus \frac1x=1$.
- **Distributivity (7, 8):** $(xy)^c=x^cy^c$ and $x^{c+d}=x^cx^d$.

The others (2, 3, 9, 10) follow from exponent and multiplication rules, so $V$ **is** a vector space. Its zero vector is the number $1$.

### Problem-Solving Application

**Problem.** On $\mathbb{R}^2$, keep ordinary addition but define $c\odot(x,y)=(cx,\,y)$. Is this a vector space?

**Strategy.** To disprove, find one axiom and one specific counterexample. Addition is standard, so examine axioms involving scalar multiplication. Test axiom 8 with $c=d=1$ and $\mathbf{u}=(0,1)$:

$$(1+1)\odot(0,1)=(0,1)$$

$$1\odot(0,1)+1\odot(0,1)=(0,2)$$

The results differ, so axiom 8 fails and this is **not** a vector space.

**Takeaway.** To prove that a set is a vector space, verify all ten axioms for arbitrary elements. To disprove it, one numerical counterexample is enough. For a subset of a known vector space using the same operations, you need only check that it contains $\mathbf{0}$ and is closed under addition and scalar multiplication.
```
