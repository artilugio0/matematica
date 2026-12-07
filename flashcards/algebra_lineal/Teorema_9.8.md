# Teorema 9.8


Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ tales que $dim\ V = n$ y $dim\ U = m$. Entonces $dim\ \mathcal{L}(V, U) = m \cdot n$.

**Demostración**:

Sean $\{v_1,\ \dots\ , v_n\}$ una base de $V$ y $\{u_1,\ \dots\ , u_m\}$ una base de $U$. Se definen las transformaciones lineales $\phi_{ij}: V \to U$ tales que:

$$
\phi_{ij}(v_k) = 
\begin{cases}
\begin{aligned}
u_i \quad &\text{si } k = j \\
o \quad &\text{si }   k \neq j \\
\end{aligned}
\end{cases}
$$

Para $1 \leq i \leq m$ y $1 \leq j \leq n$. Por _Teorema 9.3_, las transformaciones lineales $\phi_{ij}$ están bien definidas y son únicas.

Sea $T \in \mathcal{L}(V, U)$, por _Teorema 9.3_, $T$ queda definida por la imagen de cada uno de los vectores en la base $\{v_1,\ \dots\ , v_n\}$. A su vez, cada vector en la imagen de $T$ puede expresarse como una combinación lineal de los vectores en la base $\{u_1,\ \dots\ , u_m\}$. Sean $\alpha_{11},\ \dots\ , \alpha_{mn}$ tales que:

$$
\begin{aligned}
T(v_1) &= \alpha_{11} \cdot u_1 +\ \dots\ + \alpha_{m1} \cdot u_m \\
&\vdots \\
T(v_n) &= \alpha_{1n} \cdot u_1 +\ \dots\ + \alpha_{mn} \cdot u_m \\
\end{aligned}
$$

Sea $v_k \in \{v_1,\ \dots\ , v_n\}$, entonces:

$$
\begin{aligned}
T(v_k) &= \sum\limits_{i = 1}^m \alpha_{ik} \cdot u_i \\
&= \sum\limits_{i = 1}^m \alpha_{ik} \cdot \phi_{ik}(v_k) \\
&= \sum\limits_{j = 1}^n \sum\limits_{i = 1}^m \alpha_{ij} \cdot \phi_{ij}(v_k) \\
&= \sum\limits_{j = 1}^n \sum\limits_{i = 1}^m (\alpha_{ij} \cdot \phi_{ij})(v_k) \\
&= \sum\limits_{j = 1}^n \left( \sum\limits_{i = 1}^m \alpha_{ij} \cdot \phi_{ij} \right)(v_k) \\
&= \left(\sum\limits_{j = 1}^n \sum\limits_{i = 1}^m \alpha_{ij} \cdot \phi_{ij} \right)(v_k) \\
\end{aligned}
$$

La segunda igualdad se da porque $\phi_{ik}(v_k) = u_i$ por definición de $\phi_{ik}$, y la tercera igualdad se da porque $\phi_{ij}(v_k) = o$ si $j \neq k$.

Por lo tanto $T = \sum\limits_{j = 1}^n \sum\limits_{i = 1}^m \alpha_{ij} \cdot \phi_{ij}$ y es combinación lineal de las $\phi_{ij}$. Entonces, $\mathcal{L}(V, U) = \langle \phi_{11},\ \dots\ , \phi_{mn} \rangle$.

Sean $\beta_{11},\ \dots\ , \beta_{mn} \in \mathbb{K}$ tales que $\beta_{11} \cdot \phi_{11} +\ \dots\ + \beta_{mn} \cdot \phi_{mn} = O$. Sea $v_k \in \{v_1,\ \dots\ , v_n\}$, entonces:

$$
\begin{aligned}
O(v_k) &= o \\
&= \beta_{11} \cdot \phi_{11}(v_k) +\ \dots\ + \beta_{mn} \cdot \phi_{mn}(v_k) \\
&= \beta_{1k} \cdot \phi_{1k}(v_k) +\ \dots\ + \beta_{mk} \cdot \phi_{mk}(v_k) \\
&= \beta_{1k} \cdot u_1 +\ \dots\ + \beta_{mk} \cdot u_m \\
\end{aligned}
$$

Lo que implica que $\beta_{ik} = 0$ para $1 \leq i \leq m$ y $1 \leq k \leq n$. Por lo tanto $\{\phi_{11},\ \dots\ , \phi_{mn}\}$ es linealmente independiente, es una base de $\mathcal{L}(V, U)$ y $dim\ \mathcal{L}(V, U) = m \cdot n$.

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
