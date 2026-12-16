---
id: EV-61
titulo: Barbu, Martín-Valdivia y Ureña-López (2013). Open Book, descripción de la herramienta
tipo: guía o divulgación
fiabilidad: baja
estado: borrador
ultima_revision: 2026-12-16
relacionados: [R-07, R-08, R-09, EV-04]
---

# EV-61. Barbu, Martín-Valdivia y Ureña-López (2013). Open Book, descripción de la herramienta

## Cita

Barbu, E., Martín-Valdivia, M. T. y Ureña-López, L. A. (2013). Open Book: a tool for helping ASD users' semantic comprehension. En *Proceedings of the Second Workshop on Natural Language Processing for Improving Textual Accessibility (NLP4ITA)*, 11-19. Atlanta: Association for Computational Linguistics. https://aclanthology.org/W13-1502/

Comprobada en ACL Anthology y en el texto completo. El tercer autor es Ureña-López.

## Qué es

Artículo técnico de la Universidad de Jaén, dentro del proyecto europeo FIRST. Describe los componentes semánticos de Open Book. No es un estudio con personas.

## Qué demuestra

- Describe cuatro componentes: imágenes para conceptos difíciles (con desambiguación del significado de la palabra), detección de modismos con su definición, temas y palabras clave del documento, y un filtro según el perfil de la persona usuaria.
- Menciona un servicio de resolución de pronombres (anáfora) y otro de simplificación sintáctica, sin describirlos.
- **No incluye ninguna evaluación con personas autistas**. Lo dice el propio artículo: los estudios con pacientes quedan fuera de su propósito.

## Límites

- Es una descripción de herramienta: no prueba que nada funcione.
- No describe la sustitución de palabras raras por sinónimos ni el desarrollo de siglas como componentes implementados. Solo aparecen en una lista de cambios que hicieron a mano cuidadoras y cuidadores en 25 documentos en español.

## Implicación para HEROES

**Inferencia:**

- R-07 (modismos): lo respalda solo como descripción. Open Book detecta modismos y los explica.
- R-08 ("Open Book sustituye palabras raras y polisémicas"): **este artículo no lo dice**. La descripción de esa función está en EV-04.
- R-09 ("Open Book desarrolla siglas y resuelve a qué se refieren los pronombres"): **este artículo no lo respalda**. Solo menciona un servicio de pronombres sin detalles y no habla de siglas. La fuente buena es EV-04.

**Propuesta:** R-08 y R-09 ya citan EV-04 (PR #124). Falta quitar Barbu et al. (2013) de esas dos reglas y dejarlo solo en R-07.

## Fiabilidad

**Baja.** Descripción técnica sin evaluación con personas. Pasa por revisión en un taller de congreso, pero no aporta datos.
