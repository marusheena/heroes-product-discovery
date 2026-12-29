---
id: EV-73
titulo: Huryn (2026). Agent harness, cómo construir tu propio Claude Code
tipo: guía o divulgación
fiabilidad: media
estado: borrador
ultima_revision: 2026-12-22
relacionados: [EV-67, P-08]
---

# EV-73. Huryn (2026). Agent harness, cómo construir tu propio Claude Code

## Cita

Huryn, P. (2026). "Agent Harness: How I Built My Own Claude Code, Step by Step". *The Product Compass*, 5 de noviembre de 2026. https://www.productcompass.pm/p/build-your-own-agent-harness. Código: https://github.com/phuryn/mini-harness

Leído entero por la PM el 2026-12-17 y por el agente el 2026-12-16.

## Qué es

Newsletter de pago. El autor construye paso a paso un harness, el programa que rodea al modelo y hace lo que este pide: herramientas, memoria y normas de seguridad. Claude Code, Codex y Cursor son harnesses. Publica el código y unas pruebas propias.

## Qué dice

- **El modelo decide y el harness hace.** Con el mismo modelo, el resultado cambia según el harness. En sus pruebas, con Claude Haiku la nota media pasó de 7,6 a 9,2.
- **Lo que lee el agente también es diseño.** Un error que solo dice "falló" hace que el agente repita a ciegas; uno que dice qué hacer después le permite arreglarlo. Lo llama la experiencia de usuario del agente.
- **Quien hace el trabajo no lo corrige.** Antes de algo arriesgado se pide permiso. El juez que aprueba acciones nunca ve el contenido de archivos o páginas, porque ahí se esconden órdenes. Cuando el agente dice "terminado", lo revisa otra IA que no ha visto el trabajo.

## Límites

- Pocas pruebas (10 tareas, 5 intentos), hechas por el propio autor. Él mismo dice que las diferencias son pequeñas.
- Trata agentes de programación, no educación ni autismo.

## Implicación para HEROES

Propuestas, no decisiones.

1. La calidad de HEROES depende de lo que se construye alrededor del modelo (los pasos, las reglas y lo que ve), no solo de qué modelo se elija.
2. Las reglas del system prompt y los mensajes que recibe el modelo se diseñan con el mismo cuidado que una pantalla.
3. En las evals del adaptador, el juez (LLM como juez) es distinto del modelo que genera la adaptación y no ve cómo se generó.
4. Refuerza tratar el texto del enunciado como datos, nunca como órdenes (EV-67).

## Fiabilidad

**Media:** código público y pruebas propias, pero pocas y sin revisión externa.
