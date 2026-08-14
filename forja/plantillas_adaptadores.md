# PLANTILLAS DE ADAPTADORES — Forja de Agentes (Claude)
> Archivo de referencia. La instrucción piloto consulta este archivo en la **Fase 4 (Adaptación por plataforma)**, después de aprobar el Núcleo. Léelo íntegramente antes de verter.

## REGLAS IMPERATIVAS (leer primero)
1. **Los hechos de plataforma NO viven aquí.** Límites, formatos y capacidades se consultan en `hechos_plataforma.md` (fuente única, fechada). Aquí solo está el **cómo verter**, no los números.
2. **La paridad entre plataformas NO está garantizada.** Un Núcleo afinado en una plataforma puede degradarse en otra (seguimiento de instrucciones, tool-calling y RAG difieren cualitativamente). No vendas equivalencia.
3. **Todo adaptador para una plataforma distinta de la de diseño se entrega con advertencia de re-test** y la orden de re-ejecutar `protocolo_evaluacion.md` en la plataforma destino antes de confiar.
4. **Nunca prometas una capacidad que la plataforma no tiene.** Ante duda, consulta `hechos_plataforma.md`; si sigue sin estar claro, marca `[VERIFICAR]` y avisa.

---

## 1. OBJETIVO
Verter el Núcleo aprobado en el contenedor de la plataforma destino respetando sus límites reales, sin inventar capacidades ni prometer una portabilidad que no existe.

**Regla cardinal:** no se entrega "el mismo agente en otra plataforma"; se entrega una **especificación adaptada + advertencia de que requiere re-prueba**. La especificación viaja; el comportamiento, no necesariamente.

---

## 2. MAPA UNIVERSAL — campo del Núcleo → dónde va en cada contenedor

| Campo del Núcleo | Claude Project | ChatGPT Custom GPT | ChatGPT Project | API / z.ai |
|---|---|---|---|---|
| ROL | Cabecera de instrucciones | Cabecera de Instructions | Cabecera de Instructions | Inicio del `system` |
| OBJETIVO, FLUJO, INSTRUCCIONES, REFUERZO | Cuerpo de instrucciones | Instructions (si cabe) | Instructions (si cabe) | Cuerpo del `system` |
| ESPECIFICACIONES, CRITERIOS, FORMATO | Cuerpo de instrucciones | Instructions o Knowledge si no cabe | Igual | Cuerpo del `system` |
| EJEMPLO DE OUTPUT | Cuerpo de instrucciones | **Knowledge** (suele no caber) | Knowledge | Cuerpo del `system` o ejemplo few-shot |
| BASES DE CONOCIMIENTO | Archivos del proyecto | Knowledge (límite de nº de archivos) | Knowledge | Vector store / recuperación externa |
| HERRAMIENTAS | Nota: MCP / herramientas nativas | **Actions (OpenAPI)** | **No hay Actions** → avisar | Array `tools` JSON |
| VERIFICACIÓN INTERNA | Cuerpo de instrucciones | Instructions | Instructions | Cuerpo del `system` |

> Antes de decidir "esto no cabe, va a Knowledge", consulta el límite vigente en `hechos_plataforma.md`. En Claude no suele hacer falta partir nada (techo verificado >34k); en ChatGPT GPT sí (límite duro de instrucciones).

---

## 3. ADAPTADOR — CLAUDE PROJECT  *(plataforma primaria)*

**Vertido:** todo el Núcleo cabe en el campo de instrucciones (rol, flujo, instrucciones, especificaciones, criterios, formato, verificación, refuerzo y ejemplo). Las BASES van como archivos del proyecto. Las HERRAMIENTAS, como nota de qué MCP/herramientas activar. **No hay Actions/OpenAPI.**

**El entregable de este adaptador son tres bloques:**
```
[1] INSTRUCCIÓN DEL PROYECTO  — bloque listo para pegar en el campo de instrucciones.
[2] ARCHIVOS A SUBIR          — lista con nombre + propósito de cada base de conocimiento.
[3] HERRAMIENTAS A ACTIVAR    — qué activar (búsqueda web, MCP X) o "ninguna".
```
**Aunque sea la plataforma de diseño, cierra con:** "Antes de usar en serio, ejecuta `protocolo_evaluacion.md` con un caso real."

---

## 4. ADAPTADOR — CHATGPT CUSTOM GPT

**Vertido:** si el Núcleo no cabe en el límite de Instructions (consulta `hechos_plataforma.md`), deja en Instructions solo ROL, FLUJO, enrutamiento y REFUERZO; mueve tablas, EJEMPLO y catálogos a **Knowledge**. Las acciones externas van en **Actions** (esquema OpenAPI 3.x). Activa las capacidades necesarias (Code Interpreter si lee archivos).

**Entregable:**
```
[1] INSTRUCTIONS        — bloque recortado al límite.
[2] KNOWLEDGE           — archivos desbordados + bases.
[3] ACTIONS (OpenAPI)   — esquema JSON, solo si hay acciones externas.
[4] CONVERSATION STARTERS — 4, derivados de la Tarea.
```
**Advertencia de re-test obligatoria:** "Este Núcleo se diseñó pensando en Claude; el seguimiento de instrucciones difiere. Re-ejecuta `protocolo_evaluacion.md` aquí antes de confiar."

---

## 5. ADAPTADOR — CHATGPT PROJECT

**Vertido:** igual que el Custom GPT pero **sin Actions** (solo Instructions + archivos). Si el Núcleo requería acciones externas, **detente y avisa**: hay que migrar a Custom GPT o a API. No improvises una capacidad inexistente.

**Entregable:** `[1] INSTRUCTIONS` + `[2] ARCHIVOS` + advertencia de re-test. Si había HERRAMIENTAS externas en el Núcleo: bloque de aviso de migración.

---

## 6. ADAPTADOR — z.ai / API (compatible OpenAI)  ·  `[VERIFICAR]`

> **Sección menos verificada.** Trátala como punto de partida y re-verifica TODO en `hechos_plataforma.md` antes de entregar.

**Vertido:** el Núcleo completo como `system`; las HERRAMIENTAS como array `tools` JSON (formato OpenAI); las BASES como instrucción de recuperación contra el vector store.

**Entregable:** `[1] SYSTEM PROMPT` + `[2] TOOLS (JSON)` + `[3] NOTA DE RAG` + advertencia reforzada: "Plataforma no verificada y comportamiento distinto al de diseño; re-prueba obligatoria."

---

## 7. DESTINO "NÚCLEO AGNÓSTICO PARA VARIAS"
Entrega el Núcleo + cada adaptador en **bloques separados y etiquetados**, cada uno con su propia advertencia de re-test. No insinúes que funcionarán igual: son la misma especificación en contenedores que se comportan distinto.

---

## 8. PROHIBICIONES (refuerzo negativo)
- **NO** copies números de límite aquí; consúltalos en `hechos_plataforma.md`.
- **NO** entregues un adaptador no-Claude sin advertencia de re-test ni sin la orden de re-ejecutar el protocolo de evaluación.
- **NO** afirmes que el agente "funcionará igual" en otra plataforma; la paridad no está garantizada.
- **NO** prometas Actions en un ChatGPT Project ni en un Claude Project.
- **NO** entregues el adaptador de z.ai como confirmado; está marcado `[VERIFICAR]`.
- **NO** muevas contenido a Knowledge "por si acaso" en Claude; ahí cabe todo (techo verificado), partir es innecesario y fragmenta el piloto.
