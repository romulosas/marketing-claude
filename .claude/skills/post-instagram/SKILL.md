---
name: post-instagram
description: Genera un post de Instagram (feed) de primer nivel para Aerial Yogui. Úsala cuando el usuario pida "un post", "un post de Instagram", "una pieza para feed" o entregue una breve descripción del producto/clase/tema sobre el cual generar contenido. La skill se apoya en toda la estructura del proyecto (tono, públicos, ofertas, patrones visuales) y produce: visual sugerido + copy + CTA + hashtags + decisiones de tono. No usar para Reels, Stories, Meta Ads, Google Ads ni emails — esos tienen sus propios flujos.
---

# Skill — Post Instagram (feed)

Generar un post de Instagram para Aerial Yogui que sea claro, moderno, creíble y bien organizado, respetando el tono y posicionamiento de la academia.

---

## 1. Cuándo se invoca

El usuario pide un post de Instagram con una **breve descripción del tema o producto**. Ejemplos:
- "Hazme un post para promover la clase de yoga terapéutico."
- "Un post sobre el taller de respiración de junio."
- "Necesito una pieza para feed del 2x1 para amigas."
- "Un post para pilates post parto."

Si la descripción es muy genérica ("hazme un post"), aplicar el paso 3 (preguntar antes de generar).

**Antes de continuar, evaluar si el formato correcto es post simple o carrusel.** Esta skill cubre **imagen única**: anuncios simples, recordatorios, promociones cortas, branding minimalista, mantras. Si el tema necesita más de una idea (educativo, derribar objeciones, proceso, narrativa) → derivar a la skill `carousel-instagram` antes de generar. Si el usuario pide explícitamente "post" pero el tema lo amerita, sugerirle el carrusel y esperar confirmación.

---

## 2. Lectura obligatoria antes de generar

En este orden, sin saltar pasos:

1. `tono-marca.md` — voz de marca.
2. `prompts/anti-patrones.md` — qué evitar.
3. `clientes-objetivo.md` — público y lenguaje que conecta.
4. `negocio.md` y `servicios.md` — qué ofrece la academia (no inventar clases ni profesores).
5. `ofertas.md` — promociones vigentes (no inventar precios).
6. Si hay campaña activa mencionada por el usuario → `campañas/<nombre>/contexto.md` y `promociones.md`.
7. Si el tema es **pilates** → `prompts/pilates.md`.
8. Si el tema es **niños/niñas** → `prompts/contenido-niños.md`.
9. `referencia-visual-general/patrones-extraidos.md` — patrones para inspirar el visual sugerido.
10. `referencia-visual-general/notas-referencia-general.md` — reglas de uso de referencias visuales.
11. Si hay carpeta `campañas/<nombre>/referencia-visual/`, leer `notas-referencia.md` de esa campaña — manda sobre la general en conflicto.

---

## 3. Preguntar antes de generar (si falta algo)

No generar hasta tener confirmados estos 4 datos. Si alguno falta, preguntar al usuario en una sola tanda:

1. **Público específico** — adulto yoga / adulto pilates / niños/niñas / empresas.
2. **Objetivo del post** — captar nuevo alumno · recordar promo vigente · educar · fidelizar comunidad · presentar clase nueva.
3. **Oferta o CTA principal** — clase de prueba · 2x1 · plan mensual · taller específico · solo conocer la academia.
4. **Si forma parte de una campaña activa** — y cuál.

Si el usuario solo da el tema (ej. "post sobre pilates post parto"), preguntar los 3 que falten. No asumir.

---

## 4. Decisión de tono visual (basado en `patrones-extraidos.md` punto 8)

Aplicar la lógica de **convivencia por función**:

| Tipo de post | Tono visual sugerido |
|---|---|
| Adultos · educativo, mantra, testimonio | Sobrio — paleta tierra (sage, beige, oliva), mucho aire, plano cerrado |
| Adultos · promo o urgencia útil | Híbrido — sobrio con acento vibrante (botón/pill magenta sobre fondo neutro) |
| Niños / Kids / K-pop | Vibrante — paleta actual de marca (magenta, cyan, púrpura) |
| Pilates terapéutico | Sobrio, planos cerrados de cuerpo en movimiento, ropa neutra |
| Calendario / horarios densos | Funcional — puede usar paleta vibrante para diferenciar bloques |

Declarar la elección en la sección "Decisiones de tono" del entregable.

---

## 5. Estructura del post a generar

Cada post debe tener estos cuatro bloques, en este orden:

### 5.1 Visual sugerido
- Una sola descripción concreta, en 1-3 líneas.
- Usar el vocabulario del punto 10 de `patrones-extraidos.md`:
  - planos cerrados (manos, hombros, parte del cuerpo)
  - luz natural cálida
  - fondo neutro / mat oscuro / ropa neutra
  - mucho aire en la composición
  - frase corta centrada con tipografía serif
- Indicar paleta sugerida según la tabla del punto 4.
- Si aplica niños: recordar la regla de consentimiento (no rostros identificables sin autorización).
- Nunca describir como "estilo Elaris" o citar otra marca por nombre.

