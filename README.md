# HEROES · Product discovery

HEROES es un asistente académico con IA para alumnado neurodivergente. Está diseñado a partir de la investigación con alumnado autista y actúa como una capa externa de función ejecutiva: adapta el contenido de clase, organiza qué toca cada día, reparte el estudio de la evaluación y acompaña paso a paso para empezar, seguir y terminar cada tarea.

Este repositorio publica el discovery de HEROES: la investigación con la que se toman las decisiones de producto, para que pueda servir a otras familias, profesionales y equipos que trabajan en educación y neurodiversidad.

## De dónde sale

- **17 años de observación directa** acompañando a un estudiante autista en todas las etapas educativas que ha cursado.
- **Una investigación cualitativa con 12 participantes:** 7 familias, 2 profesionales de aula TEA y 3 docentes.
- **Literatura científica** que contrasta cada hallazgo, con una ficha por fuente.

## Qué hay aquí

| Carpeta | Qué contiene |
|---|---|
| `investigacion/insights/` | 15 insights: patrones que se repiten en el aprendizaje del alumnado autista, cada uno con lo observado, lo que dice la investigación, su implicación para el producto y su nivel de confianza. |
| `investigacion/evidencia/` | Una ficha por estudio o fuente externa: qué demuestra, sus límites, cómo se usa en HEROES y su fiabilidad. |
| `investigacion/evidencia/informes/` | Informes de investigación que sirven de mapa de fuentes. No son evidencia por sí mismos. |
| `principios/adaptacion-de-enunciados.md` | 21 reglas para adaptar el enunciado de una tarea o un ejercicio a un formato claro y literal, sin bajar el nivel. Cada regla dice qué hacer, por qué, en qué se apoya, con qué confianza y cómo se comprueba. Las puede usar ya el profesorado o una familia, sin esperar a HEROES. |

### Cómo se trabaja

| Archivo | Qué contiene |
|---|---|
| `como-trabajamos.md` | El flujo de Spec-Driven Development, quién decide qué, el nivel de supervisión de los agentes de IA y los límites que no se cruzan. |
| `decisiones.md` | Una selección de decisiones de producto, cada una con su porqué. Cuando una cambia, la anterior se queda marcada como sustituida. |
| `adaptador/casos-de-prueba.md` | Los enunciados con los que se prueba el prototipo del adaptador y lo que tiene que salir en cada uno. |

## Cómo leerlo

- **Códigos.** `INS-XX` es un insight, `EV-XX` una ficha de evidencia, `R-XX` una regla de adaptación de enunciados e `IDEA-XX` una idea del backlog del producto.
- **Dato, inferencia e hipótesis.** Cada documento separa lo que dice una fuente (dato), lo que deducimos para HEROES (inferencia) y lo que observamos pero aún no podemos demostrar (hipótesis).
- **Confianza de un insight:** alta si coinciden la investigación propia y la literatura; media si solo hay una de las dos o es la observación de un solo caso; baja si es una idea sin contrastar.
- **Fiabilidad de una fuente:** alta para metaanálisis, revisiones sistemáticas y ensayos controlados; media para estudios con revisión por pares pero muestra pequeña; baja para guías, divulgación o prensa.
- **Los cambios se registran.** Cuando un insight cambia, se indica qué decía antes y por qué cambió.

## Privacidad

Aquí no hay datos que identifiquen a estudiantes, menores ni familias: ni nombres, ni centros, ni cursos, ni asignaturas concretas, ni datos de salud. Las personas se citan con un código (U01 para la observación de campo, P01 para familias, A01 para profesionales de aula TEA y D01 para docentes).

## Autoría y licencia

HEROES es un proyecto de [Maruxa Moreira](https://maruxamoreira.com), Product Manager & Builder. La documentación del proyecto está registrada en Safe Creative.

Este contenido se publica con licencia [CC BY-NC 4.0](LICENSE): puedes leerlo, compartirlo y citarlo indicando la autoría, pero no usarlo con fines comerciales.
