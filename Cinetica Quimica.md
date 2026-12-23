---
categories:
  - "[[ITBA.base|ITBA]]"
Tags: []
Created: 2026-04-1014:00
Materia: "[[Quimica.base|Quimica]]"
temas:
  - Velocidad de reacción
  - Ley de velocidad y orden
  - Método integral
  - Vida media
  - Arrhenius
  - Catalizadores
  - Mecanismos de reacción
---
# Cinetica Quimica
![](Attachments/Pasted%20image%2020260410140241.png)

se hace una aproximacion de la derivada
dada una reaccion quimica
$$
aA+bB \rightarrow dD +eE
$$
definimos la velocidad de reactivo (o producto)
$$
v_a=\frac{\partial C_A}{\partial t} \approx \frac{\Delta C_A}{\Delta t}
$$

## Velocidad de reaccion
unidades de velociad
cuando trabajamos con gases se puede usar presion
$$
\frac{concetracion}{tiempo}
$$
donde la concentracion es la molaridad o la presion(en gases)
y el tiempo puede ser segundos, horas, años, etc

![](Attachments/Pasted%20image%2020260410141425.png)
en reactivos hay que restar

la velocidad de reaccion es agarrar cualquier velocidad y dividirla por su coeficiente

## Teoria de la colisiones
![](Attachments/Pasted%20image%2020260410142315.png)

## Teoria del complejo activado
![](Attachments/Pasted%20image%2020260410143003.png)
no terminan una union quimica cuando ya comienzan la siguiente

## Estado de transicion
![](Attachments/Pasted%20image%2020260410143451.png)



## Teoria del complejo activado
![](Attachments/Pasted%20image%2020260410143804.png)

# Factores que afectan a la velocidad

- Naturaleza de los reactivos
- Concentracion de los reactivos
- Temperatura
- Catalizadores

## Naturaleza de los reactivos

### 1. Identidad Quimica
![](Attachments/Pasted%20image%2020260410144213.png)
las reacciones de agua con hierro son tan lentas que no ocurre

### 2. Grado de subdivision
![](Attachments/Pasted%20image%2020260410144250.png)
mas superficie -> mas puntos de contacto -> mas rapida la reaccion

### 3. Estado de agregacion
![](Attachments/Pasted%20image%2020260410144327.png)
en estado liquido es mas facil que en solido. en dos solidos no pasa nada

## Concentración de los reactivos

### ley de velocidades
![](Attachments/Pasted%20image%2020260410144536.png)

$$
v = kC_A^\alpha C_B^\beta
$$
$$
aA+bB\rightarrow dD+eE
$$
![](Attachments/Pasted%20image%2020260410144753.png)
hay que hacer experimentos para saberlos

#### Ejemplo
![](Attachments/Pasted%20image%2020260410145123.png)
![](Attachments/Pasted%20image%2020260410145132.png)

### Metodo integral
![](Attachments/Pasted%20image%2020260410145549.png)
![](Attachments/Pasted%20image%2020260410145646.png)
solo funciona para un reactivo
![](Attachments/Pasted%20image%2020260410172706.png)
t = tiempo
T = temperatura

#### Metodo integral orden 1
![](Attachments/Pasted%20image%2020260410172835.png)

#### Metodo integra orden 2
![](Attachments/Pasted%20image%2020260410173136.png)

>[!tip]
>Para saber que metodo integral es el que se usa es ver con cual queda una recta linea

![](Attachments/Pasted%20image%2020260410173701.png)

#### Tiempo de vida media
![](Attachments/Pasted%20image%2020260410173735.png)
![imagen|343](Attachments/Pasted%20image%2020260410173804.png) ![imagen|345](Attachments/Pasted%20image%2020260410173846.png)
![imagen|379](Attachments/Pasted%20image%2020260410174032.png)
#### pseudoorden
![](Attachments/Pasted%20image%2020260410174154.png)
![](Attachments/Pasted%20image%2020260410174220.png)
para B cambia tan poco que podemos considerar B constante entonces
![](Attachments/Pasted%20image%2020260410174334.png)

## Efecto de la Tempreatura
![](Attachments/Pasted%20image%2020260410180130.png)
$$
k = Ae^{-(\frac{E_a}{RT})}
$$
$R = 8{,}314\ J/(K\cdot mol)$ y $E_a$ es la energía de activación
![](Attachments/Pasted%20image%2020260410180549.png)
### Ecuacion de Arrhenius
![](Attachments/Pasted%20image%2020260410180955.png)
T en Kelvin

## Catalizadores
![](Attachments/Pasted%20image%2020260410181311.png)
aceleran la velocidad sin ser usados
tambien hay catalizadores que hacen a la reaccion ir mas lento
![](Attachments/Pasted%20image%2020260410182941.png)
![](Attachments/Pasted%20image%2020260410182919.png)


## Mecanismo de reaccion
![](Attachments/Pasted%20image%2020260410183330.png)
![](Attachments/Pasted%20image%2020260410183837.png)ver que al sumar las dos etapas da el mecanismo global
una etapa tiene que cumplir la ley de velocidades
![](Attachments/Pasted%20image%2020260410183944.png)

![](Attachments/Pasted%20image%2020260410184729.png)

![](Attachments/Pasted%20image%2020260410184820.png)

---

## Resumen del método integral

Para un solo reactivo de coeficiente $a$, con la convención de la cátedra ($a\cdot k$):

| Orden | Ley integrada | Recta ($y$ vs $t$) | $t_{1/2}$ |
|:--:|:--|:--|:--|
| **0** | $[A]=[A]_0-a k\,t$ | $[A]$ vs $t$ | $\dfrac{[A]_0}{2ak}$ |
| **1** | $\ln[A]=\ln[A]_0-a k\,t$ | $\ln[A]$ vs $t$ | $\dfrac{\ln 2}{ak}$ |
| **2** | $\dfrac{1}{[A]}=\dfrac{1}{[A]_0}+a k\,t$ | $\dfrac1{[A]}$ vs $t$ | $\dfrac{1}{ak\,[A]_0}$ |

> [!tip] ¿Qué orden es? Se prueba con cuál de las tres columnas de $y$ da una **recta**. La pendiente vale $\pm ak$ (para orden 2 es $+ak$; orden 0 y 1, $-ak$).

---

## Arrhenius con dos temperaturas

$$\ln\frac{k_2}{k_1}=\frac{E_a}{R}\left(\frac{1}{T_1}-\frac{1}{T_2}\right)$$

Sirve para sacar $E_a$ si se sabe cómo cambia $k$, y al revés. La temperatura va **en Kelvin**.

---

## Preguntas de repaso

| Afirmación o pregunta | Respuesta |
|---|---|
| $A+2B\to P$ es siempre de orden 3 | **F**: el orden sale del experimento. Coincide con los coeficientes sólo si la reacción es **elemental** |
| Un catalizador acelera porque disminuye el número de etapas | **F**: ofrece un mecanismo alternativo con **menor $E_a$**, que puede tener incluso más etapas |
| Un catalizador cambia la constante de equilibrio | **F**: se llega a la misma meseta, más rápido. Tampoco cambia $\Delta H$ |
| ¿Qué etapa del mecanismo determina la velocidad? | La **lenta** |
| ¿Qué es pseudo-orden? | El orden que se observa cuando un reactivo está en gran exceso y su concentración se absorbe en $k$ |

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Química)**

- [Equilibrio Quimico](Equilibrio%20Quimico.md) — de la velocidad al equilibrio

<!-- notas-relacionadas:fin -->
