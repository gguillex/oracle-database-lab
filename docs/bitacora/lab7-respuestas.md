# Laboratorio 7 · Respuestas · E024

Las evidencias están en `docs/bitacora/lab7/evidencia/`. En cada respuesta indico los archivos de evidencia utilizados.

## Partes B-C · C01 · C03 · C04

1.  ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8
    sesiones? ¿Qué número de sesiones recomiendas y por qué?

    Con una sesión conseguí 7,4 llamadas por segundo y un p95 de 135,8
    ms. Con dos sesiones subí a 11,6 llamadas/s y 178 ms de p95. Con
    ocho llegué a 12 llamadas/s, pero el p95 se disparó hasta 1074,9 ms
    (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T162407Z_C01_entender.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T162449Z_C01_validar.txt`).
    Por tanto, pasar de dos a ocho sesiones apenas aporta rendimiento y
    empeora mucho la latencia. Recomendaría dos sesiones, que coincide
    con el `CPU_COUNT = 2` de la instancia.

2.  ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

    Con ocho sesiones el evento dominante fue `resmgr:cpu quantum`, con
    241 muestras, el 74,6 % del total (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T162407Z_C01_diagnosticar.txt`).
    Esto significa que las sesiones estaban esperando su turno de CPU,
    no trabajando continuamente. Oracle Resource Manager limita el uso
    de CPU en este entorno y, con ocho sesiones compitiendo por dos CPU,
    se forma una cola. Solo el 25,4 % de las muestras aparecía como
    `ON CPU`.

3.  Comprueba la ley de Little (N = X · R) con tus tres medidas.

    La ley de Little se cumple prácticamente en las tres pruebas. Con
    una sesión: 7,4 × 0,1330 = 0,98, aproximadamente 1. Con dos: 11,6 ×
    0,1706 = 1,98, aproximadamente 2. Con ocho: 12 × 0,6566 = 7,88,
    aproximadamente 7,9 (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T162450Z_C01_observar.txt`).
    Para el cálculo se utiliza el tiempo medio en segundos, no el p95.
    Se ve que el rendimiento deja de crecer, pero el tiempo de respuesta
    aumenta al añadir sesiones.

4.  Análisis completos y tiempo con literales, con variables de enlace y
    con CURSOR_SHARING = FORCE (tus cifras).

    Con literales tardó 8990 ms y generó 5059 hard parses. Con variables
    de enlace tardó 420 ms y bajó a 28 hard parses. Con
    `CURSOR_SHARING = FORCE` tardó 240 ms y también tuvo 28 hard parses
    (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T044557Z_C03_diagnosticar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T044613Z_C03_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T044644Z_C03_observar.txt`).
    La diferencia se debe a que con literales se generan muchas
    sentencias distintas, mientras que con binds se puede reutilizar el
    mismo cursor cambiando el valor del parámetro. El número de cursores
    pasó de 1461 con literales a 1 con variables de enlace
    (`docs/bitacora/lab7/evidencia/casos/20261208T044628Z_C03_validar.txt`).

5.  ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en
    V\$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

    `CURSOR_SHARING = FORCE` es un puente porque sustituye
    automáticamente los literales, pero no corrige el código de la
    aplicación. En la evidencia aparece la firma `14573098645096361820`,
    asociada a 950 SQL_ID, y en
    `docs/bitacora/lab7/evidencia/casos/20261208T044644Z_C03_observar.txt`
    aparece la consulta con `:"SYS_B_0"`. Esto permite ver que Oracle
    está sustituyendo los literales. La solución definitiva es que la
    aplicación utilice variables de enlace desde el principio.

