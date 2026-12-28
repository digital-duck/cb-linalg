# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 5284 in / 2857 out
- **Latency:** 66295ms
- **Timestamp:** 2026-12-27 21:52:13

## Output

```output


---

## Matrix Addition

Let $A = [a_{ij}]$ and $B = [b_{ij}]$ both be $m \times n$ matrices ($m$ rows, $n$ columns). Their **sum** $A + B$ is the $m \times n$ matrix formed by adding corresponding entries:

$$(A+B)_{ij} = a_{ij} + b_{ij}, \qquad 1 \le i \le m,\; 1 \le j \le n.$$

If the sizes differ, the sum is **undefined**.

Because the operation works entry by entry, it inherits rules from real-number addition. For any $m \times n$ matrices $A, B, C$:

- **Commutativity:** $A + B = B + A$
- **Associativity:** $(A+B)+C = A+(B+C)$

**Proof of commutativity:** Both $A+B$ and $B+A$ are $m \times n$, and for every $i, j$,

$$(A+B)_{ij} = a_{ij} + b_{ij} = b_{ij} + a_{ij} = (B+A)_{ij}. \qquad \blacksquare$$

Associativity follows by the same entrywise method.

### Worked Example

$$\begin{bmatrix} 3 & -1 & 4 \\ 0 & 5 & 2 \end{bmatrix} + \begin{bmatrix} 1 & 6 & -4 \\ 7 & -5 & 3 \end{bmatrix} = \begin{bmatrix} 3+1 & -1+6 & 4-4 \\ 0+7 & 5-5 & 2+3 \end{bmatrix} = \begin{bmatrix} 4 & 5 & 0 \\ 7 & 0 & 5 \end{bmatrix}$$

Both inputs are $2 \times 3$, so the output is also $2 \times 3$.

### Problem-Solving Application

**Problem:** Find $x, y, z$ such that

$$\begin{bmatrix} 2x & y \\ 3 & 4 \end{bmatrix} + \begin{bmatrix} y & 1 \\ z & x \end{bmatrix} = \begin{bmatrix} 11 & 4 \\ 8 & 8 \end{bmatrix}.$$

**Strategy:** Two matrices of the same size are equal only if all corresponding entries are equal, so one matrix equation becomes four scalar equations:

$$2x + y = 11, \quad y + 1 = 4, \quad 3 + z = 8, \quad 4 + x = 8.$$

**Solve:** Start with the equations containing one unknown: $y = 3$, $z = 5$, and $x = 4$.

**Check:** The remaining equation gives $2(4) + 3 = 11$ ✓. This check matters: there are four equations but only three unknowns, so a solution need not exist. If the upper-left target were $12$, the system would be inconsistent.

**Computational cost:** Adding two $m \times n$ matrices takes exactly $mn$ scalar additions, one per entry. The work therefore grows in direct proportion to the number of entries. No method can do asymptotically better when all $mn$ output entries must be written explicitly.

**Try it:** Find the $2 \times 2$ matrix $X$ satisfying

$$\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} + X = \begin{bmatrix} 5 & 5 \\ 5 & 5 \end{bmatrix}.$$

Then explain why only one matrix $X$ works.

---

## Matrix Scalar Multiplication

**Definition.** Let $A$ be an $m \times n$ matrix with entries $a_{ij}$, and let $c$ be a scalar (a real number here). The **scalar multiple** $cA$ is the $m \times n$ matrix defined entrywise by

$$(cA)_{ij} = c\,a_{ij}, \qquad 1 \le i \le m,\; 1 \le j \le n.$$

The shape never changes, and every entry is scaled. Computing $cA$ takes $mn$ multiplications.

Because the operation acts entry by entry, it inherits the rules of real-number arithmetic. For same-sized matrices $A, B$ and scalars $c, d$:

- $c(A+B) = cA + cB$
- $(c+d)A = cA + dA$
- $c(dA) = (cd)A$
- $1A = A$

To prove the first rule, compare the $(i,j)$ entries: $c(a_{ij}+b_{ij}) = ca_{ij}+cb_{ij}$. The other rules follow the same way.

**Worked example.** Compute $-3A$ for

$$A = \begin{bmatrix} 2 & -1 & 0 \\ 4 & \tfrac{1}{3} & -5 \end{bmatrix}.$$

Multiply all six entries by $-3$:

$$-3A = \begin{bmatrix} -6 & 3 & 0 \\ -12 & -1 & 15 \end{bmatrix}.$$

The result is still $2 \times 3$. Every nonzero entry changed sign, and zero stayed zero.

**Problem-solving application.** Scalar multiplication lets you solve matrix equations much like ordinary linear equations.

*Problem:* Find $X$ if $2X + 3B = C$, where

$$B = \begin{bmatrix} 1 & 0 \\ -2 & 4 \end{bmatrix}, \quad C = \begin{bmatrix} 7 & 6 \\ 2 & 8 \end{bmatrix}.$$

*Solve symbolically first.* Subtract $3B$ from both sides, then multiply by $\tfrac12$:

$$X = \tfrac12\,(C - 3B).$$

*Then compute.*

$$C - 3B = \begin{bmatrix} 7-3 & 6-0 \\ 2-(-6) & 8-12 \end{bmatrix} = \begin{bmatrix} 4 & 6 \\ 8 & -4 \end{bmatrix},$$

so

$$X = \begin{bmatrix} 2 & 3 \\ 4 & -2 \end{bmatrix}.$$

*Check:* $2X + 3B = \begin{bmatrix} 4+3 & 6+0 \\ 8-6 & -4+12 \end{bmatrix} = C$. ✓

**Watch for a common trap.** For determinants of an $n \times n$ matrix,

$$\det(cA) = c^n \det(A),$$

not $c\det(A)$. The scalar multiplies all $n$ rows, and each row contributes one factor of $c$. For example, doubling every entry of a $3 \times 3$ matrix multiplies its determinant by $2^3 = 8$.

**Try it.** A store's price matrix $P$ lists several products across several branches. Write the matrix of prices after a 15% discount, then after adding 8% sales tax to the discounted prices. (Answer: $1.08(0.85P) = 0.918P$.)

---

## Zero Matrix

**Definition.** The **zero matrix** $O_{m \times n}$ is the $m \times n$ matrix whose entries are all zero: $(O)_{ij} = 0$ for every $i, j$. There is one for each size, and the subscript is often dropped when the size is clear from context.

Its defining role is as the **additive identity**. For every $m \times n$ matrix $A$,

$$A + O = O + A = A.$$

This holds because addition is entrywise: $(A+O)_{ij} = a_{ij} + 0 = a_{ij}$.

**Uniqueness theorem.** Only one $m \times n$ matrix has this property. *Proof:* Suppose $Z$ is also an additive identity. Then $O + Z = O$ (since $Z$ is an identity) and $O + Z = Z$ (since $O$ is an identity). Hence $Z = O$. $\blacksquare$

The zero matrix also satisfies $A + (-A) = O$ and $0A = O$. In multiplication, $A_{m \times n}\,O_{n \times p} = O_{m \times p}$, so dimensions matter.

**Worked example.** Solve for $X$:

$$X + \begin{pmatrix} 3 & -1 \\ 0 & 5 \end{pmatrix} = O.$$

Add the additive inverse of the known matrix to both sides. The left side becomes $X + O = X$, so

$$X = \begin{pmatrix} -3 & 1 \\ 0 & -5 \end{pmatrix}.$$

Check: each entry of $X$ cancels the corresponding entry of the given matrix.

**Problem-solving application.** For real numbers, $ab = 0$ forces $a = 0$ or $b = 0$. Does $AB = O$ force $A = O$ or $B = O$?

*Problem:* Find a nonzero $B$ such that $AB = O$, where

$$A = \begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}.$$

*Strategy:* Each column $\mathbf{b}$ of $B$ must satisfy $A\mathbf{b} = \mathbf{0}$. With $\mathbf{b} = (x, y)^T$, both rows reduce to $x + 2y = 0$, so $\mathbf{b} = t(-2, 1)^T$. Choosing $t = 1$ and $t = 3$ for the two columns gives

$$B = \begin{pmatrix} -2 & -6 \\ 1 & 3 \end{pmatrix}, \qquad AB = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}.$$

So two nonzero matrices can multiply to the zero matrix. Such matrices are called **zero divisors**.

**Takeaway.** Never cancel a matrix factor automatically. From $AB = AC$ you get $A(B - C) = O$, which implies $B = C$ only under extra conditions, such as $A$ being invertible. In this example, $A$ is not invertible because $\det A = 1(4) - 2(2) = 0$.

---

## Vector Space Properties Matrices

**Definition.** Let $M_{m\times n}$ be the set of all $m\times n$ real matrices, with entrywise addition $(A+B)_{ij}=a_{ij}+b_{ij}$ and scalar multiplication $(cA)_{ij}=c\,a_{ij}$. For all $A,B,C\in M_{m\times n}$ and all scalars $c,d\in\mathbb{R}$, ten properties hold:

| Addition | Scalar multiplication |
|---|---|
| 1. $A+B\in M_{m\times n}$ (closure) | 6. $cA\in M_{m\times n}$ (closure) |
| 2. $A+B=B+A$ | 7. $c(A+B)=cA+cB$ |
| 3. $(A+B)+C=A+(B+C)$ | 8. $(c+d)A=cA+dA$ |
| 4. $A+O=A$ (zero matrix $O$) | 9. $c(dA)=(cd)A$ |
| 5. $A+(-A)=O$ | 10. $1A=A$ |

These are the **vector space axioms**, so $M_{m\times n}$ is a vector space.

**Why they hold.** Each property reduces to a fact about real numbers, applied one entry at a time. For example, to prove property 7:

$$[c(A+B)]_{ij}=c(a_{ij}+b_{ij})=ca_{ij}+cb_{ij}=[cA+cB]_{ij}.$$

Both sides are $m\times n$ and agree in every entry, so they are equal.

**Worked example.** Solve $3(X+A)=X+B$ for $X$, where

$$A=\begin{bmatrix}1&0\\2&-1\end{bmatrix},\qquad B=\begin{bmatrix}7&4\\0&1\end{bmatrix}.$$

Distribute (property 7): $3X+3A=X+B$. Add $-X$ and $-3A$ to both sides, then regroup (properties 2–5): $2X=B-3A$. Multiply by $\tfrac12$ (properties 9 and 10):

$$X=\tfrac12(B-3A)=\tfrac12\begin{bmatrix}4&4\\-6&4\end{bmatrix}=\begin{bmatrix}2&2\\-3&2\end{bmatrix}.$$

**Problem-solving application.** To decide whether a *subset* $W$ of $M_{m\times n}$ is itself a vector space (a **subspace**), you need not recheck all ten properties. The arithmetic rules are inherited, so verify only that $O\in W$ and that $W$ is closed under addition and scalar multiplication.

* **Symmetric matrices** ($A^T=A$): $O^T=O$. If $A$ and $B$ are symmetric, then $(A+B)^T=A+B$ and $(cA)^T=cA$. This is a subspace.
* **Invertible $2\times2$ matrices:** $O$ is not invertible, so this is not a subspace. Closure also fails, since $I+(-I)=O$.
* **Matrices with $\det A=0$** ($2\times 2$): $O$ belongs, and scalar multiples stay in the set. However,

$$\begin{bmatrix}1&0\\0&0\end{bmatrix}+\begin{bmatrix}0&0\\0&1\end{bmatrix}=I,\quad \det I=1.$$

Closure under addition fails, so this is not a subspace.

**Strategy:** test $O$ first, then look for a small counterexample, and write a general proof only if none appears. Note that matrix *multiplication* is not among the ten properties; in general, $AB\neq BA$.
```
