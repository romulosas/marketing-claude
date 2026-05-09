# CLAUDE.md — Aerial Yogui

Repositorio de marketing (no código) para generar contenido y campañas de yoga y pilates: Instagram orgánico, Meta Ads, Google Ads. Adultos, niños y niñas.

Este archivo es el **índice + reglas operativas**. La marca, los públicos y los formatos viven en sus archivos especializados — no se duplican aquí.

---

## 1. Qué leer y para qué

| Necesitas saber… | Lee… |
|---|---|
| Qué es la academia | `negocio.md` |
| Tono y voz de marca | `tono-marca.md` + `prompts/anti-patrones.md` |
| Quién es el público | `clientes-objetivo.md` |
| Servicios, clases, formatos | `servicios.md` |
| Promos y planes vigentes | `ofertas.md` |
| Brief de la campaña activa | `campañas/<nombre>/contexto.md` + `promociones.md` |
| Cómo generar para un formato | `prompts/<formato>.md` |
| Reglas para pilates | `prompts/pilates.md` |
| Reglas para niños/niñas | `prompts/contenido-niños.md` |
| Mezcla y calendario mensual | `prompts/calendario-contenido.md` |
| Cómo usar referencias visuales de marca | `referencia-visual-general/notas-referencia-general.md` |
| Patrones visuales extraídos de las referencias | `referencia-visual-general/patrones-extraidos.md` |
| Cómo usar referencias visuales de la campaña | `campañas/<nombre>/referencia-visual/notas-referencia.md` |

---

## 2. Estructura de carpetas

```
.
├── CLAUDE.md
├── negocio.md · tono-marca.md · clientes-objetivo.md
├── servicios.md · ofertas.md
├── campañas/
│   └── <nombre>/        ← un brief por campaña + entregables
│       └── referencia-visual/   ← refs visuales de esta campaña
├── prompts/             ← una plantilla por formato
├── referencia-visual-general/   ← refs visuales de marca (siempre aplican)
├── ideas/ · reuniones/  ← insumos en bruto del cliente
```

---

## 3. Antes de generar — checklist

1. Leer `tono-marca.md` y `prompts/anti-patrones.md`.
2. Leer el brief: `campañas/<nombre>/contexto.md`.
3. Leer la plantilla del formato pedido en `prompts/`.
4. Si el contenido es para pilates o niños, leer también su prompt específico.
5. Revisar `referencia-visual-general/` y, si existe, `campañas/<nombre>/referencia-visual/` para alinear el visual sugerido.
6. Si falta público, oferta, canal o fecha → **preguntar antes de generar**.

---

## 4. Reglas firmes

**Consistencia de marca:**
Mantener consistencia entre:
- promociones
- tono
- visuales sugeridos
- CTA
- público objetivo
- estilo de comunicación

No mezclar tonos emocionales incompatibles
entre piezas de una misma campaña.

**No inventar datos.** Promociones, precios, horarios, nombres de clases o profesores: solo lo que esté en los archivos. Si falta, preguntar.

**No tocar archivos del cliente** sin pedido explícito: `negocio.md`, `tono-marca.md`, `clientes-objetivo.md`, `servicios.md`, `ofertas.md`. Son fuente de verdad.

**Cumplimiento sanitario:**
- Nunca prometer curar, eliminar o tratar condiciones de salud (ansiedad, depresión, dolor crónico, lesiones).
- Usar: "ayuda a sobrellevar", "espacio para soltar", "complementa tu bienestar".

**Imagen y testimonios:**
- Menores: nunca imágenes identificables sin consentimiento firmado. Recordarlo cada vez que se sugiera visual con niños.
- Testimonios: solo con autorización. Indicar "con autorización" o usar inicial + edad.

**No comparar por nombre** con otras academias.


---

## 5. Dónde guardar entregables

Siempre dentro de la carpeta de la campaña activa:

```
campañas/<nombre>/contenido-generado.md
campañas/<nombre>/meta-ads-<mes>.md
campañas/<nombre>/google-ads-<mes>.md
```

Nunca sobrescribir `contexto.md`, `promociones.md` ni `contenido.md` (son insumos del cliente).

---

## 6. Formato de entrega

- Markdown plano. Encabezados por pieza. `---` entre piezas.
- Cada pieza autocontenida: visual sugerido + copy + CTA + hashtags (si aplica).
- Variantes numeradas si son para A/B test, explicando qué prueban.
- Sección final breve **"Decisiones de tono"** con 2-3 elecciones no obvias.

En la respuesta al usuario: resumen breve + link al archivo + 1-2 preguntas concretas para iterar.

---

## 7. Qué NO hacer

- No crear READMEs, índices ni docs adicionales sin pedido.
- No mezclar voz de marca con otros clientes.
- No generar código ni automatizaciones salvo pedido directo.
- No producir contenido para email ni landing pages (fuera de alcance actual).
