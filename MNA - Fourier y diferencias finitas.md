---
categories:
  - "[[ITBA.base|ITBA]]"
Tags:
  - mna
Materia: "[[MNA.base|MNA]]"
temas:
  - Series de Fourier
  - Convergencia de Dirichlet
  - Parseval
  - Transformada de Fourier
  - Ecuación del calor
  - Diferencias finitas
  - Esquema implícito y explícito
  - Dirichlet y Neumann
---
# MNA - Fourier y diferencias finitas

[MNA](Categories/MNA.base)

Series de Fourier, transformada de Fourier y esquemas numéricos para la ecuación del calor. Las fórmulas y los pasos siguen mis recetas de la cursada.

## Serie trigonométrica de Fourier

Aproxima una función periódica de período $L$ con senos y cosenos:

$$S_N f(x) = \frac{a_0}{2} + \sum_{n=1}^{N}\big(a_n\cos(\omega_n x) + b_n\sin(\omega_n x)\big), \qquad \omega_n = \frac{2\pi}{L}\,n$$

$$\frac{a_0}{2} = \frac{1}{L}\int_L f\,dx, \qquad a_n = \frac{2}{L}\int_L f\cos(\omega_n x)\,dx, \qquad b_n = \frac{2}{L}\int_L f\sin(\omega_n x)\,dx$$

