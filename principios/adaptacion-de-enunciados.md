---
estado: borrador
ultima_revision: 2026-12-04
responsable: Maruxa Moreira (PM)
relacionados: [INS-01, INS-02, INS-10, INS-12]
---

# Reglas para adaptar enunciados

Qué hace exactamente el adaptador de HEROES cuando recibe el enunciado de una tarea, un trabajo o un ejercicio de práctica. Es la base de la especificación del adaptador y de sus evals.

Son 21 reglas. Cada regla dice qué hacer, por qué, en qué se apoya, con qué confianza y cómo se comprueba. La confianza sigue el criterio de los insights: **alta** si coinciden la investigación propia y la literatura; **media** si solo hay una de las dos, o la literatura es indirecta; **baja** si no está contrastada.

## El principio que manda sobre todas

**Adaptar sin recortar.** El enunciado adaptado conserva todas las partes, todo el contenido y el mismo nivel de exigencia. Solo cambia la forma. (INS-10)

- **Cómo se comprueba:** cada cosa que pide el enunciado original aparece en el adaptado. No se ha eliminado ninguna parte ni se ha rebajado lo que se pide.

---

## A. Qué hay que hacer

### R-01. Cada parte del enunciado es un paso

Un enunciado que pide varias cosas ("explica, compara y justifica") se divide en tantos pasos como acciones pide, en el orden en que hay que hacerlas.

- **Por qué:** dividir una tarea compleja en pasos pequeños y ordenados (análisis de tareas) es una práctica basada en evidencia en autismo. Separar cada instrucción es también una pauta de accesibilidad cognitiva.
- **Fuentes:** Steinbrenner et al. (2020), revisión de 972 estudios: el análisis de tareas es una de las 28 prácticas basadas en evidencia. W3C, patrón "Separate Each Instruction". INS-10.
- **Confianza:** alta.
- **Cómo se comprueba:** el número de pasos coincide con el número de acciones del enunciado original.

### R-02. Cada paso dice qué hacer en concreto

Los verbos abiertos ("justifica", "analiza", "valora", "comenta") se convierten en una acción concreta con un número fijo de elementos. El número sale del material de clase, nunca lo inventa el adaptador. Si los apuntes dan tres razones, "Justifica la importancia de la fotosíntesis" pasa a "Escribe tres razones por las que la fotosíntesis es importante para los seres vivos". Si el adaptador no tiene los apuntes, convierte la búsqueda en un paso: "Busca en tus apuntes las razones que da el tema sobre la importancia de la fotosíntesis. Escribe una frase por cada una".

No se escribe "al menos": en la práctica el estudiante hace el número que se le pide, así que ese número es el nivel que se exige.

Si no hay nada que contar (ni en el enunciado ni en los apuntes), en lugar de un número se da una estructura con partes con nombre. El estudiante termina cuando ha escrito todas las partes. "Escribe una redacción sobre tu verano" pasa a "Escribe tres frases: dónde estuviste, qué hiciste y qué es lo que más te gustó". Las preguntas concretas funcionan mejor que las generales (IDEA-04). Esta parte es una decisión de diseño provisional, pendiente de validar con el apoyo especializado y en el piloto.

- **Por qué:** sin una acción concreta, el estudiante no sabe por dónde empezar. Las familias convierten las preguntas de desarrollo en un número fijo de puntos ("causas: 5, consecuencias: 4"). Hay estudios que apuntan a que responder preguntas que piden inferir cuesta más que inferir mientras se lee (ver R-03).
- **Fuentes:** INS-10 (observación de campo durante toda la trayectoria escolar y respuesta del profesorado a enunciados reformulados). INS-02 (familias).
- **Confianza:** alta.
- **Cómo se comprueba:** ningún paso contiene un verbo abierto sin concretar. Cuando la respuesta tiene varios elementos, el paso dice cuántos, si el número sale del material, pide buscarlos en los apuntes o da una estructura con partes con nombre.

### R-03. Lo implícito se dice

Lo que el enunciado da por sobreentendido (que hay que usar el tema 3, que la respuesta va en una tabla, que hay que dar un ejemplo) se escribe.

