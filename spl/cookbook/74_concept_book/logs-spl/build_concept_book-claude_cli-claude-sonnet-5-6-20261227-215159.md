# SPL Run: build_concept_book

- **Adapter:** claude_cli
- **Model:** claude-sonnet-5-6
- **Tokens:** 1027 in / 524 out
- **Latency:** 13453ms
- **Timestamp:** 2026-12-27 21:51:59

## Output

```output


---

## Matrix Equality

**Definition.** Matrices $A = [a_{ij}]$ and $B = [b_{ij}]$ are **equal**, written $A = B$, if and only if:

1. they have the same size, $m \times n$; and
2. $a_{ij} = b_{ij}$ for every $i = 1, \dots, m$ and $j = 1, \dots, n$.

Both conditions matter. The row matrix $\begin{bmatrix} 1 & 2 \end{bmatrix}$ and the column matrix $\begin{bmatrix} 1 \\ 2 \end{bmatrix}$ contain the same numbers, but they are not equal because their sizes differ. Likewise, two same-sized matrices are unequal if even one pair of corresponding entries differs.

The practical payoff is that **one $m \times n$ matrix equation is equivalent to $mn$ scalar equations**, which you can solve with ordinary algebra.

**Worked example.** Find $x$, $y$, and $z$ such that

$$\begin{bmatrix} x+y & 4 \\ 3z & x-y \end{bmatrix} = \begin{bmatrix} 7 & 4 \\ -12 & 1 \end{bmatrix}.$$

Both matrices are $2 \times 2$, so match entries position by position:

$$x+y = 7, \qquad 4 = 4, \qquad 3z = -12, \qquad x-y = 1.$$

Adding the first and last equations gives $2x = 8$, so $x = 4$. Then $y = 3$, and the third equation gives $z = -4$. Substituting these values reproduces every entry on the right.

**Problem-solving application.** Matrix equality also tests whether a system is *consistent* (has a solution). For which value of $k$ is there a solution to the following?

$$\begin{bmatrix} p+q & p-q \\ 2p & q \end{bmatrix} = \begin{bmatrix} 5 & 1 \\ k & 2 \end{bmatrix}$$

*Strategy:* there are four equations but only two unknowns, so solve two of them and check the rest.

- From $p+q=5$ and $p-q=1$, we get $p=3$ and $q=2$.
- The bottom-right entry requires $q=2$, which agrees.
- The bottom-left entry requires $k = 2p = 6$.

So a solution exists only when $k=6$. For any other $k$, no choice of $p$ and $q$ makes all four entries match, so the matrices cannot be equal.

**Your turn.** Find $a$ and $b$ if $\begin{bmatrix} a^2 & a+b \end{bmatrix} = \begin{bmatrix} 9 & 1 \end{bmatrix}$. Remember that every entry condition must hold at once. You should find two solution pairs: $(a,b) = (3,-2)$ and $(-3,4)$.
```