Funciona porque senos y cosenos son **ortogonales** en un período: cada coeficiente es una proyección, como en [Gram-Schmidt](Resumen%20MNA.md#Gram-Schmidt%20y%20BON%20*%28Clase%2009/04%29*).

> [!tip] Receta
> 1. Mirar la simetría. Si $f$ es **par**, $b_n = 0$. Si es **impar**, $a_n = 0$ (también $a_0$).
> 2. Calcular $\frac{a_0}{2}$, que es el valor medio de $f$.
> 3. Calcular los $a_n$ y $b_n$ que no se anulan, por partes si hace falta.
> 4. Reemplazar $\cos(2\pi n) = 1$, $\sin(2\pi n) = 0$ y $\cos(\pi n) = (-1)^n$.
> 5. Armar $f(x) \sim S_N f(x)$.

> [!warning] La simetría es de la extensión periódica
> $f(x) = x$ en $[0,1)$ con período 1 **no** es impar. Su extensión periódica es una impar más la constante $\frac12$.

### Convergencia

**Teorema de Dirichlet.** Si $f$ es suave a trozos, en cada punto la serie converge al promedio de los límites laterales:

$$\lim_{N\to\infty} S_N f(x_0) = \frac{f(x_0^+) + f(x_0^-)}{2}$$

Donde $f$ es continua, eso es $f(x_0)$. En los **bordes** del período hay que mirar la extensión periódica: el límite por izquierda en $x=0$ es el valor al final del período anterior.

### Otras formas

- **Exponencial:** $f(x) = \sum_{n=-\infty}^{\infty} c_n e^{i\omega_n x}$, con $c_0 = \frac{a_0}{2}$, $c_n = \frac{a_n - ib_n}{2}$ y $c_{-n} = \overline{c_n}$ (si $f$ es real).
- **De laboratorio:** $f(x) = p_0 + \sum p_n\cos(\omega_n x + \varphi_n)$, con $p_0 = \frac{a_0}{2}$, $p_n = \sqrt{a_n^2 + b_n^2}$ y $\varphi_n = -\arctan(b_n/a_n)$, ajustando el cuadrante si $a_n < 0$.

### Teoremas

- **Parseval:** $\frac{1}{L}\int_L |f|^2dx = \frac{a_0^2}{4} + \frac12\sum_{n=1}^{\infty}(a_n^2 + b_n^2)$. Sirve para calcular sumas de series.
- **Bessel:** con una suma finita vale $\geq$.
- **Derivada** (si la extensión periódica de $f$ es continua): $f'(x) = \sum(\omega_n b_n\cos\omega_n x - \omega_n a_n\sin\omega_n x)$.
- **Integral:** $F(x) = \frac{a_0}{2}x + \sum\left(-\frac{b_n}{\omega_n}\cos\omega_n x + \frac{a_n}{\omega_n}\sin\omega_n x\right) + C$.

### Ejemplo: $f(x) = 1 - x$ en $[0,1)$, período 1

> [!success]- Resolución
> $L = 1$, $\omega_n = 2\pi n$.
>
> $\frac{a_0}{2} = \int_0^1 (1-x)\,dx = \frac12$.
>
> $a_n = 2\int_0^1 (1-x)\cos(2\pi n x)\,dx = 0$.
>
> $b_n = 2\int_0^1 (1-x)\sin(2\pi n x)\,dx = \frac{1}{\pi n}$.
>
> $$f(x) \sim \frac12 + \sum_{n=1}^{\infty}\frac{1}{\pi n}\sin(2\pi n x)$$
>
> **¿A qué converge?** En $x = \frac12$ es continua: converge a $\frac12$. En $x = 0$ hay un salto: $\frac{f(0^+) + f(0^-)}{2} = \frac{1 + 0}{2} = \frac12$, que no es $f(0) = 1$.
>
> **Con Parseval:** $\int_0^1(1-x)^2dx = \frac13 = \frac14 + \frac12\sum\frac{1}{\pi^2n^2}$, y de ahí $\sum\frac{1}{n^2} = \frac{\pi^2}{6}$.

---

## Transformada de Fourier

$$\mathcal{F}\{f\}(\omega) = \int_{-\infty}^{+\infty} f(x)\,e^{-i\omega x}\,dx$$

> [!tip] Receta
> 1. Recortar la integral al intervalo donde $f \neq 0$.
> 2. Integrar $e^{-i\omega x}$ como cualquier exponencial, con constante $-i\omega$.
> 3. Calcular aparte $\omega = 0$ si quedó dividiendo: ahí vale $\int f$.
> 4. Usar $e^{i\theta} - e^{-i\theta} = 2i\sin\theta$ para simplificar.

| $f(x)$ | $\mathcal{F}\{f\}(\omega)$ |
|---|---|
| $1$ en $[0,1]$, $0$ afuera | $\dfrac{1 - e^{-i\omega}}{i\omega}$ |
| $1$ en $[-a,a]$, $0$ afuera | $\dfrac{2\sin(a\omega)}{\omega}$ |
| $e^{-ax}$ para $x \geq 0$, $a>0$ | $\dfrac{1}{a + i\omega}$ |
| $e^{-a\lvert x\rvert}$, $a>0$ | $\dfrac{2a}{a^2 + \omega^2}$ |

---

## Ecuación del calor por diferencias finitas

Se busca $u(x,t)$ con $u_t = u_{xx}$ en $[a,b]$, una condición inicial $u(x,0) = f(x)$ y condiciones de borde.

> [!tip] Receta
> 1. Discretizar el espacio: $h = \frac{b-a}{N+1}$, con $N$ nodos internos. Con 4 nodos internos en $[0,1]$, $h = \frac15$.
> 2. Discretizar el tiempo: $k = \Delta t$, $t^n = nk$. Definir $r = \frac{k}{h^2}$.
> 3. Escribir el esquema elegido en cada nodo interno.
> 4. Reemplazar los bordes.
> 5. Pasar a forma matricial y plantear $U_i^0 = f(x_i)$.

### Los dos esquemas

| | Implícito | Explícito |
|---|---|---|
| Segunda derivada | en $t^{n+1}$ | en $t^n$ |
| Ecuación | $-rU_{i-1}^{n+1} + (1+2r)U_i^{n+1} - rU_{i+1}^{n+1} = U_i^n$ | $U_i^{n+1} = rU_{i-1}^n + (1-2r)U_i^n + rU_{i+1}^n$ |
| Forma matricial | $A\,U^{n+1} = U^n + $ bordes | $U^{n+1} = C\,U^n + $ bordes |
| Costo por paso | resolver un sistema | multiplicar |
| Estabilidad | siempre | sólo si $r \leq \frac12$ |

### Condiciones de borde

- **Dirichlet**, $u(a,t) = \alpha$: $U_0^{n+1} = \alpha$ es un dato. El término $r\alpha$ pasa sumando al lado derecho.
- **Neumann**, $u_x(a,t) = \alpha$: $\frac{U_1^{n+1} - U_0^{n+1}}{h} = \alpha$, entonces $U_0^{n+1} = U_1^{n+1} - h\alpha$. En el otro borde, $U_{N+1}^{n+1} = U_N^{n+1} + h\beta$.

> [!warning] Hay dos formas de discretizar Neumann
> La de arriba, de primer orden, deja como incógnitas sólo los nodos internos: con $u_x = 0$, la fila del borde tiene $1+r$ en la diagonal. La otra usa un **nodo fantasma** ($U_{-1} = U_1$), agrega el borde como incógnita y su fila queda con $1+2r$ y $-2r$. El script `HEAT.py` usa la segunda, así que su matriz no coincide con la de la receta. Las dos son válidas; hay que usar la que pida el enunciado.

### Ejemplo: 4 nodos internos, esquema implícito

> [!success]- Dirichlet en los dos bordes, $u(0,t) = \alpha$ y $u(1,t) = \beta$
> $$\begin{pmatrix} 1+2r & -r & 0 & 0 \\ -r & 1+2r & -r & 0 \\ 0 & -r & 1+2r & -r \\ 0 & 0 & -r & 1+2r \end{pmatrix}\begin{pmatrix}U_1\\U_2\\U_3\\U_4\end{pmatrix}^{n+1} = \begin{pmatrix}U_1\\U_2\\U_3\\U_4\end{pmatrix}^{n} + \begin{pmatrix}r\alpha\\0\\0\\r\beta\end{pmatrix}$$

> [!success]- Dirichlet a la izquierda, $u(0,t) = \alpha$, y Neumann a la derecha, $u_x(1,t) = 0$
> De $u_x = 0$ sale $U_5 = U_4$. En la última fila, $-rU_3 + (1+2r)U_4 - rU_4 = -rU_3 + (1+r)U_4$:
>
> $$\begin{pmatrix} 1+2r & -r & 0 & 0 \\ -r & 1+2r & -r & 0 \\ 0 & -r & 1+2r & -r \\ 0 & 0 & -r & 1+r \end{pmatrix}U^{n+1} = U^n + \begin{pmatrix}r\alpha\\0\\0\\0\end{pmatrix}$$

## Problema de contorno

Para $u'' + pu' + qu = f(x)$ con $u(a)$ y $u(b)$ dados no hay tiempo: sale un único sistema. Con diferencias centradas, en cada nodo interno

$$\left(\frac{1}{h^2} - \frac{p}{2h}\right)U_{i-1} + \left(q - \frac{2}{h^2}\right)U_i + \left(\frac{1}{h^2} + \frac{p}{2h}\right)U_{i+1} = f(x_i)$$

y los valores de borde pasan restando al lado derecho.

## Errores comunes

1. Olvidar que el término constante de la serie es $\frac{a_0}{2}$ y no $a_0$.
2. Decir que la serie converge a $f(x_0)$ en un salto. Converge al promedio.
3. Usar $h = \frac1N$ cuando $N$ son los nodos **internos**. Es $\frac{1}{N+1}$.
4. Poner el término de borde en la matriz cuando es Dirichlet. Va en el lado derecho.
5. Usar el esquema explícito con $r > \frac12$: la solución oscila y crece.

---

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (MNA)**

- [Resumen MNA](Resumen%20MNA.md) — ortogonalidad y proyecciones, la base de Fourier; sistemas lineales
- [MNA - Cheatsheet de factorizaciones y scripts](MNA%20-%20Cheatsheet%20de%20factorizaciones%20y%20scripts.md) — scripts para verificar los coeficientes y la matriz

<!-- notas-relacionadas:fin -->
