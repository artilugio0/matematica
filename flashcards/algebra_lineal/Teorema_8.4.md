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

## Tags

- algebra_lineal
- espacio_fila
- teorema
