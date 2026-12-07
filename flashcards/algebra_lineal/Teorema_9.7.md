# Teorema 9.7


Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $\mathcal{L}(V, U)$ el conjunto de todas las transformaciones lineales con dominio $V$ y codominio $U$.

$\mathcal{L}(V, U)$ es un espacio vectorial sobre $\mathbb{K}$ con las operaciones definidas por:

$T_1 + T_2: V \to U \mid (T_1 + T_2)(v) = T_1(v) + T_2(v)$ 

$\alpha \cdot T_1: V \to U \mid (\alpha \cdot T_1)(v) = \alpha \cdot T_1(v)$

Para todo $T_1, T_2 \in \mathcal{L}(V, U)$, $\alpha \in \mathbb{K}$.

**Demostración**:

Sean $T_1, T_2, T_3 \in \mathcal{L}(V, U)$, $\alpha_1, \alpha_2 \in \mathbb{K}$ y $v, w \in V$.

$(T_1 + T_2)(v) = T_1(v) + T_2(v) \in U$. También, $(T_1 + T_2)(\alpha_1 \cdot v + w) = T_1(\alpha_1 \cdot v + w) + T_2(\alpha_1 \cdot v + w) = \alpha_1 \cdot T_1(v) + T_2(w) + \alpha_1 \cdot T_2(v) + T_2(w) = \alpha_1 \cdot (T_1(v) + T_2(v)) + (T_1(w) + T_2(w)) = \alpha_1 \cdot (T_1 + T_2)(v) + (T_1 + T_2)(w)$. Entonces $(T_1 + T_2) \in \mathcal{L}(V, U)$.

$(\alpha_1 \cdot T_1)(v) = \alpha_1 \cdot T_1(v) \in U$. También, $(\alpha_1 \cdot T_1)(\alpha_2 \cdot v + w) = \alpha_1 \cdot T_1(\alpha_2 \cdot v + w) = \alpha_1 \cdot (\alpha_2 \cdot T_1(v) + T_1(w)) = \alpha_2 \cdot (\alpha_1 \cdot T_1(v)) + \alpha_1 \cdot T_1(w) = \alpha_2 \cdot (\alpha_1 \cdot T_1)(v) + (\alpha_1 \cdot T_1)(w)$. Entonces $(\alpha_1 \cdot T_1) \in \mathcal{L}(V, U)$.

$((T_1 + T_2) + T_3)(v) = (T_1 + T_2)(v) + T_3(v) = T_1(v) + T_2(v) + T_3(v) = T_1(v) + (T_2(v) + T_3(v)) = T_1(v) + (T_2 + T_3)(v) = (T_1 + (T_2 + T_3))(v)$

Por lo tanto, $(T_1 + T_2) + T_3 = T_1 + (T_2 + T_3)$.

Sea $O: V \to U \mid O(v) = o$. Entonces, $O(\alpha_1 \cdot v + w) = o = \alpha_1 \cdot O(v) + O(w)$. Por lo tanto $O \in \mathcal{L}(V, U)$.

También, $(T_1 + O)(v) = T_1(v) + O(v) = T_1(v) + o = T_1(v)$, y $(O + T_1)(v) = O(v) + T_1(v) = o + T_1(v) = T_1(v)$. Por lo tanto $T_1 + O = O + T_1 = T_1$.

Sea $T_1': V \to U \mid T_1'(v) = -T_1(v)$. Entonces, $T_1'(\alpha_1 \cdot v + w) = -T_1(\alpha_1 \cdot v + w) = -\alpha_1 \cdot T_1(v) - T_1(w) = \alpha_1 \cdot (-T_1(v)) + (-T_1(w)) = \alpha_1 \cdot T_1'(v) + T_1'(w)$. Por lo tanto $T_1' \in \mathcal{L}(V, U)$.

También, $(T_1 + T_1')(v) = T_1(v) + T_1'(v) = T_1(v) - T_1(v) = o = O(v)$, y $(T_1' + T_1)(v) = T_1'(v) + T_1(v) = -T_1(v) + T_1(v) = o = O(v)$.

Por lo tanto $T_1 + T_1' = T_1' + T_1 = O$, lo que implica que $T_1' = -T_1$.

$(T_1 + T_2)(v) = T_1(v) + T_2(v) = T_2(v) + T_1(v) = (T_2 + T_1)(v)$. Por lo tanto $T_1 + T_2 = T_2 + T_1$.

$((\alpha_1 \cdot \alpha_2) \cdot T_1)(v) = (\alpha_1 \cdot \alpha_2) \cdot T_1(v) = \alpha_1 \cdot (\alpha_2 \cdot T_1(v)) = \alpha_1 \cdot (\alpha_2 \cdot T_1)(v)$. Entonces $(\alpha_1 \cdot \alpha_2) \cdot T_1 = \alpha_1 \cdot (\alpha_2 \cdot T_1)$.

$(1 \cdot T_1)(v) = 1 \cdot T_1(v) = T_1(v)$. Entonces $1 \cdot T_1 = T_1$.

$(\alpha_1 \cdot (T_1 + T_2))(v) = \alpha_1 \cdot (T_1 + T_2)(v) = \alpha_1 \cdot (T_1(v) + T_2(v)) = \alpha_1 \cdot T_1(v) + \alpha_1 \cdot T_2(v) = (\alpha_1 \cdot T_1)(v) + (\alpha_1 \cdot T_2)(v) = (\alpha_1 \cdot T_1 + \alpha_1 \cdot T_2)(v)$. Entonces $\alpha_1 \cdot (T_1 + T_2) = \alpha_1 \cdot T_1 + \alpha_1 \cdot T_2$.

$((\alpha_1 + \alpha_2) \cdot T_1)(v) = (\alpha_1 + \alpha_2) \cdot T_1(v) = \alpha_1 \cdot T_1(v) + \alpha_2 \cdot T_1(v) = (\alpha_1 \cdot T_1)(v) + (\alpha_2 \cdot T_1)(v) = (\alpha_1 \cdot T_1 + \alpha_2 \cdot T_1)(v)$. Entonces $(\alpha_1 + \alpha_2) \cdot T_1 = \alpha_1 \cdot T_1 + \alpha_2 \cdot T_1$.

Por lo tanto $\mathcal{L}(V, U)$ es un espacio vectorial sobre $\mathbb{K}$.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
