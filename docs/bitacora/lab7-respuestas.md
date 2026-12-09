# Laboratorio 7 · Respuestas · E024

Las evidencias están en `docs/bitacora/lab7/evidencia/`. En cada respuesta pongo los archivos que he usado.

## Partes B-C · C01 · C03 · C04

1.  ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8
    sesiones? ¿Qué número de sesiones recomiendas y por qué?

    Con 1 sesión saqué 7,4 llamadas/s y un p95 de 135,8 ms. Con 2
    sesiones subí a 11,6 llamadas/s con 178 ms de p95, y con 8 llegué a
    12 llamadas/s, pero el p95 se fue a 1074,9 ms (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T162407Z_C01_entender.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T162449Z_C01_validar.txt`).
    O sea, de 2 a 8 sesiones casi no gano rendimiento y la latencia se
    multiplica por seis. Recomiendo 2 sesiones, que además coincide con
    el `CPU_COUNT = 2` de la instancia.

2.  ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?

    Con 8 sesiones domina `resmgr:cpu quantum`, con 241 muestras (el
    74,6 % del total), y solo el 25,4 % aparece como `ON CPU` (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T162407Z_C01_diagnosticar.txt`).
    Las sesiones se pasan la mayor parte del tiempo esperando su turno
    de CPU, no trabajando. En Oracle Free el Resource Manager limita la
    CPU que se puede usar, así que con 8 sesiones peleándose por 2 CPU
    se forma cola.

3.  Comprueba la ley de Little (N = X · R) con tus tres medidas.

    Se cumple en las tres, usando el tiempo medio en segundos y no el
    p95. Con 1 sesión: 7,4 × 0,1330 = 0,98 ≈ 1. Con 2: 11,6 × 0,1706 =
    1,98 ≈ 2. Con 8: 12 × 0,6566 = 7,88 ≈ 8 (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T162450Z_C01_observar.txt`).
    Se ve claro que a partir de 2 sesiones el rendimiento ya no sube y
    lo único que crece es el tiempo de respuesta.

4.  Análisis completos y tiempo con literales, con variables de enlace y
    con CURSOR_SHARING = FORCE (tus cifras).

    Con literales tardó 8990 ms y hubo 5059 hard parses. Con variables
    de enlace, 420 ms y 28 hard parses. Con `CURSOR_SHARING = FORCE`,
    240 ms y también 28 hard parses (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T044557Z_C03_diagnosticar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T044613Z_C03_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T044644Z_C03_observar.txt`).
    Con literales cada valor es una sentencia distinta que hay que
    analizar desde cero; con binds se reutiliza el mismo cursor y solo
    cambia el valor. Se nota en los cursores: 1461 con literales y 1 con
    variables de enlace
    (`docs/bitacora/lab7/evidencia/casos/20261208T044628Z_C03_validar.txt`).

5.  ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en
    V\$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?

    Es un puente porque es Oracle el que cambia los literales por binds
    sobre la marcha, pero el código de la aplicación sigue igual de mal.
    En `V$SQL` el DBA lo ve porque la firma `14573098645096361820`
    aparece asociada a 950 SQL_ID distintos, y en el texto de la
    consulta salen binds `:"SYS_B_0"` que no ha escrito nadie, los mete
    Oracle (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T044644Z_C03_observar.txt`).
    La solución de verdad es que la aplicación use variables de enlace
    desde el principio.

6.  Bloques de TEMP, tipo de pasada y tiempo del informe antes y
    después. ¿Qué hacía el disparador de logon?

    En modo LEGADO el informe de un millón de filas tardó 4610 ms,
    escribió y leyó 5456 bloques de TEMP y la pasada fue `1 PASS`. En
    AUTO_COMPLETO el mismo millón de filas tardó 1540 ms, y en
    AUTO_TOP100 (solo 100 filas) 240 ms; en los dos la pasada fue
    `OPTIMAL` y no se usó TEMP. El informe completo necesitó 63,7 MB y
    el TOP 100, 0 MB (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T050309Z_C04_observar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T050245Z_C04_validar.txt`).
    El culpable era el disparador de logon `T6.C04_LEGADO`, que al
    conectar ponía `workarea_size_policy = MANUAL` y
    `sort_area_size = 1048576` (1 MB). Lo quité con `DROP TRIGGER`.

