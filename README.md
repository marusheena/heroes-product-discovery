# HEROES · Product discovery

HEROES es un asistente académico con IA para alumnado neurodivergente. Está diseñado a partir de la investigación con alumnado autista y actúa como una capa externa de función ejecutiva: adapta el contenido de clase, organiza qué toca cada día, reparte el estudio de la evaluación y acompaña paso a paso para empezar, seguir y terminar cada tarea.

Este repositorio publica el discovery de HEROES: la investigación con la que se toman las decisiones de producto, para que pueda servir a otras familias, profesionales y equipos que trabajan en educación y neurodiversidad.

## De dónde sale

- **17 años de observación directa** acompañando a un estudiante autista en todas las etapas educativas que ha cursado.
- **Una investigación cualitativa con 12 participantes:** 7 familias, 2 profesionales de apoyo especializado en autismo y 3 docentes.
- **Literatura científica** que contrasta cada hallazgo, con una ficha por fuente.

## Qué hay aquí

| Carpeta | Qué contiene |
|---|---|
| `investigacion/01-insights/` | 15 insights: patrones que se repiten en el aprendizaje del alumnado autista, cada uno con lo observado, lo que dice la investigación, su implicación para el producto y su nivel de confianza. |
| `investigacion/02-evidencia/` | Una ficha por estudio o fuente externa: qué demuestra, sus límites, cómo se usa en HEROES y su fiabilidad. |
| `investigacion/02-evidencia/informes/` | Informes de investigación que sirven de mapa de fuentes. No son evidencia por sí mismos. |
| `principios/adaptacion-de-enunciados.md` | 25 reglas para adaptar el enunciado de una tarea o un ejercicio a un formato claro y literal, sin bajar el nivel. Cada regla dice qué hacer, por qué, en qué se apoya, con qué confianza y cómo se comprueba. Las puede usar ya el profesorado o una familia, sin esperar a HEROES. |
| `principios/interaccion.md` | 10 principios de cómo se comporta y cómo habla HEROES: qué aparece en la pantalla, cómo se dirige al estudiante y cuándo toma la iniciativa. |

### Cómo se trabaja

| Archivo | Qué contiene |
|---|---|
| `como-trabajamos.md` | El flujo de Spec-Driven Development, quién decide qué, el nivel de supervisión de los agentes de IA y los límites que no se cruzan. |
| `decisiones.md` | Una selección de decisiones de producto, cada una con su porqué. Cuando una cambia, la anterior se queda marcada como sustituida. |
| `adaptador/casos-de-prueba.md` | Los enunciados con los que se prueba el prototipo del adaptador y lo que tiene que salir en cada uno. |

## Cómo leerlo

Todo se organiza en tres escalones, y cada uno se apoya en el anterior:

| | Qué es | Pregunta que responde |
|---|---|---|
| **Evidencia** (EV) | Lo que dice un estudio externo | ¿Qué ha demostrado la investigación? |
| **Insight** (INS) | Un patrón observado en el alumnado, contrastado con esa evidencia | ¿Qué le pasa al alumnado y por qué importa? |
| **Regla** (R) | Lo que hace HEROES por ese patrón | ¿Qué hacemos entonces? |

Un ejemplo con el lenguaje figurado:

1. **Evidencia (EV-04):** un estudio con 243 personas autistas comparó textos originales con textos simplificados por la herramienta Open Book, que, entre otras cosas, explica las metáforas y las frases hechas. Con los textos simplificados respondieron bien más preguntas de comprensión (Cerga-Pashoja et al., 2019).
2. **Insight (INS-02):** el problema no es solo empezar una tarea, también acceder al contenido. Cambiar la forma del texto, sin cambiar lo que dice, ayuda a entenderlo.
3. **Regla (R-07):** las instrucciones del enunciado se escriben en lenguaje literal, sin metáforas, frases hechas ni dobles sentidos.

Además:

- **Códigos.** `INS-XX` es un insight, `EV-XX` una ficha de evidencia, `R-XX` una regla de adaptación de enunciados, `P-XX` un principio de interacción e `IDEA-XX` una idea del backlog del producto.
- **Dato, inferencia e hipótesis.** Cada documento separa lo que dice una fuente (dato), lo que deducimos para HEROES (inferencia) y lo que observamos pero aún no podemos demostrar (hipótesis).
- **Confianza de un insight:** alta si coinciden la investigación propia y la literatura; media si solo hay una de las dos o es la observación de un solo caso; baja si es una idea sin contrastar.
- **Fiabilidad de una fuente:** alta para metaanálisis, revisiones sistemáticas y ensayos controlados; media para estudios con revisión por pares pero muestra pequeña; baja para guías, divulgación o prensa.
- **Los cambios se registran.** Cuando un insight cambia, se indica qué decía antes y por qué cambió.

## Estado

HEROES se construye por capas. Cada capa es una funcionalidad del producto con su propio PRD, su spec y sus evals, y se diseña, se prueba y se mide por separado.

- **Discovery:** terminado, y abierto a nuevas fuentes.
- **Capa 1, adaptador de enunciados:** prototipo en construcción. Tiene su especificación, su system prompt, los casos de prueba y las evals diseñadas.
- **Siguientes capas:** el planificador de evaluación (la primera iniciativa del producto), el adaptador de apuntes y el acompañamiento de trabajos de principio a fin.

## Privacidad

Aquí no hay datos que identifiquen a estudiantes, menores ni familias: ni nombres, ni centros, ni cursos, ni asignaturas concretas, ni datos de salud. Las personas se citan con un código (U01 para la observación de campo, P01 para familias, A01 para profesionales de apoyo especializado en autismo y D01 para docentes).

## Autoría y licencia

HEROES es un proyecto de [Maruxa Moreira](https://maruxamoreira.com), Product Manager & Builder. La documentación del proyecto está registrada en Safe Creative.

Este contenido se publica con licencia [CC BY-NC 4.0](LICENSE): puedes leerlo, compartirlo y citarlo indicando la autoría, pero no usarlo con fines comerciales.
