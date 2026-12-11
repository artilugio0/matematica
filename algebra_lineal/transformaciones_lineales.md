# Transformación lineal

Sean $V, U$ dos espacios vectoriales sobre el mismo cuerpo $\mathbb{K}$.

Una función $T: V \to U$ es una transformación lineal si y solo si para todo $v_1, v_2 \in V$ y $\alpha \in \mathbb{K}$ se cumple:

$$
\begin{aligned}
T(v_1 + v_2) &= T(v_1) + T(v_2) \\
T(\alpha \cdot v_1) &= \alpha \cdot T(v_1) \\
\end{aligned}
$$


#definicion


# Transformación lineal identidad

Sea $V$ un espacio vectorial.

Se denomina transformación lineal identidad a la transformación lineal $I: V \to V \mid I(v) = v$


#definicion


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


#teorema


# Teorema 9.2

Sea $T: V \to U$ una transformación lineal.

$T(o) = o$

Donde se utiliza el mismo símbolo $o$ para representar el neutro aditivo de cada espacio vectorial posiblemente distintos.

**Demostración**

Sea $v \in V$, como $T$ es una transformación lineal entonces $T(o) = T(0 \cdot v) = 0 \cdot T(v) = o$, donde la primera y última igualdad se da por _Teorema 4.4_.


#teorema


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


#teorema


# Imagen de una transformación lineal

Sean $V, U$ dos espacios vectoriales y $T: V \to U$ una transformación lineal.

$Im(T) = \{u \in U \mid \exists\ v \in V, T(v) = u\}$.


#definicion


# Teorema 9.4

Sean $V, U$ dos espacios vectoriales y $T: V \to U$ una transformación lineal.

$Im(T)$ es un subespacio vectorial de $U$.

**Demostración**

Por definición, $Im(T) \subseteq U$.

Por _Teorema 9.2_, $T(o) = o$, entonces $o \in Im(T)$ y $Im(T) \neq \emptyset$.

Sean $u_1, u_2 \in Im(T)$ tales que $u_1 = T(v_1)$ y $u_2 = T(v_2)$ y $\alpha \in \mathbb{K}$. Entonces $\alpha \cdot u_1 + u_2 = \alpha \cdot T(v_1) + T(v_2) = T(\alpha \cdot v_1 + v_2) \in Im(T)$. Por lo tanto, por _Teorema 5.2_, $Im(T)$ es un subespacio vectorial de $U$.


#teorema


# Rango de una transformación lineal

Sean $V, U$ dos espacios vectoriales y $T: V \to U$ una transformación lineal.

$rango(T) = dim\ Im(T)$.


#definicion


# Núcleo de una transformación lineal

Sean $V, U$ dos espacios vectoriales y $T: V \to U$ una transformación lineal.

$Nu(T) = \{v \in V \mid T(v) = o\}$.


#definicion


# Teorema 9.5

Sean $V, U$ dos espacios vectoriales y $T: V \to U$ una transformación lineal.

$Nu(T)$ es un subespacio vectorial de $V$.

**Demostración**:

Por definición, $Nu(T) \subseteq V$.

Por _Teorema 9.2_ $T(o) = o$, entonces $o \in Nu(T)$ y $Nu(T) \neq \emptyset$.

Sean $v_1, v_2 \in Nu(T)$ y $\alpha \in \mathbb{K}$. Entonces $T(\alpha \cdot v_1 + v_2) = \alpha \cdot T(v_1) + T(v_2) = \alpha \cdot o + o = o$. Por lo tanto $\alpha \cdot v_1 + v_2 \in Nu(T)$. Luego, por _Teorema 5.2_, $Nu(T)$ es un subespacio vectorial de $V$.


#teorema


# Nulidad de una transformación lineal

Sean $V, U$ dos espacios vectoriales y $T: V \to U$ una transformación lineal.

$nulidad(T) = dim\ Nu(T)$.


#definicion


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


#teorema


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


#teorema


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


#teorema


# Producto de transformaciones lineales

Sean $V, U, W$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$, $T': U \to W$ transformaciones lineales.

