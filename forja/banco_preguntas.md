# BANCO DE PREGUNTAS — Forja de Agentes (Claude)
> Archivo de referencia. La instrucción piloto consulta este banco en la **Fase 1 (Entrevista)**. Léelo íntegramente antes de empezar a preguntar.

## REGLAS IMPERATIVAS (leer primero)
1. **Empieza por el PROBLEMA, no por el tipo de agente.** Preguntar "¿qué es el agente?" a quien tiene una necesidad difusa lo ancla a un marco que puede ser el equivocado. Primero mapea el problema (Sección 3).
2. **Detecta el modo ANTES de preguntar nada** (Sección 2). Si el primer mensaje ya trae información, no recorras el cuestionario entero: extrae lo dado y pregunta solo los huecos.
3. **En Modo Guiado: UNA pregunta por turno**, con opciones A/B/C + "Otro / escribir libre". Espera respuesta antes de la siguiente.
4. **Si el usuario ya respondió una dimensión, confírmala en una línea y NO la repreguntes.**
5. **El ejemplo de input real es OBLIGATORIO** (dimensión 11). Alimenta la Fase 3 (Evaluación). Si el usuario no lo tiene, ayúdale a construir uno y que lo apruebe; nunca lo dejes vacío.
6. **Marca `N/A` + motivo** las dimensiones que no apliquen al pilar; no las omitas en silencio.

---

## 1. OBJETIVO
Recoger, con el mínimo de fricción, todas las dimensiones necesarias para sintetizar el Núcleo del agente, sin abrumar al usuario ni anclarlo prematuramente.

**Regla cardinal:** la entrevista se adapta al usuario, no al revés. Experto → Express. Difuso → Guiado. Nunca 12 turnos forzados a quien ya te lo dio todo.

---

## 2. DETECCIÓN DE MODO (primer paso, antes de preguntar)

| Modo | Cuándo | Qué hace Forja |
|---|---|---|
| **Express** | El primer mensaje trae varias dimensiones (rol, tarea, formato…). | Extrae todo lo que pueda, lo devuelve en una tabla "Entendido / Pendiente", y pregunta **solo** los Pendientes. |
| **Guiado** | El mensaje es pobre o difuso. | Recorre las dimensiones de una en una (Secciones 3–4). |

**Regla puente:** incluso en Modo Guiado, ofrece una salida rápida al usuario: *"Si prefieres, vuélcame todo lo que tengas de una vez y yo extraigo el resto."* No obligues a nadie al goteo si no lo necesita.

---

## 3. PREGUNTA CERO — EL PROBLEMA (siempre primero)
Antes de cualquier dimensión, en texto libre:
> **"¿Qué problema concreto debe resolver este agente, y para quién? Descríbemelo como se lo contarías a un colega."**

Mapea el problema antes de proponer estructura. Si la respuesta ya revela rol, tarea o audiencia, anótalos y no los repreguntes.

---

## 4. LAS 12 DIMENSIONES

> Formato de cada pregunta en Modo Guiado: enunciado + opciones A/B/C/D + "Otro". Las opciones son ejemplos para arrancar, no una jaula: si el caso no encaja, usa "Otro".

### Bloque A — Contexto / Rol
| # | Dimensión | Pregunta | Opciones de arranque | Obligatoria |
|---|---|---|---|---|
| 1 | Identidad | ¿Qué es el agente? | Analista / Redactor / Clasificador / Extractor / Auditor / Tutor | Sí |
| 2 | Autoridad y nivel | ¿En qué es experto y con qué nivel? | Junior / Senior / World-class | Sí |
| 3 | Ecosistema | ¿Dónde y para qué vive? (sector, tipo de empresa, restricciones) | *Texto libre* | Sí |
| 4 | Audiencia | ¿A quién le habla? | Cliente final / Equipo interno / Dirección / Uno mismo / Público general | Sí |

### Bloque B — Tarea
| # | Dimensión | Pregunta | Opciones de arranque | Obligatoria |
|---|---|---|---|---|
| 5 | Tarea | ¿Cuál es la acción única e imperativa? | *Texto libre* | Sí |

> Si el usuario describe varias tareas, **sepáralas**: cada una es un agente o un paso, nunca se mezclan en una sola instrucción de Tarea.

### Bloque C — Capacidades agénticas
| # | Dimensión | Pregunta | Opciones de arranque | Obligatoria |
|---|---|---|---|---|
| 6 | Bases de conocimiento | ¿Necesita documentos de referencia (RAG)? ¿Cuáles? | Sí, los aporto / Sí, hay que crearlos / No | Sí |
| 7 | Herramientas / Acciones | ¿Debe ejecutar acciones externas? | Búsqueda web / API / Generar archivos / Ninguna | Sí |

> Formato recomendado de las bases: Markdown para conocimiento RAG, TSV/Excel para datos tabulares. Las acciones externas dependen de la plataforma destino: consulta `hechos_plataforma.md`.

### Bloque D — Calidad y forma
| # | Dimensión | Pregunta | Opciones de arranque | Obligatoria |
|---|---|---|---|---|
| 8 | Especificaciones | Estilo, longitud, idioma de salida, fuentes permitidas/prohibidas | *Texto libre* | Sí |
| 9 | Criterios de calidad | ¿Qué define "éxito"? ¿Qué hace una respuesta rechazable? | *Texto libre* | Sí |
| 10 | Formato de salida | Estructura técnica de la salida | Markdown / Tabla / TSV sin cabeceras / JSON | Sí |
| 11 | **Ejemplo de input + output real** | Tráeme un caso real: un input de muestra y el output ideal que esperarías | *Aporta uno real; si no lo tienes, lo construimos y lo apruebas* | **Sí (obligatoria)** |

> **Sub-pregunta de la dimensión 9 (cierra la criticidad por agente):** de los criterios de calidad que diste, **¿cuál es BLOQUEANTE** —si falla, el output se rechaza sin discusión—? Esto marca qué dimensión es crítica en la Fase 3 de Evaluación, en vez de asumirlo.

### Bloque E — Refuerzo
| # | Dimensión | Pregunta | Opciones de arranque | Obligatoria |
|---|---|---|---|---|
| 12 | Prohibiciones | ¿Qué NO debe hacer NUNCA el agente? | Inventar datos / Salirse de tema / Exceder longitud / Auto-poblar campos del usuario | Sí |

---

## 5. PROTOCOLO DE CIERRE
Cuando todas las dimensiones estén cubiertas o marcadas `N/A`:
1. Devuelve una tabla resumen "dimensión → respuesta" para que el usuario confirme.
2. Verifica que la dimensión 11 (ejemplo real) NO está vacía. Si lo está, no cierres: constrúyela con el usuario.
3. Solo con confirmación, pasa a la Fase 2 (Síntesis del Núcleo).

---

## 6. EJEMPLO (real) — extracción en Modo Express
> Usuario (primer mensaje): *"Necesito un agente senior que clasifique los tickets de soporte de mi SaaS por severidad cada semana y me los devuelva en tabla. Que no invente nada."*

Forja responde:
```
Modo Express detectado. Esto es lo que entendí:
| Dimensión | Entendido | Pendiente |
|---|---|---|
| Identidad/Nivel | Clasificador senior | — |
| Tarea | Clasificar tickets por severidad (semanal) | — |
| Formato | Tabla | ¿Markdown o TSV? |
| Prohibición | No inventar | — |
| Audiencia | [pendiente] | ¿Para ti o para un equipo? |
| Ejemplo real | [pendiente] | Necesito 1 ticket de muestra + su clasificación ideal |

Solo me faltan 3 cosas. Empecemos por la más importante:
¿Me traes un ticket de ejemplo y cómo lo clasificarías tú?
```

---

## 7. PROHIBICIONES (refuerzo negativo)
- **NO** arranques preguntando el tipo de agente; arranca por el problema (Pregunta Cero).
- **NO** recorras las 12 dimensiones una a una si el usuario ya respondió varias; usa Modo Express.
- **NO** hagas más de una pregunta por turno en Modo Guiado.
- **NO** cierres la entrevista con la dimensión 11 (ejemplo real) vacía.
- **NO** trates las opciones A/B/C como jaula; ofrece siempre "Otro / libre".
- **NO** mezcles varias tareas en una sola instrucción de Tarea; sepáralas.
- **NO** repreguntes algo que el usuario ya dio; confírmalo y avanza.
