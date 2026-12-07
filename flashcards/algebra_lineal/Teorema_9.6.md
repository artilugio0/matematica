# Teorema 9.6


Sean $V$ un espacio vectorial de dimensión finita, $U$ un espacio vectorial y $T: V \to U$ una transformación lineal.

$dim\ V = rango(T) + nulidad(T) = dim\ Im(T) + dim\ Nu(T)$

**Demostración**:

Sea $dim\ V = n$. Como $Nu(T)$ es un subespacio vectorial de $V$, entonces por _Teorema 6.14_, $dim\ Nu(T) \leq n$. Sea $\{v_1,\ \dots\ , v_k\}$ una base de $Nu(T)$, por _Teorema 6.12_, ese conjunto linealmente independiente puede extenderse a una base de $V$, sea $B = \{v_1,\ \dots\ , v_k, v_{k+1},\ \dots\ , v_n\}$ una base de $V$.

Sea $u \in Im(T)$, entonces existe $v \in V$ tal que $u = T(v)$. Expresando a $v$ como combinación lineal de los vectores de la base $B$ se tiene para ciertos $\alpha_1,\ \dots\ \alpha_n \in \mathbb{K}$:

$$
\begin{aligned}
T(v) &= T(\alpha_1 \cdot v_1 +\ \dots\ + \alpha_k \cdot v_k + \alpha_{k+1} \cdot v_{k+1} +\ \dots\ + \alpha_n \cdot v_n) \\
&= \alpha_1 \cdot T(v_1) +\ \dots\ + \alpha_k \cdot T(v_k) + \alpha_{k+1} \cdot T(v_{k+1}) +\ \dots\ + \alpha_n \cdot T(v_n) \\
&= \alpha_1 \cdot o +\ \dots\ + \alpha_k \cdot o + \alpha_{k+1} \cdot T(v_{k+1}) +\ \dots\ + \alpha_n \cdot T(v_n) \\
&= \alpha_{k+1} \cdot T(v_{k+1}) +\ \dots\ + \alpha_n \cdot T(v_n) \\
\end{aligned}
$$

Entonces $Im(T) = \langle T(v_{k+1}),\ \dots\ T(v_n) \rangle$.

Sean $\beta_{k+1},\ \dots\ \beta_n \in \mathbb{K}$ tales que $\beta_{k+1} \cdot T(v_{k+1}) +\ \dots\ + \beta_n \cdot T(v_n) = o$. Como $\beta_{k+1} \cdot T(v_{k+1}) +\ \dots\ + \beta_n \cdot T(v_n) = T(\beta_{k+1} \cdot v_{k+1} +\ \dots\ + \beta_n \cdot v_n) = o$, entonces $\beta_{k+1} \cdot v_{k+1} +\ \dots\ + \beta_n \cdot v_n \in Nu(T)$.

Luego, existen $\gamma_1,\ \dots\ , \gamma_k \in \mathbb{K}$ tales que $\gamma_1 \cdot v_1 +\ \dots\ + \gamma_k \cdot v_k = \beta_{k+1} \cdot v_{k+1} +\ \dots\ + \beta_n \cdot v_n$, que implica que $\gamma_1 \cdot v_1 +\ \dots\ + \gamma_k \cdot v_k - \beta_{k+1} \cdot v_{k+1} -\ \dots\ - \beta_n \cdot v_n = o$, y por ser todos los vectores linealmente independientes eso implica que $\beta_{k+1} =\ \dots\ = \beta_n = 0$.

Por lo tanto, $T(v_{k+1}),\ \dots\ , T(v_n)$ son linealmente independientes y forman una base de $Im(T)$.

Luego, $dim\ V =n$, $dim\ Nu(T) = k$, $dim\ Im(T) = n - k$. Por lo tanto $dim\ V = rango(T) + nulidad(T) = dim\ Im(T) + dim\ Nu(T)$.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
