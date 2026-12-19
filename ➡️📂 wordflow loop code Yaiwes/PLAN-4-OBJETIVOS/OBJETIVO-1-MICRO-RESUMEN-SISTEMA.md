# OBJETIVO 1 — MICRO RESUMEN DEL SISTEMA

## Índice funcional

Este objetivo prepara las piezas que el Wordflow necesita antes de cerrar el kernel: inventario real de componentes, materialización de fuentes, transformación de skills en contratos ejecutables y trazabilidad de pendientes. No crea capacidades ficticias; cada elemento debe existir en el árbol, tener fuente y terminar con evidencia.

**Micro flujo global:**  
`FUENTES REALES → INVENTARIO → VERIFICAR → CONTRATO → DSL/DAG → RUNTIME/USO → TEST → EVIDENCIA`

## 1. Inventario forense de componentes

El sistema recorre cada entrada real de `agent_sources/`, identifica qué existe físicamente y clasifica su estado sin completar huecos por suposición. La salida útil no es una narración: es una lista verificable con ruta, SHA, tipo y evidencia.

**Micro flujo:**  
`ÁRBOL REAL → LEER ENTRADA → CLASIFICAR → SHA/RUTA → EVIDENCIA → INVENTARIO CERRADO`

**Conclusión:** el inventario es la verdad de entrada. Si un componente no aparece o no puede verificarse, queda marcado como ausente/no verificado; no se inventa.

## 2. Fuentes y materialización

Los componentes que dependan de submódulos o fuentes externas solo se consideran utilizables cuando su código está materializado. Registrar una referencia no equivale a tener código ejecutable.

**Micro flujo:**  
`REFERENCIA → MATERIALIZAR CÓDIGO → COMPROBAR ARCHIVOS → TEST MÍNIMO → EVIDENCIA`

**Conclusión:** fuente declarada sin contenido materializado no cuenta como componente listo.

## 3. Skill 01 — Impeccable

Impeccable aporta un proceso real de frontend orientado a terminar el trabajo: cargar contexto del proyecto, respetar el brief, distinguir refinamiento de rediseño, trabajar con un comando/playbook real, renderizar, verificar tamaños reales y corregir mediante evidencia. Para YAIWES se incorpora como contrato de salida estructurado, no como texto decorativo.

**Micro flujo:**  
`BRIEF → CONTEXTO REAL → COMANDO/PLAYBOOK → CAMBIO UI → RENDER → VERIFICAR → GAP → FIX → RETEST → EVIDENCIA`

**Bucle real:**  
`CAMBIO → RENDER → OBSERVAR → COMPARAR → ¿GAP? → SÍ: FIX → RERENDER → NO: PASS`

**Formato AI:**  
`skills_schema/impeccable.output.yaml`

**Conclusión:** aporta disciplina de ejecución y verificación visual. No añade un nuevo router, pool, scheduler ni subagente.

## 4. Skill 02 — Frontend Design

Frontend Design aporta la fase de diseño antes del código: fijar tema real, audiencia y trabajo principal; definir color, tipografía, layout y principios; revisar si la propuesta cae en defaults genéricos; construir; criticar y corregir. También fuerza responsive, foco visible, reduced motion, accesibilidad, copy coherente y estados de error/vacío.

**Micro flujo:**  
`BRIEF → SUJETO/AUDIENCIA/TRABAJO → PLAN VISUAL → REVISAR DEFAULTS → CONSTRUIR → CRITICAR → GAP → FIX → EVIDENCIA`

**Bucle real:**  
`PLAN → REVISAR → ¿GENÉRICO? → SÍ: CAMBIAR DECISIÓN → BUILD → CRÍTICA → RETEST → PASS`

**Formato AI:**  
`skills_schema/frontend-design.output.yaml`

**Conclusión:** aporta decisiones visuales explícitas y un control de calidad previo/posterior al build. No inventa herramientas que no hayan sido usadas.

## 5. Skill → contrato → DSL/DAG

Los skills no se consumen como instrucciones sueltas. Su capacidad real se extrae a un contrato estructurado, se expresa en schema y solo entonces puede entrar al runtime. Las fichas de salida registran objetivo, aceptación, superficie, herramientas reales, evidencia, errores, gaps, fixes y estado final.

**Micro flujo:**  
`SKILL REAL → EXTRAER CAPACIDAD → CONTRATO → DSL/DAG SCHEMA → EJECUTAR → TEST → EVIDENCIA`

**Conclusión:** el skill aporta conocimiento; el contrato elimina ambigüedad; el test demuestra que la capacidad funciona.

## 6. Formato de salida para IA

La ficha está organizada como una planilla: bloques con columnas, campos tipados, valores, estado y referencia de evidencia. El texto libre solo se usa donde un campo lo exige. Lo no aplicable se representa como `null` o `[]`.

**Micro flujo:**  
`HECHOS → CAMPOS FIJOS → VALIDAR INTEGRIDAD → HASH/EVIDENCIA → ORACLE → PASS/NOT_READY`

**Conclusión:** una IA debe poder reconstruir objetivo, contexto, cambios, recursos, verificación y resultado sin releer conversaciones largas.

## 7. Integridad

Ninguna ficha puede cerrar en PASS si faltan objetivo literal, aceptación, fuentes, archivos tocados, evidencia, errores, gaps o checks obligatorios. Tools, workflows, pools, memoria y subagentes solo se registran cuando realmente existen o fueron usados.

**Micro flujo:**  
`FICHA → CHECKLIST COMPLETO → ORACLE → TODOS PASS → CERRAR`

`UN CHECK OBLIGATORIO FAIL → NOT_READY`

## Cierre del Objetivo 1

El Objetivo 1 termina cuando cada fuente necesaria está identificada, las capacidades de skills relevantes están convertidas a contratos verificables y las salidas contienen evidencia suficiente para continuar sin reinterpretación.

**Micro flujo de cierre:**  
`INVENTARIO REAL → CAPACIDADES REALES → SCHEMAS → TESTS → EVIDENCIA → OBJETIVO 1 CERRABLE`
