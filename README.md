# FORJA — Constructor de agentes de IA

FORJA es un sistema de instrucciones en español para convertir una necesidad difusa en un paquete de configuración de agente: entrevista, núcleo, evaluación, adaptación a plataforma y mantenimiento.

No es una aplicación ni una librería ejecutable. Es una arquitectura de prompts y documentos de referencia diseñada originalmente para Claude Projects. Los adaptadores para otras plataformas deben volver a probarse en el entorno de destino.

## Qué problema resuelve

Un prompt improvisado suele mezclar objetivos, omitir restricciones y asumir capacidades que la plataforma no tiene. FORJA obliga a separar el trabajo en fases verificables:

0. Diagnosticar el tipo de agente y la plataforma.
1. Entrevistar al usuario en 12 dimensiones.
2. Sintetizar un núcleo canónico.
3. Ejecutar una evaluación funcional con casos normal y adversarial.
4. Adaptar el núcleo a la plataforma elegida.
5. Verificar la sintaxis y las dependencias.
6. Entregar el paquete completo.
7. Documentar el ciclo de vida.

## Contenido

| Archivo | Función |
|---|---|
| `forja/instruccion_piloto.md` | Orquesta el pipeline completo. |
| `forja/banco_preguntas.md` | Guía la entrevista de requisitos. |
| `forja/libreria_nucleos.md` | Define los 12 campos y aporta ejemplos completos. |
| `forja/protocolo_evaluacion.md` | Evalúa el comportamiento antes de adaptar o entregar. |
| `forja/hechos_plataforma.md` | Registra capacidades y límites conocidos por plataforma. |
| `forja/plantillas_adaptadores.md` | Explica cómo verter el núcleo en cada contenedor. |
| `docs/ORIGEN_Y_VERSIONES.md` | Explica de qué versión procede cada módulo. |

## Uso en Claude Projects

1. Crea un Project nuevo.
2. Copia el contenido completo de `forja/instruccion_piloto.md` en las instrucciones del Project.
3. Sube como conocimiento los otros cinco archivos de la carpeta `forja/`.
4. Activa la búsqueda web si la plataforma la ofrece; la Fase 4 necesita verificar hechos volátiles.
5. Inicia con una petición como: `Quiero crear un agente para clasificar tickets de soporte`.

## Uso en otras plataformas

Consulta primero `forja/hechos_plataforma.md` y `forja/plantillas_adaptadores.md`. No asumas paridad con Claude: vuelve a ejecutar `forja/protocolo_evaluacion.md` en la plataforma de destino.

## Estado y límites

- Versión del orquestador: **2.1**.
- Idioma principal: español.
- Los hechos de plataforma están fechados y pueden caducar. Verifica los de volatilidad alta antes de usarlos.
- El repositorio documenta un método de construcción y evaluación; no demuestra por sí solo calidad universal ni elimina la necesidad de revisión humana.
- No se incluyen conversaciones privadas, credenciales, archivos de clientes ni materiales de trabajo personales.

## Licencia

Este proyecto se publica bajo la licencia MIT. Consulta `LICENSE`.

## Autor

Pável Montilla — [@robotiaproject](https://github.com/robotiaproject)
