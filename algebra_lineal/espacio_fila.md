# Vectores fila de una matriz

Sea $A \in \mathbb{K}^{m \times n}$.

Los vectores fila de $A$ son $v_i \in \mathbb{K}^n$ tales que $(v_i)_j = (A)_{ij}$, con $1 \leq i \leq m$.


#definicion


# Vectores columna de una matriz

Sea $A \in \mathbb{K}^{m \times n}$.

Los vectores columna de $A$ son $v_j \in \mathbb{K}^m$ tales que $(v_j)_i = (A)_{ij}$, con $1 \leq j \leq n$.


#definicion


# Espacio fila de una matriz

Sean $A \in \mathbb{K}^{m \times n}$ y $S$ el conjunto de los vectores fila de $A$.

El espacio fila de $A$ es el subespacio de $\mathbb{K}^n$ generado por los vectores fila de $A$.

Espacio fila de $A = \langle S \rangle$.


#definicion


# Espacio columna de una matriz

Sean $A \in \mathbb{K}^{m \times n}$ y $S$ el conjunto de los vectores columna de $A$.

El espacio columna de $A$ es el subespacio de $\mathbb{K}^m$ generado por los vectores columna de $A$.

Espacio columna de $A = \langle S \rangle$.


#definicion


# Teorema 8.1

Sean $A, B \in \mathbb{K}^{m \times n}$ matrices equivalentes por filas.

$A$ y $B$ tienen el mismo espacio fila.

**Demostración**:

Sean $V$ el espacio fila de $A$ y $U$ el espacio fila de $B$.

Si $A$ es equivalente por filas a $B$, entonces por _Teorema 2.5_, las filas de $B$ son combinaciones lineales de las filas de $A$. Por lo tanto $U \subseteq V$. Por _Teorema 2.4_, $B$ es equivalente por filas a $A$, y por el mismo razonamiento se obtiene que $V \subseteq U$. Por lo tanto los espacios fila son iguales.


#teorema


# Teorema 8.2

Sea $R \in \mathbb{K}^{m \times n}$ una matriz escalonada reducida por filas no nula.

Los vectores fila no nulos de $R$ forman una base del espacio fila de $R$.

**Demostración**:

Los vectores fila de $R$ no nulos generan el espacio fila de $R$, dado que los vectores nulos son combinaciones lineales de los no nulos.

Sean $v_1,\ \dots\ , v_r \in \mathbb{K}^n$ los vectores fila no nulos de $R$ ordenados por su número de fila y $k_i$ la columna donde el vector $v_i$ tiene su primera coordenada no nula.

Si $\alpha_1 \cdot v_1 +\ \dots\ + \alpha_r \cdot v_r = o$ con $\alpha_i \in \mathbb{K}$, entonces se debe cumplir que $\alpha_1 \cdot (v_1)_j +\ \dots\ + \alpha_r \cdot (v_r)_j = 0$ para $1 \leq j \leq n$ (es decir que cada coordenada sea $0$). En particular se debe cumplir que $\alpha_1 \cdot (v_1)_{k_i} +\ \dots\ + \alpha_r \cdot (v_r)_{k_i} = 0$ para todo $1 \leq i \leq r$. Pero eso implica que $\alpha_i \cdot (v_i)_{k_i} = 0$, dado que por definición de $R$ el único vector fila con coordenada no nula en la posición $k_i$ es $v_i$. Y por lo tanto, $\alpha_i = 0$. Como esto se cumple para todo $i$, entonces $\alpha_1 =\ \dots\ = \alpha_r = 0$. Por lo tanto $v_1,\ \dots\ , v_r$ son linealmente independientes y forman una base del espacio fila de $R$.


#teorema


# Primera entrada no nula de un vector de $\mathbb{K}^n$

Sea $v \in \mathbb{K}^n$ con $v \neq o$.

$lead(v) = i$ si y solo si $(v)_i \neq 0$ y $(v)_j = 0$ para $1 \leq j < i$.


#definicion


# Teorema 8.3

Sean $R \in \mathbb{K}^{m \times n}$ una matriz escalonada reducida por filas no nula, $v_1,\ \dots\ , v_r$ los vectores fila no nulos de $R$, $S$ el espacio fila de $R$ y $u \in S$.

Sean $k_i = lead(v_i)$.

$u = \sum\limits_{i = 1}^r (u)_{k_i} \cdot v_i$.

**Demostración**:

Como $R$ es una matriz escalonada reducida por filas, por _Teorema 8.2_, sus vectores fila no nulos forman una base de $S$. Entonces, existen $x_1,\ \dots\ , x_r \in \mathbb{K}$ tales que $u = x_1 \cdot v_1 +\ \dots\ + x_r \cdot v_r$. Planteando la igualdad por coordenadas y aplicando el _Teorema 7.2_, se tiene $(u)_j = x_1 \cdot (v_1)_j +\ \dots\ + x_r \cdot (v_r)_j$.

