# Teorema 7.3


Sean $V$ un espacio vectorial de dimensión $n$, $B = \{v_1,\ \dots\ , v_n\}$ y $B' = \{v'_1,\ \dots\ , v'_n\}$ bases de $V$.

Existe una única matriz inversible $P \in \mathbb{K}^{n \times n}$ tal que $[v]_B = P \cdot [v]_{B'}$ y $[v]_{B'} = P^{-1} \cdot [v]_B$ para todo $v \in V$.

Las columnas de $P$ son: $P_j = [v'_j]_B$.

**Demostración**:

Sea $v \in V$, y $\alpha'_1,\ \dots\ , \alpha'_n$ las coordenadas de $v$ en la base $B'$, y $\alpha_{1j},\ \dots\ , \alpha_{nj}$ las coordenadas de $v'_j$ en la base $B$, entonces:

$$
\begin{aligned}
v &= \alpha'_1 \cdot v'_1 +\ \dots\ + \alpha'_n \cdot v'_n \\
&= \alpha'_1 \cdot (\alpha_{11} \cdot v_1 +\ \dots\ + \alpha_{n1} \cdot v_n) +\ \dots\ + \alpha'_n \cdot (\alpha_{1n} \cdot v_1 +\ \dots\ + \alpha_{nn} \cdot v_n) \\
&= (\alpha_{11} \cdot \alpha'_1 +\ \dots\ + \alpha_{1n} \cdot \alpha'_n) \cdot v_1 +\ \dots\ + (\alpha_{n1} \cdot \alpha'_1 +\ \dots\ + \alpha_{nn} \cdot \alpha'_n) \cdot v_n \\
\end{aligned}
$$

Por lo tanto, $([v]_B)_{i1} = \sum\limits_{k = 1}^n \alpha_{ik} \cdot \alpha'_k$.

Sea $P \in \mathbb{K}^{n \times n}$ tal que $(P)_{ij} = \alpha_{ij}$, entonces $[v]_B = P \cdot [v]_{B'}$, donde se cumple que la columna $j$ de $P$ es $P_j = [v'_j]_B$.

De la misma manera puede encontrarse una matriz $P'$ tal que $[v]_{B'} = P' \cdot [v]_B$. Luego, $[v]_B = P \cdot P' \cdot [v]_{B}$ se cumple para todo $v$, por lo que $X = P \cdot P' \cdot X$ para todo $X \in \mathbb{K}^{n \times 1}$. Por _Teorema 2.14_, $P \cdot P' = I_n$.
 Entonces, por _Teorema 3.15_, $P$ es inversible, $P^{-1} = P'$ y $[v]_{B'} = P^{-1} \cdot [v]_B$.

Sea $Q \in \mathbb{K}^{n \times n}$ tal que $[v]_B = Q \cdot [v]_{B'}$ para todo $v$, entonces $[v]_B = Q \cdot [v]_{B'} = Q \cdot P^{-1} \cdot [v]_B$ para todo $v$. Por _Teorema 2.14_, $Q \cdot P^{-1} = I_n$, luego por _Teorema 3.15_, $Q$ es inversible y $Q = (P^{-1})^{-1} = P$. Por lo tanto, $P$ es única.

## Tags

- algebra_lineal
- coordenadas
