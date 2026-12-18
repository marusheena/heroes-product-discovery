---
titulo: Decisiones globales de HEROES
estado: borrador
ultima_revision: 2026-12-04
---

# Decisiones globales de HEROES

Este archivo recoge las decisiones que afectan a todo el producto. Aquí se publica una selección: las que explican cómo se decide en HEROES. Las internas del equipo se quedan fuera, así que la numeración tiene huecos.

## Cómo se usa este archivo

- Cada decisión tiene un apartado propio con un ID (DEC-01, DEC-02...), fecha, decisión, por qué y estado.
- Las decisiones nunca se reescriben. Si una decisión cambia, se añade una nueva al final y la anterior pasa a estado "sustituida por DEC-XX". El texto de la anterior se deja tal cual, porque el motivo de cada cambio vale tanto como el estado actual.
- Cuando no conocemos la fecha exacta, pone "antes del 31/10/2026".
- Estados posibles: vigente o sustituida por DEC-XX.

## DEC-02. Segmento: alumnado neurodivergente de cualquier etapa educativa

- **Fecha:** antes del 31/10/2026
- **Decisión:** HEROES se dirige al alumnado neurodivergente de Primaria, ESO, Bachillerato y FP. Está diseñado a partir de la investigación con alumnado autista. La universidad queda fuera hasta validarla.
- **Por qué:** la investigación cubre esas etapas y parte del alumnado autista. Que HEROES sirva igual a otros perfiles (TDAH, dislexia u otros) es una hipótesis pendiente de validar. La universidad no se ha investigado todavía.
- **Estado:** vigente

## DEC-03. La primera iniciativa es el planificador de evaluación

- **Fecha:** antes del 31/10/2026
- **Decisión:** la primera iniciativa de producto es el planificador de evaluación.
- **Por qué:**
  - Es la necesidad más fuerte observada: repartir exámenes, trabajos y tareas diarias en el tiempo disponible sin que el estudiante cargue con el plan entero. Sale de dos casos reales (U01 y U02).
  - El adaptador de enunciados avanza en paralelo como prototipo técnico, para comprobar pronto si un modelo de IA puede adaptar un enunciado sin recortarlo. El planificador es la primera iniciativa que sigue el flujo completo, empezando por el PRD.
  - El núcleo del planificador es lógica de calendario y no depende de un modelo de lenguaje. Eso reduce el riesgo de errores de la IA con menores.
  - Pendiente: contrastar "necesidad más fuerte" con la investigación propia antes de cerrar el PRD.
- **Estado:** vigente

## DEC-04. Se quita el rango de minutos del patrón 9

- **Fecha:** antes del 31/10/2026
- **Decisión:** el patrón 9 (INS-09) no fija un rango de minutos para los bloques de trabajo.
- **Por qué:** la cifra no se puede confirmar con evidencia suficiente, aunque coincide con la experiencia observada.
- **Estado:** vigente

## DEC-05. Flujo de trabajo con Spec-Driven Development

- **Fecha:** 2026-11-03
- **Decisión:** trabajamos con Spec-Driven Development y Spec Kit, la herramienta de GitHub. El flujo es: Investigación → Insights → PRD → Spec → Plan técnico → Tareas → Código.
- **Por qué:** Spec Kit es la herramienta de GitHub para SDD y la PM ya la practica en otro proyecto. Separa la spec, el plan técnico y las tareas.
- **Estado:** vigente

## DEC-07. Nivel de supervisión B

- **Fecha:** antes del 31/10/2026
- **Decisión:** el repositorio trabaja en nivel de supervisión B. Un agente propone cambios y Maruxa aprueba cada uno antes de guardarlo en la rama principal. Lo que toque privacidad se queda siempre en revisión completa.
- **Por qué:** viene del playbook de Shakers, que da autonomía a los agentes sin perder el control. Además, HEROES trata datos de menores.
- **Estado:** vigente

## DEC-09. El estudiante elige el idioma de la explicación

- **Fecha:** 2026-11-04
- **Decisión:** el estudiante elige el idioma en el que HEROES le explica el contenido. Los términos clave aparecen también en el idioma de la asignatura. Qué idiomas entran en el MVP está pendiente de decidir.
- **Por qué:** el examen es en el idioma de la asignatura, así que el estudiante necesita conocer los términos clave en ese idioma.
- **Estado:** vigente

## DEC-11. Cada spec define su outcome y cómo se observa desde el primer día

- **Fecha:** 2026-11-16
- **Decisión:** HEROES suma Observability-Driven Development (ODD) a Spec-Driven Development. Cada spec dice, antes de construir, qué resultado tiene que conseguir para el estudiante (outcome) y qué se registra desde el primer día para saber si lo consigue (observability). Nunca se registra nada que identifique a estudiantes, menores o familias.
- **Por qué:** los agentes de IA no siempre responden igual. Si no se registra desde el principio qué hacen y qué consigue el estudiante, no se puede saber por qué fallan. Medir después de lanzar deja huecos que no se recuperan.
- **Estado:** vigente

## DEC-12. Ninguna petición a un modelo de IA dice el diagnóstico del estudiante

- **Fecha:** 2026-11-19
- **Decisión:** los prompts y las peticiones que HEROES envía a un modelo de IA no dicen que el estudiante es autista ni nombran ningún otro diagnóstico. Describen lo que el estudiante necesita: instrucciones literales, un paso cada vez, saber cuándo ha terminado. Vale para todas las piezas: el adaptador de enunciados, el planificador, el buscador de insights y lo que venga.
- **Por qué:**
  - Los modelos han aprendido estereotipos. Al leer un diagnóstico pueden infantilizar el tono, simplificar de más o bajar el nivel, y eso choca con el principio de adaptar sin recortar.
  - Un diagnóstico es un dato de salud. Si no se nombra, ese dato de un menor no sale hacia la API del modelo.
  - Las mismas necesidades las puede tener otro alumnado (por ejemplo, con TDAH o dislexia), que es la hipótesis de HEROES.
