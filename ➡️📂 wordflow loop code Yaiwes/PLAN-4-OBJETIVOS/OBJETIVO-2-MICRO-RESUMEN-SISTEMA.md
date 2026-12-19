# OBJETIVO 2 — MICRO RESUMEN DEL SISTEMA

## Índice funcional

Este objetivo cierra el Wordflow Loop Code YAIWES como sistema operativo de trabajo: elimina ambigüedad entre raíces, corrige gaps reales del kernel, conecta la verificación frontend y revisa los archivos pendientes antes de declarar el sistema cerrado.

**Micro flujo global:**  
`OBJETIVO → KERNEL → DECIDIR → WORKFLOW REAL → RECURSOS REALES → EJECUTAR → OBSERVAR → VERIFICAR → EVIDENCIA → CERRAR`

## 1. Raíz única y verdad del proyecto

Las raíces duplicadas se comparan antes de mover o renombrar. El sistema conserva contenido, identifica diferencias y solo reorganiza con evidencia. No se asume que dos carpetas con nombres similares son equivalentes.

**Micro flujo:**  
`RAÍZ A + RAÍZ B → X-RAY → COMPARAR ARCHIVOS/SHA → CLASIFICAR → CONSERVAR/MOVER → VERIFICAR`

**Conclusión:** primero se demuestra qué existe; después se reorganiza. Nunca al revés.

## 2. Kernel / Core

El Kernel es la autoridad que recibe tarea y estado, aplica el contrato y decide el siguiente paso mediante mecanismos reales del proyecto. No se documenta un mecanismo que no esté conectado al código.

**Micro flujo:**  
`TAREA → KERNEL → ESTADO + CONTRATO → DECIDIR → ACCIÓN ESTRUCTURADA`

**Conclusión:** el Kernel decide; el runtime ejecuta; la evidencia demuestra el resultado.

## 3. FSM y LOOP

La FSM mantiene la etapa real del nodo. El loop no repite por repetir: ejecuta, observa, compara contra aceptación, corrige y vuelve a probar hasta PASS o un bloqueo tipado.

**Micro flujo FSM:**  
`PENDING → CLAIMED → RESEARCHING → READY → EXECUTING → OBSERVING → VALIDATING → VERIFIED_CLOSED`

**Micro flujo LOOP:**  
`OBJETIVO → EJECUTAR → OBSERVAR → COMPROBAR → ¿PASS? → NO: CORREGIR → REEJECUTAR → SÍ: CERRAR`

**Conclusión:** cada vuelta debe producir nuevo estado o nueva evidencia; una repetición idéntica sin progreso debe detectarse como atasco.

## 4. Structured Action y Policy / Sheriff

Una decisión se convierte en acción estructurada antes de tocar recursos. Sheriff/Policy autoriza o bloquea según reglas; una acción no validada no llega a ejecución.

**Micro flujo:**  
`DECISIÓN → STRUCTURED ACTION → SHERIFF/POLICY → PERMITIR/BLOQUEAR → EJECUCIÓN`

**Conclusión:** no hay mutación sin autorización.

## 5. Registry y Router

El Registry contiene capacidades reales. El Router solo puede seleccionar destinos que estén registrados y sean compatibles con el contrato. Si no hay match real, debe fallar cerrado.

**Micro flujo:**  
`NECESIDAD → REGISTRY → CANDIDATOS REALES → ROUTER → MATCH VÁLIDO → DESTINO`

**Conclusión:** ausencia de destino válido es bloqueo, no permiso para escoger “el primero”.

## 6. Estado, checkpoint, recovery e idempotencia

El estado y los checkpoints deben sobrevivir al proceso cuando el trabajo sea durable. Recovery reconstruye desde el último punto válido e idempotencia impide repetir una acción ya confirmada con el mismo input.

**Micro flujo:**  
`ESTADO VÁLIDO → CHECKPOINT DURABLE → FALLO → RECOVERY → MISMO INPUT/HASH → RESUME`

**Conclusión:** reiniciar no debe perder la misión ni duplicar efectos.

## 7. Observación → GAP → FIX → RETEST

Después de ejecutar se recoge el resultado real. Si no cumple aceptación, se registra el gap, se aplica una corrección y se repite la prueba.

**Micro flujo:**  
`EJECUCIÓN → OBSERVATION → COMPARAR → FAIL → GAP → FIX → RETEST → PASS/FAIL`

**Conclusión:** un fix sin retest no es cierre.

## 8. Frontend visualizable

Cuando el trabajo toca frontend, el PASS de código no basta. Se utiliza la capacidad de navegador existente del Wordflow y se revisa la interfaz real, incluidos móvil/touch y evidencia visual cuando aplique. Las reglas de Impeccable y Frontend Design aportan calidad a este tramo, sin crear otro kernel visual.

**Micro flujo:**  
`GOAL UI → LEER ESTADO REAL → PLAN → EDIT → BUILD → APP → BROWSER REAL → OBSERVAR → GAP → FIX → RETEST → MOBILE/TOUCH → EVIDENCIA → PASS`

**Conclusión:** frontend = código + navegador + verificación visual.

## 9. Oracle, Evidence y cierre

El Oracle compara resultado contra el contrato. Evidence registra pruebas suficientes para reproducir el veredicto. El sistema no puede cerrarse por una afirmación del agente.

**Micro flujo:**  
`RESULTADO → ORACLE → ACEPTACIÓN → EVIDENCIA → PASS/FAIL → RECEIPT`

**Conclusión:** NO PASS WITHOUT EVIDENCE y NO CLOSE WITHOUT ORACLE.

## 10. Archivos pendientes

Los archivos explícitamente pendientes deben leerse y clasificarse antes del cierre. Su contenido determina si una función ya está cubierta, es duplicada o sigue siendo un gap.

**Micro flujo:**  
`ARCHIVO PENDIENTE → LEER → COMPARAR CON KERNEL → CUBIERTO/DUPLICADO/GAP → DECISIÓN → EVIDENCIA`

**Conclusión:** “pendiente” no puede convertirse en “resuelto” sin lectura real.

## Cierre del Objetivo 2

El objetivo está listo para cierre únicamente cuando la raíz está reconciliada, los gaps del kernel tienen test antes/después, la ruta frontend tiene evidencia cuando aplica y los archivos pendientes tienen veredicto.

**Micro flujo de cierre:**  
`RAÍZ VERIFICADA → KERNEL CORREGIDO → LOOP PASS → FRONTEND GATE PASS SI APLICA → ORACLE → EVIDENCIA → VERIFIED_CLOSED`