En particular para $1 \leq i \leq r$ se cumple $(u)_{k_i} = x_1 \cdot (v_1)_{k_i} +\ \dots\ + x_r \cdot (v_r)_{k_i} = x_i \cdot (v_i)_{k_i} = x_i$ por definición de las filas de una matriz escalonada reducida por filas. Por lo tanto $x_i = (u)_{k_i}$ y $u = \sum\limits_{i = 1}^r (u)_{k_i} \cdot v_i$.


#teorema


# Teorema 8.4

Sean $R \in \mathbb{K}^{m \times n}$ una matriz escalonada reducida por filas no nula, $S$ su espacio fila y $k_1,\ \dots\ , k_r$ las columnas de la primera entrada no nula de cada una de las filas no nulas de $R$.

Para todo $v \in S$ con $v \neq o$, $lead(v) \in \{k_1,\ \dots\ , k_r\}$, y también $\{k_1,\ \dots\ , k_r\} = \{lead(v) \mid v \in S \wedge v \neq o\}$.

**Demostración**:

Sean $u_1,\ \dots\ , u_r$ los vectores fila no nulos de $R$, $v \in S$ y $lead(v) = t$.

Si $t < k_1$, por _Teorema 8.3_, $(v)_t = \left(\sum\limits_{i = 1}^r (v)_{k_i} \cdot u_i \right)_t = \sum\limits_{i = 1}^r (v)_{k_i} \cdot (u_i)_t = \sum\limits_{i = 1}^r (v)_{k_i} \cdot 0 = 0$, lo cual es absurdo, por lo tanto $t \geq k_1$.

Si $t \not\in \{k_1,\ \dots\ , k_r\}$, entonces $t > k_1$, y por _Teorema 8.3_, $v = \sum\limits_{i = 2}^r (v)_{k_i} \cdot u_i$.

Dado que $R$ es escalonada reducida por filas, si $t < k_2$, por el mismo argumento anterior, se obtendría que $(v)_t = 0$, lo cual es absurdo, entonces $t \geq k_2$. Y si $t \not\in \{k_2,\ \dots\ , k_r\}$, entonces $t > k_2$, y por _Teorema 8.3_, $v = \sum\limits_{i = 3}^r (v)_{k_i} \cdot u_i$.

El procedimiento puede repetirse hasta obtener que $t > k_r$, luego por _Teorema 8.3_, $v = \sum\limits_{i > r}^r (v)_{k_i} \cdot u_i = o$, lo cual es un absurdo. Por lo tanto $t \in \{k_1,\ \dots\ , k_r\}$.

Por otro lado también se cumple que $k_i = lead(u_i) \in \{lead(v) \mid v \in S \wedge v \neq o\}$. Por lo tanto $\{k_1,\ \dots\ , k_r\} = \{lead(v) \mid v \in S \wedge v \neq o\}$.


#teorema


# Teorema 8.5

Sean $S$ un subespacio vectorial de $\mathbb{K}^n$ y $m \in \mathbb{N}$ tal que $dim\ S \leq m$.

Existe una única matriz $R \in \mathbb{K}^{m \times n}$ escalonada reducida por filas tal que su espacio fila sea $S$.


**Demostración**:

Dado que $S$ es un espacio vectorial de dimensión finita, tiene una base finita.

Si $S = \{o\}$, entonces la matriz $O$ es escalonada reducida por filas y su espacio fila es $S$. Es la única matriz que genera a $S$ dado que si hubiera otra matriz distinta tendría al menos un vector fila no nulo y generaría un espacio vectorial que contendría ese vector fila, y por lo tanto su espacio fila no sería $S$.

Si $S \neq \{o\}$, sea $B = \{v_1,\ \dots\ , v_r\}$ una base de $S$. Como $dim\ S \leq m$ entonces $r \leq m$. Sea $A \in \mathbb{K}^{m \times n}$ la matriz cuyas primeras $r$ filas son los vectores de la base $B$ y el resto de las filas son nulas, el espacio fila de $A$ es $S$. Por _Teorema 2.8_, existe una matriz escalonada reducida por filas $R$ equivalente por filas a $A$, y por _Teorema 8.1_, el espacio fila de $R$ es $S$.

Dado que $B$ tiene $r$ vectores, $dim\ S = r \leq m$, por _Teorema 8.2_, $R$ tiene $r$ filas no nulas. Sea $k_i$ la columna en la que la fila $i$ de $R$ tiene su primera entrada no nula, con $1 \leq i \leq r$.

Sea $R'$ una matriz escalonada reducida por filas tal que su espacio fila sea $S$. $R'$ tiene $r$ filas no nulas por el mismo razonamiento anterior.

Sea $k'_i$ la columna en la que la fila $i$ de $R'$ tiene su primera entrada no nula. Dado que $R$ y $R'$ tienen el mismo espacio fila, por _Teorema 8.4_, $\{k_1,\ \dots\ , k_r\} = \{k'_1,\ \dots\ , k'_r\}$, y dado que $k_1 <\ \dots\ < k_r$ y $k'_1 <\ \dots\ < k'_r$, entonces $k_i = k'_i$.