Se define el producto de transformaciones lineales como $T' \cdot T: V \to W \mid (T' \cdot T)(v) = (T' \circ T)(v) = T'(T(v))$


#definicion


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


#teorema


# Operador lineal

Sea $V$ un espacio vectorial. Un operador lineal en $V$ es una transformación lineal cuyo dominio y codominio son $V$.

Se denota por $\mathcal{L}(V)$ al espacio vectorial de operadores lineales en $V$. Es decir, $\mathcal{L}(V) = \mathcal{L}(V, V)$.


#definicion


# Teorema 9.10

Sean $V$ un espacio vectorial y $T \in \mathcal{L}(V)$.

$I \cdot T = T \cdot I = T$.

**Demostración**:

Sea $v \in V$.

$(I \cdot T)(v) = I(T(v)) = T(v)$

$(T \cdot I)(v) = T(I(v)) = T(v)$

Por lo tanto, $I \cdot T = T \cdot I = T$.


#teorema


# Teorema 9.11

Sean $V$ un espacio vectorial y $T, F, G \in \mathcal{L}(V)$.

$T \cdot (F + G) = T \cdot F + T \cdot G$.

**Demostración**:

Sea $v \in V$.

$(T \cdot (F + G))(v) = T((F + G)(v)) = T(F(v) + G(v)) = T(F(v)) + T(G(v)) = (T \cdot F)(v) + (T \cdot G)(v) = (T \cdot F + T \cdot G)(v)$

Por lo tanto, $T \cdot (F + G) = T \cdot F + T \cdot G$.


#teorema


# Teorema 9.12

Sean $V$ un espacio vectorial, $T, F \in \mathcal{L}(V)$ y $\alpha \in \mathbb{K}$.

$(\alpha \cdot T) \cdot F = \alpha \cdot (T \cdot F) = T \cdot (\alpha \cdot F)$.

**Demostración**:

Sea $v \in V$.

$((\alpha \cdot T) \cdot F)(v) = (\alpha \cdot T)(F(v)) = \alpha \cdot (T(F(v))) = \alpha \cdot (T \cdot F)(v) = (\alpha \cdot (T \cdot F))(v)$

$((\alpha \cdot T) \cdot F)(v) = (\alpha \cdot T)(F(v)) = \alpha \cdot (T(F(v))) = T(\alpha \cdot F(v)) = T((\alpha \cdot F)(v)) = (T \cdot (\alpha \cdot F))(v)$

Por lo tanto, $(\alpha \cdot T) \cdot F = \alpha \cdot (T \cdot F) = T \cdot (\alpha \cdot F)$.


#teorema


# Transformación lineal inversible

Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$ una transformación lineal.

$T$ es inversible si y solo si tiene función inversa a izquierda y a derecha.

De forma equivalente $T$ es inversible si y solo si es biyectiva.

$T^{-1}: U \to V \mid T^{-1}(u) = v \Leftrightarrow T(v) = u$.


#definicion


# Teorema 9.13

Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$ una transformación lineal inversible.

$T^{-1}: U \to V$ es una transformación lineal.

**Demostración**:

Sean $u_1, u_2 \in U$, y $\alpha \in \mathbb{K}$.

Sean $v_1, v_2 \in V$ tales que $T^{-1}(u_1) = v_1$ y $T^{-1}(u_2) = v_2$. Entonces, $T(v_1) = u_1$ y $T(v_2) = u_2$.

Luego, $T(\alpha \cdot v_1 + v_2) = \alpha \cdot u_1 + u_2$

Entonces, $T^{-1}(\alpha \cdot u_1 + u_2) = \alpha \cdot v_1 + v_2 = \alpha \cdot T^{-1}(u_1) + T^{-1}(u_2)$.

Por _Teorema 9.1_, $T^{-1}$ es una transformación lineal.


#teorema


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


#teorema


# Monomorfismo

Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$ una transformación lineal.

$T$ es un monomorfismo si y solo si $T$ es inyectiva.

También se dice que $T$ es una transformación lineal no singular.


#definicion


# Epimorfismo

Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$ una transformación lineal.

$T$ es un epimorfismo si y solo si $T$ es sobreyectiva.


#definicion


# Isomorfismo

Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$ una transformación lineal.

$T$ es un isomorfismo si y solo si $T$ es biyectiva.


#definicion


# Teorema 9.15

Sean $V, U$ espacios vectoriales sobre $\mathbb{K}$ y $T: V \to U$ una transformación lineal.

$T$ es un monomorfismo si y solo si $Nu(T) = \{o\}$.

**Demostración**:

($\Rightarrow$)

Si $T$ es un monomorfismo, sea $v \in V$ tal que $v \in Nu(T)$. Entonces, $T(v) = o$, también por _Teorema 9.2_, $T(o) = o$. Como $T$ es un monomorfismo, entonces $v = o$, y por lo tanto $Nu(T) = \{o\}$.

($\Leftarrow$)

Si $Nu(T) = \{o\}$, sean $v_1, v_2 \in V$ tales que $T(v_1) = T(v_2)$. Entonces, $o = T(v_1) - T(v_2) = T(v_1 - v_2)$. Por lo tanto, $v_1 - v_2 \in Nu(T)$ y $v_1 - v_2 = o$, lo que implica que $v_1 = v_2$. Entonces $T$ es inyectiva y es un monomorfismo.


#teorema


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


#teorema


# Teorema 9.17

Sean $V, U$ espacios vectoriales de dimensión finita sobre $\mathbb{K}$ tales que $dim\ V = dim\ U$ y $T: V \to U$ una transformación lineal.

Las siguientes afirmaciones son equivalentes:

- $T$ es un monomorfismo
- $T$ es un epimorfismo
- $T$ es un isomorfismo
- $T$ es inversible

**Demostración**:

Si $T$ es un monomorfismo entonces por _Teorema 9.15_, $Nu(T) = \{o\}$. Por _Teorema 9.6_ $dim\ V = dim\ Nu(T) + dim\ Im(T) = 0 + dim\ Im(T) = dim\ Im(T)$. Y como $dim\ V = dim\ U$, entonces $dim\ U = dim\ Im(T)$. Una base de $Im(T)$ es un conjunto linealmente independiente con la misma cantidad de elementos que la dimensión de $U$ y, por _Teorema 6.9_, también es una base de $U$. Por lo tanto $Im(T) = U$ y $T$ es un epimorfismo.

Si $T$ es un epimorfismo, entonces $Im(T) = U$ y por _Teorema 9.6_, $dim\ Nu(T) = dim\ V - dim\ U = 0$. Entonces $Nu(T) = \{o\}$ y por _Teorema 9.15_, $T$ es un monomorfismo. Luego $T$ es biyectiva y es un isomorfismo.

Si $T$ es un isomorfismo, entonces $T$ es biyectiva y por lo tanto es inversible.

Si $T$ es inversible, entonces $T$ es inyectiva y es un monomorfismo.


#teorema
