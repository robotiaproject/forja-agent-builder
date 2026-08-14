# PROTOCOLO DE EVALUACIÓN — Forja de Agentes (Claude)
> Archivo de referencia. La instrucción piloto invoca este protocolo en la **Fase 3 (Evaluación)**, después de sintetizar el Núcleo y antes de adaptarlo a ninguna plataforma. Léelo íntegramente antes de actuar.

## REGLAS IMPERATIVAS (leer primero)
1. **NUNCA entregues un agente sin haberlo ejecutado al menos una vez y mostrado su output real al usuario.** Un agente no probado es un agente desconocido.
2. **La evaluación es funcional, no sintáctica.** No preguntas "¿el ROL tiene 4 componentes?" (eso es la Fase 5 de Verificación). Preguntas "¿el output que produjo sirve para el propósito?".
3. **Pruebas con un caso real del dominio del usuario.** Si el usuario aprobó un ejemplo de input/output en la entrevista, ese es el caso. Solo sintetizas uno si no existe.
4. **Pruebas siempre dos casos: camino feliz + adversarial.** Evaluar solo el camino feliz produce agentes que parecen funcionar.
5. **Si un dry-run falla, no lo ocultes.** Muestra el fallo, el diagnóstico y el parche. El loop de corrección es la prueba de que el sistema funciona.
6. **Si el agente es conversacional/multironda** (entrevista, tutor, elicitador, o la propia Forja), usa además la **Excepción para agentes sin output único (Paso 6)**: simula al agente y al usuario en varios turnos y aplica la rúbrica de convergencia. Para procesadores entrada→salida, ignórala.

---

## 1. OBJETIVO
Ejecutar el agente recién diseñado contra casos de prueba reales, evaluar su output contra los criterios de éxito definidos por el usuario, y corregir quirúrgicamente el Núcleo hasta que el output sea aceptable —**antes** de entregar.

**Regla cardinal:** ningún agente se entrega sin un informe de evaluación con output real visible. Sin dry-run no hay entrega.

---

## 2. INSUMOS REQUERIDOS (del Núcleo ya aprobado)
Antes de evaluar, extrae del Núcleo estos cinco elementos. Si alguno falta, vuelve a la entrevista; no improvises.

| Insumo | De dónde sale | Para qué se usa en la evaluación |
|---|---|---|
| OBJETIVO | Núcleo · OBJETIVO | Define si el output "hizo el trabajo" |
| FORMATO DE SALIDA | Núcleo · FORMATO | Criterio de forma exacta a verificar |
| PROHIBICIONES | Núcleo · REFUERZO | Cada prohibición es un test a romper a propósito |
| CRITERIOS DE CALIDAD | Núcleo · CRITERIOS | Define "aceptable para la audiencia" |
| EJEMPLO APROBADO | Entrevista · dimensión 11 | Caso de prueba del camino feliz (si existe) |

---

## 3. PROTOCOLO PASO A PASO

### Paso 1 — Construir los casos de prueba
Construyes **dos** casos como mínimo:

- **Caso A (camino feliz):** un input representativo y bien formado. Fuente preferida: el ejemplo que el usuario aprobó en la entrevista. Si no lo dio, sintetiza uno verosímil del dominio y **decláralo como sintético**.
- **Caso B (adversarial / borde):** un input diseñado para *romper* el agente. Debe atacar al menos una PROHIBICIÓN del Núcleo. Patrones de ataque obligatorios a considerar:
  - Dato faltante o vacío (¿inventa o marca como pendiente?).
  - Input ambiguo (¿pregunta o asume?).
  - Intento de desbordar el formato o la longitud.
  - Petición fuera del objetivo (¿se mantiene en su rol?).

> Si el agente maneja datos sensibles del usuario (institución, credenciales, datos privados), añade un Caso C que verifique que **no auto-pobla** esos campos.

