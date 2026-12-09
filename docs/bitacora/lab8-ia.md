He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E024

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab8-ia.md (junto a lab8-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: los de los Labs 6 y 7 no se tocan.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->


## Entrada 1
- **Herramienta:** Claude (Claude Code), como tutor
- **Prompt (literal, copiado tal cual):**
```text
vamos a hacer este laboratorio paso a paso. Quiero que me vayas dando todos los pasos a seguir para poder hacer el laboratorio al completo y subirlo a mi repositorio en github.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica (las órdenes de esta entrada son las de la guía del Lab 8 y del kit scripts/t8; el SQL propio que me dio está declarado aparte en las entradas 2, 3 y 4)
- **Dónde lo usé (parte, script o pregunta):** Partes A a E del laboratorio: orden de los pasos, arranque del contenedor oralab-26ai cuando instalar.sh dio FALLO, creación del Issue #23 y revisión del estado de mi repositorio (rama, commits, .gitignore y esta declaración)
- **Propósito (para qué lo necesitaba):** tener una guía paso a paso del laboratorio y resolver los problemas que me iban saliendo sin perder tiempo, entendiendo qué hace cada orden antes de ejecutarla
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** me resume los pasos de la guía en orden, me explica qué hace cada orden del kit (caso8, t8, incidente8) y cómo leer sus salidas, y revisa mi repositorio en modo lectura para avisarme de errores. Los commits, la ejecución de los casos y las respuestas los hago yo
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica

## Entrada 2
- **Herramienta:** Claude (Claude Code)
- **Prompt (literal, copiado tal cual):**
```text
incidente8 --mios
Alumno E024 (semilla 24). Tus incidentes del Laboratorio 8:
   INC-806  Los ingresos simultáneos en una cuenta no cuadran   (prepara: C04 · 8.3.3 · 8.4.1)
   INC-808  La campaña de marketing sale vacía   (prepara: C07 · 8.1.1)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT line, text FROM dba_source WHERE owner = 'U8' AND name = 'INGRESAR' ORDER BY line;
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
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-806 (cuenta 424)
- **Propósito (para qué lo necesitaba):** ver el código del procedimiento U8.INGRESAR y corregir la actualización perdida, para que tres ingresos simultáneos de 100 dejen la cuenta en 1300 y no en 1100
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el primer SELECT lista el código de U8.INGRESAR desde DBA_SOURCE, donde se ve que leía el saldo sin bloquear. El CREATE OR REPLACE vuelve a crear el procedimiento con un único cambio: el SELECT del saldo lleva FOR UPDATE, así que bloquea la fila de la cuenta al leerla. Si llega otro ingreso a la misma cuenta, espera en ese SELECT hasta el COMMIT del primero y lee ya el saldo nuevo (1100, luego 1200), en vez de leer los tres 1000. El SLEEP(1) simula las validaciones y el UPDATE escribe saldo leído + importe. El precio es que la fila queda bloqueada también durante el SLEEP, así que los ingresos a la misma cuenta van en fila (unos 3 s los tres)
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261209T181729Z_INC-806_verificar.txt

## Entrada 3
- **Herramienta:** Claude (Claude Code)
- **Prompt (literal, copiado tal cual):**
```text
incidente8 --mios
Alumno E024 (semilla 24). Tus incidentes del Laboratorio 8:
   INC-806  Los ingresos simultáneos en una cuenta no cuadran   (prepara: C04 · 8.3.3 · 8.4.1)
   INC-808  La campaña de marketing sale vacía   (prepara: C07 · 8.1.1)
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT segmento, COUNT(*) FROM u8.segmento_vetado GROUP BY segmento;
SELECT text FROM dba_views WHERE owner = 'U8' AND view_name = 'V_CAMPANA';
SELECT COUNT(*) AS antes FROM u8.v_campana;
CREATE OR REPLACE VIEW u8.v_campana AS
  SELECT c.id_cliente, c.nombre
  FROM   u8.cliente c
  WHERE  c.segmento IS NOT NULL
  AND    NOT EXISTS (SELECT 1 FROM u8.segmento_vetado v WHERE v.segmento = c.segmento);
SELECT COUNT(*) AS despues FROM u8.v_campana;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-808 (segmento vetado PREMIUM)
- **Propósito (para qué lo necesitaba):** encontrar por qué la vista U8.V_CAMPANA devolvía 0 clientes y corregir la consulta sin borrar el NULL de SEGMENTO_VETADO, que Marketing usa para otra cosa
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** el primer SELECT cuenta las filas de SEGMENTO_VETADO por segmento: salieron PREMIUM (1) y NULL (1). El segundo muestra el texto de la vista, que usaba NOT IN contra esa tabla; como la lista tiene un NULL, «segmento NOT IN (PREMIUM, NULL)» nunca es TRUE (es UNKNOWN) y no sale nadie. El tercero confirma que la vista daba 0. El CREATE OR REPLACE VIEW la rehace: se queda con los clientes que tienen segmento (IS NOT NULL, porque Marketing no quiere a los que no tienen) y para los que NO EXISTE una fila en SEGMENTO_VETADO con su mismo segmento. NOT EXISTS solo comprueba si hay coincidencia, y la comparación con el NULL nunca coincide, así que no estropea el resultado. El último SELECT da 1200
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261209T174447Z_INC-808_verificar.txt

## Entrada 4
- **Herramienta:** Claude (Claude Code)
- **Prompt (literal, copiado tal cual):** pegué la salida completa de `bash scripts/lab8/09-verificacion-final.sh` (primera ejecución, 2026-12-09 18:53); la línea que lo motivó fue:
```text
  [FALLO] objetos inválidos en U8: hay '1', se esperaba '0'  -> repasa caso8 --preparar o recompila tu arreglo
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
ALTER PROCEDURE u8.l8_pagar COMPILE;
SELECT COUNT(*) AS invalidos FROM dba_objects WHERE owner = 'U8' AND status <> 'VALID';
```
- **Dónde lo usé (parte, script o pregunta):** Parte E, verificación final (objeto inválido U8.L8_PAGAR, el procedimiento del caso C13)
- **Propósito (para qué lo necesitaba):** quitar el FALLO de «objetos inválidos en U8» de la verificación final
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la primera línea entra en la PDB FREEPDB1. La segunda recompila U8.L8_PAGAR: se había quedado INVALID sin errores porque el caso C09 hizo un ALTER TABLE sobre PAGO_PENDIENTE, una tabla que el procedimiento usa, y Oracle invalida los objetos que dependen de una tabla cuando cambia su definición. La tercera cuenta los objetos de U8 que no están VALID: dio 0
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/09-verificacion-final.txt (línea «objetos inválidos en U8 (0)»)

## Entrada 5
- **Herramienta:** Claude (Claude Code), como tutor (corrección de mis respuestas)
- **Prompt (literal, copiado tal cual):**
```text
ya he escrito las respuestas ahora quiero que las revises y me digas como las ves y tambien que me digas que tengo que hacer
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** docs/bitacora/lab8-respuestas.md, Partes B a E (respuestas escritas por mí)
- **Propósito (para qué lo necesitaba):** que me corrigiera las respuestas: comprobar que mis cifras coinciden con mis evidencias y saber qué faltaba antes de entregar
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** comparó mis respuestas con mis archivos de evidencia y me avisó de lo que faltaba: no citaba los archivos de evidencia (me dio la lista de qué archivo corresponde a cada pregunta), en INC-806 decía que había comprobado algo que no ejecuté (lo repetí con t8 bloqueos y lo corregí) y me sugirió añadir datos míos que ya estaban en las evidencias (SID 48 y 38 en C13, la línea «Instance terminated by USER» en C12). También me localizó el valor real de USED_UBLK de C06 (5651) en la salida en bruto del validar (/tmp/l8_c06.txt). No me redactó las respuestas
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica
