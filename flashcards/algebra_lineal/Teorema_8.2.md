# Teorema 8.2


Sea $R \in \mathbb{K}^{m \times n}$ una matriz escalonada reducida por filas no nula.

Los vectores fila no nulos de $R$ forman una base del espacio fila de $R$.

**Demostración**:

Los vectores fila de $R$ no nulos generan el espacio fila de $R$, dado que los vectores nulos son combinaciones lineales de los no nulos.

Sean $v_1,\ \dots\ , v_r \in \mathbb{K}^n$ los vectores fila no nulos de $R$ ordenados por su número de fila y $k_i$ la columna donde el vector $v_i$ tiene su primera coordenada no nula.

Si $\alpha_1 \cdot v_1 +\ \dots\ + \alpha_r \cdot v_r = o$ con $\alpha_i \in \mathbb{K}$, entonces se debe cumplir que $\alpha_1 \cdot (v_1)_j +\ \dots\ + \alpha_r \cdot (v_r)_j = 0$ para $1 \leq j \leq n$ (es decir que cada coordenada sea $0$). En particular se debe cumplir que $\alpha_1 \cdot (v_1)_{k_i} +\ \dots\ + \alpha_r \cdot (v_r)_{k_i} = 0$ para todo $1 \leq i \leq r$. Pero eso implica que $\alpha_i \cdot (v_i)_{k_i} = 0$, dado que por definición de $R$ el único vector fila con coordenada no nula en la posición $k_i$ es $v_i$. Y por lo tanto, $\alpha_i = 0$. Como esto se cumple para todo $i$, entonces $\alpha_1 =\ \dots\ = \alpha_r = 0$. Por lo tanto $v_1,\ \dots\ , v_r$ son linealmente independientes y forman una base del espacio fila de $R$.

## Tags

- algebra_lineal
- espacio_fila
- teorema
