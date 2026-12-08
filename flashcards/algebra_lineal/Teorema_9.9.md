# Teorema 9.9


Sean $V, U, W$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$, $T': U \to W$ transformaciones lineales.

$T' \cdot T: V \to W$ es una transformación lineal.

**Demostración**:

Sean $v_1, v_2 \in V$, $\alpha \in \mathbb{K}$.

$$
\begin{aligned}
(T' \cdot T)(\alpha \cdot v_1 + v_2) &= T'(T(\alpha \cdot v_1 + v_2)) \\
&= T'(\alpha \cdot T(v_1) + T(v_2)) \\
&= \alpha \cdot T'(T(v_1)) + T'(T(v_2)) \\
&= \alpha \cdot (T'\cdot T)(v_1) + (T' \cdot T)(v_2) \\
\end{aligned}
$$

Por _Teorema 9.1_, $T' \cdot T$ es una transformación lineal.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
