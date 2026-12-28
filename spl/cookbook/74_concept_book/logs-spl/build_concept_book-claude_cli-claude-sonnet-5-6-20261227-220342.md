# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2085 in / 1223 out
- **Latency:** 34798ms
- **Timestamp:** 2026-12-27 22:03:42

## Output

```output


---

## Identity Matrix

**Definition.** The *identity matrix* $I_m$ is the $m \times m$ matrix with entries

$$(I_m)_{ij} = \begin{cases} 1 & i = j \\ 0 & i \neq j \end{cases} \qquad \text{for example, } I_3 = \begin{bmatrix} 1&0&0\\0&1&0\\0&0&1 \end{bmatrix}.$$

It is already in reduced row-echelon form: each row has a leading 1, each leading 1 lies to the right of the one above, and each is the only nonzero entry in its column. So all $m$ columns are pivot columns.

**Key property.** For any $m \times n$ matrix $A$, $I_mA = A = AI_n$.

*Proof.* The $(i,j)$ entry of $I_mA$ is $\sum_{k=1}^{m} (I_m)_{ik}A_{kj}$. Every term vanishes except $k=i$, leaving $A_{ij}$. The argument for $AI_n$ is the same. $\blacksquare$

Thus $I$ plays the role in matrix multiplication that $1$ plays for numbers. In particular, $I\mathbf{x} = \mathbf{x}$.

**Worked example.** Let $A = \begin{bmatrix} 2&1\\5&3 \end{bmatrix}$. To find its inverse, the matrix satisfying $AA^{-1} = I_2$, row-reduce $[A \mid I_2]$:

$$\left[\begin{array}{cc|cc} 2&1&1&0\\5&3&0&1 \end{array}\right] \xrightarrow{R_1/2} \left[\begin{array}{cc|cc} 1&\tfrac12&\tfrac12&0\\5&3&0&1 \end{array}\right] \xrightarrow{R_2-5R_1} \left[\begin{array}{cc|cc} 1&\tfrac12&\tfrac12&0\\0&\tfrac12&-\tfrac52&1 \end{array}\right]$$

$$\xrightarrow{2R_2} \left[\begin{array}{cc|cc} 1&\tfrac12&\tfrac12&0\\0&1&-5&2 \end{array}\right] \xrightarrow{R_1-\frac12R_2} \left[\begin{array}{cc|cc} 1&0&3&-1\\0&1&-5&2 \end{array}\right]$$

The left block is now $I_2$, so the right block is $A^{-1} = \begin{bmatrix} 3&-1\\-5&2 \end{bmatrix}$.

**Problem-solving application.** Solve $2x + y = 4$ and $5x + 3y = 11$.

In matrix form this is $A\mathbf{x} = \mathbf{b}$. Multiply both sides on the left by $A^{-1}$:

$$A^{-1}A\mathbf{x} = A^{-1}\mathbf{b} \;\Rightarrow\; I_2\mathbf{x} = A^{-1}\mathbf{b} \;\Rightarrow\; \mathbf{x} = \begin{bmatrix} 3&-1\\-5&2 \end{bmatrix}\begin{bmatrix}4\\11\end{bmatrix} = \begin{bmatrix}1\\2\end{bmatrix}.$$

Check: $2(1)+2 = 4$ and $5(1)+3(2) = 11$.

**Strategy to remember.** Row-reduce a square matrix $A$. If you reach $I_m$, every column has a pivot, so there are no free variables: $A$ is invertible and $A\mathbf{x}=\mathbf{b}$ has exactly one solution for every $\mathbf{b}$. If you cannot reach $I_m$, then $A$ has no inverse, and the system has either no solution or infinitely many.

---

## Row Operations

An **augmented matrix** stores a linear system compactly: each row is an equation, and each column holds the coefficients of one variable, with the constants last. **Elementary row operations** are the three legal moves on these rows:

| Operation | Notation | Undone by |
|---|---|---|
| Swap two rows | $R_i \leftrightarrow R_j$ | $R_i \leftrightarrow R_j$ |
| Multiply a row by $c \neq 0$ | $R_i \to cR_i$ | $R_i \to \tfrac{1}{c}R_i$ |
| Add a multiple of another row ($i \neq j$) | $R_i \to R_i + cR_j$ | $R_i \to R_i - cR_j$ |

Matrices connected by a sequence of these moves are **row equivalent**.

**Theorem.** Row-equivalent augmented matrices represent systems with the same solution set.

**Proof.** Any solution of the old system still satisfies the new one, since swapping, scaling, or adding true equations yields true equations. Each operation is reversible by another of the same type, so every solution of the new system also satisfies the old one. $\blacksquare$

### Worked Example

Solve $x+y+z=6$, $2x+3y+z=11$, $-x+y+2z=7$.

Use the top-left $1$ (the **pivot**) to clear the entries below it:

$$\left[\begin{array}{ccc|c}1&1&1&6\\2&3&1&11\\-1&1&2&7\end{array}\right] \xrightarrow[R_3 \to R_3+R_1]{R_2 \to R_2-2R_1} \left[\begin{array}{ccc|c}1&1&1&6\\0&1&-1&-1\\0&2&3&13\end{array}\right]$$

Then clear below the second pivot:

$$\xrightarrow{R_3 \to R_3-2R_2} \left[\begin{array}{ccc|c}1&1&1&6\\0&1&-1&-1\\0&0&5&15\end{array}\right]$$

This triangular form is solved from the bottom up (**back-substitution**): $5z=15$ gives $z=3$; then $y-3=-1$ gives $y=2$; finally $x+2+3=6$ gives $x=1$.

### Problem-Solving Application

**Problem.** For which $h$ and $k$ does the system $x-2y=4$, $-3x+hy=k$ have one solution, none, or infinitely many?

Apply $R_2 \to R_2+3R_1$:

$$\left[\begin{array}{cc|c}1&-2&4\\-3&h&k\end{array}\right] \to \left[\begin{array}{cc|c}1&-2&4\\0&h-6&k+12\end{array}\right]$$

The last row says $(h-6)y = k+12$, so:

- **One solution:** $h \neq 6$, because we can divide by $h-6$.
- **No solution:** $h=6$ and $k \neq -12$, because the row reads $0 = \text{nonzero}$.
- **Infinitely many:** $h=6$ and $k=-12$, because the row reads $0=0$, leaving $y$ free.

**Strategy tip:** Never divide by an expression containing a parameter until you have considered when it equals zero. Scaling by $\frac{1}{h-6}$ is a valid row operation only if $h \neq 6$.

---

## Elementary Matrix

An **elementary matrix** is a square matrix obtained by performing exactly **one** elementary row operation on the identity matrix $I_n$. There are three types, one for each operation:

| Row operation | Example ($2\times 2$) | Inverse operation | $\det E$ |
|---|---|---|---|
| Swap $R_i \leftrightarrow R_j$ $(i \neq j)$ | $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ | Swap again | $-1$ |
| Scale $R_i \to cR_i$ $(c\neq 0)$ | $\begin{bmatrix}1&0\\0&c\end{bmatrix}$ | Scale by $1/c$ | $c$ |
| Replace $R_i \to R_i + kR_j$ $(i\neq j)$ | $\begin{bmatrix}1&0\\k&1\end{bmatrix}$ | Add $-kR_j$ | $1$ |

**Key theorem.** If $E$ comes from applying a row operation to $I_m$, then for any $m \times n$ matrix $A$, the product $EA$ is the result of applying that same operation to $A$.

*Why:* row $i$ of $EA$ is a linear combination of the rows of $A$, with weights taken from row $i$ of $E$. The weights that alter $I$ therefore alter $A$ in the same way.

Because every row operation can be undone, every elementary matrix is invertible, and its inverse is also elementary.

### Worked Example

Reduce $A=\begin{bmatrix}1&2\\3&8\end{bmatrix}$ to $I$, recording each step as a matrix.

| Step | Elementary matrix | Result |
|---|---|---|
| $R_2 \to R_2 - 3R_1$ | $E_1=\begin{bmatrix}1&0\\-3&1\end{bmatrix}$ | $\begin{bmatrix}1&2\\0&2\end{bmatrix}$ |
| $R_2 \to \tfrac12 R_2$ | $E_2=\begin{bmatrix}1&0\\0&\frac12\end{bmatrix}$ | $\begin{bmatrix}1&2\\0&1\end{bmatrix}$ |
| $R_1 \to R_1 - 2R_2$ | $E_3=\begin{bmatrix}1&-2\\0&1\end{bmatrix}$ | $\begin{bmatrix}1&0\\0&1\end{bmatrix}$ |

Thus $E_3E_2E_1A = I$. Order matters: the first operation sits closest to $A$.

### Problem-Solving Application

**Problem.** Find $A^{-1}$, solve $A\mathbf{x}=\begin{bmatrix}5\\19\end{bmatrix}$, and find $\det A$.

**Inverse.** Since $E_3E_2E_1A=I$,

$$A^{-1}=E_3E_2E_1=\begin{bmatrix}4&-1\\-\frac32&\frac12\end{bmatrix}.$$

**Solution.**

$$\mathbf{x}=A^{-1}\begin{bmatrix}5\\19\end{bmatrix}=\begin{bmatrix}1\\2\end{bmatrix}.$$

Check: $1+2(2)=5$ and $3(1)+8(2)=19$.

**Determinant.** Taking determinants of $E_3E_2E_1A=I$ gives $(1)(\tfrac12)(1)\det A = 1$, so $\det A = 2$.

**Takeaway.** A square matrix is invertible exactly when it can be written as a product of elementary matrices. Here, $A=E_1^{-1}E_2^{-1}E_3^{-1}$. Notice that the order reverses when you undo the steps.

---

## Nonsingular Matrix

**Definition.** A *square* $n \times n$ matrix $A$ is **nonsingular** if the homogeneous system $LS(A,\mathbf{0})$, that is, $A\mathbf{x}=\mathbf{0}$, has only the trivial solution $\mathbf{x}=\mathbf{0}$. Otherwise, $A$ is **singular**.

**Theorem.** The following are equivalent:

1. $A$ is nonsingular.
2. $A$ row-reduces to the identity matrix $I_n$.
3. The null space is trivial: $\mathcal{N}(A)=\{\mathbf{0}\}$.
4. $LS(A,\mathbf{b})$ has a unique solution for every $\mathbf{b}$.

*Proof.* (1) and (3) say the same thing by the definition of null space. For (1) ⇒ (2): if the reduced form had fewer than $n$ pivots, there would be a free variable and hence a nontrivial solution. So there are $n$ pivots, giving $I_n$. For (2) ⇒ (4): row-reducing $[A \mid \mathbf{b}]$ yields $[I_n \mid \mathbf{c}]$, so $\mathbf{x}=\mathbf{c}$ is the only solution. For (4) ⇒ (1): take $\mathbf{b}=\mathbf{0}$. $\blacksquare$

**Worked example.** Solve $A\mathbf{x}=\mathbf{b}$ and classify $A$:

$$[A\mid\mathbf{b}]=\left[\begin{array}{ccc|c}1&2&1&1\\2&5&3&3\\1&3&3&4\end{array}\right]$$

Apply $R_2-2R_1$ and $R_3-R_1$, then subtract the new $R_2$ from the new $R_3$:

$$\left[\begin{array}{ccc|c}1&2&1&1\\0&1&1&1\\0&0&1&2\end{array}\right]$$

There are three pivots, so $A$ is nonsingular. Back-substitution gives $x_3=2$, $x_2=-1$, $x_1=1$.

**Problem-solving application.** *For which $k$ is the matrix below singular, and what happens to $B\mathbf{x}=(1,3,c)^T$ then?*

$$B=\begin{bmatrix}1&2&1\\2&5&3\\1&3&k\end{bmatrix}$$

The same row operations turn the last augmented row into

$$[\,0\;\;0\;\;k-2\mid c-2\,].$$

- If $k\neq 2$, there are three pivots: $B$ is nonsingular and every $c$ gives exactly one solution.
- If $k=2$, $B$ is singular. Setting $x_3=t$ in $B\mathbf{x}=\mathbf{0}$ gives $\mathbf{x}=t(1,-1,1)^T$, a nontrivial null space.
  - When $c=2$, the system has infinitely many solutions.
  - When $c\neq 2$, the last row reads $0=c-2$, so there are none.

**Strategy.** To test for nonsingularity, row-reduce $A$ alone and count pivots. No particular $\mathbf{b}$ is needed. Be careful with the converse direction: a singular matrix does not mean "no solution." It means that, depending on $\mathbf{b}$, there are either none or many (over the real numbers, infinitely many).

---

## Elementary Matrices Nonsingular

**Definition.** An **elementary matrix** $E$ is an $n \times n$ matrix obtained by applying exactly one elementary row operation to the identity $I_n$. A square matrix $A$ is **nonsingular** if it row-reduces to $I_n$; equivalently, $A\mathbf{x}=\mathbf{0}$ has only the solution $\mathbf{x}=\mathbf{0}$, and $A^{-1}$ exists.

**Theorem.** Every elementary matrix is nonsingular, and its inverse is an elementary matrix of the same type.

**Proof.** Every row operation can be undone by another row operation:

| Operation that builds $E$ | Operation that returns $E$ to $I_n$ |
|---|---|
| $R_i \leftrightarrow R_j$ | $R_i \leftrightarrow R_j$ |
| $R_i \to cR_i,\ c \neq 0$ | $R_i \to \tfrac{1}{c}R_i$ |
| $R_i \to R_i + kR_j,\ i \neq j$ | $R_i \to R_i - kR_j$ |

So $E$ row-reduces to $I_n$ in one step. Performing a row operation is the same as left-multiplying by its elementary matrix, so if $F$ represents the undoing operation, then $FE = I_n$. Reversing the roles gives $EF = I_n$. Hence $E^{-1} = F$. $\blacksquare$

The condition $c \neq 0$ is essential: multiplying a row by $0$ destroys information and cannot be undone.

**Worked example.** Let

$$E=\begin{bmatrix}1&0&0\\0&1&0\\-4&0&1\end{bmatrix}.$$

This is $I_3$ after $R_3 \to R_3 - 4R_1$. To invert it, apply $R_3 \to R_3 + 4R_1$ to $I_3$:

$$E^{-1}=\begin{bmatrix}1&0&0\\0&1&0\\4&0&1\end{bmatrix}.$$

Multiplying confirms that $E^{-1}E=I_3$. No lengthy inversion algorithm is needed.

**Problem-solving application.** Suppose $A$ is reduced to $I_2$, and you want to write $A$ as a product of elementary matrices, where

$$A=\begin{bmatrix}1&2\\3&8\end{bmatrix}.$$

1. $R_2 \to R_2 - 3R_1$ gives $\begin{bmatrix}1&2\\0&2\end{bmatrix}$.
2. $R_2 \to \tfrac12 R_2$ gives $\begin{bmatrix}1&2\\0&1\end{bmatrix}$.
3. $R_1 \to R_1 - 2R_2$ gives $I_2$.

Thus $E_3E_2E_1A=I_2$. Because each $E_i$ is nonsingular, we can peel them off in reverse order:

$$A=E_1^{-1}E_2^{-1}E_3^{-1}=\begin{bmatrix}1&0\\3&1\end{bmatrix}\begin{bmatrix}1&0\\0&2\end{bmatrix}\begin{bmatrix}1&2\\0&1\end{bmatrix}.$$

Multiplying the right side recovers $A$. The same argument shows that any nonsingular matrix is a product of elementary matrices. Conversely, any such product is nonsingular, since a product of invertible matrices is invertible.

**Try it:** If $\det A \neq 0$ for a $2\times 2$ matrix with top-left entry $0$, which type of elementary operation must come first in the standard reduction? (A row swap, to create a nonzero pivot.)
```
