# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 2821 in / 1851 out
- **Latency:** 52166ms
- **Timestamp:** 2026-12-27 23:11:56

## Output

```output


---

## Matrix

**Definition.** A *matrix* is a rectangular array of numbers arranged in $m$ rows and $n$ columns. We say it has size $m \times n$. The entry in row $i$, column $j$ is written $a_{ij}$:

$$A = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix}$$

A linear system of $m$ equations in $n$ unknowns has a **coefficient matrix** $A$ ($m \times n$) and a constant vector $\mathbf{b}$ ($m \times 1$). Joining them gives the **augmented matrix** $[A \mid \mathbf{b}]$, of size $m \times (n+1)$.

Three **elementary row operations** preserve the solution set: swapping two rows, multiplying a row by a nonzero number, and adding a multiple of one row to another. Each is reversible, so no solutions are gained or lost.

**Worked example.** Solve

$$\begin{aligned} x + 2y &= 8 \\ 3x - y &= 3 \end{aligned}$$

Encode the system, then eliminate $x$ from row 2 using $R_2 \to R_2 - 3R_1$:

$$\left[\begin{array}{cc|c} 1 & 2 & 8 \\ 3 & -1 & 3 \end{array}\right] \to \left[\begin{array}{cc|c} 1 & 2 & 8 \\ 0 & -7 & -21 \end{array}\right]$$

Row 2 says $-7y = -21$, so $y = 3$. Row 1 then gives $x = 8 - 2(3) = 2$. Check in the second equation: $3(2) - 3 = 3$. ✓

```mermaid
flowchart LR
    A["Linear system"] --> B["Augmented matrix"]
    B --> C["Row operations"]
    C --> D["Triangular form"]
    D --> E["Back-substitution"]
    E --> F["Solution"]
