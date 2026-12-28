# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2116 in / 1252 out
- **Latency:** 37997ms
- **Timestamp:** 2026-12-27 23:07:16

## Output

```output


---

## Vector Representation

Every vector space $V$ of dimension $n$ over a field $\mathbb{C}$ becomes concrete once we fix an ordered basis $B = (b_1, b_2, \dots, b_n)$. Because $B$ spans $V$ and its vectors are linearly independent, any $w \in V$ can be written as a *unique* linear combination
$$
w = c_1 b_1 + c_2 b_2 + \cdots + c_n b_n.
$$
The coordinate map $\rho_B : V \to \mathbb{C}^n$ sends $w$ to the column vector of these coefficients:
$$
\rho_B(w) = \begin{pmatrix} c_1 \\ c_2 \\ \vdots \\ c_n \end{pmatrix}.
$$
Uniqueness of the coefficients is what makes $\rho_B$ a well-defined function, and it follows directly from linear independence of $B$: if $w$ had two different coordinate representations, subtracting them would produce a nontrivial linear combination of the $b_i$ equal to zero, contradicting independence. Because $\rho_B$ is linear and bijective, it is a **linear isomorphism** — it lets us translate every question about an abstract vector space into a question about ordinary column vectors in $\mathbb{C}^n$, where we already know how to compute.

**Worked example.** Let $V = \mathbb{R}^2$ with the basis $B = (b_1, b_2) = \big((1,1), (1,-1)\big)$. Take $w = (4, 2)$. We solve $c_1(1,1) + c_2(1,-1) = (4,2)$, giving $c_1 + c_2 = 4$ and $c_1 - c_2 = 2$, so $c_1 = 3$, $c_2 = 1$. Thus $\rho_B(w) = (3, 1)^T$. Note that this differs from the standard-basis coordinates $(4,2)$ — the numbers describing $w$ depend entirely on which basis you choose, even though $w$ itself never changes.

**Problem-solving application.** Coordinate maps are the workhorse behind representing linear operators as matrices, changing basis, and computing in coordinate systems adapted to a problem (e.g., eigenbases, which turn a general linear transformation into simple scaling). To find $\rho_B(w)$ for any $w$, solve the linear system $Bc = w$, where $B$ is the matrix whose columns are the basis vectors — equivalently, $c = B^{-1}w$. This single computation — inverting the basis matrix — is the practical core of every basis-change technique you will use later, including diagonalization and change-of-basis matrices between two representations $\rho_B$ and $\rho_{B'}$.

---

## Vector Representation Is Linear Transformation

Let $V$ be a vector space over $\mathbb{C}$ with basis $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$. Every $\mathbf{u}\in V$ can be written in exactly one way as $\mathbf{u}=a_1\mathbf{v}_1+\cdots+a_n\mathbf{v}_n$. The **vector representation** function $\rho_B:V\to\mathbb{C}^n$ records those coefficients:

$$\rho_B(\mathbf{u})=\begin{bmatrix}a_1\\ \vdots\\ a_n\end{bmatrix}$$

**Theorem.** $\rho_B$ is a linear transformation.

**Proof.** Take $\mathbf{u}=\sum a_i\mathbf{v}_i$, $\mathbf{w}=\sum b_i\mathbf{v}_i$, and $c\in\mathbb{C}$. Then

$$\mathbf{u}+\mathbf{w}=\sum (a_i+b_i)\mathbf{v}_i,\qquad c\,\mathbf{u}=\sum (ca_i)\mathbf{v}_i.$$

Because coordinates relative to a basis are unique, these *are* the coordinates of $\mathbf{u}+\mathbf{w}$ and $c\mathbf{u}$. Reading them off gives $\rho_B(\mathbf{u}+\mathbf{w})=\rho_B(\mathbf{u})+\rho_B(\mathbf{w})$ and $\rho_B(c\mathbf{u})=c\,\rho_B(\mathbf{u})$. $\blacksquare$

The payoff is that questions about abstract vectors (polynomials, matrices, functions) can be translated into column vectors, where row reduction works.

### Worked example

In $P_2$, the polynomials of degree at most 2, let $B=\{1,\;1+x,\;1+x+x^2\}$ and $p=4+3x+2x^2$. Solving $a_1(1)+a_2(1+x)+a_3(1+x+x^2)=p$ by matching powers gives $a_3=2$, $a_2=1$, $a_1=1$. So $\rho_B(p)=(1,1,2)^T$.

For $q=1+x^2$, the same method gives $\rho_B(q)=(1,-1,1)^T$. Linearity then yields, with no new system to solve,

$$\rho_B(2p-3q)=2\begin{bmatrix}1\\1\\2\end{bmatrix}-3\begin{bmatrix}1\\-1\\1\end{bmatrix}=\begin{bmatrix}-1\\5\\1\end{bmatrix}.$$

Check: $-1+5(1+x)+(1+x+x^2)=5+6x+x^2=2p-3q$.

### Problem-solving application

**Problem.** Is $S=\{1+x,\;x+x^2,\;1+2x+x^2\}$ linearly independent in $P_2$?

**Strategy.** $\rho_B$ is linear and also one-to-one (only $\mathbf{0}$ has all-zero coordinates). Therefore a dependence relation holds among vectors in $V$ exactly when the same relation holds among their coordinate vectors. We may use any basis, so choose the easiest, $C=\{1,x,x^2\}$:

$$\begin{bmatrix}1&0&1\\1&1&2\\0&1&1\end{bmatrix}\xrightarrow{\text{RREF}}\begin{bmatrix}1&0&1\\0&1&1\\0&0&0\end{bmatrix}$$

The third column has no pivot, so $S$ is **dependent**. The column entries reveal the relation: $1+2x+x^2=(1+x)+(x+x^2)$.

**Your turn.** Use $\rho_C$ to decide whether $3+x^2$ lies in the span of $S$. (Set up an augmented matrix and test for consistency.)

---

## Vector Representation Invertible

Let $V$ be a vector space over a field $F$ with ordered basis $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$. Every $\mathbf{v}\in V$ can be written as $\mathbf{v}=a_1\mathbf{v}_1+\cdots+a_n\mathbf{v}_n$. The **vector representation** $\rho_B:V\to F^n$ records these coefficients:

$$\rho_B(\mathbf{v})=(a_1,\dots,a_n)^T$$

**Theorem.** $\rho_B$ is an invertible linear transformation, that is, an isomorphism from $V$ to $F^n$.

**Proof.** *Linearity:* adding two vectors, or scaling one, adds or scales their coefficients in the same way.

*Injective:* if $\rho_B(\mathbf{v})=\mathbf{0}$, then $\mathbf{v}=0\mathbf{v}_1+\cdots+0\mathbf{v}_n=\mathbf{0}$. The kernel is trivial.

*Surjective:* given any $(c_1,\dots,c_n)^T\in F^n$, the vector $c_1\mathbf{v}_1+\cdots+c_n\mathbf{v}_n$ lies in $V$ and has exactly those coordinates.

Therefore $\rho_B$ is invertible, with

$$\rho_B^{-1}\big((c_1,\dots,c_n)^T\big)=c_1\mathbf{v}_1+\cdots+c_n\mathbf{v}_n.\qquad\blacksquare$$

The consequence is that any $n$-dimensional space over $F$ behaves exactly like $F^n$. You can translate a problem into column vectors, solve it, and translate the answer back.

### Worked Example

Let $B=\{1,\;1+x,\;1+x+x^2\}$ be a basis of $P_2$, the polynomials of degree at most 2. Find $\rho_B(3+5x+2x^2)$.

We need

$$c_1(1)+c_2(1+x)+c_3(1+x+x^2)=3+5x+2x^2.$$

Matching coefficients gives $c_1+c_2+c_3=3$, $c_2+c_3=5$, and $c_3=2$. Back-substitution yields $\rho_B(3+5x+2x^2)=(-2,3,2)^T$.

Check with the inverse: $-2+3(1+x)+2(1+x+x^2)=3+5x+2x^2$. ✓

### Problem-Solving Application

**Problem.** Is $\{1+x,\;x+x^2,\;1+2x+x^2\}$ linearly independent in $P_2$?

**Strategy.** Since $\rho_C$ is linear,

$$\rho_C\Big(\sum k_i p_i\Big)=\sum k_i\,\rho_C(p_i).$$

Since it is injective, the left side is zero exactly when $\sum k_ip_i=0$. So the polynomials and their coordinate vectors satisfy the *same* linear relations.

**Solution.** Choose the convenient basis $C=\{1,x,x^2\}$. The coordinate vectors are

$$(1,1,0)^T,\quad(0,1,1)^T,\quad(1,2,1)^T.$$

The third is the sum of the first two, so the set is **dependent**. Translating back with $\rho_C^{-1}$:

$$1+2x+x^2=(1+x)+(x+x^2).$$

**Your turn.** Do these three polynomials span $P_2$? Decide using the rank of the matrix whose columns are their coordinate vectors, and explain why surjectivity of $\rho_C$ justifies your conclusion.

---

## Coordinatization And Linear Independence Spanning

**Definition.** Let $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$ be a basis of a complex vector space $V$. Each $\mathbf{u}\in V$ can be written uniquely as $\mathbf{u}=a_1\mathbf{v}_1+\dots+a_n\mathbf{v}_n$. The **coordinate map** $\rho_B:V\to\mathbb{C}^n$ sends $\mathbf{u}$ to $(a_1,\dots,a_n)^T$. It is linear, one-to-one, and onto.

**Theorem.** For $\mathbf{u}_1,\dots,\mathbf{u}_k,\mathbf{w}\in V$:

1. $\{\mathbf{u}_i\}$ is linearly independent iff $\{\rho_B(\mathbf{u}_i)\}$ is.
2. $\mathbf{w}\in\operatorname{span}\{\mathbf{u}_i\}$ iff $\rho_B(\mathbf{w})\in\operatorname{span}\{\rho_B(\mathbf{u}_i)\}$.
3. $\{\mathbf{u}_i\}$ spans $V$ iff $\{\rho_B(\mathbf{u}_i)\}$ spans $\mathbb{C}^n$.

**Proof.** By linearity,

$$\rho_B\Big(\sum c_i\mathbf{u}_i\Big)=\sum c_i\,\rho_B(\mathbf{u}_i).$$

Since $\rho_B$ is one-to-one,

$$\sum c_i\mathbf{u}_i=\mathbf{w}\iff\sum c_i\,\rho_B(\mathbf{u}_i)=\rho_B(\mathbf{w}).$$

Both equations therefore have exactly the same solutions $c_i$. Taking $\mathbf{w}=\mathbf{0}$ gives (1), and arbitrary $\mathbf{w}$ gives (2). Because $\rho_B$ is onto, applying (2) to every $\mathbf{w}\in V$ gives (3). $\blacksquare$

**Worked example.** In $P_2$, let $p_1=1+x$, $p_2=x+x^2$, $p_3=1+2x+x^2$, and $q=2+3x+x^2$. Are the $p_i$ independent, and is $q$ in their span?

Using $B=\{1,x,x^2\}$, place the coordinate vectors in an augmented matrix and row-reduce:

$$\left[\begin{array}{ccc|c}1&0&1&2\\1&1&2&3\\0&1&1&1\end{array}\right]\longrightarrow\left[\begin{array}{ccc|c}1&0&1&2\\0&1&1&1\\0&0&0&0\end{array}\right]$$

The third column has no pivot, so the set is **dependent**: $p_3=p_1+p_2$. The system is consistent, so $q$ **is in the span**: $q=2p_1+p_2$.

**Problem-solving application.** Suppose you need a basis for $P_2$ containing $p_1$ and $p_2$. The candidate $p_3$ fails because it adds no new direction. Try $r=1+x^2$ instead:

$$\det\begin{bmatrix}1&0&1\\1&1&0\\0&1&1\end{bmatrix}=2\neq 0$$

The coordinate vectors are independent and span $\mathbb{C}^3$, so $\{p_1,p_2,r\}$ is a basis of $P_2$.

**Strategy.** For any finite-dimensional problem involving polynomials, matrices, or other abstract vectors:

1. Choose one convenient basis.
2. Convert *every* vector using that same ordered basis.
3. Row-reduce.
4. Translate the conclusion back to $V$.

A pivot in every column means independence; a pivot in every row of the coefficient matrix means spanning.

---

## Coordinatization Principle

**Definition.** Let $V$ be a vector space over $\mathbb{C}$ with basis $B=\{\mathbf{v}_1,\dots,\mathbf{v}_n\}$. Every $\mathbf{v}\in V$ can be written uniquely as $\mathbf{v}=a_1\mathbf{v}_1+\cdots+a_n\mathbf{v}_n$. The **vector representation** $\rho_B:V\to\mathbb{C}^n$ records these coordinates:

$$\rho_B(\mathbf{v})=(a_1,\dots,a_n)^T$$

The **coordinatization principle** says that questions involving addition, scalar multiplication, linear independence, or spanning can be answered in $\mathbb{C}^n$ and translated back to $V$.

**Theorem.** Let $S=\{\mathbf{u}_1,\dots,\mathbf{u}_k\}\subseteq V$ and $R=\{\rho_B(\mathbf{u}_1),\dots,\rho_B(\mathbf{u}_k)\}$. Then $S$ is linearly independent if and only if $R$ is, and $\mathbf{w}\in\langle S\rangle$ (the span of $S$) if and only if $\rho_B(\mathbf{w})\in\langle R\rangle$.

**Proof.** The map $\rho_B$ is linear and bijective. Therefore

$$\mathbf{w}=\sum_{i=1}^k c_i\mathbf{u}_i \iff \rho_B(\mathbf{w})=\sum_{i=1}^k c_i\,\rho_B(\mathbf{u}_i).$$

Linearity gives the forward direction, and injectivity gives the reverse. This proves the span claim. Taking $\mathbf{w}=\mathbf{0}$ shows that $S$ and $R$ have exactly the same dependence relations. $\blacksquare$

Since $\rho_B$ is surjective, it also follows that $S$ spans $V$ exactly when $R$ spans $\mathbb{C}^n$.

### Worked Example

Is $\{1+x,\; x+x^2,\; 1+x^2\}$ a basis for $P_2$, the polynomials of degree at most 2?

Using $B=\{1,x,x^2\}$, place the coordinate vectors in the columns of a matrix:

$$M=\begin{bmatrix}1&0&1\\1&1&0\\0&1&1\end{bmatrix}$$

Since $\det M=2\neq 0$, the columns are linearly independent and span $\mathbb{C}^3$. Hence the three polynomials form a basis for $P_2$.

### Problem-Solving Application

Find a basis for the span of

$$A_1=\begin{bmatrix}1&2\\0&1\end{bmatrix},\quad A_2=\begin{bmatrix}0&1\\1&1\end{bmatrix},\quad A_3=\begin{bmatrix}2&7\\3&5\end{bmatrix}.$$

**1. Translate.** Use the standard basis of $M_{22}$, reading entries row by row.

**2. Compute.** Row-reduce the matrix of coordinate vectors:

$$\begin{bmatrix}1&0&2\\2&1&7\\0&1&3\\1&1&5\end{bmatrix}\longrightarrow\begin{bmatrix}1&0&2\\0&1&3\\0&0&0\\0&0&0\end{bmatrix}$$

**3. Translate back.** The pivots are in columns 1 and 2, so $\{A_1,A_2\}$ is a basis for the span, which has dimension 2. The third column shows that $A_3=2A_1+3A_2$.

**Strategy:** choose one convenient basis, use it for *every* vector, solve the problem in $\mathbb{C}^n$, and state your answer in terms of the original objects.
```