Sean $u_i, w_i$ los vectores fila $i$ de $R$ y $R'$ respectivamente. Por _Teorema 8.3_, $u_i = (u_i)_{k'_1} \cdot w_1 +\ \dots\ + (u_i)_{k'_r} \cdot w_r = (u_i)_{k_1} \cdot w_1 +\ \dots\ + (u_i)_{k_r} \cdot w_r = (u_i)_{k_i} \cdot w_i = 1 \cdot w_i = w_i$, por definición de las filas de una matriz escalonada reducida por filas. 

Por lo tanto las filas no nulas de $R$ y $R'$ son las mismas en el mismo orden, $R = R'$ y $R$ es única.


#teorema


# Teorema 8.6

Sea $A \in \mathbb{K}^{m \times n}$.

$A$ es equivalente por filas a una y solo una matriz escalonada reducida por filas.

**Demostración**:

Por _Teorema 2.8_, existe una matriz $R$ escalonada reducida por filas equivalente por filas a $A$. Sea $R'$ una matriz escalonada reducida por filas equivalente por filas a $A$. Como $R$ y $R'$ son equivalentes por filas a $A$, entonces por _Teorema 8.1_, tienen el mismo espacio fila que $A$. El espacio fila de $A$ está generado por los $m$ vectores fila de $A$, por lo tanto su dimensión es menor o igual a $m$. Por _Teorema 8.5_, existe una única matriz en $\mathbb{K}^{m \times n}$ escalonada reducida por filas tal que su espacio fila sea el espacio fila de $A$. Por lo tanto $R = R'$.


#teorema


# Teorema 8.7

Sean $A, B \in \mathbb{K}^{m \times n}$.

$A$ y $B$ son equivalentes por filas si y solo si tienen el mismo espacio fila.

**Demostración**:

($\Rightarrow$)

Por _Teorema 8.1_, si $A$ y $B$ son equivalentes por filas entonces tienen el mismo espacio fila.

($\Leftarrow$)

Por _Teorema 2.8_, $A$ es equivalente por filas a una matriz escalonada reducida por filas $R$ y $B$ es equivalente por filas a una matriz escalonada reducida por filas $R'$.

Si $A$ tiene el mismo espacio fila que $B$, entonces por _Teorema 8.1_, $R$ tiene el mismo espacio fila que $R'$. Luego, como el espacio fila de $A$ es de dimensión menor o igual a $m$, por _Teorema 8.5_, $R = R'$. Entonces $A$ y $B$ son equivalentes por filas a $R$, y por _Teorema 2.4_, $A$ es equivalente por filas a $B$.


#teorema


# Rango fila de una matriz

Sea $A \in \mathbb{K}^{m \times n}$.

El rango fila de $A$ es la dimensión de su espacio fila.


#definicion


# Rango columna de una matriz

Sea $A \in \mathbb{K}^{m \times n}$.

El rango columna de $A$ es la dimensión de su espacio columna.


#definicion


# Teorema 8.8

Sea $A \in \mathbb{K}^{m \times n}$.

$\text{rango fila}(A) = \text{rango columna}(A)$

**Demostración**:

Sean $\{v_1,\ \dots\ , v_n\}$ los vectores columna de $A$.

Si $A = O$, entonces ambos rangos son $0$.

Si $A \neq O$, sea $c = \text{rango columna}(A)$. Entonces existe una base $\{u_1,\ \dots\ , u_c\}$ que genera al espacio columna de $A$, y por lo tanto a los vectores $v_1,\ \dots\ , v_n$.

Por lo tanto, existen $\alpha_{1j},\ \dots\ , \alpha_{cj} \in \mathbb{K}$ tales que $v_j = \alpha_{1j} \cdot u_1 +\ \dots\ + \alpha_{cj} \cdot u_c$, que equivale a decir que $A = U \cdot C$, donde $U \in \mathbb{K}^{m \times c}$ y sus vectores columna son $u_1,\ \dots\ , u_c$, y $C \in \mathbb{K}^{c \times n}$ tal que $(C)_{ij} = \alpha_{ij}$.

Pero $A = U \cdot C$ implica que los vectores fila de $C$ generan a los vectores fila de $A$ y por lo tanto el espacio fila de $A$ está incluido en el espacio fila de $C$, entonces $\text{rango fila}(A) \leq \text{rango fila}(C)\leq c = \text{rango columna}(A)$. Luego, $\text{rango fila}(A) \leq \text{rango columna}(A)$.

Usando el mismo razonamiento sobre $A^t$, se tiene que $\text{rango fila}(A^t) \leq \text{rango columna}(A^t)$. Por definición de matriz traspuesta, eso implica que $\text{rango columna}(A) \leq \text{rango fila}(A)$.

Por lo tanto, $\text{rango columna}(A) = \text{rango fila}(A)$.
