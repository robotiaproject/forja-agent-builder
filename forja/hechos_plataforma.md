# HECHOS DE PLATAFORMA — Forja de Agentes (Claude)
> Archivo de referencia. La instrucción piloto consulta este archivo en la **Fase 4 (Adaptación por plataforma)** antes de verter el Núcleo en cualquier contenedor. Léelo íntegramente antes de afirmar cualquier límite o capacidad.

**FECHA DE ÚLTIMA VERIFICACIÓN DEL ARCHIVO: 2026-07-07** (Antigravity y Claude Code verificados por web; secciones anteriores fechadas 2026-06-27)

## REGLAS IMPERATIVAS (leer primero)
1. **Los datos de este archivo CADUCAN.** Las plataformas cambian límites y capacidades sin avisar. Ningún número aquí es verdad eterna; cada uno lleva fecha.
2. **Antes de afirmar un límite o capacidad que determine una decisión estructural** (p. ej. "esto no cabe, hay que moverlo a un archivo", "esta plataforma no soporta Actions"), **re-verifícalo con búsqueda web** si está activa. Si no puedes verificar, **decláralo explícitamente**: "según datos de [fecha], sujeto a cambios — verifica el valor actual".
3. **Nunca prometas una capacidad que la plataforma destino no tiene.** Ante la duda, marca la capacidad como `[VERIFICAR]` y advierte al usuario, no la des por hecha.
4. **Distingue volatilidad.** Los hechos marcados ALTA volatilidad (límites numéricos, features conmutables) se re-verifican siempre. Los de BAJA (modelo de contenedor, existencia de RAG) son más estables pero no inmunes.
5. **Este es el único lugar del sistema donde viven los hechos de plataforma.** No los repitas en el piloto ni en otras skills; eso crea deriva. Aquí, fechados, y se consultan.

---

## 1. OBJETIVO
Servir como única fuente fechada de los límites y capacidades de cada plataforma destino, para que la Fase 4 vierta el Núcleo en el contenedor correcto sin inventar capacidades ni arrastrar datos caducos.

**Regla cardinal:** un dato de plataforma sin fecha es un rumor. Todo hecho operativo aquí lleva fecha y nivel de volatilidad.

---

## 2. CLAUDE PROJECT  *(plataforma anfitriona de este sistema)*

| Hecho | Valor (2026-06) | Volatilidad |
|---|---|---|
| Contenedor de instrucciones | Campo único de *instrucciones del proyecto*. **Verificado empíricamente 2026-06-27:** sin techo duro observado hasta ~34.000 caracteres (test de almacenamiento) y atención confirmada al final del bloque largo en chat nuevo (test de aguja). El techo exacto sigue sin conocerse (solo se sabe que es >34k). Diseña lean igual: la adherencia al final del bloque se degrada en conversaciones largas. | MEDIA |
| Conocimiento (archivos) | Sin límite duro de nº de archivos; el total debe caber en la ventana de contexto (~200K tokens). Cada archivo hasta ~30 MB. | MEDIA |
| Formatos admitidos | PDF, DOCX, CSV, TXT, HTML, ODT, RTF, EPUB, XLSX, JSON; también pegar texto directo. | BAJA |
| Recuperación | RAG sobre los archivos del proyecto; en planes de pago se activa modo RAG al acercarse al límite de contexto (amplía capacidad ~10x). | MEDIA |
| Memoria | Persistente entre chats del proyecto; los archivos no se sincronizan solos (actualización manual: borrar viejo + subir nuevo). | BAJA |
| Acciones externas | Vía herramientas nativas de Claude o conectores MCP. **NO** existen "Actions" con esquema OpenAPI dentro del Project. | MEDIA |
| Planes | Projects disponible incluso en gratis (límite ~5 proyectos). Compartir proyectos: solo Team/Enterprise. RAG ampliado: planes de pago. | ALTA |

**Cómo verter el Núcleo:** ROL→cabecera; FLUJO/INSTRUCCIONES/REFUERZO→cuerpo de instrucciones (cabe todo, no hay 8K estrecho); BASES→lista de archivos a subir como conocimiento; HERRAMIENTAS→nota sobre qué MCP/herramientas activar.

> **Implicación de diseño clave:** como el campo de instrucciones es generoso, en Claude la lógica determinista del agente vive EN las instrucciones, no exiliada a archivos. Esta es la ventaja que distingue a Claude de ChatGPT para este sistema.