7.  ¿Por qué el TOP 100 cabe en memoria y el informe completo no?

    El informe completo tiene que ordenar el millón de filas entero, y
    eso necesitó 63,7 MB. El TOP 100 solo va guardando los 100 mejores
    mientras recorre los datos, así que el área óptima fue de 0 MB
    (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T050309Z_C04_observar.txt`).
    Por eso tarda 240 ms frente a 1540 ms. Ojo, esta mejora es distinta
    de la de quitar el disparador: una viene de pedir menos filas y la
    otra de recuperar la gestión automática de memoria.

## Partes D-E · C07 · C08 · C12 · C13 · C14

8.  Copia el predicado que delata el problema en el plan real y explica
    de dónde sale.

    El predicado es `filter(TO_NUMBER("CODIGO_POSTAL")=:B1)` (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T050605Z_C07_diagnosticar.txt`).
    Sale de que el bind llega como `NUMBER` y la columna
    `CODIGO_POSTAL` es `VARCHAR2`, así que Oracle convierte la columna a
    número para poder comparar. Al haber una función sobre la columna ya
    no puede usar el índice normal y acaba haciendo `TABLE ACCESS FULL`
    sobre PEDIDO.

9.  Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?

    V1 hacía 5227 lecturas por ejecución con un p95 de 155,8 ms; V2 bajó
    a 96 lecturas y 1,4 ms (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T050605Z_C07_diagnosticar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T050529Z_C07_entender.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T050703Z_C07_validar.txt`).
    La diferencia es que V2 recibe el código postal como texto, igual
    que la columna. `EXPLAIN PLAN` no lo vio porque no ejecuta la
    consulta ni sabe de qué tipo es el bind real: lo trató como texto y
    predijo acceso por índice. En la ejecución real el bind era
    `NUMBER`, se aplicó `TO_NUMBER` sobre la columna y salió el
    `TABLE ACCESS FULL`. Por eso hay que mirar el plan del cursor que se
    ha ejecutado de verdad.

10. Estimación y filas reales antes y después del grupo de columnas. ¿En
    qué línea del plan se separan por primera vez?

    Antes del grupo de columnas la línea 3 estimaba 3 filas y devolvía
    56; después estimó 50, bastante más cerca. Esa línea 3, el acceso a
    CLIENTE con el filtro de COMUNIDAD, es la primera donde se separan
    (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T052401Z_C08_diagnosticar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T052423Z_C08_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T052443Z_C08_validar.txt`).
    Eso sí, el plan siguió siendo el mismo (`2405883318`) con 850
    buffers, así que mejoró la estimación pero no el rendimiento.

11. ¿Por qué el optimizador multiplicaba mal las dos selectividades?

    Porque daba por hecho que CIUDAD y COMUNIDAD eran independientes y
    multiplicaba sus selectividades, cuando en realidad una ciudad
    siempre está en la misma comunidad. Con 2000 ciudades distintas y 18
    comunidades la cuenta salía en unas 2,9 filas, frente a las 56
    reales (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T052340Z_C08_entender.txt`).
    Con las estadísticas extendidas el optimizador conoce esa relación y
    la estimación sube de 3 a 50.

12. Filas según las estadísticas y reales; método de unión y lecturas
    antes y después.

    Las estadísticas decían que CARRITO tenía 100 filas y en realidad
    tenía 200100 después de las inserciones. Antes usaba
    `NESTED LOOPS` (plan `3942147839`, 212402 buffers) y, tras recoger
    estadísticas, pasó a `HASH JOIN` (plan `582079594`, 5907 buffers)
    (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T052828Z_C12_entender.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T052852Z_C12_diagnosticar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T052916Z_C12_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T052939Z_C12_validar.txt`).
    Al saber el tamaño real, el optimizador vio que el hash join salía
    más barato.

13. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién
    debe recoger y cuándo?

    La tarea automática está activada, pero solo se ejecuta en la
    ventana de mantenimiento: en la evidencia sale `TUESDAY_WINDOW`, a
    las 22:00 y durante 4 horas, y la carga había terminado sobre las
    05:28
    (`docs/bitacora/lab7/evidencia/casos/20261208T053002Z_C12_observar.txt`).
    Hasta esa noche la consulta habría seguido funcionando con
    estadísticas viejas. Lo suyo es que el propio proceso de carga
    recoja las estadísticas nada más terminar. En la práctica lo hice a
    mano y no cambié ningún job.