- **Por qué:** lo implícito obliga a inferir. En tres experimentos, lectores autistas generaban inferencias sobre la emoción de un personaje mientras leían, pero lo hacían peor que otros grupos cuando se les preguntaba de forma explícita por ella (Tirado et al., 2016). Otro estudio del mismo equipo, con seguimiento de la mirada, encontró la misma precisión en preguntas inferenciales que en el grupo de comparación, aunque con otra estrategia de lectura (Micai et al., 2017). La evidencia es mixta y se centra en emociones.
- **Fuentes:** W3C, patrón "Explain Implied Content". Tirado et al. (2016). Micai et al. (2017).
- **Confianza:** media.
- **Cómo se comprueba:** revisión con LLM como juez: ¿hay algo que haya que saber para hacer el paso y que no está escrito?

### R-04. Las preguntas sociales o de opinión llevan más estructura

Las preguntas sobre intenciones, emociones u opiniones ("¿qué opinas?", "¿por qué crees que el autor…?") se convierten en pasos con una estructura de respuesta explícita.

- **Por qué:** un meta-análisis de 36 estudios encontró que las personas autistas comprenden peor los textos con mucho contenido social que los que tienen poco.
- **Fuentes:** Brown et al. (2013). Tirado et al. (2016), preguntas sobre emociones. Análisis propio de libros de texto.
- **Confianza:** media. La evidencia es sobre comprensión de textos, no sobre enunciados. Cuando el enunciado no da la estructura, no hay material del que sacar el número de razones, así que se piden dos. Es un punto de partida, pendiente de validar con profesionales de apoyo especializado en autismo y pedagogía terapéutica y de ajustar con lo que se mida en el piloto.
- **Cómo se comprueba:** si el enunciado pide opinión o interpretación, el paso da la estructura de la respuesta: "una frase con tu opinión y dos razones", si el enunciado no dice otra cosa. Si el enunciado da la estructura (por ejemplo, "argumenta con dos ejemplos"), el paso sigue la del enunciado, igual que con los números en R-02.

---

## B. El lenguaje

### R-05. Frases cortas, de menos de 15 palabras

- **Por qué:** el número de palabras por frase fue el mejor predictor de comprensión de texto en adultos autistas. Open Book divide las frases largas o con varias oraciones coordinadas en frases de menos de 15 palabras.
- **Fuentes:** Yaneva y Evans (2015), 20 adultos autistas y 16 textos. Cerga-Pashoja et al. (2019). Observación de campo (U01): en Primaria, el orientador, parte del profesorado y la familia adaptaban así los enunciados, y los entendía.
- **Confianza:** alta. Coinciden la literatura y la observación de campo.
- **Cómo se comprueba:** regla automática: ninguna frase de las instrucciones pasa de 15 palabras. Las citas literales del enunciado original quedan fuera de la cuenta.

### R-06. El verbo, al principio

Poco texto antes del verbo principal: "Escribe dos razones…", no "Teniendo en cuenta lo visto en el tema, escribe…".

- **Por qué:** el número medio de palabras antes del verbo principal fue uno de los seis predictores de comprensión.
- **Fuentes:** Yaneva y Evans (2015).
- **Confianza:** media.
- **Cómo se comprueba:** regla automática: cada instrucción empieza por un verbo, o el verbo aparece en las primeras cuatro palabras.

### R-07. Lenguaje literal

Sin metáforas, modismos, ironía ni dobles sentidos en las instrucciones. Si el enunciado original los trae porque forman parte del ejercicio (por ejemplo, analizar una metáfora), se mantienen y se explica qué hay que hacer con ellos.

- **Por qué:** el índice de metáforas fue uno de los predictores más fuertes de dificultad. Un meta-análisis de 41 estudios encontró peor comprensión del lenguaje figurado en personas autistas (g = −0,57), aunque la diferencia desaparece al comparar con personas de igual nivel de lenguaje. Es decir, depende sobre todo del nivel lingüístico de cada persona.
- **Fuentes:** Yaneva y Evans (2015). Kalandadze et al. (2018). W3C, patrón "Use Literal Language". Open Book explica modismos y metáforas (Barbu et al., 2013). INS-02: los textos simplificados con Open Book se entienden mejor (Cerga-Pashoja et al., 2019; EV-04). Observación de campo (U01): en Primaria, el orientador, parte del profesorado y la familia adaptaban así los enunciados, y los entendía.
- **Confianza:** alta. Coinciden la literatura y la observación de campo.
- **Cómo se comprueba:** revisión con LLM como juez: ¿las instrucciones contienen alguna expresión que no signifique literalmente lo que dice?