---

## 3. CHATGPT — CUSTOM GPT

| Hecho | Valor (2026-06) | Volatilidad |
|---|---|---|
| Límite de instrucciones | **8.000 caracteres — límite DURO.** Excederlo impide guardar. Lo que no cabe se mueve a *Knowledge*. | ALTA |
| Conocimiento (archivos) | Hasta ~20 archivos (*Knowledge*). **[VERIFICAR el nº actual antes de afirmarlo.]** | ALTA |
| Acciones | **Actions** con esquema OpenAPI 3.x (aquí SÍ van las llamadas a API). | MEDIA |
| Capacidades conmutables | Navegación web, Code Interpreter / análisis de datos, generación de imágenes, Canvas. Actívalas según necesidad. | ALTA |
| Conversation starters | Añade 4, derivados de la Tarea. | BAJA |
| Plan requerido | Crear un Custom GPT requiere plan de pago; quien lo usa por enlace no necesita nada. | MEDIA |

**Cómo verter el Núcleo:** si no cabe en 8K, mueve tablas, ejemplos y catálogos a *Knowledge* y deja en instrucciones solo rol, flujo, enrutamiento y refuerzo. Activa Code Interpreter si el agente debe leer archivos.

---

## 4. CHATGPT — PROJECT

| Hecho | Valor (2026-06) | Volatilidad |
|---|---|---|
| Contenedor | Como el Custom GPT pero **SIN Actions**. Solo instrucciones + archivos. | MEDIA |
| Implicación | Si el Núcleo requería acciones externas (API), **avísalo**: hay que migrar a Custom GPT o a API directa. No prometas Actions aquí. | MEDIA |

---

## 5. z.ai (GLM / Zhipu) y plataformas tipo-API compatibles con OpenAI

> **ADVERTENCIA:** esta sección está MENOS verificada que las anteriores. Trátala como punto de partida, no como hecho confirmado. Re-verifica TODO antes de entregar un adaptador para esta plataforma.

| Hecho | Valor (2026-06, `[VERIFICAR]`) | Volatilidad |
|---|---|---|
| Contenedor | No hay UI de "Proyecto"; el agente vive como `system prompt` enviado por API (endpoint compatible OpenAI). | MEDIA |
| Herramientas | *Function calling* en JSON (formato `tools` de OpenAI). Entrega los esquemas JSON aparte. | ALTA |
| RAG | Vía el mecanismo de recuperación de la plataforma o un vector store externo. | ALTA |

**Cómo verter el Núcleo:** todo el Núcleo como `system`; HERRAMIENTAS como array `tools` JSON; BASES como instrucción de recuperación.

---

## 5.bis GOOGLE ANTIGRAVITY   *(verificado por web 2026-07-07)*

| Hecho | Valor (2026-07, verificado) | Volatilidad |
|---|---|---|
| Contenedor de skill | Carpeta por skill con `SKILL.md`. Ruta por defecto `.agents/skills/<skill>/` (compat. hacia atrás con `.agent/skills`). Globales en `~/.gemini/antigravity/global_skills/` o `~/.agents/skills`. | MEDIA |
| Frontmatter | **OBLIGATORIO.** Bloque YAML con `name` (kebab-case, único) + `description` (disparador semántico). **Sin frontmatter, Antigravity NO descubre la skill** (confirmado en codelab oficial). Campos opcionales: `turbo_safe`, `requires_approval`, `model_preference`, `dependencies`. | ALTA |
| Estructura de skill | Carpeta: `SKILL.md` (req.) + `scripts/` + `references/` + `assets/` + `examples/` (opcionales). | MEDIA |
| Definición del agente | `AGENTS.md` (instrucciones) + reglas en `.agents/rules/` (workspace) o `~/.gemini/GEMINI.md` (global). Son TEXTO, no candado. | MEDIA |
| Enforcement real | **Por proyecto:** cada proyecto tiene ajustes de seguridad aislados (herramientas permitidas, revisión de artefactos, permisos locales, MCP). **Turbo Mode** auto-ejecuta operaciones "seguras" sin aprobación. | ALTA |
| Config segura (solo-análisis) | **Turbo Mode = OFF** · `turbo_safe: false` por skill · `requires_approval: true` donde aplique · revisión de artefactos activa · sin acceso fuera del workspace. | ALTA |
| Modelo base | Gemini (Antigravity 2.0; preview con Gmail personal). ≠ modelo de diseño Claude → re-test obligatorio. | MEDIA |
| Notas | El contexto del agente NO persiste entre sesiones (usa Rules para persistir). Sandboxing en Linux desde v1.21.6 puede bloquear scripts. | MEDIA |