14. Describe el ciclo que seguiste (pendientes, probar, publicar,
    restaurar, bloquear) con la vista que comprueba cada paso.

    Primero desactivé la publicación automática y recogí estadísticas,
    que se quedaron como pendientes; lo comprobé en
    `DBA_TAB_PENDING_STATS`, comparándolo con `DBA_TAB_STATISTICS`.
    Luego, para probarlas, activé
    `optimizer_use_pending_statistics = TRUE` solo en mi sesión y miré
    el plan en `PLAN_TABLE`, que ya estimaba 185277 filas. Después las
    publiqué y lo comprobé en `DBA_TAB_STATISTICS`. Por último restauré
    las anteriores, comprobándolo con `DBA_TAB_STATS_HISTORY` y
    `DBA_TAB_COL_STATISTICS`, y las bloqueé, que se ve en
    `STATTYPE_LOCKED` (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T053436Z_C13_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T053525Z_C13_observar.txt`).

15. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo
    se recoge si de verdad hace falta?

    Me salió `ORA-20005: object statistics are locked (stattype = ALL)`
    (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T053525Z_C13_observar.txt`).
    Mientras están bloqueadas, Oracle no deja tocarlas. Si de verdad
    hace falta recoger hay dos opciones: desbloquear con
    `UNLOCK_TABLE_STATS` y volver a recoger, que es lo que hice yo, o
    lanzar la recogida con `force => TRUE`, que no la probé.

16. Lecturas por apertura del panel antes y después. ¿Cómo probaste el
    índice sin que lo viera nadie más?

    Antes del índice, cada apertura del panel hacía 5266 lecturas y
    tardaba 36,8 ms; después, 118 lecturas y 0,82 ms (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T055402Z_C14_provocar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T055422Z_C14_entender.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T055510Z_C14_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T055530Z_C14_validar.txt`).
    Para probarlo sin afectar a nadie creé el índice como invisible, así
    el optimizador de las demás sesiones no lo usa, y en mi sesión puse
    `optimizer_use_invisible_indexes = TRUE`. Cuando vi que funcionaba,
    volví a poner el parámetro a FALSE e hice el índice visible.

17. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?

    Sin índice se generaron 9008 KB de redo, con el índice invisible
    10403 KB y con el visible los mismos 10403 KB (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T055557Z_C14_observar.txt`).
    Son unos 1395 KB más, un 15 % aproximadamente. Es decir, aunque sea
    invisible, el índice se sigue actualizando en cada modificación y
    cuesta lo mismo; lo de invisible solo decide si el optimizador lo
    puede elegir o no.

## Partes F-G · C17 · C18

18. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.

    El SLI era el p95 del tiempo de respuesta de la búsqueda y el SLO,
    que ese p95 estuviera por debajo de 20 ms. Antes del arreglo el p95
    era de 61,4 ms, así que no se cumplía; después bajó a 0,23 ms
    (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T160950Z_C17_entender.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T161216Z_C17_validar.txt`).
    Usé las instantáneas AWR 63→64 para V1 y 65→66 para V2 (evidencias
    `docs/bitacora/lab7/evidencia/herramientas/20261208T184813Z_t6-awr.txt`
    y
    `docs/bitacora/lab7/evidencia/herramientas/20261208T184844Z_t6-awr.txt`).
    Comparando con la línea base se pasó de 67,71 a 0,15 ms por
    ejecución y de 5102 a 92 lecturas.

19. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el
    ÚNICO cambio?

    ASH sacó 257 muestras `ON CPU` para el SQL problemático (y 19 en
    `resmgr:cpu quantum`). AWR registró para ese SQL 3455 ejecuciones,
    233,9 s y 5102 gets. ADDM le atribuyó el 100 % del hallazgo Top SQL
    y recomendó pasar el SQL Tuning Advisor (evidencia
    `docs/bitacora/lab7/evidencia/casos/20261208T160952Z_C17_diagnosticar.txt`).
    Lo que no podían decirme es el porqué: localizan la sentencia y
    dicen cuánto cuesta, pero la causa la encontré en el plan, con el
    predicado `TO_NUMBER("CODIGO_POSTAL")=:B1`. El único cambio fue
    pasar de `BUSCAR_CP_V1(P_CP NUMBER)` a
    `BUSCAR_CP_V2(P_CP VARCHAR2)`.

20. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea
    base.

    El lunes se usaba el plan `1767728868`, con `INDEX RANGE SCAN`, 200
    lecturas y 3,5 ms por ejecución. El martes, el plan `2571571058`,
    con acceso completo, 5227 lecturas y 15,2 ms. Con la línea base de
    SQL Plan Management se recuperó el plan del lunes: 180 lecturas y
    3,6 ms (evidencias
    `docs/bitacora/lab7/evidencia/casos/20261208T161551Z_C18_provocar.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T161552Z_C18_entender.txt`,
    `docs/bitacora/lab7/evidencia/casos/20261208T161559Z_C18_solucionar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T161559Z_C18_validar.txt`).
    La línea base la cargué desde AWR con los snapshots 67 y 68.

21. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda
    pendiente para que no vuelva a pasar?

    El plan nuevo, el de acceso completo, se capturó automáticamente
    pero se quedó sin aceptar en la línea base. El informe de evolución
    dice que no pasó el criterio de beneficio porque su rendimiento era
    0,13191 veces peor que el de la línea base
    (`docs/bitacora/lab7/evidencia/casos/20261208T161600Z_C18_observar.txt`).
    Lo que quedaba pendiente era corregir la preferencia `METHOD_OPT`,
    que estaba con `SIZE 1`, y eso es lo que se arregló después en
    INC-608.

## Incidente 1 · INC-608

-   **Síntoma (con números):** El informe por estado estimaba 250000
    filas para el estado P y en realidad había 20000. `ESTADO` no tenía
    histograma y la preferencia `METHOD_OPT` estaba en
    `FOR ALL COLUMNS SIZE 1` (evidencias
    `docs/bitacora/lab7/evidencia/incidentes/20261208T161819Z_INC-608_verificar.txt`
    y
    `docs/bitacora/lab7/evidencia/herramientas/20261208T161828Z_t6-estad.txt`).

-   **Playbook y pasos seguidos (herramientas y vistas):** Playbook PB-3
    y runbook RB-2. Ejecuté `bash scripts/t6/incidente.sh INC-608 romper`,
    `pistas` y `verificar`, y después `bash scripts/t6/t6.sh estad PEDIDO`
    para ver la preferencia `METHOD_OPT`, el histograma de `ESTADO` y
    sus estadísticas. Antes de cambiar nada comparé las filas estimadas
    con las reales. Evidencias:
    `docs/bitacora/lab7/evidencia/herramientas/20261208T161828Z_t6-estad.txt`
    y los archivos `INC-608_*`.

-   **Causa raíz:** Con `SIZE 1` en todas las columnas, cada recogida de
    estadísticas se quedaba sin histograma en `ESTADO`. Sin él, el
    optimizador reparte las filas por igual entre los valores y no ve
    que P es un estado poco frecuente.

-   **Arreglo aplicado (órdenes exactas) y por qué ese:** Cambié la
    preferencia para que todas las columnas sigan con `SIZE 1` menos
    `ESTADO`, que lleva histograma, y lo probé con estadísticas
    pendientes antes de publicarlas:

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

    Lo hice así porque el problema era solo la falta del histograma en
    `ESTADO`; de esta forma no meto histogramas en todas las columnas ni
    cambio cómo se comporta el resto. Evidencia:
    `docs/bitacora/lab7/evidencia/incidentes/20261208T161919Z_INC-608_arreglo.txt`.

-   **Verificación (archivo de evidencia con todo OK):** El plan volvió
    a `1767728868` y la estimación a 20000 filas. El verificador terminó
    con las cuatro comprobaciones OK
    (`docs/bitacora/lab7/evidencia/incidentes/20261208T161923Z_INC-608_verificar.txt`).

-   **Prevención (qué evitaría que se repita):** Dejar fija esa
    preferencia de `METHOD_OPT` en PEDIDO (al ser de tabla, también la
    usa la recogida automática) y, después de cada mantenimiento de
    estadísticas, comprobar que `ESTADO` sigue teniendo histograma.

## Incidente 2 · INC-611

-   **Síntoma (con números):** La consulta por ciudad y comunidad
    estimaba 3 filas y devolvía 60 (evidencia
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162008Z_INC-611_verificar.txt`).
    No había estadísticas extendidas para esas dos columnas.

-   **Playbook y pasos seguidos (herramientas y vistas):** Playbook PB-2
    y runbook RB-2. Ejecuté `bash scripts/t6/incidente.sh INC-611 romper`,
    `pistas` y `verificar`, y `bash scripts/t6/t6.sh estad CLIENTE`.
    Comprobé que no existía ninguna extensión para `(CIUDAD, COMUNIDAD)`
    y comparé E-Rows con A-Rows en el plan real antes y después.
    Evidencias:
    `docs/bitacora/lab7/evidencia/herramientas/20261208T162020Z_t6-estad.txt`
    y
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162046Z_INC-611_diagnostico-y-arreglo.txt`.

-   **Causa raíz:** El optimizador trataba `CIUDAD` y `COMUNIDAD` como
    independientes y multiplicaba sus selectividades, pero están
    relacionadas (cada ciudad pertenece a una comunidad), así que se
    quedaba muy corto en la estimación.

-   **Arreglo aplicado (órdenes exactas) y por qué ese:**

    ``` sql
    SELECT DBMS_STATS.CREATE_EXTENDED_STATS('T6','CLIENTE','(CIUDAD,COMUNIDAD)') AS extension FROM dual;
    EXEC DBMS_STATS.GATHER_TABLE_STATS('T6','CLIENTE');
    SELECT /*+ GATHER_PLAN_STATISTICS inc611_despues */ COUNT(*), SUM(p.importe) FROM t6.cliente c JOIN t6.pedido p ON p.id_cliente = c.id_cliente WHERE c.ciudad = 'Ciudad1372' AND c.comunidad = 'COM13';
    SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST -BYTES -NOTE'));
    ```

    Creé un grupo de columnas porque el fallo venía de la correlación
    entre `CIUDAD` y `COMUNIDAD`; con la extensión el optimizador tiene
    estadísticas de la combinación de las dos. La estimación pasó de 3 a
    50 filas. Evidencia:
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162046Z_INC-611_diagnostico-y-arreglo.txt`.