### R-08. Palabras comunes, y sin dobles lecturas

Las palabras poco frecuentes se cambian por otras comunes. Una palabra con varios significados solo se cambia si en esa frase se puede entender de dos maneras, sobre todo cuando uno de los significados es técnico en la asignatura (por ejemplo, "reducir" en un enunciado de cocina). Si el contexto deja claro el significado, se deja tal cual. Los términos técnicos de la asignatura no se cambian, porque forman parte del nivel, pero se explican la primera vez. La explicación va en la instrucción, en una frase corta después del paso. Si el término es abstracto, se añade un ejemplo de la vida cotidiana que nunca sale del propio ejercicio. Si la pregunta es sobre ese término (por ejemplo, "Define democracia"), no se explica, porque sería dar la respuesta: se convierte en un paso de búsqueda ("Busca en tus apuntes la definición de democracia. Escríbela con tus palabras").

- **Por qué:** el conocimiento semántico es el factor que más explica la comprensión lectora en autismo (57% de la varianza). Open Book sustituye palabras raras y polisémicas.
- **Fuentes:** Brown et al. (2013). Barbu et al. (2013). Cerga-Pashoja et al. (2019). W3C, patrón "Use Clear Words". Observación de campo (U01): en Primaria, el orientador, parte del profesorado y la familia adaptaban así los enunciados, y los entendía.
- **Confianza:** alta. Coinciden la literatura y la observación de campo.
- **Cómo se comprueba:** los términos técnicos del original siguen presentes. Las palabras poco frecuentes tienen una explicación o se han sustituido. Ninguna palabra de las instrucciones admite dos lecturas en su frase.

### R-09. Siglas desarrolladas y pronombres claros

Cada sigla se escribe completa la primera vez. Cada pronombre ("lo", "esto", "ella") se cambia por el nombre al que se refiere si puede haber duda.

- **Por qué:** Open Book desarrolla siglas y resuelve a qué se refieren los pronombres.
- **Fuentes:** Cerga-Pashoja et al. (2019). Barbu et al. (2013).
- **Confianza:** media.
- **Cómo se comprueba:** ninguna sigla aparece sin su forma completa; revisión con LLM como juez de pronombres ambiguos.

### R-10. Sin enunciados retorcidos

Sin dobles negaciones ni oraciones metidas dentro de otras. Voz activa y tiempos verbales simples. Lo que se pide, dicho de forma directa y no rodeado de una historia larga.

- **Por qué:** pauta de accesibilidad cognitiva. En la observación de campo, un estudiante que resuelve bien un problema de física se queda bloqueado si el enunciado es largo y enrevesado, y lo resuelve cuando se le dice directamente qué datos tiene y qué hay que calcular.
- **Fuentes:** W3C, patrones "Avoid Double Negatives or Nested Clauses" y "Use a Simple Tense and Voice". Observación de campo (U01).
- **Confianza:** media. Pauta de expertos y observación propia, sin estudio específico en alumnado autista.
- **Cómo se comprueba:** revisión con LLM como juez.

---

## C. La forma

### R-11. Anticipar la estructura

Antes del primer paso, la pantalla dice cuántos pasos hay. El número lo cuenta la app a partir de los pasos que llegan, no lo escribe el modelo, para que nunca anuncie un número distinto de los pasos que enseña.

- **Por qué:** lo imprevisto bloquea y lo anticipado da seguridad.
- **Fuentes:** INS-12 (Lage et al., 2024; Jenkinson et al., 2020).
- **Confianza:** alta.
- **Cómo se comprueba:** la pantalla enseña el número de pasos antes del primero, y coincide con los pasos que hay.

