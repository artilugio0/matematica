# Teorema 7.4


Sean $V$ un espacio vectorial de dimensión $n$, $B = \{v_1,\ \dots\ , v_n\}$ una base de $V$ y $P \in \mathbb{K}^{n \times n}$ una matriz inversible.

Existe una única base $B'$ de $V$ tal que $[v]_B = P \cdot [v]_{B'}$ y $[v]_{B'} = P^{-1} \cdot [v]_B$ para todo $v \in V$.

**Demostración**:

Sean los vectores $u_j$ tales que sus coordenadas en la base $B$ sean las columnas de $P$, entonces $u_j = \sum\limits_{i=1}^n (P)_{ij} \cdot v_i$, con $1 \leq j \leq n$.

Sea $B'$ el conjunto de los $u_j$, si $B'$ es linealmente independiente, entonces $B'$ es una base y, por su definición, $P$ será la matriz de cambio de base de $B'$ a $B$.

Para demostrar que $B'$ es linealmente independiente, si $x_1 \cdot u_1 +\ \dots\ + x_n \cdot u_n = o$, entonces por _Teorema 7.2_, $x_1 \cdot [u_1]_B +\ \dots\ + x_n \cdot [u_n]_B = [o]_B = O$, que puede expresarse como $P \cdot X = O$, con $(X)_{i1} = x_i$. Como $P$ es inversible, por _Teorema 3.10_, la única solución al sistema de ecuaciones es $X = O$, por lo tanto $x_1 =\ \dots\ = x_n = 0$. Entonces $B'$ es linealmente independiente y, por _Teorema 6.9_, es una base de $V$.

Por lo tanto $B'$ es la base tal que $P$ es la matriz de cambio de base de $B'$ a $B$.

Si hubiera otra base $C = \{c_1,\ \dots\ , c_n\}$ tal que $[v]_B = P \cdot [v]_C$ para todo $v \in V$, entonces $P \cdot [v]_{B'} = P \cdot [v]_C$, como $P$ es inversible, $[v]_{B'} = [v]_C$. Entonces $[c_i]_{B'} = [c_i]_C$ para $1 \leq i \leq n$, lo que implica que $[c_i]_{B'} = E_{i1}$ y por lo tanto $c_i = u_i$, por lo cual $B' = C$. Entonces, la base $B'$ es única.

## Tags

- algebra_lineal
- coordenadas
