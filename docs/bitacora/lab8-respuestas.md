# Laboratorio 8 · Respuestas · E024

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora

1. Bloqueaba el SID 48 (pantalla de Ana), en INACTIVE desde hacía 14 s. Había hecho un UPDATE sobre la cuenta 1 sin COMMIT. Detrás esperaban 3 sesiones (21, 60 y 62) en enq: TX - row lock contention.
(evidencia: casos/20261209T120936Z_C01_diagnosticar.txt)

2. Porque la fila sigue bloqueada hasta que esa transacción hace COMMIT o ROLLBACK, da igual el aislamiento. Reiniciar solo sirve para tirar el trabajo de todos, y la próxima vez que alguien deje la pantalla abierta pasa lo mismo. La maté con KILL SESSION y puse MAX_IDLE_BLOCKER_TIME = 5 minutos, que mata sola a una sesión parada que esté bloqueando a otras. Aun así, en la prueba el bloqueo solo duró 14 s, así que no habría llegado a saltar: lo que hay que arreglar es la aplicación.
(evidencia: casos/20261209T120940Z_C01_solucionar.txt, casos/20261209T120941Z_C01_validar.txt)

## Parte B · C02 · El interbloqueo (ORA-00060)

1.
```
TX-0009001C-000003D6-CE1992F3-00000000   31  175  X   49148   82  21      X  38317
TX-00070019-00000367-CE1992F3-00000000   82   21  X   38317   31  175     X  49148
```
(evidencia: casos/20261209T120949Z_C02_diagnosticar.txt)

La 175 tiene un recurso que pide la 21 y la 21 tiene otro que pide la 175. Ninguna puede seguir.

2. Oracle deshace solo la sentencia de la víctima; la transacción sigue abierta y el ROLLBACK lo hizo la aplicación. Con orden fijo (ORDER BY id_cuenta FOR UPDATE) todas cogen las filas en el mismo orden, así que la segunda espera sin tener nada y no se puede cerrar el ciclo.
(evidencia: casos/20261209T120948Z_C02_entender.txt, casos/20261209T120954Z_C02_validar.txt)

## Parte B · C03 · La clave ajena sin índice

1. Evento enq: TX - row lock contention, REQUEST S(4), y ROW_WAIT_OBJ# apuntando a MOVIMIENTO, la tabla hija, donde el DELETE ni siquiera tenía filas.
(evidencia: casos/20261209T121005Z_C03_diagnosticar.txt)

2. Antes estaba atascado (4 s y sin terminar); después tarda 0,00 s. El índice se creó en 0,46 s. Lo creé ONLINE para no parar las inserciones en una tabla que se está usando.
(evidencia: casos/20261209T121003Z_C03_entender.txt, casos/20261209T121008Z_C03_solucionar.txt, casos/20261209T121015Z_C03_validar.txt)

## Parte B · C04 · La actualización perdida

1. Esperaba 1300 y salió 1100.
```
I1 lee 1000 → I2 lee 1000 → I3 lee 1000
I1 escribe 1100 → I2 escribe 1100 → I3 escribe 1100
```
Las tres parten del mismo saldo y cada una pisa a la anterior. No hay ni error ni espera, por eso no se ve.
(evidencia: casos/20261209T121019Z_C04_entender.txt)

2. FOR UPDATE es seguro pero pone los ingresos en fila. El UPDATE atómico es lo más sencillo, pero solo vale si no tienes que decidir nada con el valor que lees. El optimista con versión no bloquea, pero si alguien se adelanta te toca reintentar.
(evidencia: casos/20261209T121024Z_C04_validar.txt, casos/20261209T121024Z_C04_observar.txt)

## Parte B · C09 · ORA-00054 y la cola de pagos

1. SID 228, MODULE L8-C09, ACTION cobros, con RX(3) sobre PAGO_PENDIENTE. DDL_LOCK_TIMEOUT estaba a 0, así que falló al instante.
(evidencia: casos/20261209T121031Z_C09_diagnosticar.txt)

2. Cogió los pagos 3 a 6 y se saltó el 1 y el 2. El ALTER esperó 5,05 s y terminó. NOWAIT falla al momento, WAIT n espera n segundos antes de fallar y SKIP LOCKED te da directamente las filas libres.
(evidencia: casos/20261209T121039Z_C09_solucionar.txt)

## Parte B · C13 · SAVEPOINT y LOCK TABLE

1. Antes 1000 / 1000 / 0, porque se perdía el pago entero. Después 900 / 1100 / 0, con la comisión pendiente. ROLLBACK TO deshace solo lo posterior al savepoint y suelta esas filas, pero la transacción sigue abierta porque no hay COMMIT ni ROLLBACK.
(evidencia: casos/20261209T120710Z_C13_entender.txt, casos/20261209T120727Z_C13_validar.txt)

2. S2 (SID 48) esperaba a la transacción de S1 (SID 38), no a la fila, y esa transacción seguía viva. S3 llegó nueva, vio la fila libre y la cogió. La tabla estaba en RX(3): SHARE es incompatible con RX y ROW SHARE no.
(evidencia: casos/20261209T120725Z_C13_diagnosticar.txt)

## Parte B · C14 · Lectura consistente del cuadre

1. READ COMMITTED 500, SERIALIZABLE 0, READ ONLY 0. En READ COMMITTED cada consulta ve su propio momento, y entre una y otra entró un ingreso de 500. En las otras dos todo el informe ve el mismo momento.
(evidencia: casos/20261209T121044Z_C14_entender.txt, casos/20261209T121048Z_C14_diagnosticar.txt)

2. ORA-01456. Cuanto más dura, más undo necesita para mantener la foto, y si ese undo se reutiliza salta ORA-01555.
(evidencia: casos/20261209T121048Z_C14_diagnosticar.txt)

## Parte C · C05 · ORA-01555

1. 10 MB, sin autoextend, UNDO_RETENTION 900, y el informe falló a los 20,10 s. SSOLDERRCNT = 1, que es justo ese error. MAXQUERYLEN me salió 0, que no cuadra con un informe de 20 s. Creo que es porque V$UNDOSTAT va por franjas de unos 10 minutos y la mía todavía no se había cerrado, pero no lo pude comprobar porque el SHUTDOWN ABORT del C12 la borró. Lo que sí está claro es que TUNED_UNDORETENTION era 35 s: con 10 MB fijos los 900 eran imposibles.
(evidencia: casos/20261209T121230Z_C05_entender.txt, casos/20261209T121231Z_C05_diagnosticar.txt)

2. Lo sufre el informe y lo provocan los lotes que escriben y confirman mientras tanto. RETENTION GUARANTEE protege al informe, pero si el undo se llena el que falla es el que escribe.
(evidencia: casos/20261209T121254Z_C05_observar.txt)

## Parte C · C06 · ORA-30036

1. 5651 bloques, 44,1 MB (lo saqué de la salida en bruto del validar, /tmp/l8_c06.txt). El undo tenía 10 MB, así que no cabía ni de lejos.
(evidencia: casos/20261209T121256Z_C06_entender.txt, casos/20261209T121259Z_C06_validar.txt)

2. Si falla a mitad, una parte queda guardada y otra no, y ya no lo puedes deshacer. Solo lo haría si la carga se puede relanzar sin duplicar nada.
(evidencia: casos/20261209T121302Z_C06_observar.txt)

## Parte C · C12 · Recuperación de la instancia

1. Cuenta 1 = 1111, porque tenía COMMIT. Cuenta 2 = 1000, porque no lo tenía y se deshizo.
```
Shutting down Oracle instance (abort) (OS id: 7075).
Instance terminated by USER, PID = 7075
12:14:19 Started redo application at
12:14:20 Completed redo application of 53.11MB
12:14:20 Completed crash recovery at
```
(evidencia: casos/20261209T121418Z_C12_diagnosticar.txt, casos/20261209T121421Z_C12_solucionar.txt, casos/20261209T121422Z_C12_validar.txt)

2. El redo vuelve a dejarlo todo como antes de la caída y el undo quita lo que no estaba confirmado. No hubo que restaurar porque los ficheros estaban bien; solo se cayó la instancia.
(evidencia: casos/20261209T121423Z_C12_observar.txt)

## Parte C · C15 · Flashback, undo temporal y cambio de undo

