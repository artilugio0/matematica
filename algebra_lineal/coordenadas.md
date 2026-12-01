# Base ordenada

Sea $V$ un espacio vectorial de dimensión $n$, la lista ordenada $v_1,\ \dots\ , v_n$ es una base ordenada de $V$ si y solo si el conjunto $\{v_1,\ \dots\ , v_n\}$ es una base de $V$.

Cuando el contexto esté claro y el orden de los vectores de la base sea importante, se dirá simplemente que $\{v_1,\ \dots\ , v_n\}$ es una base de $V$ respetando el orden en el que aparecen listados los vectores.


# Coordenadas

Sean $V$ un espacio vectorial de dimensión $n$, $B = \{v_1,\ \dots\ , v_n\}$ una base de $V$ y $v \in V$.

$\alpha_1,\ \dots\ , \alpha_n \in \mathbb{K}$ son las coordenadas de $v$ en la base $B$ si y solo si $v = \alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n$.

Se define el vector de coordenadas de $v$ en la base $B$ como $(\alpha_1,\ \dots\ , \alpha_n) \in \mathbb{K}^{n}$.

Se define a la matriz de coordenadas de $v$ en la base $B$ como

$$
\begin{aligned}
\begin{bmatrix}
v
\end{bmatrix}_B = 
\begin{bmatrix}
\alpha_1 \\
\vdots \\
\alpha_n \\
\end{bmatrix}
\end{aligned}
\in \mathbb{K}^{n \times 1}
$$


# Teorema 7.1

Sean $V$ un espacio vectorial de dimensión $n$, $B = \{v_1,\ \dots\ , v_n\}$ una base de $V$.

Para todo $v \in V$ sus coordenadas en la base $B$ existen y son únicas.

**Demostración**:

Como $B$ es una base de $V$, entonces existen $\alpha_1,\ \dots\ , \alpha_n \in \mathbb{K}$ tales que $v = \alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n$.

Sean $\beta_1,\ \dots\ , \beta_n$ tales que $v = \beta_1 \cdot v_1 +\ \dots\ + \beta_n \cdot v_n$, entonces $\alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n = \beta_1 \cdot v_1 +\ \dots\ + \beta_n \cdot v_n$. Por lo tanto $(\alpha_1 - \beta_1) \cdot v_1 +\ \dots\ + (\alpha_n - \beta_n) \cdot v_n = o$. Como $B$ es una base, $v_1,\ \dots\ , v_n$ son linealmente independientes, lo que implica que $\alpha_1 - \beta_1 =\ \dots\ = \alpha_n - \beta_n = 0$, es decir, $\alpha_1 = \beta_1,\ \dots\ , \alpha_n = \beta_n$. Por lo tanto, las coordenadas son únicas.


# Teorema 7.2

Sean $V$ un espacio vectorial de dimensión $n$, $B = \{v_1,\ \dots\ , v_n\}$ una base de $V$, $v, u \in V$, y $\alpha, \beta \in \mathbb{K}$.

$[\alpha \cdot v + \beta \cdot u]_B = \alpha \cdot [v]_B + \beta \cdot [u]_B$. 

**Demostración**:

Si $v = \alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n$ y $u = \beta_1 \cdot v_1 +\ \dots\ + \beta_n \cdot v_n$, entonces

$$
\begin{aligned}
\alpha \cdot v + \beta \cdot u &= \alpha \cdot (\alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n) + \beta \cdot (\beta_1 \cdot v_1 +\ \dots\ + \beta_n \cdot v_n) \\
&= (\alpha \cdot \alpha_1 + \beta \cdot \beta_1) \cdot v_1 +\ \dots\ + (\alpha \cdot \alpha_n + \beta \cdot \beta_n) \cdot v_n \\
\end{aligned}
$$

Por lo tanto, $[\alpha \cdot v + \beta \cdot u]_B = \alpha \cdot [v]_B + \beta \cdot [u]_B$. 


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


# Teorema 7.4

Sean $V$ un espacio vectorial de dimensión $n$, $B = \{v_1,\ \dots\ , v_n\}$ una base de $V$ y $P \in \mathbb{K}^{n \times n}$ una matriz inversible.

Existe una única base $B'$ de $V$ tal que $[v]_B = P \cdot [v]_{B'}$ y $[v]_{B'} = P^{-1} \cdot [v]_B$ para todo $v \in V$.

**Demostración**:

Sean los vectores $u_j$ tales que sus coordenadas en la base $B$ sean las columnas de $P$, entonces $u_j = \sum\limits_{i=1}^n (P)_{ij} \cdot v_i$, con $1 \leq j \leq n$.

Sea $B'$ el conjunto de los $u_j$, si $B'$ es linealmente independiente, entonces $B'$ es una base y, por su definición, $P$ será la matriz de cambio de base de $B'$ a $B$.

Para demostrar que $B'$ es linealmente independiente, si $x_1 \cdot u_1 +\ \dots\ + x_n \cdot u_n = o$, entonces por _Teorema 7.2_, $x_1 \cdot [u_1]_B +\ \dots\ + x_n \cdot [u_n]_B = [o]_B = O$, que puede expresarse como $P \cdot X = O$, con $(X)_{i1} = x_i$. Como $P$ es inversible, por _Teorema 3.10_, la única solución al sistema de ecuaciones es $X = O$, por lo tanto $x_1 =\ \dots\ = x_n = 0$. Entonces $B'$ es linealmente independiente y, por _Teorema 6.9_, es una base de $V$.

Por lo tanto $B'$ es la base tal que $P$ es la matriz de cambio de base de $B'$ a $B$.

Si hubiera otra base $C = \{c_1,\ \dots\ , c_n\}$ tal que $[v]_B = P \cdot [v]_C$ para todo $v \in V$, entonces $P \cdot [v]_{B'} = P \cdot [v]_C$, como $P$ es inversible, $[v]_{B'} = [v]_C$. Entonces $[c_i]_{B'} = [c_i]_C$ para $1 \leq i \leq n$, lo que implica que $[c_i]_{B'} = E_{i1}$ y por lo tanto $c_i = u_i$, por lo cual $B' = C$. Entonces, la base $B'$ es única.