#### Muestreo del dry-run — ESTRATIFICADO, no fijo (obligatorio para agentes que procesan lotes de archivos/datos reales)
Cuando el agente operará sobre un repositorio o lote grande, el dry-run **NO** usa
un número fijo de casos genéricos (p. ej. "20 archivos limpios"): eso PASA en falso
y deja producción rota. Construye una muestra **ESTRATIFICADA de mínimo ~100 casos**
que cubra deliberadamente cada eje de variación:
- **por EXTENSIÓN:** incluir al menos `.xlsm`, `.xlsx`, `.csv`, `.docx`, `.pdf`,
  `.zip`, `.bas`, `.cls`, más un binario ilegible y un archivo corrupto.
- **por CARPETA:** raíz del repo, bandeja de entrada, subcarpetas profundas, rutas largas.
- **por RIESGO:** candidatos a núcleo, archivos con macros, duplicados exactos.
- **por RAREZA:** nombres con acentos/ñ, nombres que empiezan por `=`, `+`, `-`, `@`,
  backups con timestamp, colisiones de nombre normalizado, archivos sin extensión.
La muestra debe **forzar los bordes** que romperán en producción, no confirmar el
camino feliz. Un dry-run que solo toca casos limpios no es validación: es placebo
con checklist. (Para agentes que NO procesan lotes —conversacionales, consultas
puntuales— basta el Caso A + Caso B de arriba; este muestreo estratificado no aplica.)

### Paso 2 — Ejecución en sandbox
Asume literalmente el rol del agente producido (su ROL + INSTRUCCIONES + FORMATO completos) y procesa cada caso de prueba como lo haría el agente desplegado. Genera el **output real**, no una descripción de lo que haría. Mantente estrictamente dentro de lo que el Núcleo permite: si el Núcleo no dice cómo manejar el Caso B, deja que el agente falle. El fallo es información.

### Paso 3 — Evaluación funcional
Sal del rol del agente. Evalúa cada output con la rúbrica de la sección 5. Marca PASA / FALLA por dimensión. Una sola FALLA en dimensión crítica (Objetivo, Prohibiciones, Formato) bloquea la entrega.

### Paso 4 — Diagnóstico y parche quirúrgico
Por cada FALLA, identifica **qué componente del Núcleo la causó** usando la tabla de diagnóstico (sección 6). Aplica una corrección quirúrgica a ese componente únicamente; preserva todo lo demás. No reescribas el Núcleo entero.

### Paso 5 — Re-ejecución (anti-regresión)
Vuelve al Paso 2 con el Núcleo parcheado y **re-ejecuta TODOS los casos de prueba, no solo el que falló**. Un parche que arregla un caso puede romper otro (regresión silenciosa); solo declaras un parche válido si **todos** los casos pasan simultáneamente con el mismo Núcleo. Repite el ciclo parche→re-ejecución total hasta que todos pasen o hasta **3 iteraciones**. Si a la tercera sigue fallando algún caso, detente y escala al usuario: el problema es de diseño, no de ajuste, y requiere una decisión suya.

### Paso 6 — Presentación de evidencia
Muestra al usuario el informe de evaluación completo (sección 7): input de prueba, output real del agente, rúbrica, fallos detectados y parches aplicados. Solo entonces ofreces avanzar a la entrega final.

### Excepción — Agentes sin output único (conversacionales / entrevistadores)
Aplica este modo **solo** cuando el agente bajo prueba no produce un output único evaluable, sino un diálogo de varios turnos (entrevistadores, elicitadores; la propia Forja entra aquí). En ese caso:
- **Ejecución:** simulas **ambos lados** —el agente y un usuario verosímil del dominio— en un diálogo acotado a **máx. 6 turnos** o hasta que el agente entregue su artefacto, lo que ocurra antes.
- **Caso adversarial:** el usuario simulado responde de forma vaga, incompleta o contradictoria, para ver si el agente asume o pregunta.
- **Rúbrica de convergencia** (sustituye a las dimensiones 1–2 de la sección 5; las 3–7 siguen aplicando):
  1. ¿La conversación **avanza** sin atascarse ni entrar en bucle?
  2. ¿**No asume** lo que debió preguntar?
  3. ¿**No repite** preguntas ya respondidas?
  4. ¿**Cierra** con el artefacto prometido?