1. SCN 8859785: 20 filas antes, 0 después y 20 recuperadas. Se podían recuperar mientras durara el undo, unos 900 s, sin garantía.
(evidencia: casos/20261209T121955Z_C15_provocar.txt, casos/20261209T121958Z_C15_diagnosticar.txt, casos/20261209T121958Z_C15_solucionar.txt)

2. 124748 bytes de redo con FALSE y 280 con TRUE. El undo antiguo quedó con sus 10 segmentos OFFLINE y el nuevo con 10 ONLINE.
(evidencia: casos/20261209T121958Z_C15_diagnosticar.txt)

## Parte D · Incidente 1 · INC-806
- **Síntoma (con números):** la cuenta 424 debía quedar en 1300 y quedó en 1100, sin errores.
(evidencia: incidentes/20261209T181550Z_INC-806_romper.txt)
- **Pasos del PB-8 seguidos (herramientas y vistas):** Paso 0: no había error ni espera, solo un resultado mal, así que apartado D. Con la avería puesta lancé t8 bloqueos y el árbol salió vacío, sin bloqueador ni nadie esperando, así que no era un bloqueo. Miré t8 transacciones y después leí el código de U8.INGRESAR con dba_source, donde vi el SELECT sin FOR UPDATE.
- **Causa raíz:** lo mismo que el C04. SELECT sin FOR UPDATE, un SLEEP de 1 s y un UPDATE con el valor leído.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
```sql
CREATE OR REPLACE PROCEDURE u8.ingresar (p_cuenta NUMBER, p_importe NUMBER) AS
  v_saldo NUMBER;
BEGIN
  SELECT saldo INTO v_saldo FROM u8.cuenta WHERE id_cuenta = p_cuenta FOR UPDATE;
  DBMS_SESSION.SLEEP(1);
  UPDATE u8.cuenta SET saldo = v_saldo + p_importe WHERE id_cuenta = p_cuenta;
  COMMIT;
END;
/
```
Añadir FOR UPDATE era el cambio más pequeño que lo arreglaba.
- **Verificación (archivo de evidencia con todo OK):** incidentes/20261209T181729Z_INC-806_verificar.txt (1300).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** usar el UPDATE atómico (saldo = saldo + p_importe) siempre que se pueda. El precio de mi arreglo es que la fila se queda bloqueada durante el SLEEP, así que cada ingreso tarda como mínimo 1 s.

## Parte D · Incidente 2 · INC-808
- **Síntoma (con números):** la vista U8.V_CAMPANA devolvía 0 clientes y debían salir 1200. El segmento vetado era PREMIUM.
(evidencia: incidentes/20261209T171321Z_INC-808_verificar.txt)
- **Pasos del PB-8 seguidos (herramientas y vistas):** Paso 0: resultado incorrecto sin error, apartado D. Miré la vista y la tabla de vetados: estaban PREMIUM y un NULL.
- **Causa raíz:** NOT IN con un NULL en la lista nunca da TRUE, así que no sale nadie. Ya me había pasado en el C07.
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
```sql
CREATE OR REPLACE VIEW u8.v_campana AS
  SELECT c.id_cliente, c.nombre
  FROM   u8.cliente c
  WHERE  c.segmento IS NOT NULL
  AND    NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);
```
NOT EXISTS no tiene ese problema con los NULL. No borré la fila del NULL porque arreglaría los datos, pero no la consulta.
- **Verificación (archivo de evidencia con todo OK):** incidentes/20261209T174447Z_INC-808_verificar.txt (1200).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** no usar NOT IN si la columna puede tener NULL. Poner NOT NULL en la tabla sería lo ideal, pero antes habría que saber quién mete ese NULL, así que de momento lo dejo.

## Parte E · Reflexión
1. El C04. Leer, sumar en la aplicación y guardar es algo que he visto mil veces y parece que está bien, porque probándolo tú solo nunca falla. Ahora antes de hacerlo me preguntaría si puede ser un UPDATE atómico.

2. El C07. No sabía que un NULL dentro de un NOT IN te deja la consulta sin resultados y sin dar ningún error. Lo bueno es que luego me encontré lo mismo en el INC-808 y lo vi enseguida.
(evidencia: casos/20261209T175915Z_C07_entender.txt, casos/20261209T175915Z_C07_diagnosticar.txt, casos/20261209T175916Z_C07_solucionar.txt)