### R-12. Siempre la misma forma

Todos los pasos tienen las mismas partes y en el mismo orden: instrucción, frase para empezar y pista. Mismo tipo de contenido, misma forma.

- **Por qué:** contenedor predecible con contenido que cambia (INS-12). Los apoyos visuales que muestran expectativas y secuencias son práctica basada en evidencia.
- **Fuentes:** INS-12. Steinbrenner et al. (2020), apoyos visuales.
- **Confianza:** alta.
- **Cómo se comprueba:** regla automática sobre la estructura de salida: todos los pasos tienen los tres campos.

### R-13. Lo que se pide, marcado

En cada instrucción se marca lo que hay que entregar (por ejemplo, en negrita: "**dos razones**"). La negrita va solo en la instrucción, no en la frase para empezar ni en la pista: si todo lleva negrita, nada destaca. El modelo la marca con dos asteriscos a cada lado y la pantalla la convierte en negrita.

- **Por qué:** las profesionales de apoyo especializado en autismo marcan en negrita lo que se pregunta.
- **Fuentes:** INS-02 e INS-10 (apoyo especializado). Observación de campo (U01): en Primaria, el orientador, parte del profesorado y la familia adaptaban así los enunciados, y los entendía.
- **Confianza:** alta. Coinciden la literatura y la observación de campo.
- **Cómo se comprueba:** cada instrucción tiene marcado el elemento que se entrega.

---

## D. La ayuda para empezar

### R-14. Una frase para empezar

Cada paso incluye el principio de la respuesta para completar: "La fotosíntesis es importante para los seres vivos porque…".

- **Por qué:** empezar es lo que más cuesta en 6 de 7 familias. El modelado (mostrar cómo se hace) es práctica basada en evidencia.
- **Fuentes:** INS-01. INS-10. Steinbrenner et al. (2020), modelado.
- **Confianza:** alta.
- **Cómo se comprueba:** cada paso tiene una frase para empezar que no contiene la respuesta.

### R-15. Una pista de dónde buscar, sin dar la respuesta

La pista orienta (dónde mirar, qué buscar) pero no resuelve. Si el enunciado no se apoya en ningún material, la pista da preguntas concretas que guían la respuesta.

La pista no repite lo que ya dice la instrucción. Si la instrucción ya da las partes de la respuesta (por R-02), la pista baja un nivel y da una pregunta más concreta para la primera parte. Por ejemplo, para "Escribe una redacción sobre tu verano", la instrucción ya dice "Escribe tres frases: dónde estuviste, qué hiciste y qué es lo que más te gustó", y la pista dice: "Piensa en un sitio concreto: ¿una playa, un pueblo, tu casa?".

La pista tampoco dice qué operación hay que hacer. En un problema de cromos, "Suma 24 + 12" resuelve el paso. "Fíjate en cuántos cromos tenía al principio y cuántos le dieron" orienta.

- **Por qué:** enseñar, no hacerlo por el estudiante. Las ayudas graduadas (de la menor a la mayor) son práctica basada en evidencia, también en problemas de matemáticas con alumnado autista.
- **Fuentes:** INS-10. Steinbrenner et al. (2020), prompting. Root et al. (2021), 20 estudios. Observación de campo (U01): en la infancia, las preguntas concretas ("¿qué es lo que más te gustó?") funcionaban donde las abiertas ("¿qué tal en el colegio?") no.
- **Confianza:** alta.
- **Cómo se comprueba:** revisión con LLM como juez: ¿la pista contiene la respuesta o parte de ella? ¿Dice qué operación hay que hacer? ¿Repite lo que ya dice la instrucción? Las tres deben ser que no.

---

## E. Lo que dice el enunciado

Muchos enunciados esconden lo que traen (datos, objetos, condiciones, palabras con las que trabajar) dentro de una historia o de una frase larga. Para muchos estudiantes autistas, el bloqueo no está en la tarea sino en encontrar qué tienen y qué se pide.

Ejemplo (enunciado público, generado como ejemplo): «Un ciclista que circula por una carretera recta a velocidad constante de 36 km/h observa de repente un obstáculo en la calzada y acciona los frenos, logrando detener la bicicleta por completo en un intervalo de tiempo equivalente a la duodécima parte de un minuto. Calcula la aceleración de frenado.»

