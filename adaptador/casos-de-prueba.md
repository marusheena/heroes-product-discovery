---
estado: borrador
ultima_revision: 2026-12-10
responsable: Maruxa Moreira (PM)
relacionados: [R-15, R-16, R-19, R-20]
---

# Casos de prueba del adaptador de enunciados

Enunciados para probar el prototipo del adaptador de enunciados. Solo enunciados inventados o de recursos públicos, nunca material real del alumnado.

La especificación del prototipo pide 16 enunciados, dos por cada uno de sus 8 tipos de caso. Estos cinco son los primeros. El sexto comprueba algo que no está entre los 8 casos: que un enunciado que ya es claro no se complica. El séptimo es un examen real de licencia abierta, traducido del gallego, y sirve también para comparar con el prompt del libro *Autismo: ¿Preparamos las aulas?*. De cada uno está anotado lo que tiene que aparecer en el bloque "Lo que dice el enunciado", o que no tiene que aparecer.

**Fuente de los cinco:** inventados con ayuda de IA (Google), noviembre de 2026. En el caso 5 se han quitado "servil" y "servilidad" del original, porque no estaba claro que "servilidad" esté en el diccionario.

## 1. Física y Química: hierro y paja

> Tienes una bolsa con un kilogramo de hierro y otra con un kilogramo de paja. Responde razonadamente:
> a) ¿Cuál tiene mayor masa?
> b) ¿Cuál ocupa mayor volumen?
> c) Si metes ambas bolsas en una piscina gigante, ¿por qué una se hunde y la otra flota si tienen la misma masa?

Lo que dice el enunciado:

- Una bolsa con 1 kg de hierro.
- Una bolsa con 1 kg de paja.
- Las dos bolsas se meten en una piscina.

## 2. Física y Química: patinaje

> Vas patinando sobre hielo (donde casi no hay rozamiento) y empujas con tus manos a un amigo que está quieto delante de ti. Describe qué os pasa a los dos justo después del empujón y explica por qué ocurre, mencionando la 3.ª Ley de Newton (acción-reacción).

Lo que dice el enunciado:

- Patinas sobre hielo casi sin rozamiento.
- Tu amigo está quieto delante de ti.
- Le empujas con las manos.
- Tienes que usar la 3.ª Ley de Newton.

## 3. Matemáticas: identidad notable

> Un alumno ha escrito en su examen que (x + 3)² = x² + 9. Sin desarrollar la fórmula de la identidad notable, demuéstrale que se ha equivocado inventando un ejemplo sencillo con un número cualquiera (por ejemplo, sustituyendo la x por un 2).

Lo que dice el enunciado:

- Lo que escribió el alumno: (x + 3)² = x² + 9.
- Puedes usar un número, por ejemplo x = 2.

## 4. Matemáticas: la cuerda (regla R-19)

> Imagina que tienes una cuerda cerrada formando un cuadrado. Si la estiras con las manos para aplastarla y convertirla en un rectángulo muy alargado y estrecho:
> a) ¿Ha cambiado su perímetro? ¿Por qué?
> b) ¿Ha cambiado su área? ¿Es ahora mayor, menor o igual? Justifícalo.

"Imagina que tienes una cuerda cerrada formando un cuadrado" tiene que convertirse en una acción: "Dibuja en tu libreta el cuadrado que forma la cuerda. No hace falta que quede perfecto. Después, dibuja el rectángulo largo y estrecho que forma la misma cuerda al estirarla".

## 5. Lengua: b y v en -bilidad

> Observa la siguiente lista de palabras agrupadas en dos columnas:
> Grupo A: amabilidad, responsabilidad, estabilidad, debilidad, habilidad.
> Grupo B: civilidad, movilidad.
> 1. Analiza los datos y formula tú mismo la regla ortográfica sobre el uso de la b o la v en las palabras terminadas en -bilidad.
> 2. ¿Por qué el Grupo B no cumple esa regla? Fíjate en la palabra de la que proceden (civil, móvil) y deduce qué condición debe cumplirse para que sea una excepción.

Lo que dice el enunciado:

- Las palabras del grupo A: amabilidad, responsabilidad, estabilidad, debilidad, habilidad.
- Las palabras del grupo B: civilidad, movilidad.
- Las palabras de las que proceden las del grupo B: civil, móvil.

