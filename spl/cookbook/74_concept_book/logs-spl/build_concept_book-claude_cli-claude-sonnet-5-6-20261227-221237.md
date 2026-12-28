# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2073 in / 1154 out
- **Latency:** 31307ms
- **Timestamp:** 2026-12-27 22:12:37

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

## Similarity Equivalence Relation

**Definition.** For $n\times n$ matrices $A$ and $B$, we say $A$ is **similar** to $B$, written $A\sim B$, if there is an invertible matrix $P$ such that $B=P^{-1}AP$. Similar matrices represent the same linear transformation in different bases, with $P$ changing coordinates.

**Theorem.** Similarity is an equivalence relation.

**Proof.**
- *Reflexive:* $A=I^{-1}AI$, so $A\sim A$.
- *Symmetric:* If $B=P^{-1}AP$, then $A=PBP^{-1}=(P^{-1})^{-1}B(P^{-1})$, so $B\sim A$.
- *Transitive:* If $B=P^{-1}AP$ and $C=Q^{-1}BQ$, then $C=Q^{-1}P^{-1}APQ=(PQ)^{-1}A(PQ)$, so $A\sim C$. $\qquad\blacksquare$

Consequently, the $n\times n$ matrices split into non-overlapping **similarity classes**. To show two matrices are similar, you may connect both to a convenient third matrix, such as a diagonal one.

**Worked example.** Are these matrices similar?

$$A=\begin{pmatrix}1&1\\0&2\end{pmatrix},\qquad B=\begin{pmatrix}1&0\\3&2\end{pmatrix}$$

Both have distinct eigenvalues $1$ and $2$, so both diagonalize to $D=\operatorname{diag}(1,2)$. Using eigenvectors as columns gives

$$P=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad Q=\begin{pmatrix}1&0\\-3&1\end{pmatrix}$$

with $P^{-1}AP=D=Q^{-1}BQ$. Thus $A\sim D$ and $B\sim D$. Symmetry gives $D\sim B$, and transitivity gives $A\sim B$.

To find the direct change of basis, solve for $B$:

$$B=QDQ^{-1}=(PQ^{-1})^{-1}A\,(PQ^{-1}),$$

so

$$R=PQ^{-1}=\begin{pmatrix}4&1\\3&1\end{pmatrix}.$$

As a check without inverses, $AR=RB=\begin{pmatrix}7&2\\6&2\end{pmatrix}$.

**Problem-solving application.** Similar matrices share **invariants**, including trace, determinant, rank, and characteristic polynomial. If any invariant differs, the matrices are not similar. Matching invariants, however, do not guarantee similarity.

Consider

$$J=\begin{pmatrix}2&1\\0&2\end{pmatrix},\qquad 2I=\begin{pmatrix}2&0\\0&2\end{pmatrix}.$$

Both have trace $4$, determinant $4$, rank $2$, and characteristic polynomial $(\lambda-2)^2$. But every invertible $P$ satisfies

$$P^{-1}(2I)P=2I.$$

The similarity class of $2I$ therefore contains only itself. Since $J\ne 2I$, the two are **not** similar.

**Strategy:** first compare invariants to rule out similarity. If they match, compare diagonal forms (or, more generally, Jordan forms over $\mathbb{C}$, up to the order of blocks).
```