6.  Bloques de TEMP, tipo de pasada y tiempo del informe antes y
    después. ¿Qué hacía el disparador de logon?

    En el modo LEGADO se procesó un millón de filas en 4610 ms,
    escribiendo y leyendo 5456 bloques de TEMP. La operación terminó con
    una pasada `1 PASS`. Al pasar a AUTO_COMPLETO, el mismo millón de
    filas tardó 1540 ms y no utilizó TEMP. Con AUTO_TOP100, al solicitar
    solo 100 filas, tardó 240 ms y tampoco utilizó TEMP (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T050309Z_C04_observar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T050245Z_C04_validar.txt`).
    El problema inicial era el disparador `T6.C04_LEGADO`, que
    establecía `workarea_size_policy = MANUAL` y
    `sort_area_size = 1048576`. Se eliminó con `DROP TRIGGER`.

En AUTO_COMPLETO y AUTO_TOP100 la pasada fue `OPTIMAL`,
    sin escrituras ni lecturas de TEMP. En la evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T050309Z_C04_observar.txt`,
    el informe completo utilizó 63,7 MB y el TOP 100 0 MB.

7.  ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

    El informe completo necesita ordenar un millón de filas, por lo que
    requiere bastante memoria. En la prueba utilizó 63,7 MB con la
    política automática. En cambio, el TOP 100 solo necesita conservar
    los mejores candidatos y utilizó 0 MB de área óptima (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T050309Z_C04_observar.txt`).
    Por eso tardó 240 ms frente a los 1540 ms del informe completo. No
    hay que confundir esta mejora con la eliminación del disparador: son
    dos cambios diferentes.

## Partes D-E · C07 · C08 · C12 · C13 · C14

8.  Copia el predicado que delata el problema en el plan real y explica
    de dónde sale.

    El predicado que muestra el problema es
    `filter(TO_NUMBER("CODIGO_POSTAL")=:B1)` (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T050605Z_C07_diagnosticar.txt`).
    El bind aparece como `NUMBER`, mientras que `CODIGO_POSTAL` es
    `VARCHAR2`. Oracle convierte la columna de texto a número para hacer
    la comparación y eso impide aprovechar correctamente el índice
    normal. Por eso aparece un `TABLE ACCESS FULL` sobre PEDIDO.

9.  Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

    La versión V1 necesitaba 5227 lecturas por ejecución y tenía un p95
    de 155,8 ms. La V2 bajó a 96 lecturas y 1,4 ms de p95 (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T050605Z_C07_diagnosticar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T050529Z_C07_entender.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T050703Z_C07_validar.txt`).
    La diferencia está en que V2 recibe el código postal como texto,
    igual que la columna. `EXPLAIN PLAN` no ejecuta la consulta con el
    bind real de la aplicación, por lo que puede mostrar un plan
    distinto del que se utiliza realmente. Para comprobar la ejecución
    real hay que consultar el cursor ejecutado. 

    `EXPLAIN PLAN` no ejecuta la consulta con el bind real ni conoce su
    tipo; en esta prueba lo trató como texto y predijo el acceso por
    índice. En la ejecución real, el bind era `NUMBER`, por lo que
    Oracle aplicó `TO_NUMBER` sobre `CODIGO_POSTAL` (`VARCHAR2`) y
    terminó haciendo `TABLE ACCESS FULL`. Evidencia:
    `docs/bitacora/lab7/evidencia/casos/20261208T050529Z_C07_entender.txt`
    y `...050605Z_C07_diagnosticar.txt`.

10.  Estimación y filas reales antes y después del grupo de columnas. ¿En
    qué línea del plan se separan por primera vez?

    Antes de crear las estadísticas extendidas, la línea 3 estimaba 3
    filas y realmente devolvía 56. Después pasó a estimar 50, mucho más
    cerca del resultado real. La primera diferencia importante aparece
    en la línea 3, correspondiente al acceso a CLIENTE con el filtro de
    COMUNIDAD (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T052401Z_C08_diagnosticar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T052423Z_C08_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T052443Z_C08_validar.txt`).
    El plan siguió teniendo el mismo hash, `2405883318`, y los buffers
    se mantuvieron en 850. Por tanto, mejoró la estimación, pero no se
    demostró una mejora de rendimiento.

11.  ¿Por qué el optimizador multiplicaba mal las dos selectividades?

    El optimizador calculaba mal porque trataba CIUDAD y COMUNIDAD como
    columnas independientes, aunque están relacionadas. Una ciudad
    pertenece a una comunidad, así que las dos condiciones no son
    independientes. Había 2000 ciudades distintas y 18 comunidades, y la
    estimación independiente era de 2,9 filas frente a las 56 reales
    (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T052340Z_C08_entender.txt`).
    Las estadísticas extendidas permiten representar esa relación y la
    estimación pasó de 3 a 50 filas.

12.  Filas según las estadísticas y reales; método de unión y lecturas
    antes y después.

    Las estadísticas indicaban que CARRITO tenía 100 filas, pero
    realmente había 200100 después de las inserciones. Antes se
    utilizaba `NESTED LOOPS`, con el plan `3942147839` y 212402 buffers.
    Después de recoger estadísticas se utilizó `HASH JOIN`, con el plan
    `582079594` y 5907 buffers (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T052828Z_C12_entender.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T052852Z_C12_diagnosticar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T052916Z_C12_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T052939Z_C12_validar.txt`).
    El optimizador pudo elegir otro método de unión porque ahora conocía
    el tamaño real de la tabla.

13.  ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién
    debe recoger y cuándo?

    La recopilación automática de estadísticas estaba habilitada, pero
    se ejecutaba durante la ventana de mantenimiento. En la evidencia
    aparece `TUESDAY_WINDOW`, programada a las 22:00 durante cuatro
    horas, mientras que la carga había terminado aproximadamente a las
    05:28
    (`docs/bitacora/lab7/evidencia/casos/20261208T053002Z_C12_observar.txt`).
    Por eso no habría actualizado las estadísticas inmediatamente
    después de la carga. Lo recomendable es que el propio proceso de
    carga recoja las estadísticas al terminar. En esta práctica se hizo
    manualmente, pero no se modificó ningún job.

14.  Describe el ciclo que seguiste (pendientes, probar, publicar,
    restaurar, bloquear) con la vista que comprueba cada paso.

    Primero se desactivó la publicación automática de las estadísticas y
    se recogieron estadísticas pendientes. Después se activó
    `optimizer_use_pending_statistics = TRUE` en la sesión de prueba y
    se comprobó el resultado en `PLAN_TABLE`, donde aparecieron 185277
    filas estimadas. A continuación se publicaron las estadísticas y se
    comprobó el estado en `DBA_TAB_STATISTICS`. Finalmente se
    restauraron las estadísticas anteriores y se bloquearon,
    comprobándolo mediante `DBA_TAB_STATS_HISTORY`,
    `DBA_TAB_COL_STATISTICS` y `STATTYPE_LOCKED` (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T053436Z_C13_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T053525Z_C13_observar.txt`).

Para comprobar las estadísticas pendientes se consultó
    `DBA_TAB_PENDING_STATS`, comparándola con `DBA_TAB_STATISTICS`. Esa
    vista permite ver las estadísticas aún no publicadas antes de
    probarlas en la sesión. Evidencia:
    `docs/bitacora/lab7/evidencia/casos/20261208T053436Z_C13_solucionar.txt`.

15.  ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo
    se recoge si de verdad hace falta?

    Al intentar recoger estadísticas estando bloqueadas apareció
    `ORA-20005: object statistics are locked (stattype = ALL)`
    (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T053525Z_C13_observar.txt`).
    Esto significa que Oracle no permite modificar esas estadísticas
    mientras estén bloqueadas. En la práctica se utilizó
    `UNLOCK_TABLE_STATS` para desbloquearlas. También existe la opción
    de utilizar `force => TRUE`, pero esa alternativa no fue la que se
    ejecutó.

16.  Lecturas por apertura del panel antes y después. ¿Cómo probaste el
    índice sin que lo viera nadie más?

    Antes del índice, el panel necesitaba 5266 lecturas y tardaba 36,8
    ms por apertura. Después pasó a 118 lecturas y 0,82 ms (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T055402Z_C14_provocar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T055422Z_C14_entender.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T055510Z_C14_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T055530Z_C14_validar.txt`).
    El índice se creó primero como invisible para poder probarlo sin que
    el optimizador de las demás sesiones lo utilizara. Después se activó
    `optimizer_use_invisible_indexes = TRUE` en la sesión de prueba. Al
    comprobar que funcionaba, se devolvió el parámetro a FALSE y se hizo
    visible el índice.

17.  Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

    Sin índice se generaron 9008 KB de redo. Con el índice invisible
    fueron 10403 KB y con el visible también 10403 KB (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T055557Z_C14_observar.txt`).
    Esto demuestra que un índice invisible sigue manteniéndose cuando se
    modifican los datos. La invisibilidad solo afecta a si el
    optimizador puede elegirlo, no a si Oracle actualiza su contenido.
    El incremento fue de unos 1395 KB, aproximadamente un 15 %.

## Partes F-G · C17 · C18

18.  SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

    El SLI utilizado fue el p95 del tiempo de respuesta de la búsqueda y
    el SLO establecía que debía ser inferior a 20 ms. Antes del arreglo
    el p95 era de 61,4 ms, por lo que no se cumplía el objetivo. Después
    bajó a 0,23 ms (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T160950Z_C17_entender.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T161216Z_C17_validar.txt`).
    Para analizarlo se utilizaron los snapshots AWR 63→64 para V1 y
    65→66 para V2. En la comparación de la línea base se pasó de 67,71 a
    0,15 ms por ejecución y de 5102 a 92 lecturas. 

  Para
    el intervalo AWR de V2 se usaron los snapshots 65→66. Añade estas
    dos evidencias a la cita:
    `docs/bitacora/lab7/evidencia/herramientas/20261208T184813Z_t6-awr.txt`
    y
    `docs/bitacora/lab7/evidencia/herramientas/20261208T184844Z_t6-awr.txt`.

19.  ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el
    ÚNICO cambio?

    ASH permitió observar dónde pasaban el tiempo las sesiones activas,
    AWR permitió comparar la actividad entre snapshots y ADDM señaló los
    principales problemas del intervalo. En el análisis aparecieron
    esperas por `resmgr:cpu quantum`, actividad de CPU y consumo
    importante de SQL y PL/SQL (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T160952Z_C17_diagnosticar.txt`).
    Estas herramientas permitieron localizar la sentencia problemática,
    pero para encontrar la causa concreta hubo que revisar el plan. El
    predicado mostraba `TO_NUMBER("CODIGO_POSTAL")=:B1`. El único cambio
    aplicado fue utilizar BUSCAR_CP_V2, que recibe `P_CP VARCHAR2`, en
    lugar de BUSCAR_CP_V1, que recibía `P_CP NUMBER`. 

  ASH
    registró 257 muestras `ON CPU` para el SQL problemático (y 19 en
    `resmgr`); AWR registró 3455 ejecuciones, 233,9 s y 5102 gets para
    ese SQL. ADDM atribuyó el 100 % del hallazgo Top SQL a esa carga y
    recomendó SQL Tuning Advisor. Estas herramientas localizan y
    cuantifican el problema, pero el motivo concreto se identificó en el
    plan: `TO_NUMBER("CODIGO_POSTAL")=:B1`. El único cambio fue pasar de
    `BUSCAR_CP_V1(P_CP NUMBER)` a `BUSCAR_CP_V2(P_CP VARCHAR2)`.
    Evidencia:
    `docs/bitacora/lab7/evidencia/casos/20261208T160952Z_C17_diagnosticar.txt`.

20.  PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea
    base.

    El lunes se utilizaba el plan `1767728868`, con un
    `INDEX RANGE SCAN`, 200 lecturas y 3,5 ms por ejecución. El martes
    se utilizó el plan `2571571058`, con acceso completo, 5227 lecturas
    y 15,2 ms. Con SQL Plan Management se recuperó el plan del lunes y
    se consiguieron 180 lecturas y 3,6 ms (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T161551Z_C18_provocar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T161552Z_C18_entender.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T161559Z_C18_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T161559Z_C18_validar.txt`).
    La línea base se cargó desde AWR utilizando los snapshots 67 y 68.

21.  ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda
    pendiente para que no vuelva a pasar?

    El plan nuevo de acceso completo fue capturado automáticamente, pero
    quedó sin aceptar como línea base. El informe de evolución indicó
    que no cumplía el criterio de beneficio porque su rendimiento era
    0,13191 veces peor que el de la línea base
    (`docs/bitacora/lab7/evidencia/casos/20261208T161600Z_C18_observar.txt`).
    Quedaba pendiente corregir la preferencia `METHOD_OPT`, que
    utilizaba `SIZE 1`. Ese problema se abordó posteriormente en
    INC-608.

## Incidente 1 · INC-608

-   **Síntoma (con números):** El informe por estado estimaba 250000
    filas para el estado P, cuando realmente había 20000. Además, no
    existía histograma para ESTADO y la preferencia `METHOD_OPT` estaba
    configurada como `FOR ALL COLUMNS SIZE 1` (evidencias
    `docs/bitacora/lab7/evidencia/incidentes/20261208T161819Z_INC-608_verificar.txt`
    y
    `docs/bitacora/lab7/evidencia/herramientas/20261208T161828Z_t6-estad.txt`).

-   **Playbook y pasos seguidos (herramientas y vistas):** 

  Playbook PB-3 y runbook RB-2. Se
    ejecutaron `bash scripts/t6/incidente.sh INC-608 romper`, `pistas` y
    `verificar`; después `bash scripts/t6/t6.sh estad PEDIDO` para
    revisar la preferencia `METHOD_OPT`, el histograma de `ESTADO` y sus
    estadísticas. Se comparó la estimación de filas con las reales antes
    de aplicar el cambio. Evidencias:
    `docs/bitacora/lab7/evidencia/herramientas/20261208T161828Z_t6-estad.txt`
    y los archivos `INC-608_*`.

-   **Causa raíz:** La causa era que esa preferencia impedía mantener el
    histograma necesario.

-   **Arreglo aplicado (órdenes exactas) y por qué ese:** 

  Se mantuvo el histograma de `ESTADO`
    sin imponer histogramas a todas las columnas. Órdenes ejecutadas:

    ``` sql
    EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','METHOD_OPT','FOR ALL COLUMNS SIZE 1 FOR COLUMNS ESTADO SIZE 254');
    EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','PUBLISH','FALSE');
    EXEC DBMS_STATS.GATHER_TABLE_STATS('T6','PEDIDO');
    ALTER SESSION SET optimizer_use_pending_statistics = TRUE;
    EXPLAIN PLAN FOR SELECT COUNT(*), SUM(importe), MAX(fecha_pedido) FROM t6.pedido WHERE estado = 'P';
    ALTER SESSION SET optimizer_use_pending_statistics = FALSE;
    EXEC DBMS_STATS.PUBLISH_PENDING_STATS('T6','PEDIDO');
    EXEC DBMS_STATS.SET_TABLE_PREFS('T6','PEDIDO','PUBLISH','TRUE');
    ```

    Se eligió porque el problema era la pérdida del histograma de
    `ESTADO`; el cambio conserva la configuración general `SIZE 1` y
    añade un histograma solo para esa columna. Evidencia:
    `docs/bitacora/lab7/evidencia/incidentes/20261208T161919Z_INC-608_arreglo.txt`.

-   **Verificación (archivo de evidencia con todo OK):** El plan volvió
    a `1767728868` y la estimación pasó a 20000 filas. El verificador
    terminó con cuatro comprobaciones correctas
    (`docs/bitacora/lab7/evidencia/incidentes/20261208T161923Z_INC-608_verificar.txt`).

-   **Prevención (qué evitaría que se repita):** Como prevención, hay
    que mantener la preferencia adecuada y comprobar las estadísticas
    después del mantenimiento.

## Incidente 2 · INC-611

-   **Síntoma (con números):** La consulta estimaba 3 filas y devolvía
    60 para la combinación de ciudad y comunidad (evidencia
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162008Z_INC-611_verificar.txt`).
    No existían estadísticas extendidas para esas columnas.

-   **Playbook y pasos seguidos (herramientas y vistas):** 

  Playbook PB-2 y runbook RB-2. Se
    ejecutaron `bash scripts/t6/incidente.sh INC-611 romper`, `pistas` y
    `verificar`, y `bash scripts/t6/t6.sh estad CLIENTE`. Se revisó que
    no existía una extensión para `(CIUDAD, COMUNIDAD)` y se compararon
    E-Rows con A-Rows del plan real antes y después. Evidencias:
    `docs/bitacora/lab7/evidencia/herramientas/20261208T162020Z_t6-estad.txt`,
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162046Z_INC-611_diagnostico-y-arreglo.txt`.

-   **Causa raíz:** La causa era que el optimizador las trataba como
    independientes pese a que estaban relacionadas.

-   **Arreglo aplicado (órdenes exactas) y por qué ese:** 

    ``` sql
    SELECT DBMS_STATS.CREATE_EXTENDED_STATS('T6','CLIENTE','(CIUDAD,COMUNIDAD)') AS extension FROM dual;
    EXEC DBMS_STATS.GATHER_TABLE_STATS('T6','CLIENTE');
    SELECT /*+ GATHER_PLAN_STATISTICS inc611_despues */ COUNT(*), SUM(p.importe) FROM t6.cliente c JOIN t6.pedido p ON p.id_cliente = c.id_cliente WHERE c.ciudad = 'Ciudad1372' AND c.comunidad = 'COM13';
    SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST -BYTES -NOTE'));
    ```

    Se eligió un grupo de columnas porque `CIUDAD` y `COMUNIDAD` están
    correlacionadas; tratarlas como independientes provocaba la
    estimación errónea. La estimación pasó de 3 a 50 filas. El plan
    siguió siendo `2763311425`, con `NESTED LOOPS` y 830 buffers: no
    afirmes que cambió el método de unión. Evidencia:
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162046Z_INC-611_diagnostico-y-arreglo.txt`.

-   **Verificación (archivo de evidencia con todo OK):** La estimación
    pasó a 50 filas y el verificador terminó con tres comprobaciones
    correctas
    (`docs/bitacora/lab7/evidencia/incidentes/20261208T162047Z_INC-611_verificar.txt`).
    El plan no cambió: se mantuvo el hash `2763311425`, con NESTED LOOPS
    y 830 buffers antes y después.

-   **Prevención (qué evitaría que se repita):** 

Mantener estadísticas extendidas para las
    columnas correlacionadas y volver a recoger estadísticas de
    `CLIENTE` después de cargas o cambios relevantes. Revisar
    periódicamente E-Rows frente a A-Rows para detectar desviaciones
    como la de 3 filas estimadas frente a 60 reales.

## Incidente 3 · INC-612

-   **Síntoma (con números):** La búsqueda de contraseña necesitaba 1426
    lecturas y no existía un índice basado en la expresión utilizada
    (evidencia
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162139Z_INC-612_verificar.txt`).

-   **Playbook y pasos seguidos (herramientas y vistas):** 

  Playbook PB-5 y runbook RB-3. Se
    ejecutaron `bash scripts/t6/incidente.sh INC-612 romper`, `pistas` y
    `verificar`, además de `bash scripts/t6/t6.sh indices CLIENTE`. Se
    inspeccionaron los índices existentes y el plan real, que mostraba
    `TABLE ACCESS FULL` y `filter(UPPER("EMAIL")=...)`. Evidencias:
    `docs/bitacora/lab7/evidencia/herramientas/20261208T162148Z_t6-indices.txt`
    y
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162210Z_INC-612_diagnostico-y-arreglo.txt`.

-   **Causa raíz:** El plan mostraba un acceso completo y el filtro
    `UPPER("EMAIL")=...`, aunque ya había un índice normal sobre EMAIL.
    La función aplicada sobre la columna impedía utilizar ese índice
    directamente.

-   **Arreglo aplicado (órdenes exactas) y por qué ese:** 

    ``` sql
    CREATE INDEX t6.ix_t6_cli_email_up
      ON t6.cliente (UPPER(email))
      TABLESPACE tbs_t6 INVISIBLE ONLINE;
    ALTER SESSION SET optimizer_use_invisible_indexes = TRUE;
    SELECT /*+ GATHER_PLAN_STATISTICS inc612_prueba */ MAX(id_cliente) FROM t6.cliente WHERE UPPER(email) = UPPER('Cliente20464@TiendaSur.es');
    SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST -BYTES -NOTE'));
    ALTER SESSION SET optimizer_use_invisible_indexes = FALSE;
    ALTER INDEX t6.ix_t6_cli_email_up VISIBLE;
    SELECT /*+ GATHER_PLAN_STATISTICS inc612_despues */ MAX(id_cliente) FROM t6.cliente WHERE UPPER(email) = UPPER('Cliente20464@TiendaSur.es');
    SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST -BYTES -NOTE'));
    ```

    Se eligió un índice basado en función porque la consulta aplica
    `UPPER` a `EMAIL`; el índice normal sobre `EMAIL` no cubría esa
    expresión. Primero se probó como invisible para limitar el efecto a
    la sesión de prueba y después se hizo visible. Evidencia:
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162210Z_INC-612_diagnostico-y-arreglo.txt`.

-   **Verificación (archivo de evidencia con todo OK):** La prueba del
    plan llegó a cuatro buffers y el verificador terminó con cuatro
    comprobaciones correctas y 20 lecturas
    (`docs/bitacora/lab7/evidencia/incidentes/20261208T162212Z_INC-612_verificar.txt`).

-   **Prevención (qué evitaría que se repita):** Como prevención, hay
    que revisar las expresiones utilizadas por las consultas y disponer
    de índices adecuados para ellas.

## Parte H · Reflexión
22.  De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo?
    Justifícalo con tus números.

Elegiría C04 porque retirar el disparador heredado `T6.C04_LEGADO` mejoró el informe completo de 4610 a 1540 ms y eliminó el uso de TEMP (5456 bloques escritos y leídos frente a 0). El riesgo parece bajo porque se elimina una configuración específica de la cuenta de informes que forzaba PGA manual, recuperando la gestión automática de memoria. Evidencias: `docs/bitacora/lab7/evidencia/casos/20261208T050309Z_C04_observar.txt` y `docs/bitacora/lab7/evidencia/casos/20261208T050245Z_C04_validar.txt`.
