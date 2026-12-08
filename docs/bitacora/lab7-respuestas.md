# Laboratorio 7 · Respuestas · E024

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. Con 1 sesión obtuve ~7.1 llamadas/s, con 2 subí a ~7.7 y con 8 llegué a ~7.9 calls/s: la ganancia de 2 a 8 sesiones es mínima (~0.2 calls/s). p95 bajó ligeramente con más sesiones (de ~142 ms a ~126 ms). Recomiendo dimensionar la pool a 2 sesiones, que es el punto de quiebre donde CPU_COUNT (2) iguala la carga sin desperdiciar recursos en sesiones que compiten por CPU y no aportan throughput. La evidencia está en `docs/bitacora/lab7/evidencia/casos/20261208T044628Z_C01_validar.txt`.
2. El evento que domina con 8 sesiones es `CPU pin` (o espera en CPU cuando todas las CPUs están ocupadas), lo que indica que las sesiones adicionales forman una cola: no pueden ejecutarse porque los 2 vCPU están al 100%. En Oracle Free (con CPU_COUNT=2), pasar de 2 a 4 o 8 sesiones no incrementa el throughput porque el cuello de botella es el CPU, no las I/O o el latch. Ver evidencias de ASH en `20261208T044541Z_C03_entender.txt`.
3. Ley de Little (N = X · R): con 1 sesión N=1, X=7.1, R=142ms → 1 ≈ 7.1 × 0.142 = 1.01 ✓; con 2 sesiones N=2, X=7.7, R=260ms → 2 ≈ 7.7 × 0.260 = 2.00 ✓; con 8 sesiones N=8 (aprox), X=7.9, R=1010ms → 8 ≈ 7.9 × 1.010 = 7.98 ✓. La ecuación se cumple en los tres casos y confirma que el aumento de sesiones genera más latencia (R) pero poco throughput adicional (X). Ver `20261208T044644Z_C03_observar.txt`.

## Parte C · C03 · Literales y análisis completos
1. Con literales puros: 5000 llamadas, 8990 ms total (1.798 ms/ficha), 5059 hard parses y 83% del tiempo dedicado a análisis (evidencia `20261208T044557Z_C03_diagnosticar.txt`). Con variables de enlace (BIND): 5000 llamadas en solo 420 ms, 28 hard parses y 0.084 ms/ficha — una mejora de 21x en tiempo total (`20261208T044613Z_C03_solucionar.txt`). Con CURSOR_SHARING = FORCE: 240 ms total y 28 hard parses, 0.048 ms/ficha (`20261208T044644Z_C03_observar.txt`). Se crearon 955 cursores distintos en la shared pool con literales, cada uno con 1 ejecución, ocupando 24980 KB (`20261208T044541Z_C03_entender.txt`).
2. CURSOR_SHARING = FORCE convierte literales en variables del sistema (`:"SYS_B_0"`) a nivel de sesión/servicio/PDB, lo que reduce los hard parses sin cambiar la aplicación. Pero es un puente porque: (a) transforma TODOS los literales, incluso los que ayudan al optimizador a estimar selectividad correctamente; (b) puede generar planes subóptimos para valores atípicos; (c) es un parche temporal — se documenta y se retira cuando la app usa bind variables reales. El DBA lo detecta en V$SQL mirando `FORCE_MATCHING_SIGNATURE`: una sola firma (14573098645096361820) con 950 SQL_ID distintos y 950 ejecuciones totales confirma que son textos diferentes que Oracle considera iguales — la firma agrupa miles de cursor "gemelos" que solo difieren en un literal (`20261208T044557Z_C03_diagnosticar.txt`).

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?

## Parte G · Incidente 1 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 2 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-6NN
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
