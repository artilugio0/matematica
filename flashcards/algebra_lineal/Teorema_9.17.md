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

## Tags

- algebra_lineal
- transformaciones_lineales
- teorema
