---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[Quimica.base|Quimica]]"
temas:
  - Electrólisis
  - Leyes de Faraday
  - Sal fundida y solución acuosa
---
# Electrólisis

[Quimica](Categories/Quimica.base)

## Celda electrolítica

Es lo **inverso** de la pila: se usa una **fuente externa** para forzar una reacción **no espontánea**
($\Delta E<0$). Se invierten los signos respecto de la galvánica:

> [!important] Signos invertidos en electrólisis
> - **Cátodo** = reducción = polo **negativo** (–) (conectado al – de la fuente). Hacia él van los cationes.
> - **Ánodo** = oxidación = polo **positivo** (+). Hacia él van los aniones.

## Leyes de Faraday

> *"La cantidad de sustancia oxidada/reducida en un electrodo es proporcional a la carga que circula."*
$$Q = i\cdot t \qquad n_{e^-}=\frac{Q}{F}=\frac{i\,t}{96500}$$
Luego, por estequiometría de la hemirreacción, se obtienen los moles/masa de producto. Si hay
**rendimiento de corriente** $<100\%$, se multiplica $Q$ útil por ese factor. Para gases se usa $PV=nRT$.

## ¿Sal fundida o solución acuosa?

En solución acuosa, **el agua compite** con los iones por reducirse/oxidarse:
- Reducción del agua: $2H_2O+2e^-\to H_2+2OH^-$ ($E^\circ=-0{,}83$ V)
- Oxidación del agua: $2H_2O\to O_2+4H^++4e^-$ ($E^\circ=+1{,}23$ V; algunos enunciados dan $0{,}40$ con $O_2+2H_2O+4e^-\to4OH^-$)

> [!warning] Cómo decidir qué especie reacciona
> Calculá con Nernst (concentraciones reales) el **potencial de reducción** de la especie y del agua en cada electrodo.
> - **Cátodo:** se reduce la de potencial de reducción **más alto**.
> - **Ánodo:** se oxida la de potencial de reducción **más bajo**.
>
> Si en el cátodo gana el agua, **no se obtiene el metal en solución acuosa** y hay que usar la **sal fundida**. Pasa con Na, K, Mg y Al: $Mg^{2+}$ ($-2{,}38$ V) pierde contra el agua ($-0{,}83$ V).

## Receta

1. Disociar la sal; ubicar catión → cátodo (red.), anión → ánodo (ox.).
2. En **acuoso**, comparar cada hemirreacción con la del agua vía Nernst → elegir la real.
3. Escribir hemirreacciones + global.
4. $Q=i\,t$ (× rendimiento si lo hay) → $n_{e^-}=Q/F$ → moles/masa/volumen por estequiometría.
5. Para el pH final: contar los $H^+$ ó $OH^-$ generados en los electrodos.

## Ejercicios resueltos

### Ejemplo 1: Obtener Mg metálico
Se quieren 10 g de Mg de MgCl₂; $i=5$ A.
**a)** Para reducir $Mg^{2+}$ ($\Delta E=-2{,}41$ V con Nernst) vs. reducir agua ($\Delta E=-0{,}3$ V): gana el agua → **hay que usar la sal fundida**.
**b)** Cátodo: $Mg^{2+}+2e^-\to Mg$; ánodo: $2Cl^-\to Cl_2+2e^-$; global $Mg^{2+}+2Cl^-\to Mg+Cl_2$.
**c)** $n_{Mg}=\frac{10}{24{,}31}=0{,}41$ mol → $Q=0{,}41\cdot2\cdot96500=79130$ C → $t=\frac{79130}{5}=\boxed{15826\ \text{s}}$.

### Ejemplo 2: Recubrir con Ni; ¿se puede con Mg?
Electrólisis de NiSO₄ para depositar 10 g de Ni con $i=5$ A.
**a)** $Ni^{2+}+2e^-\to Ni$ (reducción, ocurre en el **cátodo, polo –**) → el objeto se conecta al **polo negativo**.
**b)** $n_{Ni}=\frac{10}{58{,}7}=0{,}17$ mol → $Q=0{,}17\cdot2\cdot96500=32810$ C → $t=\frac{32810}{5}=\boxed{6562\ \text{s}}$.
**c)** Con MgCl₂ acuoso **no** se puede (gana la reducción del agua, igual que el Ejemplo 1).

### Ejemplo 3: Electrólisis de CuSO₄ acuoso
1 L CuSO₄ 1 M, 2,3 A, 2 h, rendimiento 80%, electrodos inertes:
- **a)** Cátodo: $Cu^{2+}+2e^-\to Cu$ (gana al agua). Ánodo: $2H_2O\to O_2+4H^++4e^-$ (el $SO_4^{2-}$ ya está en máxima oxidación).
- **b)** Volumen de O₂ medido a 25 °C, 1,2 atm → $V=0{,}699$ L.
- **c)** pH final por los $H^+$ generados → $pH=0{,}86$. **d)** Si se diluye a 2 L → $pH=1{,}16$.

> [!tip] Si el ánodo es del mismo metal (no inerte)
> Con **ánodo de cobre** en CuSO₄, en vez de oxidarse el agua se **oxida el cobre del ánodo**
> ($Cu\to Cu^{2+}+2e^-$): el metal se disuelve en un electrodo y se deposita en el otro
> (principio de la **refinación electrolítica del cobre**).

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Química)**

- [Electroquímica](Electroquímica.md) — celdas galvánicas y Nernst, que se usa para decidir qué especie reacciona
- [Química - Formulario](Química%20-%20Formulario.md) — potenciales estándar y constantes

<!-- notas-relacionadas:fin -->
