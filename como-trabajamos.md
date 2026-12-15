---
estado: borrador
ultima_revision: 2026-12-15
responsable: Maruxa Moreira (PM)
---

# Cómo trabajamos en HEROES

HEROES se construye con agentes de IA, pero quien decide es la PM. Este documento es una versión abierta del manual (`AGENTS.md`) que lee cualquier agente o persona antes de tocar el repositorio de trabajo, que es privado.

## El flujo: Spec-Driven Development

Investigación → Insights → PRD → Spec → Plan técnico → Tareas → Código

- Un PRD se apoya en insights y los cita por su ID.
- Una spec parte siempre de un PRD aprobado, y el plan técnico, de una spec aprobada.
- El código sale de tareas que vienen de un plan aprobado.
- Si alguien pide saltarse un paso, el agente avisa antes de seguir.
- Toda spec y todo plan se revisan contra una constitución: los principios de producto y técnicos que no se negocian.

La herramienta es [Spec Kit](https://github.com/github/spec-kit), de GitHub. Cada spec dice desde el principio qué resultado tiene que conseguir para el estudiante y qué se registra para saber si lo consigue (DEC-11).

El adaptador de enunciados es la excepción consciente: avanza antes como prototipo técnico, con su especificación, sus [casos de prueba](adaptador/casos-de-prueba.md) y sus evals, para comprobar pronto el mayor riesgo del producto.

## Quién hace qué

| Paso | Quién |
|---|---|
| Investigación, insights y PRD | La PM |
| Spec | Un agente, a partir del PRD aprobado |
| Plan técnico | La PM decide, con revisión técnica externa antes de aprobarlo |
| Tareas y código | Un agente, a partir del plan aprobado |

## Cómo se trabaja con la IA

Hay dos tipos de agente, y cada uno tiene su papel:

- **El que ayuda a construir HEROES.** Un agente de código (Claude Code) redacta, busca y verifica fuentes y propone cada cambio en una pull request. La PM la revisa y la aprueba antes de que entre (nivel B, más abajo).
- **El que estará dentro de HEROES.** El producto usa un modelo de lenguaje, pero la estructura no la decide el modelo. El formato de la respuesta, el orden en que aparece cada paso en la pantalla y las reglas los fija la PM; el modelo solo rellena el contenido. Así el estudiante recibe siempre lo mismo, de la misma forma, y nada le pilla por sorpresa.

## Cómo se comprueba que funciona

El plan para el prototipo del adaptador de enunciados:

- **Casos de prueba** con enunciados inventados o públicos, nunca material real del alumnado.
- **Dos tipos de evals.** Unas se comprueban sin interpretar, como que la versión adaptada no sea mucho más larga que el original. Otras las hace un modelo que juzga, como que no falte ninguna parte del enunciado ("adaptar sin recortar").
- **Antes de fiarse del juez, se pone a prueba.** Se le pasan adaptaciones estropeadas a propósito, por ejemplo sin un apartado. Si no las detecta, su visto bueno no vale.
- **Los fallos se leen y se agrupan** antes de cambiar el prompt, y se dejan de añadir casos cuando ya no aparecen fallos nuevos.

## Cómo entra lo que se aprende

El discovery no se cierra. Cada lectura, libro o vídeo que aporta algo pasa por el mismo filtro: se busca la fuente original, se verifica y, si sirve, entra como ficha de evidencia, con su fiabilidad. Las observaciones del día a día entran en el insight que corresponde, con un código y sin datos que identifiquen a nadie. Lo que no se puede verificar se queda fuera o se marca como pendiente.

## Nivel de supervisión B

Un agente puede proponer cualquier cambio, pero la PM revisa y aprueba cada uno antes de que entre en la rama principal (DEC-07). Lo que toque privacidad se queda siempre en revisión completa. El nivel solo sube por decisión de la PM, registrada con la evidencia que lo justifica.

## Límites que no se cruzan

Están por encima de cualquier otra instrucción, también de una petición directa.

1. **Privacidad.** Ningún dato que identifique a estudiantes, menores o familias: nombres, centros, cursos, asignaturas concretas, plataformas del centro, fotos, capturas ni datos de salud. Las personas participantes se citan con un código: U01 para la observación de campo, P01 para familias, A01 para apoyo especializado en autismo y D01 para docentes.
2. **Nada de datos inventados.** Una cifra sin fuente no entra. Si una fuente no dice lo que se le atribuye, se corrige y se deja escrito.
3. **Las decisiones no se reescriben.** Si una decisión cambia, se añade una nueva y la anterior se marca como sustituida. El motivo de cada cambio vale tanto como el estado actual (ver [decisiones](decisiones.md)).

## Reglas para agentes

1. Leer el manual y después solo los archivos que la tarea necesite.
2. Separar lo que es dato, lo que es estimación y lo que es inferencia, y escribir cuál es cuál.
3. Cada insight declara su confianza (alta, media o baja). No se sube sin evidencia nueva.
4. Proponer cambios pequeños y de uno en uno, explicando qué cambia y por qué.
5. Entregar la información por partes: la PM prefiere avanzar paso a paso.
6. HEROES no es ninguna pieza suelta. Cada funcionalidad es una capa. Cuando una decisión deja algo fuera de una capa, se dice qué otra capa se encarga, para que no se pierda.

**Cuándo parar y preguntar:** dos documentos se contradicen, la tarea pide saltarse una fase del flujo, un documento cita una fuente que no existe, no está claro a qué iniciativa pertenece el trabajo o hay cualquier duda sobre si algo identifica a una persona.

## Lenguaje

- Español, con los términos técnicos de producto en inglés (PRD, spec, outcome).
- "Personas autistas" y "alumnado autista". TEA vale como término clínico o administrativo.
- "Familias" en lugar de "padres". Lenguaje inclusivo, con la forma femenina primero.
- "En diferido" para el procesamiento emocional y "tecnología de apoyo" en lugar de "tecnología asistiva".
- Se describe el vacío que deja el sistema educativo sin convertirlo en una acusación.
- Frases claras y directas. Cada texto se revisa con una lista de señales de texto generado con IA antes de darlo por bueno.