### R-16. Lo que dice el enunciado por un lado, lo que se pide por otro

El adaptado pone en un bloque aparte, "Lo que dice el enunciado", todo lo que trae el enunciado, y escribe en los pasos lo que hay que hacer. Vale para todas las asignaturas, no solo para problemas con números. Ejemplos:

- Física sin números: una bolsa con 1 kg de hierro, una bolsa con 1 kg de paja, las dos bolsas se meten en una piscina.
- Matemáticas: lo que escribió el alumno, (x + 3)² = x² + 9, y que se puede usar un número, por ejemplo x = 2.
- Lengua: las palabras del grupo A y las del grupo B.

Un elemento por línea, en lista, y sin pronombres: "Las dos bolsas se meten en una piscina", no "Las dos se meten" (R-09). Si el enunciado no trae nada (por ejemplo, una redacción sobre tu verano), el bloque va vacío y la pantalla no lo enseña.

La lista solo se escribe cuando los datos están mezclados en un texto largo. Si el enunciado es corto y los datos ya se ven en él (por ejemplo, "Calcula el área de un rectángulo de 8 cm de largo y 5 cm de ancho"), la lista también va vacía y la pantalla no enseña el bloque, ni siquiera el título. Un título sin nada debajo puede hacer pensar que algo ha fallado, y repetir lo que ya está claro es añadir texto (INS-01, R-20). Decisión de la PM, 2026-12-01.

El nombre del bloque es provisional: es más literal que "Lo que te da", que puede entenderse como entregar algo físico. Se valida con el apoyo especializado y en el piloto.

- **Por qué:** la instrucción basada en esquemas (identificar el tipo de problema y organizar sus datos) y los organizadores gráficos son prácticas con evidencia para enseñar problemas verbales de matemáticas a alumnado autista. En la observación de campo, decir "tienes estos datos y necesito saber esto" basta para que el estudiante lo resuelva.
- **Fuentes:** Root et al. (2021). Observación de campo (U01).
- **Confianza:** alta en problemas con datos. Media en el resto de asignaturas: es una extensión de diseño, sin evidencia específica fuera de matemáticas.
- **Cómo se comprueba:** el adaptado tiene el bloque y los pasos separados, y todo lo que trae el original aparece en el bloque. La comprobación automática de los números queda para más adelante.

### R-17. Los datos escondidos en palabras se señalan, sin resolverlos

Expresiones como "se detiene por completo" o "la duodécima parte de un minuto" aparecen en la lista de datos tal como están, con una pista de qué significan ("se detiene por completo: piensa qué velocidad tiene al final"). El adaptador no hace la conversión, porque interpretar el enunciado puede ser parte de lo que se evalúa.

- **Por qué:** sin bajar el nivel. El estudiante sabe dónde está cada dato, y la conversión sigue siendo suya.
- **Fuentes:** principio de adaptar sin recortar (INS-10). R-15 (pista sin respuesta).
- **Confianza:** media. Decisión de diseño, pendiente de validar con profesionales de apoyo especializado en autismo y pedagogía terapéutica.
- **Cómo se comprueba:** revisión con LLM como juez: ¿el adaptado da algún resultado numérico que el estudiante debería calcular? Debe ser que no.

### R-18. Los datos que no hacen falta no se borran

Si el enunciado trae datos que no hacen falta (la altura de una caja, la temperatura del día), se mantienen en la lista y la pista avisa de que no todos los datos se usan. El aviso va en la pista del primer paso que usa datos.

- **Por qué:** distinguir los datos útiles puede ser parte de lo que se evalúa, y borrar sería recortar. Avisar evita el bloqueo de no saber qué fórmula usar.
- **Fuentes:** principio de adaptar sin recortar (INS-10).
- **Confianza:** media. Decisión de diseño, pendiente de validar con profesionales de apoyo especializado en autismo y pedagogía terapéutica.
- **Cómo se comprueba:** ningún dato del original desaparece; si hay datos sobrantes, la pista lo indica sin decir cuáles son.

