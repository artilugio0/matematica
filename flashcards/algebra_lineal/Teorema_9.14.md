# Teorema 9.14


Sean $V, U, W$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$, $F: U \to W$ transformaciones lineales inversibles.

$(F \cdot T)^{-1} = T^{-1} \cdot F^{-1}$

**Demostración**:

Sea $w \in W$.

Sea $u \in U$ tal que $F^{-1}(w) = u$, entonces $F(u) = w$.

Sea $v \in V$ tal que $T^{-1}(u) = v$, entonces $T(v) = u$.

Entonces, $(F \cdot T)(v) = F(T(v)) = F(u) = w$. Luego,

$$
\begin{aligned}
((F \cdot T) \cdot (T^{-1} \cdot F^{-1}))(w) &= (F \cdot T)((T^{-1} \cdot F^{-1})(w)) \\
&= (F \cdot T)(T^{-1}(F^{-1}(w))) \\
&= (F \cdot T)(T^{-1}(u)) \\
&= (F \cdot T)(v) \\
&= w \\
\end{aligned}
$$

Por lo tanto, $(F \cdot T) \cdot (T^{-1} \cdot F^{-1}) = I_W$.

Sea $v \in V$.

Sea $u \in U$ tal que $T(v) = u$, entonces $T^{-1}(u) = v$.

Sea $w \in W$ tal que $F(u) = w$, entonces $F^{-1}(w) = u$.

Entonces, $(T^{-1} \cdot F^{-1})(w) = T^{-1}(F^{-1}(w)) = T^{-1}(u) = v$. Luego,

$$
\begin{aligned}
((T^{-1} \cdot F^{-1}) \cdot (F \cdot T))(v) &= (T^{-1} \cdot F^{-1})((F \cdot T)(v)) \\
&= (T^{-1} \cdot F^{-1})(F(T(v))) \\
&= (T^{-1} \cdot F^{-1})(F(u)) \\
&= (T^{-1} \cdot F^{-1})(w) \\
&= v \\
\end{aligned}
$$

Por lo tanto, $(T^{-1} \cdot F^{-1}) \cdot (F \cdot T) = I_V$.

Entonces, $(F \cdot T)^{-1} = T^{-1} \cdot F^{-1}$.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
