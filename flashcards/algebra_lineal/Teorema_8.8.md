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

## Tags

- algebra_lineal
- espacio_fila
