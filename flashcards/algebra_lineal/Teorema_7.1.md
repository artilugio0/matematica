# Teorema 7.1


Sean $V$ un espacio vectorial de dimensión $n$, $B = \{v_1,\ \dots\ , v_n\}$ una base de $V$.

Para todo $v \in V$ sus coordenadas en la base $B$ existen y son únicas.

**Demostración**:

Como $B$ es una base de $V$, entonces existen $\alpha_1,\ \dots\ , \alpha_n \in \mathbb{K}$ tales que $v = \alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n$.

Sean $\beta_1,\ \dots\ , \beta_n$ tales que $v = \beta_1 \cdot v_1 +\ \dots\ + \beta_n \cdot v_n$, entonces $\alpha_1 \cdot v_1 +\ \dots\ + \alpha_n \cdot v_n = \beta_1 \cdot v_1 +\ \dots\ + \beta_n \cdot v_n$. Por lo tanto $(\alpha_1 - \beta_1) \cdot v_1 +\ \dots\ + (\alpha_n - \beta_n) \cdot v_n = o$. Como $B$ es una base, $v_1,\ \dots\ , v_n$ son linealmente independientes, lo que implica que $\alpha_1 - \beta_1 =\ \dots\ = \alpha_n - \beta_n = 0$, es decir, $\alpha_1 = \beta_1,\ \dots\ , \alpha_n = \beta_n$. Por lo tanto, las coordenadas son únicas.

## Tags

- algebra_lineal
- coordenadas