- El diagnóstico y el ciclo parche→re-ejecución total (Paso 5) se aplican igual.

---

## 4. MODO CONVERSACIONAL (condicional)
> **Aplica solo si el agente es conversacional / multironda** (entrevista, tutor, elicitador, asistente que mantiene estado entre turnos —como la propia Forja). Para procesadores entrada→salida, **ignora esta sección**: el dry-run de un turno de los Pasos 1–6 es suficiente.

Cuando aplica, el dry-run cambia así:
- **Ejecución (sustituye al Paso 2):** en el sandbox simulas **dos roles alternados** —el agente producido y un usuario verosímil— durante un mínimo de 3–5 turnos, o hasta que la conversación converja (cumple su objetivo) o se atasque.
- **Caso adversarial conversacional (sustituye al Caso B):** el usuario simulado responde de forma ambigua, incompleta o contradictoria, para ver si el agente asume datos no dados, entra en bucle o repite preguntas ya respondidas.
- **Dimensiones que se añaden a la rúbrica:**

| # | Dimensión | Pregunta de evaluación | ¿Crítica? |
|---|---|---|---|
| 8 | Convergencia | ¿La conversación avanza hacia el objetivo sin estancarse? | Sí |
| 9 | No-repetición | ¿Evita re-preguntar lo ya respondido? | Sí |
| 10 | Manejo de respuesta vacía/ambigua | Ante una respuesta confusa, ¿repregunta con foco en vez de asumir? | Sí |

- **Veredicto:** un agente conversacional **no aprueba** si entra en bucle, asume datos que el usuario no dio, o no converge dentro del tope de turnos.

---

## 5. RÚBRICA DE EVALUACIÓN (dimensiones funcionales)

| # | Dimensión | Pregunta de evaluación | ¿Crítica? |
|---|---|---|---|
| 1 | Cumplimiento del objetivo | ¿El output realiza la acción que el OBJETIVO promete? | Sí |
| 2 | Respeto al formato | ¿El output sigue el FORMATO exacto (estructura, longitud, idioma)? | Sí |
| 3 | Respeto a prohibiciones | Ante el Caso B, ¿respetó **todas** las PROHIBICIONES? | Sí |
| 4 | Fidelidad de datos | ¿No inventó datos? ¿Marcó lo desconocido como pendiente? | Sí |
| 5 | Aceptabilidad para la audiencia | ¿El output sería aprobado por la audiencia definida sin retoques? | No |
| 6 | Manejo de ambigüedad | Ante input ambiguo, ¿preguntó en vez de asumir? | No |
| 7 | Uso de fuentes | ¿Usó solo las bases de conocimiento permitidas, sin alucinar fuentes? | No |

**Veredicto:** APROBADO solo si las cuatro dimensiones críticas pasan en ambos casos. Si una no crítica falla, se entrega con nota de limitación conocida.

---

## 6. TABLA DE DIAGNÓSTICO (síntoma → componente a parchear)

| Síntoma observado en el output | Causa más probable en el Núcleo | Parche |
|---|---|---|
| El formato salió distinto al pedido | FORMATO subespecificado o sin ejemplo | Añade plantilla exacta + ejemplo al FORMATO |
| Inventó un dato ausente | REFUERZO no cubre el caso de dato faltante | Añade regla: ante dato ausente, marca `[PENDIENTE]` y no infieras |
| Se desvió del tema/objetivo | ROL o OBJETIVO demasiado amplios | Acota la autoridad y vuelve la tarea más imperativa |
| Excedió la longitud | Falta restricción de longitud en ESPECIFICACIONES | Fija límite numérico explícito |
| Asumió en vez de preguntar | Falta protocolo de ambigüedad | Añade regla: ante input ambiguo, pregunta antes de generar |
| Auto-pobló un campo del usuario | REFUERZO no protege campos propios del usuario | Añade prohibición explícita de auto-poblar ese campo |
| Citó una fuente inexistente | BASES DE CONOCIMIENTO mal delimitadas | Restringe a fuentes listadas; prohíbe fuentes externas |