-   **Verificación (archivo de evidencia con todo OK):** La estimación
    quedó en 50 filas y el verificador terminó con las tres
    comprobaciones OK
    (`docs/bitacora/lab7/evidencia/incidentes/20261208T162047Z_INC-611_verificar.txt`).
    El plan no cambió: siguió siendo `2763311425`, con `NESTED LOOPS` y
    830 buffers antes y después, así que se corrigió la estimación pero
    no hubo mejora de rendimiento.

-   **Prevención (qué evitaría que se repita):** Mantener estadísticas
    extendidas en las columnas que estén correlacionadas, volver a
    recoger estadísticas de `CLIENTE` después de cargas o cambios
    grandes y revisar de vez en cuando E-Rows frente a A-Rows para pillar
    desviaciones como esta (3 estimadas frente a 60 reales).

## Incidente 3 · INC-612

-   **Síntoma (con números):** La búsqueda de contraseña hacía 1426
    lecturas y no había ningún índice sobre la expresión que usa la
    consulta (evidencia
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162139Z_INC-612_verificar.txt`).

-   **Playbook y pasos seguidos (herramientas y vistas):** Playbook PB-5
    y runbook RB-3. Ejecuté `bash scripts/t6/incidente.sh INC-612 romper`,
    `pistas` y `verificar`, y también `bash scripts/t6/t6.sh indices CLIENTE`.
    Revisé los índices que había y el plan real, que mostraba
    `TABLE ACCESS FULL` y `filter(UPPER("EMAIL")=...)`. Evidencias:
    `docs/bitacora/lab7/evidencia/herramientas/20261208T162148Z_t6-indices.txt`
    y
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162210Z_INC-612_diagnostico-y-arreglo.txt`.

-   **Causa raíz:** La consulta compara `UPPER(EMAIL)` y el único índice
    que había era el normal sobre `EMAIL`. Al aplicar una función a la
    columna, Oracle no puede usar ese índice y recorre la tabla entera.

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

    Elegí un índice basado en función porque cubre justo la expresión
    que usa la consulta, sin tener que tocar el código. Lo creé
    invisible para probarlo solo en mi sesión y, cuando vi que
    funcionaba, lo hice visible. Evidencia:
    `docs/bitacora/lab7/evidencia/incidentes/20261208T162210Z_INC-612_diagnostico-y-arreglo.txt`.

-   **Verificación (archivo de evidencia con todo OK):** En la prueba el
    plan bajó a 4 buffers y el verificador terminó con las cuatro
    comprobaciones OK y 20 lecturas
    (`docs/bitacora/lab7/evidencia/incidentes/20261208T162212Z_INC-612_verificar.txt`).

-   **Prevención (qué evitaría que se repita):** Cuando una consulta
    aplique funciones sobre columnas en el `WHERE` (`UPPER`, `TRUNC`,
    conversiones...), revisar que haya un índice para esa expresión o
    cambiar la consulta, y probar los índices nuevos como invisibles
    antes de hacerlos visibles.

## Parte H · Reflexión

22. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo?
    Justifícalo con tus números.

    Elegiría C04. Quitar el disparador heredado `T6.C04_LEGADO` bajó el
    informe completo de 4610 a 1540 ms (unas tres veces más rápido) y
    dejó de usar TEMP (de 5456 bloques escritos y leídos a ninguno). Y
    el riesgo es bajo: no hay que tocar el código de la aplicación ni
    crear un índice que añada redo en cada escritura (en C14 fue un 15 %
    más); solo se quita un ajuste que forzaba la PGA manual en la cuenta
    de informes y se vuelve a la gestión automática. Evidencias:
    `docs/bitacora/lab7/evidencia/casos/20261208T050309Z_C04_observar.txt`
    y
    `docs/bitacora/lab7/evidencia/casos/20261208T050245Z_C04_validar.txt`.
