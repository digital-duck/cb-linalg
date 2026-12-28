# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1036 in / 622 out
- **Latency:** 16212ms
- **Timestamp:** 2026-12-27 21:43:05

## Output

```output


---

## Standard Unit Vectors

**Definition.** In $\mathbb{R}^n$, the **standard unit vector** $\mathbf{e}_j$ (for $j = 1, \dots, n$) has a $1$ in position $j$ and $0$ elsewhere. Its $i$-th entry is the Kronecker delta:
$$(\mathbf{e}_j)_i = \delta_{ij} = \begin{cases} 1 & i = j \\ 0 & i \neq j \end{cases}$$

These vectors are the columns of the identity matrix, $I_n = [\,\mathbf{e}_1 \; \mathbf{e}_2 \; \cdots \; \mathbf{e}_n\,]$. Each has length $1$, and distinct ones are perpendicular: $\mathbf{e}_i \cdot \mathbf{e}_j = \delta_{ij}$.

**Theorem.** Every $\mathbf{x} \in \mathbb{R}^n$ can be written in exactly one way as a linear combination of $\mathbf{e}_1, \dots, \mathbf{e}_n$.

*Proof.* For any scalars $c_j$, the sum $\sum_j c_j \mathbf{e}_j$ has $i$-th entry $\sum_j c_j \delta_{ij} = c_i$. So the sum equals $\mathbf{x}$ if and only if $c_i = x_i$ for every $i$. $\blacksquare$

Thus the standard unit vectors form a **basis** for $\mathbb{R}^n$. Two consequences make them powerful tools:

- $\mathbf{e}_j \cdot \mathbf{x} = x_j$ (they extract components).
- $A\mathbf{e}_j$ is the $j$-th column of the matrix $A$.

**Worked example.** Write $\mathbf{x} = (4, -2, 7)$ in terms of standard unit vectors, and find $A\mathbf{e}_2$ for
$$A = \begin{bmatrix} 1 & 5 & 0 \\ 3 & -1 & 2 \\ 6 & 4 & 8 \end{bmatrix}.$$

Reading off the components gives $\mathbf{x} = 4\mathbf{e}_1 - 2\mathbf{e}_2 + 7\mathbf{e}_3$. Since $\mathbf{e}_2 = (0,1,0)$, the product $A\mathbf{e}_2$ selects the second column: $(5, -1, 4)$. Similarly, $\mathbf{e}_3 \cdot \mathbf{x} = 7$.

**Problem-solving application.** *A linear transformation $T: \mathbb{R}^2 \to \mathbb{R}^3$ satisfies $T(1,0) = (2,1,0)$ and $T(0,1) = (-1,3,5)$. Find $T(3,4)$ and a formula for $T$.*

**Strategy:** A linear map is completely determined by what it does to the standard unit vectors, because
$$T(\mathbf{x}) = T\Big(\sum_j x_j \mathbf{e}_j\Big) = \sum_j x_j T(\mathbf{e}_j).$$

So place the images $T(\mathbf{e}_j)$ in the columns of a matrix:
$$A = \begin{bmatrix} 2 & -1 \\ 1 & 3 \\ 0 & 5 \end{bmatrix}.$$

Then $T(3,4) = 3(2,1,0) + 4(-1,3,5) = (2, 15, 20)$, and in general
$$T(x_1, x_2) = (2x_1 - x_2,\; x_1 + 3x_2,\; 5x_2).$$

**Takeaway:** To find the matrix of any linear transformation, ask where each $\mathbf{e}_j$ goes. For example, a $90^\circ$ counterclockwise rotation sends $\mathbf{e}_1 \to \mathbf{e}_2$ and $\mathbf{e}_2 \to -\mathbf{e}_1$, so its matrix is $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$.
```