### 5.1.1 Prompt imagen (automático)

Convertir el visual sugerido en un prompt optimizado para modelos generativos de imagen.

Debe:
- conservar el tono visual elegido
- describir iluminación
- describir composición
- describir paleta
- describir emoción
- indicar relación de aspecto
- incluir restricciones negativas
- priorizar estética editorial premium
- evitar look stock/fitness genérico

Formato:
- inglés preferentemente
- una sola pieza continua
- listo para Midjourney / Flux / DALL·E

### 5.2 Copy
- **Primer renglón:** frase corta y específica que detenga el scroll. No pregunta vacía. No clickbait.
- **2–4 párrafos cortos** desarrollando el ángulo. Frases cortas, espacios en blanco.
- Usar lenguaje físico y concreto cuando aplique a adultos (cuello, mandíbula, dormir mal, hombros tensos) — evitar lenguaje espiritual denso.
- Para pilates: lenguaje más anatómico (postura, control, alineación) — evitar "tonificar", "marcar abdomen".
- Para niños: hablarle al adulto que decide, no al niño. Sin diminutivos excesivos.
- Para promos: integrar la oferta exacta de `ofertas.md` o de `campañas/<nombre>/promociones.md`. **Nunca inventar precios ni descuentos.**

### 5.3 CTA
- Casi siempre WhatsApp ("Escríbenos por WhatsApp", "Reserva tu cupo por WhatsApp").
- Suave, sin urgencia agresiva ("¡Última oportunidad!" → prohibido).
- Una sola acción.

### 5.4 Hashtags
- 4–8 hashtags máximo. No hashtag-spam.
- Mezcla: marca + nicho + local (Puerto Montt cuando aplique).
- Coherentes con el público específico del post.

---

## 6. Reglas firmes (no opinar, aplicar)

- **No inventar datos** — precios, horarios, profesores, nombres de clases solo de los archivos.
- **No promesas de salud** — nunca "cura ansiedad", "elimina dolor". Sí "ayuda a sobrellevar", "espacio para soltar".
- **No comparar por nombre** con otras academias.
- **No copiar branding, frases textuales ni layouts** de las referencias visuales.
- **Sin emojis** — máximo 1-2 por pieza si suman algo, normalmente cero.
- **Sin frases motivacionales vacías**, sin clichés fitness, sin lenguaje corporativo.
- **No tocar archivos fuente** del cliente: `negocio.md`, `tono-marca.md`, `clientes-objetivo.md`, `servicios.md`, `ofertas.md`.

---

## 7. Verificación antes de entregar

Hacer estas preguntas mentalmente; si alguna falla, reescribir:

1. ¿Una alumna agotada después del trabajo se sentiría **acogida** o **presionada** al leer esto? Si presiona, suavizar.
2. ¿El primer renglón funciona como hook **sin sonar a venta**?
3. ¿La promesa es **honesta** (sin curar/tratar/eliminar)?
4. ¿El visual sugerido se alinea con el tono visual elegido en el punto 4?
5. ¿El CTA es **una sola acción**?
6. ¿Hay algún dato (precio, horario, profesor) que no esté en los archivos? Si sí, **eliminar o preguntar**.

---

## 8. Dónde guardar el entregable

Si el post forma parte de una campaña: dentro de `campañas/<nombre>/`. Nombre sugerido: `post-<tema>-<fecha>.md` (ej. `post-pilates-postparto-2026-05.md`).

Si es un post suelto sin campaña: guardar en `campañas/generacion-automatica-instagram-campañas/post-<tema>-<fecha>.md`. Crear la carpeta si no existe.

Nunca sobrescribir `contexto.md`, `promociones.md` ni `contenido.md` (insumos del cliente).

---

## 9. Formato del archivo entregable

```markdown
# Post Instagram — <tema corto> · <fecha>

**Público:** <quién>
**Objetivo:** <para qué>
**Tono visual:** <sobrio / híbrido / vibrante> — justificar en 1 línea.

---

## Visual sugerido
<descripción concreta en 1-3 líneas>

## Copy
<copy completo, listo para pegar en IG>

## CTA
<llamado a la acción>

## Hashtags
<4-8 hashtags separados por espacio>

---

## Decisiones de tono
- <elección no obvia 1 + por qué>
- <elección no obvia 2 + por qué>
- <elección no obvia 3 + por qué, opcional>
```

---

## 10. Respuesta al usuario

Después de crear el archivo, responder con:

1. **Resumen breve** (3-5 líneas): qué se generó, para qué público, con qué CTA.
2. **Link al archivo** en formato `[ruta](ruta)`.
3. **1-2 preguntas concretas** para iterar (ej. "¿Cambio el ángulo a algo más educativo?", "¿Sumo una variante para A/B?").

No pegar el copy completo en la respuesta — vive en el archivo.

---

## 11. Si el usuario pide variantes

Si pide A/B test o varias versiones, generar 2-3 variantes **dentro del mismo archivo**, numeradas, explicando qué prueba cada una (ej. "Variante A: hook desde el dolor; Variante B: hook desde la promesa positiva").