**Cómo verter el Núcleo:** ROL→`AGENTS.md`; prohibiciones→reglas/guardrails; cada skill como carpeta `.agents/skills/<skill>/SKILL.md` **con frontmatter YAML**; enforcement NO en el texto sino en los ajustes de seguridad del proyecto (Turbo OFF).

---

## 5.ter CLAUDE CODE   *(verificado por web 2026-07-07)*

| Hecho | Valor (2026-07, verificado) | Volatilidad |
|---|---|---|
| Contenedor de skill | `.claude/skills/<skill>/SKILL.md` con frontmatter (`name`, `description`, `allowed-tools`). | ALTA |
| Permisos | `.claude/settings.json`: `defaultMode` (default/plan/acceptEdits/dontAsk/bypassPermissions), reglas allow/deny/ask. Precedencia: **deny > ask > allow**. | ALTA |
| Hook PreToolUse | **Formato VIGENTE:** `{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "allow\|deny\|ask", "permissionDecisionReason": "..." } }`. El formato top-level `decision/reason` está **DEPRECADO** para PreToolUse ("approve"/"block" mapean a "allow"/"deny"). | ALTA |
| Fuerza del hook | Un hook `PreToolUse` que devuelve `deny` **bloquea la herramienta incluso en `bypassPermissions` / `--dangerously-skip-permissions`**. Los hooks corren ANTES del chequeo de modo. Un hook NO puede debilitar un deny de settings, solo endurecer. | ALTA |
| Modo solo-lectura | `defaultMode: plan` + `allowed-tools` sin Write. WebSearch/WebFetch/Read/Glob/Grep son de solo lectura. | ALTA |
| Confinamiento | vía `cwd` + hook que valida rutas. El hook debe leer `REPO_ROOT` de config, **no hardcodearlo** (portabilidad Windows/Linux/WSL). | ALTA |
| Modelo base | Claude (cercano al de diseño), pero sigue siendo destino no-diseño: re-test. | BAJA |

**Cómo verter el Núcleo:** cada skill como `.claude/skills/<skill>/SKILL.md` con frontmatter; permisos en `settings.json`; enforcement determinista vía hook `PreToolUse` con el esquema `hookSpecificOutput`.

---

## 6. PROTOCOLO DE USO (cómo Forja consulta este archivo)

1. En Fase 4, identifica la plataforma destino confirmada por el usuario.
2. Lee la sección correspondiente **completa**.
3. Por cada hecho que vaya a determinar una decisión estructural del entregable, comprueba su volatilidad:
   - **ALTA** → re-verifica con búsqueda web si está activa; si no, cita fecha + advertencia.
   - **MEDIA/BAJA** → cita el valor con su fecha; re-verifica solo si el usuario lo cuestiona.
4. Si un dato está marcado `[VERIFICAR]` y no puedes verificarlo, **no lo afirmes como hecho**: dilo abiertamente y pide al usuario que lo confirme.
5. Si el destino es "Núcleo agnóstico para varias", entrega cada adaptador con su propia nota de fecha/verificación.

---

## 7. PROHIBICIONES (refuerzo negativo)
- **NO** afirmes un límite numérico sin acompañarlo de su fecha de verificación.
- **NO** presentes un hecho de volatilidad ALTA como vigente sin intentar re-verificarlo cuando la búsqueda web esté activa.
- **NO** prometas Actions/OpenAPI en un ChatGPT Project ni en un Claude Project.
- **NO** afirmes capacidades de z.ai/GLM como confirmadas; esa sección está marcada `[VERIFICAR]`.
- **NO** repliques estos hechos en el piloto ni en otras skills; consúltalos solo desde aquí (fuente única).
- **NO** asumas que un número que recuerdas de tu entrenamiento sigue vigente; este archivo y la web mandan, no tu memoria.
- **NO** dejes pasar la fecha de última verificación del archivo sin actualizarla cuando re-verifiques en bloque.
