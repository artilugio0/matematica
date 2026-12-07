# Teorema 9.3


Sean $V, U$ dos espacios vectoriales sobre el mismo cuerpo $\mathbb{K}$, $B = \{v_1,\ \dots\ , v_n\}$ una base de $V$ y $u_1,\ \dots\ , u_n \in U$.

Existe una única transformación lineal $T$ tal que $T(v_i) = u_i$, con $1 \leq i \leq n$.

**Demostración**

Sea $v \in V$, existen $\alpha_1,\ \dots\ , \alpha_n$ únicos tales que $v = \alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n$.

Se define:

$$
\begin{aligned}
T(v) &= \alpha_1 \cdot u_1 +\ \dots\ + \alpha_n \cdot u_n \\
\end{aligned}
$$

$T$ es una función bien definida ya que, por _Teorema 7.1_, los $\alpha_i$ existen y son únicos para todo $v \in V$.

Por su definición se cumple $T(v_i) = u_i$.

Por otro lado, sean $v, w \in V$, tales que $v = \alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n$ y $w = \gamma_1 \cdot v_1 +\ \dots\ + \gamma_n \cdot v_n$, y $\beta \in \mathbb{K}$.

$$
\begin{aligned}
T(\beta \cdot v + w) &= T \left(\beta \cdot (\alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n) + (\gamma_1 \cdot v_1 +\ \dots\ + \gamma_n \cdot v_n) \right) \\
&= T(\beta \cdot \alpha_1 \cdot v_1 +\ \dots\ + \beta \cdot \alpha_n \cdot v_n + \gamma_1 \cdot v_1 +\ \dots\ + \gamma_n \cdot v_n) \\
&= T \left((\beta \cdot \alpha_1 + \gamma_1) \cdot v_1 +\ \dots\ + (\beta \cdot \alpha_n + \gamma_n) \cdot v_n \right) \\
&= (\beta \cdot \alpha_1 + \gamma_1) \cdot u_1 +\ \dots\ + (\beta \cdot \alpha_n + \gamma_n) \cdot u_n \\
&= \beta \cdot (\alpha_1 \cdot u_1 +\ \dots\ + \alpha_n \cdot u_n) + (\gamma_1 \cdot u_1 +\ \dots\ + \gamma_n \cdot u_n) \\
&= \beta \cdot T(v) + T(w) \\
\end{aligned}
$$

Por _Teorema 9.1_, $T$ es una transformación lineal.

Sea $T': V \to U$ una transformación lineal tal que $T'(v_i) = u_i$. Sea $v \in V$, tal que $v = \alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n$, entonces:

$$
\begin{aligned}
T'(v) &= T'(\alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n) \\
&= \alpha_1 \cdot u_1 +\ \dots\ + \alpha_n \cdot u_n \\
&= \alpha_1 \cdot T(v_1) +\ \dots\ + \alpha_n \cdot T(v_n) \\
&= T(\alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n) \\
&= T(v) \\
\end{aligned}
$$

Por lo tanto $T = T'$, y $T$ es única.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