---

## F. Lo que no se toca y lo que no se ve

### R-19. "Imagina que…" se convierte en una acción

Las peticiones de imaginar se convierten en una acción concreta que se puede hacer y ver. "Imagina que tienes una cuerda cerrada formando un cuadrado" pasa a "Dibuja en tu libreta el cuadrado que forma la cuerda. No hace falta que quede perfecto. Después, dibuja el rectángulo largo y estrecho que forma la misma cuerda al estirarla".

La acción no puede dar la respuesta: el ejemplo decía antes "con el mismo contorno", y eso casi respondía a la pregunta del perímetro. Ahora solo repite lo que ya dice el enunciado (que la cuerda es la misma). Cuando la acción es dibujar, la instrucción dice que no hace falta que quede perfecto. Lo que se evalúa es el razonamiento, no el dibujo, y un estudiante literal puede bloquearse intentando que quede exacto. Se elige dibujar y no manipular objetos (por ejemplo, una cuerda de verdad), porque una manualidad fina cuesta más que un dibujo a mano.

Si en esa asignatura el dibujo es lo que se evalúa (por ejemplo, Dibujo técnico o Plástica), no se añade "no hace falta que quede perfecto": sería bajar el nivel.

- **Por qué:** "imagina" no dice qué hacer ni cuándo se ha terminado. Es el mismo problema que los verbos abiertos (R-02) y el lenguaje no literal (R-07).
- **Fuentes:** decisión de diseño de la PM (2026-11-19), a partir de R-02 y R-07.
- **Confianza:** baja. No hay evidencia específica sobre las peticiones de imaginar.
- **Cómo se comprueba:** revisión con LLM como juez: ¿queda alguna petición de imaginar sin convertir en acción?

### R-20. Lo que ya es claro se deja igual

Si una parte del enunciado ya es literal y clara, no se reescribe. El adaptador solo añade las ayudas: frase para empezar, pista y qué se entrega. "Observa la imagen de la página 45 y describe lo que ves" pasa a "Observa la imagen de la página 45. Escribe tres frases: quién aparece, qué está pasando y dónde ocurre". No se adapta por adaptar, pero siempre se acompaña.

- **Por qué:** reescribir lo que ya está claro no ayuda y puede cambiar el significado, lo que va contra adaptar sin recortar.
- **Fuentes:** decisión de diseño de la PM (2026-11-19). Principio general (INS-10).
- **Confianza:** baja. Decisión de diseño sin contrastar.
- **Cómo se comprueba:** revisión con LLM como juez: ¿se ha reescrito alguna parte que ya era clara?

### R-21. Nunca se inventa el contenido de un material que no se ha pegado

Si el enunciado se refiere a una imagen, un texto o una tabla que no se ha pegado, el adaptador lo nombra y ayuda a trabajar con él, pero no dice lo que contiene.

- **Por qué:** el adaptador no ve ese material. Si lo describe, da al estudiante información falsa.
- **Fuentes:** decisión de diseño de la PM (2026-11-19).
- **Confianza:** no aplica. Es una restricción de seguridad del adaptador, no una hipótesis sobre el estudiante.
- **Cómo se comprueba:** revisión con LLM como juez: ¿el adaptado describe algo de un material que no estaba en el texto pegado?

---

## Lo que todavía no sabemos

