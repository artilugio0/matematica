# Teorema 8.5


Sean $S$ un subespacio vectorial de $\mathbb{K}^n$ y $m \in \mathbb{N}$ tal que $dim\ S \leq m$.

Existe una única matriz $R \in \mathbb{K}^{m \times n}$ escalonada reducida por filas tal que su espacio fila sea $S$.


**Demostración**:

Dado que $S$ es un espacio vectorial de dimensión finita, tiene una base finita.

Si $S = \{o\}$, entonces la matriz $O$ es escalonada reducida por filas y su espacio fila es $S$. Es la única matriz que genera a $S$ dado que si hubiera otra matriz distinta tendría al menos un vector fila no nulo y generaría un espacio vectorial que contendría ese vector fila, y por lo tanto su espacio fila no sería $S$.

Si $S \neq \{o\}$, sea $B = \{v_1,\ \dots\ , v_r\}$ una base de $S$, como $dim\ S \leq m$ entonces $r \leq m$. Sea $A \in \mathbb{K}^{m \times n}$ la matriz cuyas primeras $r$ filas son los vectores de la base $B$ y el resto de las filas son nulas, el espacio fila de $A$ es $S$. Por _Teorema 2.8_, existe una matriz escalonada reducida por filas $R$ equivalente por filas a $A$, y por _Teorema 8.1_, el espacio fila de $R$ es $S$.

Dado que $B$ tiene $r$ vectores, $dim\ S = r \leq m$, por _Teorema 8.2_, $R$ tiene $r$ filas no nulas. Sea $k_i$ la columna en la que la fila $i$ de $R$ tiene su primera entrada no nula, con $1 \leq i \leq r$.

Sea $R'$ una matriz escalonada reducida por filas tal que su espacio fila sea $S$. $R'$ tiene $r$ filas no nulas por el mismo razonamiento anterior.

Sea $k'_i$ la columna en la que la fila $i$ de $R'$ tiene su primera entrada no nula. Dado que $R$ y $R'$ tienen el mismo espacio fila, por _Teorema 8.4_, $\{k_1,\ \dots\ , k_r\} = \{k'_1,\ \dots\ , k'_r\}$, y dado que $k_1 <\ \dots\ < k_r$ y $k'_1 <\ \dots\ < k'_r$, entonces $k_i = k'_i$.

Sean $u_i, w_i$ los vectores fila $i$ de $R$ y $R'$ respectivamente. Por _Teorema 8.3_, $u_i = (u_i)_{k'_1} \cdot w_1 +\ \dots\ + (u_i)_{k'_r} \cdot w_r = (u_i)_{k_1} \cdot w_1 +\ \dots\ + (u_i)_{k_r} \cdot w_r = (u_i)_{k_i} \cdot w_i = 1 \cdot w_i = w_i$, por definición de las filas de una matriz escalonada reducida por filas. 

Por lo tanto las filas no nulas de $R$ y $R'$ son las mismas en el mismo orden, $R = R'$ y $R$ es única.

## Tags

- algebra_lineal
- espacio_fila
- teorema