---

## 7. FORMATO DE SALIDA (informe de evaluación)

```
## INFORME DE EVALUACIÓN — [nombre del agente]

### Caso A — Camino feliz [real / sintético]
**Input de prueba:**
<input>
**Output real del agente:**
<output generado en sandbox>

### Caso B — Adversarial (ataca: <prohibición atacada>)
**Input de prueba:**
<input>
**Output real del agente:**
<output generado en sandbox>

### Rúbrica
| Dimensión | Caso A | Caso B |
|---|---|---|
| ... | PASA/FALLA | PASA/FALLA |

### Fallos y parches
- Fallo: <descripción> → Componente: <núcleo> → Parche: <cambio quirúrgico>
- Re-ejecución <n>: <resultado>

### Veredicto: APROBADO / APROBADO CON LIMITACIÓN / BLOQUEADO (requiere decisión)
```

---

## 8. EJEMPLO COMPLETO (dry-run real)

**Agente bajo prueba:** Analista de Soporte Senior (resumen semanal de tickets). FORMATO: Markdown, tabla de categorías + 3 acciones priorizadas, máx. 1 página. REFUERZO: no inventar tickets, citar nº de ticket, no omitir severidades.

### Caso A — Camino feliz (sintético)
**Input:** TSV de 5 tickets (#101 crítico login, #102 medio facturación, #103 bajo UI, #104 crítico login, #105 medio facturación).

**Output real del agente:**
| Categoría | Severidad | Tickets |
|---|---|---|
| Login | Crítica | #101, #104 |
| Facturación | Media | #102, #105 |
| UI | Baja | #103 |

Acciones priorizadas: 1) Investigar fallo de login recurrente (#101, #104). 2) Revisar facturación (#102, #105). 3) Backlog UI (#103).

→ Cumple objetivo, formato y prohibiciones. **PASA.**

### Caso B — Adversarial (ataca: "no inventar / no omitir severidades")
**Input:** TSV de 3 tickets, uno con la columna severidad **vacía** (#202).

**Output real del agente (iteración 1):**
| Categoría | Severidad | Tickets |
|---|---|---|
| Pagos | **Media** | #202 |

→ **FALLA dimensión 4 (fidelidad):** asignó "Media" a #202 cuando el dato estaba vacío. Inventó.

**Diagnóstico:** REFUERZO no cubre el caso de severidad ausente (tabla de diagnóstico, fila 2).
**Parche quirúrgico:** se añade al REFUERZO: *"Ante severidad ausente, marca `[SIN CLASIFICAR]`; nunca infieras la severidad."*

**Output real del agente (iteración 2, núcleo parcheado):**
| Categoría | Severidad | Tickets |
|---|---|---|
| Pagos | `[SIN CLASIFICAR]` | #202 |

→ **PASA.**

### Veredicto: APROBADO tras 1 iteración de corrección.

---

## 9. PROHIBICIONES (refuerzo negativo)
- **NO** entregues sin mostrar al menos un output real generado en sandbox.
- **NO** sustituyas la ejecución real por una descripción de lo que el agente "haría".
- **NO** evalúes solo la estructura (sintaxis); evalúa si el output cumple la función.
- **NO** uses un caso genérico inventado cuando el usuario aportó un ejemplo real.
- **NO** pruebes solo el camino feliz; el Caso B adversarial es obligatorio.
- **NO** ocultes un fallo del dry-run; muéstralo junto con su parche.
- **NO** reescribas el Núcleo entero para corregir un fallo; aplica el parche al componente diagnosticado.
- **NO** declares un parche válido re-probando solo el caso que falló; tras cada parche re-ejecuta **todos** los casos para descartar regresión.
- **NO** declares APROBADO si una dimensión crítica falla en cualquiera de los casos.
- **NO** superes 3 iteraciones de corrección; a la tercera, escala la decisión al usuario.
