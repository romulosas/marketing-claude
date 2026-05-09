---
name: carousel-instagram
description: Genera un carrusel de Instagram (3-5 slides) de primer nivel para Aerial Yogui, siguiendo la estructura narrativa dolor → insight → solución → CTA. Úsala cuando el usuario pida "un carrusel", "un carousel", "un post de varios slides", "una pieza educativa para feed", o cuando el tema requiera más de una idea para desarrollarse bien. La skill se apoya en toda la estructura del proyecto (tono, públicos, ofertas, patrones visuales) y produce: estructura por slide + visual sugerido + texto en pantalla + caption global + CTA + hashtags + decisiones de tono. No usar para Reels, Stories, Meta Ads, Google Ads ni emails.
---

# Skill — Carrusel Instagram

Generar un carrusel de Instagram para Aerial Yogui que sea claro, moderno, creíble y bien organizado, siguiendo una narrativa que lleve al lector desde el reconocimiento de un dolor hasta una acción concreta.

---

## 1. Decidir formato antes de generar

Antes de invocar esta skill o la de `post-instagram`, evaluar:

**Usar carrusel (esta skill) cuando:**
- El mensaje necesita **más de una idea** para entenderse.
- Hay un proceso, una progresión, una historia o un razonamiento.
- El tema es educativo, terapéutico o requiere desarrollar un argumento.
- Hay objeciones que vale la pena tratar (ej. "no soy flexible", "no tengo tiempo").
- Se quiere mostrar antes/después emocional o comparar enfoques.

**Usar imagen única (skill `post-instagram`) cuando:**
- Anuncios simples (recordatorio de horario, apertura de cupos).
- Recordatorios o avisos breves.
- Promociones muy cortas (ej. "2x1 hasta el 30").
- Branding minimalista o piezas tipo mantra.
- El mensaje cabe en una sola idea sin perder fuerza.

Si el usuario pide explícitamente "carrusel", "carousel" o "varios slides" → esta skill.
Si pide "post" sin más → evaluar el tema y proponer el formato correcto antes de generar.

---

## 2. Cuándo se invoca

El usuario pide un carrusel con una **breve descripción del tema o producto**. Ejemplos:
- "Un carrusel sobre objeciones de quienes nunca han hecho yoga."
- "Carousel educativo sobre yoga para dolor cervical."
- "Una pieza de varios slides para explicar pilates post parto."
- "Un carrusel para presentar el taller de respiración."

Si la descripción es muy genérica ("hazme un carrusel"), aplicar el paso 4 (preguntar antes de generar).

---

## 3. Lectura obligatoria antes de generar

En este orden, sin saltar pasos:

1. `tono-marca.md` — voz de marca.
2. `prompts/anti-patrones.md` — qué evitar.
3. `clientes-objetivo.md` — público, lenguaje, **objeciones frecuentes** (insumo clave para el slide de dolor).
4. `negocio.md` y `servicios.md` — qué ofrece la academia (no inventar clases ni profesores).
5. `ofertas.md` — promociones vigentes (no inventar precios).
6. Si hay campaña activa mencionada por el usuario → `campañas/<nombre>/contexto.md` y `promociones.md`.
7. Si el tema es **pilates** → `prompts/pilates.md`.
8. Si el tema es **niños/niñas** → `prompts/contenido-niños.md`.
9. `referencia-visual-general/patrones-extraidos.md` — patrones para inspirar el sistema visual del carrusel.
10. `referencia-visual-general/notas-referencia-general.md` — reglas de uso de referencias visuales.
11. Si hay carpeta `campañas/<nombre>/referencia-visual/`, leer `notas-referencia.md` de esa campaña — manda sobre la general en conflicto.

---

## 4. Preguntar antes de generar (si falta algo)

No generar hasta tener confirmados estos 4 datos. Si alguno falta, preguntar al usuario en una sola tanda:

1. **Público específico** — adulto yoga / adulto pilates / niños/niñas / empresas.
2. **Objetivo del carrusel** — captar nuevo alumno · educar · derribar objeciones · presentar clase nueva · fidelizar comunidad.
3. **CTA principal** — clase de prueba · taller específico · plan mensual · solo conocer la academia.
4. **Si forma parte de una campaña activa** — y cuál.

---

## 5. Decisión de tono visual (basado en `patrones-extraidos.md` punto 8)

Aplicar la lógica de **convivencia por función**:

| Tipo de carrusel | Tono visual sugerido |
|---|---|
| Adultos · educativo, mantra, testimonio | Sobrio — paleta tierra (sage, beige, oliva), mucho aire, plano cerrado |
| Adultos · promo o urgencia útil | Híbrido — sobrio con acento vibrante (botón/pill magenta sobre fondo neutro) |
| Niños / Kids / K-pop | Vibrante — paleta actual de marca (magenta, cyan, púrpura) |
| Pilates terapéutico | Sobrio, planos cerrados de cuerpo en movimiento, ropa neutra |
| Calendario / horarios densos | Funcional — puede usar paleta vibrante para diferenciar bloques |

**Importante para carruseles:** el sistema visual debe ser **consistente entre todos los slides** (misma paleta, misma tipografía, mismo marco). Lo que cambia entre slides es la composición y la imagen, no la identidad. Esto es lo que crea la sensación de "set" y eleva la calidad percibida.

Declarar la elección en la sección "Decisiones de tono" del entregable.

---

## 6. Estructura narrativa del carrusel

**Default: 4 slides** siguiendo esta narrativa:

| Slide | Función | Qué debe contener |
|---|---|---|
| 1 | **Dolor** | Reconocer una situación con la que el público se identifica. Concreto, físico o emocional. Sin diagnóstico-culpa. |
| 2 | **Insight** | Una idea que reencuadra ese dolor. Algo que el lector no sabía o no había pensado así. La pieza más memorable. |
| 3 | **Solución** | Cómo la academia (clase, taller, enfoque) responde a ese dolor. Sin venta agresiva, sin promesas de salud. |
| 4 | **CTA** | Acción única y suave. Casi siempre WhatsApp. |

**Variaciones permitidas:**
- **3 slides:** colapsar solución + CTA en uno solo si la oferta es muy corta o el público ya conoce la academia.
- **5 slides:** insertar slide de **testimonio real** (con autorización) entre solución y CTA, o un slide intermedio entre insight y solución para un sub-paso.

**Nunca menos de 3 slides ni más de 5.** Si el tema necesita más, dividir en dos carruseles (por ejemplo, "parte 1" educativo, "parte 2" práctico).

---

## 7. Estructura por slide

Cada slide debe entregar tres bloques:

### 7.1 Visual sugerido
- Una sola descripción concreta, en 1-3 líneas.
- Vocabulario de `patrones-extraidos.md` punto 10: planos cerrados, luz natural cálida, fondo neutro, mucho aire, frase corta centrada con tipografía serif.
- Indicar paleta sugerida según la tabla del punto 5.
- Si aplica niños: recordar la regla de consentimiento (no rostros identificables sin autorización).
- Nunca describir como "estilo Elaris" o citar otra marca por nombre.
- **Consistencia visual entre slides** explícita (ej. "mismo marco crema, logo en misma posición que slide 1").

### 7.2 Prompt imagen (automático)

Convertir el visual sugerido en un prompt optimizado para modelos generativos de imagen.

Debe:
- conservar el tono visual elegido
- describir iluminación
- describir composición
- describir paleta
- describir emoción
- indicar relación de aspecto (1:1 estándar para carrusel; 4:5 si todo el set es vertical)
- incluir restricciones negativas
- priorizar estética editorial premium
- evitar look stock/fitness genérico

Formato:
- inglés preferentemente
- una sola pieza continua
- listo para Midjourney / Flux / DALL·E

### 7.3 Texto en pantalla
- Frase corta que vive **dentro de la imagen del slide**.
- Slide 1 (dolor): 6-12 palabras, identificable.
- Slide 2 (insight): 6-15 palabras, la pieza más cuidada del carrusel.
- Slide 3 (solución): 8-15 palabras, concreta.
- Slide 4 (CTA): 3-6 palabras, acción clara ("Reserva tu cupo", "Escríbenos por WhatsApp").
- Tipografía consistente entre slides (ver punto 5).
- Nunca poner el copy completo en pantalla — solo la frase ancla.

---

## 8. Caption global del carrusel

Instagram permite **un solo caption** para todo el carrusel. Estructura:

- **Primer renglón:** retoma el dolor del Slide 1 con otras palabras, o introduce el carrusel ("4 cosas que casi nadie te dice antes de empezar yoga.").
- **2-4 párrafos cortos** desarrollando lo que los slides muestran en imagen. El caption complementa los slides, no los repite.
- **Cierre con CTA** alineado al Slide 4 (WhatsApp, clase de prueba, etc.).
- **Reglas de tono:** mismas que para post simple — lenguaje físico/concreto para adultos, anatómico para pilates, dirigido al cuidador para niños, sin emojis, sin clichés, sin promesas de salud.

---

## 9. Hashtags