- **Pendiente:** en el prototipo del adaptador se comparará esta versión del prompt con otra que sí nombra el autismo, para comprobar con evals cuál funciona mejor. Si la comparación lo contradice, se registrará una decisión nueva.
- **Estado:** vigente

## DEC-13. En lo que ve el estudiante no aparecen ni "adaptar" ni "ayuda"

- **Fecha:** 2026-11-19
- **Decisión:** en las pantallas, botones, avisos y mensajes que ve el estudiante no aparecen las palabras "adaptar" ni "ayuda" (ni sus variantes: "adaptación", "adaptador", "ayúdame", "te ayudo"). Los textos dicen lo que pasa o lo que va a hacer el estudiante: "Empezar", "Estoy preparando los pasos", "Pega el enunciado del ejercicio que vas a hacer". HEROES decide por dentro si un enunciado se adapta o solo se acompaña, sin que el estudiante tenga que decidirlo ni notarlo. "Adaptador" se queda como nombre interno del equipo (repositorio, specs y evals).
- **Por qué:**
  - Para el estudiante no existe "adaptar": le pasa un ejercicio a su copilota y sigue. Un niño de Primaria no sabe qué es adaptar ni por qué haría falta.
  - Un adolescente puede rechazar cualquier cosa que le recuerde que necesita algo distinto que el resto de la clase, y "ayúdame" pesa tanto como "adaptar".
  - Que adaptar sea algo que HEROES hace por dentro encaja con "lo que ya es claro se deja igual": unas veces se adapta y otras solo se acompaña, y el estudiante no tiene por qué distinguirlo.
- **Estado:** vigente

## DEC-15. Se publica en abierto una selección de HEROES en un repositorio aparte

- **Fecha:** 2026-12-04
- **Decisión:** se publica en abierto el repositorio [`heroes-product-discovery`](https://github.com/marusheena/heroes-product-discovery), con licencia CC BY-NC 4.0. Contiene los insights, la evidencia, las reglas de adaptación de enunciados, cómo se trabaja, una selección de decisiones y los casos de prueba del adaptador. El repositorio de trabajo, con los PRD, las specs y el trabajo en curso, sigue privado. El contenido pasa de uno a otro una vez por semana, con una revisión de privacidad.
- **Por qué:**
  - Compartir la investigación con familias, profesionales y equipos que trabajan en educación y neurodiversidad.
  - Enseñar el método de trabajo como Product Builder: decisiones con su porqué, evidencia comprobada y trabajo con agentes de IA.
  - Un repositorio aparte, sin historial, protege lo que no se publica: el system prompt del adaptador, el trabajo en curso y los detalles de la observación de campo.
- **Revisión de privacidad:** hecha por bloques entre el 2026-12-03 y el 2026-12-04, con aprobación de la PM en cada uno. Se ha revisado archivo por archivo lo que se publica. No hay nombres, centros, cursos, asignaturas concretas ni datos de salud, y los detalles de U01 que podían identificarle están quitados. En todo el historial de este repositorio no aparece ningún nombre real.
- **Estado:** vigente

## DEC-16. HEROES no usa prácticas para quitar o corregir conductas

- **Fecha:** 2026-12-09
- **Decisión:** HEROES no usa prácticas cuyo objetivo es quitar, reducir o corregir conductas del estudiante, aunque tengan respaldo científico: extinción, refuerzo diferencial, interrumpir y redirigir estereotipias, aprendizaje sin error como norma, ni sistemas de fichas o recompensas externas. Tampoco pide al estudiante que deje de moverse, que mire a la pantalla ni que cambie su forma de regularse, y no mide la atención por el movimiento. HEROES acompaña la función ejecutiva: anticipa, divide en pasos, da la ayuda justa y la retira poco a poco.
- **Por qué:**
  - Muchas personas autistas critican estas prácticas, sobre todo cuando se trata de quitar estereotipias, que a menudo sirven para regularse y concentrarse (capítulos 4, 8 y 15 del libro, EV-51; reel de Doble Equipo y observación de campo de U01).
  - Que una práctica tenga evidencia no la hace adecuada para HEROES: la revisión del NCAEP las incluye, pero mide si cambian una conducta, no si respetan a la persona (EV-55).
  - El error forma parte de aprender, y la motivación viene de ver el propio progreso, no de premios de la herramienta (IDEA-10).
- **Lo que sí se usa de la misma revisión (EV-55):** apoyos visuales, análisis de tareas, ayudas graduadas que se retiran, intervenciones antes de que surja el bloqueo y empezar por una tarea fácil.
- **Estado:** vigente

## DEC-17. Los enunciados cedidos con permiso se pueden usar para probar chatbots

- **Fecha:** 2026-12-17
- **Decisión:** además de los enunciados inventados o públicos, se pueden usar para probar chatbots los enunciados que sus autoras o autores ceden con permiso para HEROES, siempre que no tengan ningún dato que identifique a estudiantes, centros o familias. Se revisan antes de usarlos. Por ahora no se publican en el repositorio público: el permiso es para probar HEROES, no para difundirlos.
- **Por qué:** una profesional de apoyo especializado en autismo ha cedido, con permiso de quienes los hicieron, exámenes de Lengua e Historia en dos versiones, la original y la que ella adaptó. Son la mejor referencia disponible para comparar lo que hace HEROES con lo que hace una profesional. La revisión del 2026-12-17 no encontró datos personales.
- **Estado:** vigente
