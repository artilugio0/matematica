# Teorema 9.15


Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$ una transformación lineal.

$T$ es un monomorfismo si y solo si $Nu(T) = \{o\}$.

**Demostración**:

($\Rightarrow$)

Si $T$ es un monomorfismo, sea $v \in V$ tal que $v \in Nu(T)$. Entonces, $T(v) = o$, también por _Teorema 9.2_, $T(o) = o$. Como $T$ es un monomorfismo, entonces $v = o$, y por lo tanto $Nu(T) = \{o\}$.

($\Leftarrow$)

Si $Nu(T) = \{o\}$, sean $v_1, v_2 \in V$ tales que $T(v_1) = T(v_2)$. Entonces, $o = T(v_1) - T(v_2) = T(v_1 - v_2)$. Por lo tanto, $v_1 - v_2 \in Nu(T)$ y $v_1 - v_2 = o$, lo que implica que $v_1 = v_2$. Entonces $T$ es inyectiva y es un monomorfismo.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