```
*Solving a linear system with a matrix (here, one with a unique solution).*

**Problem-solving application.** A theater sells adult tickets for \$12 and student tickets for \$8. It sells 200 tickets for \$2,000. How many of each were sold?

Let $a$ and $s$ be the numbers of adult and student tickets. One equation counts tickets and the other counts dollars:

$$\left[\begin{array}{cc|c} 1 & 1 & 200 \\ 12 & 8 & 2000 \end{array}\right] \xrightarrow{R_2 - 12R_1} \left[\begin{array}{cc|c} 1 & 1 & 200 \\ 0 & -4 & -400 \end{array}\right]$$

Thus $s = 100$ and $a = 100$.

**Reading the outcome.** Elimination also reveals when there is no unique answer. A row $[0 \;\cdots\; 0 \mid c]$ with $c \neq 0$ claims $0 = c$, so the system has **no solution**. If no such row appears but there are fewer pivots (leading nonzero entries) than unknowns, there are **infinitely many solutions**.

**Try it:** For what value of $k$ does the system $x + 2y = 4$, $3x + 6y = k$ have solutions? Apply $R_2 - 3R_1$ and interpret the last row. (Answer: $k = 12$, giving infinitely many.)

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

## Diagonal Matrix

A **diagonal matrix** is a square matrix $D=[d_{ij}]$ with $d_{ij}=0$ whenever $i\neq j$. We write it as $D=\operatorname{diag}(d_1,\dots,d_n)$. The diagonal entries may be any numbers, including zero, so both the identity matrix and the zero matrix are diagonal.

Diagonal matrices matter because they act on each coordinate independently: $(D\mathbf{x})_i=d_ix_i$.

**Product rule.** If $D=\operatorname{diag}(d_i)$ and $E=\operatorname{diag}(e_i)$, then $DE=\operatorname{diag}(d_ie_i)$.

*Proof.* $(DE)_{ij}=\sum_k d_{ik}e_{kj}$. Only the $k=i$ term can involve a nonzero $d_{ik}$, so $(DE)_{ij}=d_ie_{ij}$. This equals $d_ie_i$ when $i=j$ and $0$ otherwise. $\blacksquare$

It follows that $D^m=\operatorname{diag}(d_i^m)$ for every positive integer $m$. Also, $\det D=d_1d_2\cdots d_n$, the eigenvalues are the $d_i$, and $D$ is invertible exactly when every $d_i\neq0$, with $D^{-1}=\operatorname{diag}(1/d_i)$.

### Worked Example

Let $D=\operatorname{diag}(2,-1,3)$ and $\mathbf{x}=(4,5,1)^T$.

- $D\mathbf{x}=(8,-5,3)^T$
- $D^4=\operatorname{diag}(16,1,81)$
- $\det D=(2)(-1)(3)=-6$
- $D^{-1}=\operatorname{diag}\left(\tfrac12,-1,\tfrac13\right)$

No row reduction is needed.

### Problem-Solving Application

**Problem.** A system evolves by $\mathbf{x}_{n+1}=A\mathbf{x}_n$, where

$$A=\begin{bmatrix}4&1\\2&3\end{bmatrix},\qquad \mathbf{x}_0=\begin{bmatrix}4\\1\end{bmatrix}.$$

Find a formula for $\mathbf{x}_n$.

**Strategy.** Change coordinates so that $A$ becomes diagonal.

1. Solving $\det(A-\lambda I)=0$ gives eigenvalues $5$ and $2$, with eigenvectors $(1,1)^T$ and $(1,-2)^T$.
2. Put the eigenvectors in the columns of $P$. Then $A=PDP^{-1}$ with $D=\operatorname{diag}(5,2)$.
3. The inner factors $P^{-1}P$ cancel, so $A^n=PD^nP^{-1}$.
4. The new coordinates $\mathbf{c}=P^{-1}\mathbf{x}_0$ satisfy $c_1+c_2=4$ and $c_1-2c_2=1$, so $\mathbf{c}=(3,1)^T$.
5. Therefore

$$\mathbf{x}_n=PD^n\mathbf{c}=3\cdot5^n\begin{bmatrix}1\\1\end{bmatrix}+2^n\begin{bmatrix}1\\-2\end{bmatrix}.$$

**Check.** At $n=1$, the formula gives $(17,11)^T$, which matches $A\mathbf{x}_0$.

**Takeaway.** When a problem involves repeated matrix multiplication, check whether the matrix is *diagonalizable*. Not every matrix is, but when one is, a coupled system splits into independent scalar problems.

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

## Diagonalizable Matrix

An $n \times n$ matrix $A$ is **diagonalizable** if there is an invertible matrix $P$ and a diagonal matrix $D$ such that

$$A = PDP^{-1}.$$

**Theorem.** $A$ is diagonalizable if and only if it has $n$ linearly independent eigenvectors.

*Proof.* Since $P$ is invertible, $A = PDP^{-1}$ is equivalent to $AP = PD$. If $P$ has columns $\mathbf{v}_i$ and $D$ has diagonal entries $\lambda_i$, then comparing columns of $AP = PD$ gives $A\mathbf{v}_i = \lambda_i\mathbf{v}_i$. A square matrix $P$ is invertible exactly when its columns are linearly independent, so such a $P$ exists precisely when $A$ has $n$ independent eigenvectors. $\blacksquare$

Because eigenvectors belonging to distinct eigenvalues are independent, $n$ distinct eigenvalues *guarantee* diagonalizability. Repeated eigenvalues require a closer check.

### Worked Example

Diagonalize $A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$.

1. **Find eigenvalues.** $\det(A - \lambda I) = \lambda^2 - 7\lambda + 10 = 0$, so $\lambda = 5, 2$.
2. **Find eigenvectors.** Solving $(A - \lambda I)\mathbf{v} = \mathbf{0}$ gives $\mathbf{v}_1 = (1,1)^T$ for $\lambda=5$ and $\mathbf{v}_2 = (1,-2)^T$ for $\lambda = 2$.
3. **Assemble**, keeping the same order in $P$ and $D$:

$$P = \begin{pmatrix} 1 & 1 \\ 1 & -2 \end{pmatrix}, \quad D = \begin{pmatrix} 5 & 0 \\ 0 & 2 \end{pmatrix}, \quad P^{-1} = \frac{1}{3}\begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix}.$$

### Problem-Solving Application

**Problem:** Find a formula for $A^k$.

In the product $(PDP^{-1})(PDP^{-1})\cdots(PDP^{-1})$, every inner $P^{-1}P$ cancels, leaving $A^k = PD^kP^{-1}$. Powering a diagonal matrix only requires powering its entries, so

$$A^k = \frac{1}{3}\begin{pmatrix} 2\cdot 5^k + 2^k & 5^k - 2^k \\ 2\cdot 5^k - 2^{k+1} & 5^k + 2^{k+1} \end{pmatrix}.$$

Check $k=1$: the formula returns $A$. This technique solves linear recurrences $\mathbf{x}_{k+1} = A\mathbf{x}_k$, including population models and Markov chains with diagonalizable transition matrices.

**Watch for failure.** $B = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ has the repeated eigenvalue $\lambda = 2$. However, $(B - 2I)\mathbf{v} = \mathbf{0}$ forces $v_2 = 0$, giving only one independent eigenvector. Therefore $B$ is **not** diagonalizable. In general, each eigenvalue's number of independent eigenvectors (*geometric multiplicity*) must equal its number of appearances as a root (*algebraic multiplicity*), with all eigenvalues lying in the number system you are using.

---

## Eigenvalue Eigenvector

**Definition.** A nonzero vector $\mathbf{x}$ is an **eigenvector** of a square matrix $A$ with **eigenvalue** $\lambda$ if

$$A\mathbf{x} = \lambda\mathbf{x}.$$

Multiplying by $A$ usually changes a vector's direction. An eigenvector stays on the same line through the origin and is only scaled by $\lambda$ (reversed if $\lambda<0$, sent to zero if $\lambda=0$).

**Finding them.** Rewrite the equation as $(A-\lambda I)\mathbf{x}=\mathbf{0}$. A nonzero solution exists exactly when $A-\lambda I$ is not invertible, so the eigenvalues are the roots of the **characteristic equation**

$$\det(A-\lambda I)=0.$$

For each root, solve $(A-\lambda I)\mathbf{x}=\mathbf{0}$ to get its eigenvectors. Any nonzero multiple of an eigenvector is also an eigenvector.

**Worked example.** Let $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$. Then

$$\det(A-\lambda I)=(4-\lambda)(3-\lambda)-2=(\lambda-5)(\lambda-2)=0,$$

so $\lambda_1=5$ and $\lambda_2=2$.

- For $\lambda_1=5$: $-x_1+x_2=0$, giving $\mathbf{v}_1=(1,1)^T$.
- For $\lambda_2=2$: $2x_1+x_2=0$, giving $\mathbf{v}_2=(1,-2)^T$.

Check: $A\mathbf{v}_1=(5,5)^T=5\mathbf{v}_1$.

**Problem-solving application.** Each year, 10% of City A's residents move to City B, and 20% of City B's residents move to City A. City A starts with 300 people and City B with 600. When does City A first exceed 500?

The model is $\mathbf{p}_{k+1}=M\mathbf{p}_k$, where $M=\begin{pmatrix}0.9&0.2\\0.1&0.8\end{pmatrix}$.

1. **Eigenpairs:** $\lambda=1$ with $(2,1)^T$, and $\lambda=0.7$ with $(1,-1)^T$.
2. **Decompose the start:** $\mathbf{p}_0=300(2,1)^T-300(1,-1)^T$.
3. **Evolve each piece:** Applying $M$ repeatedly just multiplies each eigenvector by its eigenvalue:

$$\mathbf{p}_k=300\begin{pmatrix}2\\1\end{pmatrix}-300(0.7)^k\begin{pmatrix}1\\-1\end{pmatrix}.$$

4. **Solve:** City A has $600-300(0.7)^k>500$ when $(0.7)^k<\tfrac13$, or $k>\ln 3/\ln(1/0.7)\approx 3.08$. City A first exceeds 500 after **4 years**.

The formula also reveals the long-term behavior. Since $(0.7)^k\to 0$, the populations approach $(600,300)$. The eigenvector with $\lambda=1$ gives the steady state, while $\lambda=0.7$ controls how quickly the system approaches it.

**Strategy:** For repeated multiplication by $A$, try writing the starting vector as a combination of eigenvectors. This works for every starting vector when an $n\times n$ matrix has $n$ linearly independent eigenvectors, but not every matrix does.

---

## Diagonalization Characterization

An $n \times n$ matrix $A$ over a field $F$ (such as $\mathbb{R}$ or $\mathbb{C}$) is **diagonalizable** if $A = PDP^{-1}$ for some invertible matrix $P$ and diagonal matrix $D$, both with entries in $F$.

**Theorem.** $A$ is diagonalizable if and only if $A$ has $n$ linearly independent eigenvectors.

**Proof.** Let $P$ have columns $v_1, \dots, v_n$ and let $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$. Comparing columns,

$$AP = PD \iff Av_i = \lambda_i v_i \text{ for every } i.$$

If $A = PDP^{-1}$, then $AP = PD$. Since $P$ is invertible, its columns are linearly independent (hence nonzero), so they are $n$ independent eigenvectors. Conversely, given $n$ independent eigenvectors, use them as the columns of $P$. Then $AP = PD$ and $P$ is invertible, so $A = PDP^{-1}$. $\blacksquare$

### Worked Example

Let $A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$. The characteristic equation is $\lambda^2 - 7\lambda + 10 = 0$, so $\lambda = 5, 2$. Solving $(A - \lambda I)v = 0$ gives $v_1 = (1,1)^T$ and $v_2 = (1,-2)^T$. These are independent, so

$$P = \begin{pmatrix} 1 & 1 \\ 1 & -2 \end{pmatrix}, \qquad D = \begin{pmatrix} 5 & 0 \\ 0 & 2 \end{pmatrix}.$$

The order of the eigenvalues in $D$ must match the order of the eigenvectors in $P$. The payoff is that powers become easy: $A^k = PD^kP^{-1}$, where $D^k = \operatorname{diag}(5^k, 2^k)$.

### Problem-Solving Application

**Problem.** For which values of $k$ is $B$ diagonalizable?

$$B = \begin{pmatrix} 2 & k & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{pmatrix}$$

**Strategy.** Eigenvectors from distinct eigenvalues are independent, so count the independent eigenvectors available for each eigenvalue and check whether the total reaches $n$.

**Solution.** $B$ is triangular, so its eigenvalues are $2, 2, 3$. The eigenvalue $3$ contributes one independent eigenvector. For $\lambda = 2$,

$$B - 2I = \begin{pmatrix} 0 & k & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$

- If $k = 0$, the rank is $1$, so the null space has dimension $3 - 1 = 2$. The total is $2 + 1 = 3$, and $B$ is diagonalizable.
- If $k \neq 0$, the rank is $2$, so the null space has dimension $1$. The total is only $2$, and $B$ is **not** diagonalizable.

**Takeaway.** A repeated eigenvalue does not by itself rule out diagonalization. What matters is whether its *geometric multiplicity* (the dimension of its eigenspace) equals its *algebraic multiplicity* (the number of times it is a root). Having $n$ distinct eigenvalues guarantees diagonalizability, but it is not required.

---

## Matrix Power Via Diagonalization

A square matrix $A$ is **diagonalizable** if $A = SDS^{-1}$, where the columns of $S$ are linearly independent eigenvectors of $A$ and $D$ is the diagonal matrix of the corresponding eigenvalues, in the same order.

**Theorem.** If $A = SDS^{-1}$, then $A^k = SD^kS^{-1}$ for every integer $k \ge 1$.

**Proof.** The case $k=1$ is given. If the formula holds for $k$, then

$$A^{k+1} = A^kA = (SD^kS^{-1})(SDS^{-1}) = SD^k(S^{-1}S)DS^{-1} = SD^{k+1}S^{-1}. \qquad \blacksquare$$

The payoff is that $D^k$ only requires raising each diagonal entry $\lambda_i$ to the $k$th power. Instead of repeated matrix multiplication, you compute scalar powers and then multiply by $S$ and $S^{-1}$.

### Worked Example

Find $A^k$ for $A = \begin{pmatrix}4&1\\2&3\end{pmatrix}$.

**Eigenvalues:** $\det(A-\lambda I) = \lambda^2-7\lambda+10 = 0$, so $\lambda = 5, 2$.

**Eigenvectors:** $(1,1)^T$ for $\lambda=5$ and $(1,-2)^T$ for $\lambda=2$. Therefore

$$S=\begin{pmatrix}1&1\\1&-2\end{pmatrix},\quad D=\begin{pmatrix}5&0\\0&2\end{pmatrix},\quad S^{-1}=\frac13\begin{pmatrix}2&1\\1&-1\end{pmatrix}.$$

**Multiply:**

$$A^k = SD^kS^{-1} = \frac13\begin{pmatrix}2\cdot5^k+2^k & 5^k-2^k\\ 2\cdot5^k-2^{k+1} & 5^k+2^{k+1}\end{pmatrix}.$$

**Check:** setting $k=1$ recovers $A$.

### Problem-Solving Application

**Problem:** Find a closed formula for the Fibonacci numbers, where $F_0=0$, $F_1=1$, and $F_{k+1}=F_k+F_{k-1}$.

**Model it as a matrix power.** Let $Q=\begin{pmatrix}1&1\\1&0\end{pmatrix}$. By induction,

$$Q^k=\begin{pmatrix}F_{k+1}&F_k\\F_k&F_{k-1}\end{pmatrix}.$$

**Diagonalize.** The characteristic equation $\lambda^2-\lambda-1=0$ gives $\varphi=\frac{1+\sqrt5}{2}$ and $\psi=\frac{1-\sqrt5}{2}$, with eigenvectors $(\varphi,1)^T$ and $(\psi,1)^T$.

**Extract the needed entry.** You don't need all of $Q^k$. The lower-left entry of $SD^kS^{-1}$ is

$$F_k=\frac{\varphi^k-\psi^k}{\sqrt5}.$$

For $k=10$, this gives $F_{10}=55$.

**Interpret.** Since $|\psi|<1$, the $\psi^k$ term fades, so $F_k$ grows like $\varphi^k/\sqrt5$.

**Watch the limits.** Not every matrix is diagonalizable: $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ has only one independent eigenvector. Also, floating-point powers of irrational eigenvalues accumulate rounding error. For exact large Fibonacci numbers, apply the recurrence $F_{k+1}=F_k+F_{k-1}$ using integer arithmetic.

---

## Payoff

**Definition.** If $A$ is an $n \times n$ matrix with $n$ linearly independent eigenvectors, then $A = PDP^{-1}$, where the columns of $P$ are those eigenvectors and $D=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$ holds the matching eigenvalues. Then for every integer $k \ge 0$,

$$A^k = PD^kP^{-1}, \qquad D^k=\operatorname{diag}(\lambda_1^k,\dots,\lambda_n^k).$$

*Proof.* In $(PDP^{-1})(PDP^{-1})\cdots(PDP^{-1})$, each interior $P^{-1}P$ collapses to $I$, leaving $k$ copies of $D$. The case $k=0$ gives $I$. $\square$

This is the natural endpoint because it uses everything before it: matrix multiplication, inverses, eigenvalues, eigenvectors and bases. It turns repeated, coupled multiplication into independent scalar powers: change to eigen-coordinates, scale each axis, and change back.

**Worked example.** Let $A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$. Its eigenpairs are $\lambda=3$ with $(1,1)^T$ and $\lambda=1$ with $(1,-1)^T$. Therefore

$$A^k=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}\begin{pmatrix}3^k&0\\0&1\end{pmatrix}\begin{pmatrix}1&1\\1&-1\end{pmatrix}=\frac12\begin{pmatrix}3^k+1&3^k-1\\3^k-1&3^k+1\end{pmatrix}.$$

Setting $k=1$ recovers $A$, a quick check worth making every time.

**Application: Fibonacci closed form.** With $F_0=0$ and $F_1=1$, the recurrence $F_{k+1}=F_k+F_{k-1}$ becomes a matrix power:

$$\begin{pmatrix}F_{k+1}\\F_k\end{pmatrix}=M^k\begin{pmatrix}1\\0\end{pmatrix},\qquad M=\begin{pmatrix}1&1\\1&0\end{pmatrix}.$$

The characteristic equation $\lambda^2-\lambda-1=0$ has roots $\varphi=\frac{1+\sqrt5}{2}$ and $\psi=\frac{1-\sqrt5}{2}$, with eigenvectors $(\varphi,1)^T$ and $(\psi,1)^T$. Writing the starting vector in this basis gives

$$\begin{pmatrix}1\\0\end{pmatrix}=\frac{1}{\sqrt5}\left[\begin{pmatrix}\varphi\\1\end{pmatrix}-\begin{pmatrix}\psi\\1\end{pmatrix}\right].$$

Applying $M^k$ multiplies these pieces by $\varphi^k$ and $\psi^k$. Reading the second component yields **Binet's formula**:

$$F_k=\frac{\varphi^k-\psi^k}{\sqrt5}.$$

**Your turn.** Explore Binet's formula in depth. Since $|\psi|<1$, show that $F_k$ is the integer nearest $\varphi^k/\sqrt5$, and use this to find how many digits $F_{100}$ has. Then compare computing $F_k$ by floating-point Binet with repeated squaring of $M$, which needs only $O(\log k)$ matrix multiplications in exact integer arithmetic. At what $k$ does your floating-point answer first go wrong, and why? Finally, try the recurrence $G_{k+1}=2G_k-G_{k-1}$. Its matrix cannot be diagonalized, so what should replace $D$?
```
