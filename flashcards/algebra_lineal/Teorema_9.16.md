# Teorema 9.16


Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$ una transformación lineal.

$T$ es un monomorfismo si y solo si $T$ transforma a todo subconjunto linealmente independiente de $V$ en un conjunto linealmente independiente de $U$.

Los monomorfismos preservan la independencia lineal.

**Demostración**:

($\Rightarrow$)

Si $T$ es un monomorfismo, sea $S \subseteq V$ un conjunto linealmente independiente. Sean $T(v_1),\ \dots\ , T(v_k) \in T(S)$ distintos, entonces por ser $T$ monomorfismo, $v_1,\ \dots\ v_k$ son distintos y linealmente independientes por ser miembros de $S$. Si $\sum\limits_{i = 1}^k \alpha_i \cdot T(v_i) = o$, entonces $T \left(\sum\limits_{i = 1}^k \alpha_i \cdot v_i \right) = o$. Como $T$ es un monomorfismo, por _Teorema 9.15_, $\sum\limits_{i = 1}^k \alpha_i \cdot v_i = o$, lo que implica que $\alpha_1 =\ \dots\ = \alpha_k = 0$ porque $v_1,\ \dots\ , v_k$ son linealmente independientes. Entonces, el conjunto $T(S)$ es linealmente independiente.

($\Leftarrow$)

Si $V = \{o\}$, la única transformación lineal es la definida por $T(o) = o$ que es un monomorfismo. 

Se supone que $V \neq \{o\}$ y que para todo conjunto $S \subseteq V$ linealmente independiente se cumple que $T(S)$ es linealmente independiente. Sea $\{v\} \subseteq V$ un conjunto linealmente independiente, entonces $v \neq o$. Por hipótesis, $\{T(v)\}$ es linealmente independiente y por lo tanto $T(v) \neq o$. Luego, $v \neq o$ implica que $v \not\in Nu(T)$, y por lo tanto $Nu(T) = \{o\}$. Por _Teorema 9.15_, $T$ es un monomorfismo.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
