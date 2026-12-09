---
categories:
  - "[[ITBA.base|ITBA]]"
Materia: "[[protos.base|protos]]"
temas:
  - Switch
  - Capa 2
  - MAC
---
### 🔀 Switch

Un **switch** es un dispositivo de red inteligente que opera en la **capa 2 (Enlace de datos)** del modelo OSI.

**¿Qué hace?**

- Aprende y almacena las **direcciones MAC** de cada dispositivo conectado en una tabla (MAC Address Table)
- Cuando recibe un frame, lo envía **únicamente al puerto de destino correcto**
- Cada puerto tiene su propio **dominio de colisión** separado
- Permite comunicaciones **simultáneas** entre múltiples pares de dispositivos

---

<!-- notas-relacionadas:inicio -->

## Notas relacionadas

**Misma materia (Protos)**

- [8. Protos - Enlace](8.%20Protos%20-%20Enlace.md) — capa 2, direcciones MAC
- [Hub](Hub.md) — Retoma los dominios de colisión para comparar el comportamiento del switch y del hub.

- [Interfaz](Interfaz.md) — puertos e interfaces

<!-- notas-relacionadas:fin -->