- 4–8 hashtags máximo. No hashtag-spam.
- Mezcla: marca + nicho + local (Puerto Montt cuando aplique).
- Coherentes con el público específico del carrusel.

---

## 10. Reglas firmes (no opinar, aplicar)

- **No inventar datos** — precios, horarios, profesores, nombres de clases solo de los archivos.
- **No promesas de salud** — nunca "cura ansiedad", "elimina dolor". Sí "ayuda a sobrellevar", "espacio para soltar".
- **No comparar por nombre** con otras academias.
- **No copiar branding, frases textuales ni layouts** de las referencias visuales.
- **Sin emojis** — máximo 1-2 por pieza si suman algo, normalmente cero.
- **Sin frases motivacionales vacías**, sin clichés fitness, sin lenguaje corporativo.
- **No tocar archivos fuente** del cliente: `negocio.md`, `tono-marca.md`, `clientes-objetivo.md`, `servicios.md`, `ofertas.md`.
- **Consistencia visual obligatoria** entre slides — misma paleta, misma tipografía, mismo sistema de marco.

---

## 11. Verificación antes de entregar

Hacer estas preguntas mentalmente; si alguna falla, reescribir:

1. ¿El Slide 1 reconoce el dolor **sin culpar** al lector ni diagnosticarlo?
2. ¿El Slide 2 tiene un **insight real** — algo que el lector no había pensado así — o es una frase genérica?
3. ¿El Slide 3 conecta la solución de forma **honesta** (sin curar/tratar/eliminar)?
4. ¿El Slide 4 propone **una sola acción**?
5. ¿El sistema visual es **consistente** entre los 3-5 slides?
6. ¿El caption global **complementa** los slides en vez de repetirlos?
7. ¿Hay algún dato (precio, horario, profesor) que no esté en los archivos? Si sí, **eliminar o preguntar**.
8. ¿Una alumna agotada después del trabajo sentiría el carrusel como acompañamiento o como presión? Si presiona, suavizar.

---

## 12. Dónde guardar el entregable

Si el carrusel forma parte de una campaña: dentro de `campañas/<nombre>/`. Nombre sugerido: `carrusel-<tema>-<fecha>.md` (ej. `carrusel-objeciones-yoga-2026-05.md`).

Si es un carrusel suelto sin campaña: guardar en `campañas/generacion-automatica-instagram-campañas/carrusel-<tema>-<fecha>.md`. Crear la carpeta si no existe.

Nunca sobrescribir `contexto.md`, `promociones.md` ni `contenido.md` (insumos del cliente).

---

## 13. Formato del archivo entregable

```markdown
# Carrusel Instagram — <tema corto> · <fecha>

**Público:** <quién>
**Objetivo:** <para qué>
**Cantidad de slides:** <3 / 4 / 5> — justificar en 1 línea por qué esa cantidad.
**Tono visual:** <sobrio / híbrido / vibrante> — justificar en 1 línea.

---

## Slide 1 — Dolor

### Visual sugerido
<descripción concreta en 1-3 líneas>

### Prompt imagen
<prompt en inglés, una sola pieza continua>

### Texto en pantalla
<frase corta de 6-12 palabras>

---

## Slide 2 — Insight

(misma estructura)

---

## Slide 3 — Solución

(misma estructura)

---

## Slide 4 — CTA

(misma estructura)

---

(Slide 5 opcional — Testimonio o sub-paso)

---

## Caption global

<caption completo, listo para pegar en IG, alineado con la narrativa de los slides>

## Hashtags

<4-8 hashtags separados por espacio>

---

## Decisiones de tono
- <elección no obvia 1 + por qué>
- <elección no obvia 2 + por qué>
- <elección no obvia 3 + por qué, opcional>
```

---

## 14. Respuesta al usuario

Después de crear el archivo, responder con:

1. **Resumen breve** (3-5 líneas): cantidad de slides, narrativa elegida, público, CTA.
2. **Link al archivo** en formato `[ruta](ruta)`.
3. **1-2 preguntas concretas** para iterar (ej. "¿Sumo un slide de testimonio?", "¿Cambio el insight por uno más práctico?").

No pegar el contenido completo en la respuesta — vive en el archivo.

---

## 15. Si el usuario pide variantes

Si pide A/B test, generar 2 versiones del mismo carrusel **dentro del mismo archivo**, numeradas, explicando qué prueba cada una (ej. "Variante A: dolor desde lo físico (cervical, sueño); Variante B: dolor desde lo emocional (ansiedad, agotamiento)").

Cada variante repite la estructura completa de 3-5 slides — no mezclar slides entre variantes.
