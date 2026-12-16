---
id: EV-67
titulo: Huryn (2026). Agentes de Claude dentro de un producto
tipo: guía o divulgación
fiabilidad: baja
estado: borrador
ultima_revision: 2026-12-16
relacionados: [P-08]
---

# EV-67. Huryn (2026). Agentes de Claude dentro de un producto

## Cita

Huryn, P. (2026). "Claude Agents in Your Product: The Ultimate Guide for PMs". *The Product Compass*, 28 de noviembre de 2026. https://www.productcompass.pm/p/build-ai-agents-with-claude

## Qué es

Newsletter de pago. El autor cuenta cómo construyó cuatro agentes que atienden a las personas suscritas a su web, uno de ellos con operaciones de facturación.

## Qué demuestra

Nada como dato sobre personas. Describe una práctica de diseño:

- Hay reglas que se piden en el prompt, y el modelo casi siempre las cumple. Otras se hacen cumplir en código, y el modelo no puede saltárselas (guardrails).
- Un cambio que propone el agente solo se ejecuta cuando la persona pulsa un botón. El agente no puede hacer ese clic.
- Antes de lanzar un agente hay que intentar romperlo con seis preguntas. El autor dice que siguen las listas Top 10 de OWASP para aplicaciones con LLM y con agentes.

## Límites

- Sin datos de usuarias. Los costes (0,003 $ por mensaje con Sonnet 5.5) salen de una sola prueba del autor, del 26 de noviembre de 2026.
- No trata el autismo ni la educación.

## Implicación para HEROES

**Inferencia.** P-08 la usa para decidir que el plan solo cambia cuando la estudiante o su familia pulsa «Sí, cámbialo», y que eso lo garantiza el programa, no el prompt.

## Fiabilidad

**Baja** como evidencia: es la práctica de un profesional reconocido, no un estudio. Las seis preguntas se apoyan en OWASP, que es una referencia de seguridad reconocida.
