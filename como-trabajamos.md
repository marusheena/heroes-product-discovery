---
estado: borrador
ultima_revision: 2026-12-04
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
