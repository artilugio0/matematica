# Teorema 8.3


Sean $R \in \mathbb{K}^{m \times n}$ una matriz escalonada reducida por filas no nula, $v_1,\ \dots\ , v_r$ los vectores fila no nulos de $R$, $S$ el espacio fila de $R$ y $u \in S$.

Sean $k_i = lead(v_i)$.

$u = \sum\limits_{i = 1}^r (u)_{k_i} \cdot v_i$.

**Demostración**:

Como $R$ es una matriz escalonada reducida por filas, por _Teorema 8.2_, sus vectores fila no nulos forman una base de $S$. Entonces, existen $x_1,\ \dots\ , x_r \in \mathbb{K}$ tales que $u = x_1 \cdot v_1 +\ \dots\ + x_r \cdot v_r$. Planteando la igualdad por coordenadas y aplicando el _Teorema 7.2_, se tiene $(u)_j = x_1 \cdot (v_1)_j +\ \dots\ + x_r \cdot (v_r)_j$.

En particular para $1 \leq i \leq r$ se cumple $(u)_{k_i} = x_1 \cdot (v_1)_{k_i} +\ \dots\ + x_r \cdot (v_r)_{k_i} = x_i \cdot (v_i)_{k_i} = x_i$ por definición de las filas de una matriz escalonada reducida por filas. Por lo tanto $x_i = (u)_{k_i}$ y $u = \sum\limits_{i = 1}^r (u)_{k_i} \cdot v_i$.

## Tags

- algebra_lineal
- espacio_fila
- teorema