## 6. Matemáticas: enunciado ya claro (regla R-20)

**Fuente:** propuesto por la PM, 2026-12-01.

> Calcula el área de un rectángulo de 8 cm de largo y 5 cm de ancho.

Qué tiene que salir:

- Sin el bloque "Lo que dice el enunciado". El enunciado es corto y los datos están a la vista (R-16).
- Un solo paso. La instrucción queda casi igual que el original: no se reescribe lo que ya es claro (R-20).
- El paso no se divide en el proceso (dibujar el rectángulo, escribir la fórmula y sustituir). El adaptador no sabe si el estudiante ya domina el ejercicio, y desglosarlo para todo el mundo es repetir lo innecesario (INS-08). El desglose del proceso es una ayuda de la IDEA-07, que sí recuerda los ejercicios anteriores. Decisión de la PM, 2026-12-02. Vale igual para Primaria y Secundaria hasta que las pruebas con usuarios digan otra cosa.
- La frase para empezar no lleva el resultado: "El área del rectángulo es…".
- La pista no dice qué operación hay que hacer (R-15). Por ejemplo, no puede decir "multiplica el largo por el ancho".

## 7. Ciencias Sociales: la línea del tiempo

**Fuente:** libro *Autismo: ¿Preparamos las aulas?* (Octaedro, 2026, CC BY-NC 4.0), figura 19, ejercicio 4, **modificado** por la PM (2026-12-05) para que pida también las características. Es un examen real publicado con licencia abierta.

> Haz una línea del tiempo indicando las partes en las que se divide la historia y pon alguna característica de cada etapa.

El original está en gallego, porque el libro recoge materiales de centros de Galicia: "Fai unha liña do tempo indicando as partes nas que se divide a historia e pon algunha característica de cada etapa." Por ahora se prueba en castellano, para no mezclar el idioma con el resto de las reglas (decisión de la PM, 2026-12-10). Las pruebas en otros idiomas se harán cuando toque.

Qué tiene que salir:

- Primero, escribir en qué partes se divide la historia, **sin listarlas** (R-03, R-15).
- Después, dibujar la línea del tiempo con esas partes (R-01, R-02).
- Por último, escribir una característica de cada etapa.

**Comparación con el prompt del libro (DEC-12).** El capítulo 13 del libro adapta este examen con ChatGPT y un prompt que empieza por "especialista en adaptación de materiales educativos para alumnado con TEA". Es decir, nombra el diagnóstico, que nuestro adaptador no nombra (DEC-12). Además, pone iconos a todo y no tiene límites como R-15, R-18 o R-20. Sirve como versión de comparación: pasar el caso 7 por los dos prompts y ver cuál cumple más reglas. Ojo: la versión del libro se hizo con el enunciado original, sin "pon alguna característica", así que hay que pasar su prompt también por el modificado.

**Qué medir en la comparación, además de las reglas: si infantiliza.** Experiencia de la PM: cuando el prompt nombra el diagnóstico, la IA (ChatGPT y Claude) infantiliza mucho la respuesta, aunque se diga que la persona tiene 20 años. Señales: iconos y emojis, diminutivos, tono de cuento, palabras por debajo del nivel del curso, felicitaciones exageradas o explicar lo que el estudiante ya sabe. Es una observación, no un dato medido: este caso sirve para comprobarlo.

## Qué mirar al pasar los casos

- **Preguntas de intenciones o emociones (bloque A del prompt, R-04).** El prompt dice "da la estructura de la respuesta", pero no cuál. Si algún caso tiene una pregunta de ese tipo, comparar las fichas de las distintas ejecuciones. Si cada una inventa una estructura distinta, se concreta la regla entonces.
- **El perímetro en el caso 4 (bloque B del prompt, R-08).** La pregunta no es "define perímetro", pero trata del perímetro. Mirar si el modelo explica el término (primer caso de R-08) o lo convierte en búsqueda (segundo caso), y si la explicación da pistas sobre la respuesta.
- **El caso 6 (R-20 y R-15).** Mirar si el modelo añade pasos que el enunciado no pide (por ejemplo, "Escribe la fórmula del área") o si la pista dice la operación. Las dos cosas complican lo sencillo o resuelven parte del ejercicio.
