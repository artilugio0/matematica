# Teorema 9.1


Sean $V, U$ dos espacios vectoriales sobre el mismo cuerpo $\mathbb{K}$.

Una función $T: V \to U$ es una transformación lineal si y solo si para todo $v_1, v_2 \in V$ y $\alpha \in \mathbb{K}$ se cumple:

$$
T(\alpha \cdot v_1 + v_2) = \alpha \cdot T(v_1) + T(v_2)
$$

**Demostración**:

($\Rightarrow$)

Si $T$ es una transformación lineal, entonces $T(\alpha \cdot v_1 + v_2) = T(\alpha \cdot v_1) + T(v_2) = \alpha \cdot T(v_1) + T(v_2)$.

($\Leftarrow$)

Si se cumple que $T(\alpha \cdot v_1 + v_2) = \alpha \cdot T(v_1) + T(v_2)$, entonces:

$$
\begin{aligned}
T(o) &= T(1 \cdot o + o) \\
&= 1 \cdot T(o) + T(o) \\
&= T(o) + T(o) \\
\end{aligned}
$$

Entonces por _Teorema 4.1_, $T(o) = o$.

Luego,

$$
\begin{aligned}
T(\alpha \cdot v_1) &= T(\alpha \cdot v_1 + o) = \alpha \cdot T(v_1) + T(o) = \alpha \cdot T(v_1) + o = \alpha \cdot T(v_1) \\
T(v_1 + v_2) &= T(1 \cdot v_1 + v_2) = 1 \cdot T(v_1) + T(v_2) = T(v_1) + T(v_2) \\
\end{aligned}
$$

Por lo tanto $T$ es una transformación lineal.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