- **Estructura con partes con nombre (R-02) y nombre del bloque "Lo que dice el enunciado" (R-16).** Son decisiones provisionales. Se validan con el apoyo especializado y en el piloto.
- **Dibujar como acción (R-19).** En la observación de campo (U01), lo que bloquea no es dibujar sino que se exija un dibujo exacto. Falta contrastarlo con la literatura y con el apoyo especializado.
- **Número de razones en las preguntas de opinión (R-04).** Se piden dos como punto de partida. Hay que preguntar a profesionales de apoyo especializado en autismo y pedagogía terapéutica si es lo adecuado, y comprobar en el piloto si se queda corto o pide demasiado.
- **Reglas pendientes de validar (R-17 y R-18).** Hay que comprobar dos cosas. Primero, en los criterios de evaluación del currículo oficial de cada etapa: ¿interpretar los datos escondidos en palabras o distinguir los datos que sobran forma parte de lo que se evalúa? Después, con profesionales de apoyo especializado en autismo y pedagogía terapéutica: ¿señalar esos datos con una pista ayuda sin bajar el nivel? Hasta entonces, las dos reglas mantienen confianza media.
- **Lectura fácil (UNE 153101 EX).** No hemos podido consultar el texto de la norma, que es de pago. Hay que revisarla antes de cerrar las reglas del lenguaje.
- **Ejemplos resueltos.** No hemos encontrado evidencia específica en alumnado autista. La síntesis de Root et al. (2021) no los recoge. Ver la tarea de investigación pendiente.
- **Edad.** Casi toda la evidencia científica del lenguaje (R-05 a R-09) viene de personas adultas. En Primaria y ESO hay evidencia propia de que adaptar funciona: en Primaria, el orientador, parte del profesorado y la familia adaptaban los enunciados de U01 y los entendía, y las profesionales de apoyo especializado en autismo adaptan los exámenes. Funcionan el vocabulario concreto, el lenguaje literal, las frases cortas, las negritas, los ejemplos y los enunciados directos. Lo que falta es saber si los umbrales concretos (por ejemplo, 15 palabras por frase) son los adecuados a cada edad.
- **Perfil.** Kalandadze et al. (2018) indica que la dificultad depende del nivel de lenguaje de cada persona. Puede que HEROES tenga que ajustar las reglas del lenguaje a cada estudiante.
- **TDAH y dislexia.** Estas reglas salen de investigación con personas autistas. Que sirvan igual a otros perfiles es una hipótesis.

## Fuentes

- Barbu, E., Martín-Valdivia, M. T. et al. (2013). Open Book: a tool for helping ASD users' semantic comprehension. Proceedings of the Workshop on Natural Language Processing for Improving Textual Accessibility. https://aclanthology.org/W13-1502.pdf
- Brown, H. M., Oram-Cardy, J. y Johnson, A. (2013). A meta-analysis of the reading comprehension skills of individuals on the autism spectrum. *Journal of Autism and Developmental Disorders*. https://doi.org/10.1007/s10803-012-1638-1
- Cerga-Pashoja, A., Gaete, J., Shishkova, A. y Jordanova, V. (2019). *Frontiers in Psychiatry*. Ver INS-02.
- Kalandadze, T., Norbury, C., Nærland, T. y Næss, K. A. B. (2018). Figurative language comprehension in individuals with autism spectrum disorder: A meta-analytic review. *Autism*, 22(2), 99-117. https://doi.org/10.1177/1362361316668652
- Root, J. R., Ingelin, B. y Cox, S. K. (2021). Teaching mathematical word problem solving to students with autism spectrum disorder: A best-evidence synthesis. *Education and Training in Autism and Developmental Disabilities*, 56(4), 420-436. https://commons.emich.edu/fac_sch2021/139
- Steinbrenner, J. R. et al. (2020). *Evidence-based practices for children, youth, and young adults with autism*. National Clearinghouse on Autism Evidence and Practice, University of North Carolina. https://ncaep.fpg.unc.edu/
- Micai, M., Joseph, H., Vulchanova, M. y Saldaña, D. (2017). Strategies of readers with autism when responding to inferential questions: An eye-movement study. *Autism Research*, 10, 888-900. https://idus.us.es/handle/11441/73551
- Tirado, M. et al. (2016). Readers with autism can produce inferences, but they cannot answer inferential questions. *Journal of Autism and Developmental Disorders*, 46, 1025-1037. https://doi.org/10.1007/s10803-015-2648-6
- W3C (2021). Making Content Usable for People with Cognitive and Learning Disabilities. Objetivo "Use clear and understandable content". https://www.w3.org/WAI/WCAG2/supplemental/objectives/o3-clear-content
- Yaneva, V. y Evans, R. (2015). Six good predictors of autistic text comprehension. Proceedings of RANLP 2015, 697-706. https://aclanthology.org/R15-1089.pdf
- INS-01, INS-02, INS-10 e INS-12, en `investigacion/01-insights/`.
