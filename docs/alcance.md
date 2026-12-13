# Alcance del Proyecto: LineUp de Fertilizantes – Puertos Argentinos

> **Versión:** 1.8  
> **Estado:** Borrador funcional consolidado  
> **Fecha de revisión:** 13/12/2026  
> **Fuente inicial:** ISA Independent – Line Up  
> **Objetivo:** automatizar la consulta, procesamiento, seguimiento y análisis de operaciones de descarga de fertilizantes en puertos argentinos.

---

## 1. Descripción del proyecto

El proyecto consiste en desarrollar una herramienta para obtener, procesar y mantener actualizada información pública sobre buques que transportan fertilizantes y realizan operaciones de descarga en puertos argentinos.

La solución consultará diariamente la información publicada por ISA Independent, identificará las operaciones que cumplen los criterios definidos y comparará los registros obtenidos con la última información almacenada.

Cuando se detecten altas, modificaciones, cambios de estado o bajas, el proceso actualizará una lista de SharePoint que contendrá el estado actual de las operaciones y otra lista destinada a conservar el historial de cambios.

La información será utilizada por Power BI para desarrollar un dashboard que permita consultar y analizar las operaciones por puerto, buque, producto, cantidad, estado operativo y Shipper.

La primera fuente de información será:

[ISA Independent – Line Up](https://www.isa-agents.com.ar/info/line_up_mndrn.php?lang=en)

La solución deberá estar preparada para incorporar nuevas fuentes de información en etapas posteriores.

## 2. Problema que busca resolver

La información sobre los buques que transportan fertilizantes hacia los puertos argentinos se encuentra publicada en fuentes externas y requiere tareas de consulta, recopilación, organización y seguimiento.

La actualización manual dificulta mantener una visión consolidada de las operaciones y detectar oportunamente los cambios que se producen en las fechas estimadas, cantidades, productos y empresas involucradas.

Además, una misma embarcación puede contener distintas líneas de información asociadas a diferentes Shippers. Por lo tanto, identificar una operación únicamente por buque puede provocar pérdida de información o consolidaciones incorrectas.

También puede suceder que una misma combinación de buque, producto, puerto, tipo de operación, Shipper y cantidad vuelva a aparecer en el Line Up en distintos momentos. Esto requiere distinguir cada aparición para evitar confundir operaciones diferentes o mantener registros que ISA ya dejó de publicar.

El proyecto busca automatizar este proceso, centralizar la información y facilitar su consulta y análisis, reduciendo las tareas manuales y mejorando la disponibilidad de información para el seguimiento del mercado de fertilizantes.

## 3. Objetivos

### 3.1. Objetivo general

Desarrollar un sistema automatizado de seguimiento de operaciones de descarga de fertilizantes en puertos argentinos, utilizando información pública de ISA Independent y almacenando los datos procesados para su posterior análisis.

### 3.2. Objetivos específicos

- Consultar diariamente la información publicada por ISA Independent.
- Identificar las operaciones correspondientes a fertilizantes en puertos argentinos.
- Filtrar las operaciones de descarga.
- Conservar los datos originales publicados por la fuente.
- Normalizar las fechas ETA, ETB y ETS, aplicando reglas de inferencia cuando la fuente no informe el año.
- Normalizar las cantidades para utilizarlas en la identificación de operaciones.
- Identificar nuevas operaciones, modificaciones, cambios de estado y desapariciones.
- Distinguir diferentes apariciones de una misma combinación de datos.
- Mantener una lista con el estado actual de las operaciones publicadas.
- Conservar un historial de los cambios detectados.
- Evitar actualizaciones innecesarias cuando no existan diferencias.
- Generar información confiable para su análisis mediante Power BI.

### 3.3. Criterios de éxito del MVP

El MVP se considerará funcional cuando pueda:

1. Consultar automáticamente la fuente una vez por día.
2. Identificar correctamente las operaciones incluidas en el alcance.
3. Normalizar las fechas aplicando las reglas definidas.
4. Normalizar las cantidades para construir las claves de identificación.
5. Comparar la información nueva contra la última versión almacenada.
6. Distinguir operaciones nuevas de modificaciones de operaciones existentes.
7. Detectar altas, modificaciones, cambios de estado y bajas.
8. Identificar una nueva aparición de una combinación previamente registrada.
9. Actualizar SharePoint únicamente cuando existan cambios en los datos operativos.
10. Conservar un historial que permita reconstruir qué cambió y cuándo.
11. Alimentar un dashboard de Power BI con indicadores por buque, operación, puerto, producto, cantidad, Shipper y estado.

---

## 4. Alcance funcional

### 4.1. Fuente de información

La fuente inicial será ISA Independent – Line Up.

El proceso deberá obtener una copia de la información publicada en cada consulta, conservando los valores originales antes de realizar transformaciones.

La estructura y el método de consulta deberán validarse durante el desarrollo. No se presupone que ISA disponga de una API ni que la estructura actual de su página permanezca inalterada.

### 4.2. Criterios de selección de operaciones

El proceso deberá identificar operaciones que cumplan simultáneamente con los siguientes criterios:

- **Ubicación:** puertos argentinos.
- **Categoría:** fertilizantes, identificados a través del campo `Cat` de ISA.
- **Tipo de operación:** descarga, identificado a través del campo `Ops.` de ISA.

Los valores concretos publicados por la fuente deberán relevarse y validarse durante el desarrollo para establecer las reglas de filtrado.

La identificación de puertos argentinos deberá basarse en una lista o criterio validado de puertos incluidos en el alcance.

### 4.3. Información a obtener de ISA

Se conservarán los campos originales publicados por la fuente:

| Campo ISA | Descripción |
|---|---|
| `Port` | Puerto |
| `Berth` | Muelle o sitio de atraque |
| `Vessel` | Nombre del buque |
| `Ops.` | Tipo de operación |
| `Cat` | Categoría |
| `Cargo` | Producto o carga |
| `Quantity` | Cantidad informada |
| `Dest/Orig.` | Destino u origen |
| `Area` | Área |
| `Shipper` | Empresa o entidad identificada como Shipper |
| `ETA` | Fecha estimada de llegada |
| `ETB` | Fecha estimada de atraque |
| `ETS` | Fecha estimada de salida |
| `Remarks` | Observaciones |

**Regla:** los campos originales deberán conservarse tal como los publica ISA. Las transformaciones y normalizaciones se realizarán en campos adicionales, sin sobrescribir los valores de origen.

### 4.4. Almacenamiento de información

La solución utilizará dos listas principales de SharePoint.

**Lista 1: `LineUpActual`**

Contendrá la última versión conocida de cada instancia de operación que se encuentre publicada por ISA y cumpla los criterios del proyecto.

Cada instancia se identificará mediante una clave única denominada `PKey`, construida a partir de una combinación de negocio (`PKeyBase`) y un identificador de instancia generado por el sistema (`IdInstancia`).

La PKeyBase incluirá los siguientes componentes:

- Tipo de operación.
- Buque.
- Producto.
- Puerto.
- Shipper.
- Cantidad.

Esta lista contendrá únicamente las operaciones que continúen publicadas y dentro del alcance.

Se deberá garantizar que una misma instancia de operación no genere registros duplicados en esta lista.

**Lista 2: `LineUpHistorialCambios`**

Conservará los eventos detectados entre consultas.

Se registrarán las altas, modificaciones, cambios de estado, cambios calculados, bajas y cambios de inclusión en el alcance.

La información histórica no se sobrescribirá. Se conservarán los valores anteriores y nuevos de los campos modificados, junto con la fecha y hora de detección.

El historial permitirá distinguir diferentes instancias de una misma PKeyBase, incluso cuando los seis componentes originales vuelvan a repetirse en otro momento.

**Registro técnico de ejecuciones**

Se recomienda disponer de un registro separado de las ejecuciones diarias, denominado `LineUpEjecuciones`, o utilizar un mecanismo equivalente de registro técnico de la herramienta de automatización.

Este registro permitirá conocer si cada consulta fue exitosa y completa, cuántos registros procesó y qué errores se produjeron. Es un control importante para evitar bajas incorrectas cuando la fuente no pudo consultarse correctamente.

La incorporación de una tercera lista de SharePoint para este propósito queda pendiente de definición técnica.

### 4.5. Frecuencia y actualización

El proceso realizará una consulta automática diaria a ISA.

La actualización de `LineUpActual` y `LineUpHistorialCambios` solamente se realizará cuando se detecten diferencias en los datos originales o en los resultados calculados, o cuando corresponda registrar una nueva alta o baja.

Cuando no existan cambios en la información operativa, no se modificarán esas dos listas ni se generarán eventos de historial.

El registro técnico de la ejecución, en cambio, podrá actualizarse en cada intento, incluso cuando no se detecten cambios en las operaciones.

---

## 5. Reglas de negocio y procesamiento

### 5.1. Identificación única de operaciones: PKey

La identificación de una operación deberá permitir distinguir entre:

- Una modificación de una operación que continúa publicada.
- Una operación que desapareció de ISA.
- Una nueva aparición de una combinación que ya había sido publicada anteriormente.
- Una operación cuyo volumen publicado cambió.
- Dos registros que ISA publica simultáneamente con los mismos componentes principales.

Para ello se utilizarán dos niveles de identificación.

#### 5.1.1. PKeyBase: combinación de negocio

Se construirá una clave denominada `PKeyBase`, concatenando los siguientes seis componentes:

`Ops. + Vessel + Cargo + Port + Shipper + Quantity`

La combinación representa:

- Tipo de operación.
- Buque.
- Producto.
- Puerto.
- Shipper.
- Cantidad.

La inclusión del Shipper permite distinguir las diferentes líneas de operación de una misma embarcación asociadas a distintas empresas.

La inclusión de Quantity permite distinguir operaciones de diferentes volúmenes, aun cuando coincidan los demás componentes.

Esto resulta especialmente importante cuando ISA inicialmente publica un buque completo con un volumen total y posteriormente desagrega esa operación entre distintos Shippers.

Por ejemplo:

**Primera publicación:**

| Buque | Producto | Shipper | Quantity |
|---|---|---|---:|
| Buque A | Urea | TBC | 30.000 |

**Publicación posterior:**

| Buque | Producto | Shipper | Quantity |
|---|---|---|---:|
| Buque A | Urea | Shipper 1 | 10.000 |
| Buque A | Urea | Shipper 2 | 10.000 |
| Buque A | Urea | TBC | 10.000 |

El proceso deberá interpretar esta situación como:

- Una `BAJA` del registro original de 30.000.
- Tres `ALTAS` correspondientes a las nuevas líneas de 10.000 cada una.

La incorporación de Quantity a la PKeyBase evita que el registro original de 30.000 se confunda con la nueva línea de 10.000 que también tiene Shipper `TBC`.

#### Normalización de componentes de PKeyBase

Para construir la PKeyBase se aplicarán los siguientes criterios:

- Eliminar espacios al comienzo y al final.
- Convertir los componentes de texto a mayúsculas.
- Unificar espacios consecutivos.
- Utilizar un separador consistente entre componentes.
- Evitar que el separador utilizado pueda generar colisiones con el contenido de los campos.
- Conservar los valores originales de ISA sin modificaciones.

**Normalización específica de Quantity**

El campo original `Quantity` deberá conservarse sin modificaciones.

Para construir la PKeyBase se utilizará un valor normalizado denominado `CantidadClave`, que deberá:

- Interpretar la cantidad numérica publicada por ISA.
- Unificar separadores de miles y decimales de acuerdo con el formato validado de la fuente.
- Eliminar diferencias meramente formales de representación.
- Conservar la precisión significativa del valor.
- Evitar redondeos que modifiquen el volumen identificado.

Por ejemplo, si ISA publica `30,000` y posteriormente `30000`, ambos valores deberán producir la misma CantidadClave cuando representen el mismo volumen.

La unidad de medida deberá verificarse antes de cerrar la implementación.

Si ISA utiliza diferentes unidades, la CantidadClave deberá incorporar la unidad normalizada o convertir los valores a una unidad común previamente definida.

No se deberán comparar cantidades correspondientes a unidades diferentes como si fueran equivalentes.

Hasta que la unidad esté validada, no se deberán convertir ni presentar automáticamente los valores como toneladas.

**Valores no numéricos de Quantity**

Si ISA informa expresamente `TBC` en Quantity, se utilizará el valor normalizado `TBC` como componente de la clave.

Si Quantity está vacío o no puede interpretarse, se utilizará un marcador `NOINF` para indicar que no se pudo determinar la cantidad.

En estos casos se deberá prestar especial atención a posibles colisiones de PKeyBase. Si existen dos o más registros con los mismos componentes y cantidad no determinada, no se deberán fusionar ni identificar automáticamente como una única operación.

La normalización se utilizará únicamente para construir la clave y comparar registros. Los datos originales se conservarán sin cambios.

#### 5.1.2. IdInstancia: identificador de cada aparición

Cada vez que se detecte una nueva instancia de una operación, el sistema deberá generar un identificador único denominado `IdInstancia`.

Este identificador será generado por el propio proceso, utilizando un identificador único (por ejemplo, un GUID).

El `IdInstancia` deberá cumplir las siguientes reglas:

- Se generará cuando se detecte una nueva operación que no tenga una instancia activa previamente identificada.
- Será único.
- No dependerá de las fechas estimadas publicadas por ISA.
- No cambiará mientras esa instancia continúe publicada.
- Se conservará aunque cambien ETA, ETB, ETS, cantidad, muelle u otros datos que no alteren la PKeyBase.
- Cuando la operación desaparezca y posteriormente vuelva a aparecer, se generará un nuevo `IdInstancia`, aunque la PKeyBase sea idéntica a una registrada anteriormente.

La cantidad sí forma parte de PKeyBase. Por lo tanto, si cambia la cantidad normalizada, se generará una nueva PKeyBase y se aplicará el procedimiento de baja y alta correspondiente.

#### 5.1.3. Construcción de la PKey definitiva

La clave definitiva de cada instancia será:

`PKey = PKeyBase + IdInstancia`

La PKey será el identificador único utilizado por `LineUpActual` y `LineUpHistorialCambios`.

El `IdInstancia` garantiza que una misma combinación de negocio pueda aparecer más de una vez a lo largo del tiempo sin que se confundan sus diferentes apariciones.

#### 5.1.4. Reglas de continuidad y repetición

Se aplicarán las siguientes reglas:

**A. La operación continúa publicada**

Si una PKeyBase aparece en consultas completas y exitosas consecutivas y existe una instancia activa asociada, se conservará el mismo IdInstancia.

Los cambios en las fechas estimadas, muelle, observaciones u otros campos que no formen parte de PKeyBase se considerarán modificaciones de esa misma instancia.

No se generará una nueva PKey por el simple cambio de mes o de año de las fechas estimadas.

**B. Cambia la cantidad normalizada**

Si ISA modifica la cantidad normalizada de una operación, cambia uno de los componentes de PKeyBase.

En consecuencia:

- La instancia anterior dejará de considerarse vigente.
- Se registrará una `BAJA` de la PKey anterior.
- Se generará un nuevo IdInstancia.
- Se construirá una nueva PKeyBase y una nueva PKey.
- Se registrará una `ALTA` para la nueva instancia.

Este criterio se aplicará incluso cuando los demás componentes de PKeyBase permanezcan iguales.

La decisión se fundamenta en que la cantidad representa un atributo de identificación relevante de la operación y, una vez informada junto con el Shipper, suele mantenerse estable por su vinculación con los Bill of Lading emitidos por el armador.

Si ISA informa una modificación de cantidad, el sistema no deberá asumir que se trata de una simple corrección del registro anterior: deberá tratarla como una nueva combinación de negocio.

**C. Cambia el Shipper pero se mantiene la cantidad**

Si cambia el Shipper y la cantidad se mantiene, también cambiará la PKeyBase, porque Shipper continúa formando parte de la clave.

En consecuencia, se registrará una `BAJA` de la instancia anterior y una `ALTA` de la nueva.

Esto permite conservar la trazabilidad de los cambios de titularidad o asignación comercial que puedan producirse durante la navegación, incluso cuando los Bill of Lading mantengan el mismo volumen.

**D. La operación desaparece de ISA**

Si una PKeyBase asociada a una instancia activa deja de aparecer en una consulta completa y exitosa de ISA:

- Se registrará una `BAJA`.
- Se retirará la instancia de `LineUpActual`.
- Se conservará su información en el historial.
- La instancia dejará de considerarse activa.

La ausencia en una única consulta completa y exitosa será suficiente para generar la baja. No se exigirá una segunda consulta de confirmación.

**E. La misma combinación vuelve a aparecer**

Si una PKeyBase que había sido dada de baja vuelve a aparecer en una consulta posterior:

- Se considerará una nueva aparición de la operación.
- Se generará un nuevo `IdInstancia`.
- Se construirá una nueva PKey.
- Se registrará una `ALTA`.
- Se incorporará un único registro a `LineUpActual`.

Esta regla se aplicará independientemente de que la nueva aparición ocurra en otro mes o en otro año.

Por lo tanto, una misma combinación de `Ops. + Vessel + Cargo + Port + Shipper + Quantity` podrá tener diferentes instancias históricas, pero cada instancia tendrá una PKey diferente.

**F. Cambia cualquier otro componente de PKeyBase**

Si cambia cualquiera de los componentes de la PKeyBase, se considerará que la combinación anterior dejó de existir y que apareció una nueva combinación.

Cuando la nueva combinación continúe cumpliendo los criterios del proyecto:

- Se registrará una `BAJA` de la instancia anterior.
- Se generará un nuevo `IdInstancia`.
- Se construirá una nueva PKey.
- Se registrará una `ALTA` para la nueva instancia.
- La nueva instancia reemplazará a la anterior en `LineUpActual`.

**G. La operación deja de cumplir los filtros**

Si el registro continúa publicado en ISA, pero deja de cumplir los criterios del proyecto, se registrará `FUERA_DE_ALCANCE` y se retirará de `LineUpActual`.

Si vuelve a cumplir los criterios en una consulta posterior, se registrará `REINGRESO_ALCANCE` y se generará un nuevo IdInstancia para esa nueva etapa de publicación dentro del alcance.

#### 5.1.5. Fechas de referencia e identificación cronológica

Se incorporará un campo adicional denominado `AnioReferenciaOperacion`.

Este campo se calculará utilizando el año de la fecha cronológicamente más antigua entre las fechas normalizadas ETA, ETB y ETS que se encuentren determinadas.

Su finalidad será facilitar la clasificación, consulta y análisis cronológico de las operaciones.

Reglas:

- Si existe al menos una fecha normalizada, se utilizará la más antigua.
- Si ninguna fecha puede determinarse, el campo quedará vacío.
- El año de referencia se actualizará cuando cambien las fechas normalizadas.
- Este campo no formará parte de la PKey ni de la PKeyBase.

**Justificación:** las fechas estimadas pueden modificarse durante el seguimiento de una operación. Por lo tanto, utilizar el año o la fecha estimada como componente de una clave provocaría cambios artificiales de identidad. La identificación de cada aparición debe depender del IdInstancia, que permanece inalterable durante todo su ciclo de publicación.

#### 5.1.6. Registros simultáneos con la misma PKeyBase

Puede suceder que ISA publique simultáneamente dos o más filas con idéntica PKeyBase.

Los seis componentes utilizados para construir la PKeyBase no serán suficientes, por sí solos, para determinar si se trata de registros duplicados o de operaciones diferentes.

En ese caso:

- Se deberán analizar los demás campos originales de ISA, como `Berth`, `Dest/Orig.`, `Area`, `ETA`, `ETB`, `ETS` y `Remarks`.
- Se deberá verificar si existe algún identificador adicional publicado por ISA que permita distinguir las operaciones.
- No se deberán fusionar ni eliminar registros automáticamente.
- Si no se puede establecer una correspondencia confiable, se marcará la situación en `ObservacionValidacion` y no se sincronizará automáticamente el grupo ambiguo hasta resolver su identificación.

Para el MVP se deberá verificar si ISA publica efectivamente más de una fila simultánea con la misma PKeyBase. Si sucede, será necesario definir un mecanismo adicional de discriminación antes de automatizar completamente ese escenario.

#### 5.1.7. Unicidad en SharePoint

La lista `LineUpActual` deberá tener configurada la unicidad de la columna `PKey`.

Cada instancia activa deberá ocupar una sola fila.

La PKeyBase podrá repetirse en distintos momentos históricos y, por lo tanto, podrá aparecer en diferentes registros de `LineUpHistorialCambios`.

La PKey definitiva nunca deberá repetirse.

### 5.2. Normalización de fechas

El proceso interpretará y normalizará las fechas ETA, ETB y ETS publicadas por ISA.

Se establece como regla de negocio que las tres fechas representan una secuencia cronológica de la operación:

**ETA ≤ ETB ≤ ETS**

Donde:

- **ETA:** llegada estimada del buque al puerto.
- **ETB:** atraque estimado del buque en el muelle.
- **ETS:** salida estimada del buque del muelle.

Los valores originales publicados por ISA deberán conservarse independientemente de las fechas normalizadas.

#### 5.2.1. Campos de fechas

Para cada fecha original se generará un campo normalizado:

| Campo original | Campo normalizado |
|---|---|
| `ETA` | `ETA_Normalizada` |
| `ETB` | `ETB_Normalizada` |
| `ETS` | `ETS_Normalizada` |

Los campos normalizados deberán almacenarse como fechas reales, no como texto.

También se generará un campo de motivo cuando no sea posible obtener una fecha normalizada:

- `ETA_MotivoSinFecha`
- `ETB_MotivoSinFecha`
- `ETS_MotivoSinFecha`

Se utilizarán los siguientes códigos:

| Código | Significado |
|---|---|
| `TBC` | ISA informa expresamente que la fecha está pendiente de confirmación (*To Be Confirmed*). |
| `NOINF` | No fue posible determinar la fecha de manera confiable. |

Cuando una fecha normalizada sea válida, el campo de motivo correspondiente quedará vacío.

#### 5.2.2. Reglas de interpretación

Se aplicarán las siguientes reglas:

1. **Fecha completa:** cuando ISA informe día, mes y año, se utilizará esa fecha directamente. No se modificará el año informado por la fuente.

2. **Fecha sin año con fechas completas disponibles:** cuando al menos una de las tres fechas informe día, mes y año, se utilizará como referencia para inferir el año de las fechas que solamente informen día y mes.

3. **Secuencia cronológica:** la inferencia deberá respetar ETA ≤ ETB ≤ ETS y contemplar los cambios de año calendario.

4. **Más de una fecha completa:** todas las fechas completas publicadas por ISA deberán ser compatibles entre sí. Las fechas parciales se inferirán tomando esas referencias y la secuencia cronológica.

5. **Ambigüedad:** si no existe una única inferencia razonable, no se asignará un año arbitrariamente. La fecha normalizada quedará vacía, el motivo será `NOINF` y se registrará la situación en `ObservacionValidacion`.

6. **Ninguna fecha informa el año:** si las tres fechas carecen de año, se considerarán válidos los meses que coincidan con el mes de la consulta o con alguno de los tres meses calendario siguientes. Se inferirá el año correspondiente y se verificará la secuencia cronológica.

7. **Fecha TBC:** cuando ISA publique expresamente `TBC`, se conservará ese valor original y no se intentará inferir una fecha. El campo normalizado quedará vacío y el motivo será `TBC`.

8. **Fecha ausente o ilegible:** cuando la fecha esté vacía, tenga un formato inválido o no pueda interpretarse, el campo normalizado quedará vacío y el motivo será `NOINF`.

9. **Inconsistencia cronológica:** cuando las fechas completas informadas por ISA contradigan la secuencia ETA ≤ ETB ≤ ETS, se conservarán los valores publicados y se registrará una inconsistencia. La operación quedará pendiente de clasificación.

#### 5.2.3. Criterio para inferir el año

Cuando exista al menos una fecha completa, el proceso buscará el año que permita ubicar las fechas parciales en la secuencia cronológica, tomando como referencia las fechas completas disponibles.

La inferencia deberá considerar el año de las fechas completas y los años calendario inmediatamente anterior y posterior, cuando corresponda.

Entre las alternativas que respeten la secuencia cronológica, se seleccionará la que resulte más próxima a las referencias completas. Si existen alternativas igualmente válidas y no puede resolverse la ambigüedad, se asignará `NOINF`.

Cuando ninguna fecha tenga año, se utilizará exclusivamente la ventana de cuatro meses definida en el punto anterior.

Esta regla busca evitar que el sistema asigne años arbitrarios o interprete una fecha de manera distinta sin fundamento suficiente.

#### 5.2.4. Cuándo se debe volver a inferir una fecha

La inferencia debe ser dinámica, pero no debe recalcularse innecesariamente en cada consulta.

Se aplicará el siguiente criterio:

- En la primera aparición de una operación, se normalizarán las tres fechas.
- Si ISA no modifica ninguno de los valores originales de ETA, ETB y ETS, se conservarán las fechas normalizadas previamente calculadas.
- El mero paso del tiempo o el cambio de mes de la consulta no provocará una nueva inferencia.
- Si ISA modifica cualquiera de las tres fechas originales, se volverán a evaluar conjuntamente ETA, ETB y ETS.
- Las fechas que ISA publique con día, mes y año se tomarán directamente.
- Las fechas que continúen sin año se volverán a inferir utilizando las fechas completas disponibles y la secuencia cronológica.
- Los valores `TBC` continuarán sin inferencia.
- Las fechas vacías, inválidas o que no puedan determinarse de manera confiable continuarán como `NOINF`.

Esto significa que un cambio en una sola fecha puede modificar la inferencia de las otras dos.

Las fechas inferidas se conservarán entre consultas mientras ISA no modifique ninguno de los valores originales ETA, ETB o ETS.

#### 5.2.5. Ejemplos de aplicación

**Ejemplo 1**

Primera publicación de ISA:

| Fecha | Valor original |
|---|---|
| ETA | 02/01/27 |
| ETB | 7-Jan |
| ETS | 10/01 |

Resultado:

| Fecha | Fecha normalizada |
|---|---|
| ETA | 02/01/2027 |
| ETB | 07/01/2027 |
| ETS | 10/01/2027 |

El año se obtiene de la fecha completa de ETA y se respeta la secuencia cronológica.

**Ejemplo 2**

En una publicación posterior, ISA modifica ETA y los otros valores continúan sin año:

| Fecha | Valor original |
|---|---|
| ETA | 05/01/27 |
| ETB | 10-Jan |
| ETS | 13/01 |

El proceso detecta que ETA fue modificada y vuelve a evaluar las tres fechas.

Resultado:

| Fecha | Fecha normalizada |
|---|---|
| ETA | 05/01/2027 |
| ETB | 10/01/2027 |
| ETS | 13/01/2027 |

**Ejemplo 3**

En una publicación posterior, ISA informa dos fechas completas:

| Fecha | Valor original |
|---|---|
| ETA | 06/01/27 |
| ETB | 11/01/27 |
| ETS | 14/01 |

Resultado:

| Fecha | Fecha normalizada |
|---|---|
| ETA | 06/01/2027 |
| ETB | 11/01/2027 |
| ETS | 14/01/2027 |

En este caso, ETA y ETB se utilizan directamente y el año de ETS se infiere a partir de ellas.

### 5.3. Clasificación del estado operativo

El proceso deberá calcular un campo denominado `EstadoOperacion`.

Este campo se determinará comparando las fechas normalizadas con una fecha de referencia correspondiente a la ejecución diaria.

La fecha de referencia deberá tomarse una sola vez al comienzo de cada ejecución, utilizando la zona horaria de Argentina (`America/Argentina/Buenos_Aires`). Todas las operaciones de una misma consulta deberán evaluarse con esa misma fecha.

Se utilizarán tres estados:

| Estado | Criterio |
|---|---|
| `EN CURSO` | Al menos una de las fechas normalizadas determinadas es igual o posterior a la fecha de referencia, sin inconsistencias cronológicas. |
| `FINALIZADA` | Las tres fechas están determinadas, las tres son anteriores a la fecha de referencia y respetan la secuencia cronológica. |
| `PENDIENTE` | No existe información suficiente para determinar el estado o se detecta una inconsistencia cronológica. |

#### Prioridad de clasificación

El orden de aplicación será:

1. Si existe una inconsistencia cronológica, la operación será `PENDIENTE`.
2. Si al menos una fecha determinada es igual o posterior a la fecha de referencia, la operación será `EN CURSO`.
3. Si las tres fechas están determinadas y son anteriores a la fecha de referencia, la operación será `FINALIZADA`.
4. En cualquier otro caso, será `PENDIENTE`.

La clasificación deberá recalcularse diariamente, incluso cuando ISA no haya modificado la información original.

Por ejemplo, si una operación continúa publicada por ISA con las siguientes fechas:

- ETA: 05/12/2026
- ETB: 07/12/2026
- ETS: 10/12/2026

Y la consulta se realiza el 13/12/2026, el sistema deberá clasificarla como `FINALIZADA`, siempre que las fechas estén determinadas y respeten la secuencia cronológica.

**Importante:** `FINALIZADA` significa que el período estimado de la operación ya transcurrió. No constituye una confirmación de que la descarga haya finalizado físicamente.

### 5.4. Estado de publicación

El estado de publicación será independiente del estado operativo.

Se utilizará un campo denominado `EstadoPublicacion`.

Los criterios serán:

| Estado | Criterio |
|---|---|
| `PUBLICADA` | La operación aparece en la última consulta completa y exitosa de ISA y cumple los criterios del proyecto. |
| `NO_PUBLICADA` | La operación había sido identificada anteriormente, pero ya no aparece en una consulta completa y exitosa de la fuente. |
| `FUERA_DE_ALCANCE` | La operación continúa apareciendo en ISA, pero dejó de cumplir alguno de los criterios definidos para el proyecto. |

#### Permanencia en LineUpActual

Una operación que figure como `FINALIZADA` deberá permanecer en `LineUpActual` mientras ISA continúe publicándola y siga cumpliendo los criterios del proyecto.

Por lo tanto:

- El cambio a `FINALIZADA` no genera una baja.
- La permanencia en `LineUpActual` depende de que la operación siga publicada y dentro del alcance.
- Solamente se retirará de `LineUpActual` cuando desaparezca de una consulta completa y exitosa o cuando deje de cumplir los criterios de inclusión.

#### Desaparición de una operación

Cuando una instancia previamente registrada no aparezca en una consulta completa y exitosa de ISA:

- Se registrará un evento `BAJA` en el historial.
- El estado de publicación pasará a `NO_PUBLICADA`.
- La instancia se eliminará de `LineUpActual`.
- Su información histórica y su IdInstancia se conservarán.

La desaparición se evaluará a nivel de instancia activa, utilizando la PKey y la correspondencia con la PKeyBase.

Una vez confirmada la baja, una nueva aparición de la misma PKeyBase deberá recibir otro IdInstancia.

La ausencia deberá verificarse contra la totalidad de la información obtenida de ISA, no solamente contra el conjunto de registros filtrados.

#### Cambio en un componente de PKeyBase

Cuando una combinación de negocio cambie alguno de los componentes de PKeyBase y la nueva combinación continúe cumpliendo los criterios del proyecto:

- La instancia anterior se considerará dada de baja.
- Se registrará una `BAJA` para la PKey anterior.
- Se generará una nueva instancia con un nuevo IdInstancia.
- Se registrará una `ALTA` para la nueva PKey.
- `LineUpActual` deberá contener únicamente la nueva instancia activa.

Esto incluye los cambios en Quantity y Shipper.

#### Operación que deja de cumplir los filtros

Si una operación continúa apareciendo en ISA, pero cambia su categoría, tipo de operación o ubicación de manera que deja de cumplir los criterios del proyecto:

- Se registrará un evento `FUERA_DE_ALCANCE`.
- Se retirará de `LineUpActual`.
- No se considerará una desaparición de la fuente.

Si una operación anteriormente identificada como `FUERA_DE_ALCANCE` vuelve a cumplir los criterios, se registrará un evento `REINGRESO_ALCANCE`, se generará un nuevo IdInstancia y volverá a incorporarse a `LineUpActual`.

#### Consulta incompleta o fallida

Una consulta fallida, incompleta o cuya integridad no pueda verificarse nunca deberá generar bajas automáticas.

En esos casos:

- No se considerará que las operaciones ausentes hayan desaparecido de ISA.
- No se ejecutará la reconciliación de bajas.
- Se conservará el último estado válido de `LineUpActual`.
- Se registrará el resultado de la ejecución y el motivo del inconveniente.

### 5.5. Historial de cambios

La lista `LineUpHistorialCambios` conservará los eventos detectados entre consultas.

Se utilizarán los siguientes tipos de evento:

| Evento | Descripción |
|---|---|
| `ALTA` | Se identifica una nueva instancia de operación que cumple los criterios del proyecto. |
| `MODIFICACION` | Cambia uno o más campos originales de ISA que no forman parte de PKeyBase, para una misma PKey. |
| `CAMBIO_ESTADO` | Cambia el estado operativo por el paso del tiempo, sin modificaciones en los campos originales. |
| `CAMBIO_CALCULADO` | Cambia un resultado calculado sin que exista una modificación de los campos originales que explique directamente el cambio. |
| `BAJA` | Una instancia previamente identificada desaparece de una consulta completa y exitosa de ISA o deja de tener vigencia por un cambio en un componente de PKeyBase. |
| `FUERA_DE_ALCANCE` | La operación continúa publicada, pero deja de cumplir los criterios del proyecto. |
| `REINGRESO_ALCANCE` | Una operación que había quedado fuera del alcance vuelve a cumplir los criterios. |

#### Reglas para registrar modificaciones

Cuando una instancia existente presente cambios en campos que no forman parte de PKeyBase:

- Se identificará el campo modificado.
- Se conservará el valor anterior.
- Se conservará el valor nuevo.
- Se registrará la fecha y hora de detección.
- Se mantendrán la PKey, PKeyBase e IdInstancia asociados a la operación.

Los cambios en los campos que integran PKeyBase, incluyendo Quantity y Shipper, no se registrarán como simples modificaciones de la misma instancia.

En esos casos se registrará una `BAJA` para la PKey anterior y una `ALTA` para la nueva PKey.

Una modificación de un campo original que no forme parte de PKeyBase puede provocar cambios en campos calculados. Por ejemplo, un cambio en ETA puede provocar una nueva inferencia de ETB y ETS.

En ese caso, el evento `MODIFICACION` deberá incluir tanto el cambio original como los resultados calculados derivados, evitando generar eventos duplicados por el mismo cambio.

El evento `CAMBIO_ESTADO` se utilizará cuando el estado operativo cambie únicamente por el paso del tiempo y no por una modificación de los datos originales.

El evento `CAMBIO_CALCULADO` se utilizará cuando cambien resultados derivados sin que exista una modificación de los campos originales, y el cambio no corresponda específicamente a una transición de estado operativo.

#### Información mínima del historial

Cada evento deberá permitir identificar:

- Identificador del evento.
- PKey de la instancia.
- PKeyBase.
- IdInstancia.
- Tipo de evento.
- Fecha y hora de detección.
- Identificador de la ejecución que lo generó.
- Campos modificados.
- Valores anteriores.
- Valores nuevos.
- Motivo del evento, cuando corresponda.
- URL de la fuente.

Los valores anteriores y nuevos podrán almacenarse como texto estructurado, por ejemplo JSON, siempre que puedan consultarse y recuperarse posteriormente.

#### Fecha de última modificación detectada

El campo `FechaUltimaModificacionDetectada` de `LineUpActual` se actualizará cuando se detecte un cambio significativo en los datos originales o calculados de la instancia.

No se modificará simplemente porque se haya realizado una nueva consulta diaria.

Un cambio de estado operativo provocado por el paso del tiempo sí constituye un cambio calculado y deberá actualizar esta fecha.

---

## 6. Estructura de datos

### 6.1. Campos originales

Los campos originales de ISA se conservarán al comienzo de `LineUpActual`, respetando sus nombres y valores de origen:

1. `Port`
2. `Berth`
3. `Vessel`
4. `Ops.`
5. `Cat`
6. `Cargo`
7. `Quantity`
8. `Dest/Orig.`
9. `Area`
10. `Shipper`
11. `ETA`
12. `ETB`
13. `ETS`
14. `Remarks`

### 6.2. Campos adicionales

A continuación se incorporarán los campos generados por el proceso:

| Campo | Descripción |
|---|---|
| `PKey` | Identificador único y definitivo de cada instancia de operación. |
| `PKeyBase` | Combinación normalizada de Ops., Vessel, Cargo, Port, Shipper y Quantity. |
| `IdInstancia` | Identificador único generado por el proceso para cada aparición continua de una operación. |
| `Cantidad_Normalizada` | Cantidad interpretada en formato numérico, cuando sea posible. |
| `CantidadClave` | Representación normalizada de Quantity utilizada en la construcción de PKeyBase. |
| `UnidadCantidad` | Unidad correspondiente a la cantidad, una vez validada. |
| `URLFuente` | URL de la fuente de información. |
| `ETA_Normalizada` | Fecha normalizada de llegada. |
| `ETB_Normalizada` | Fecha normalizada de atraque. |
| `ETS_Normalizada` | Fecha normalizada de salida. |
| `ETA_MotivoSinFecha` | Motivo por el cual no se obtuvo ETA normalizada. |
| `ETB_MotivoSinFecha` | Motivo por el cual no se obtuvo ETB normalizada. |
| `ETS_MotivoSinFecha` | Motivo por el cual no se obtuvo ETS normalizada. |
| `AnioReferenciaOperacion` | Año de la fecha normalizada más antigua disponible entre ETA, ETB y ETS. |
| `FechaPrimeraDeteccion` | Fecha y hora en que se identificó por primera vez esta instancia. |
| `EstadoOperacion` | Estado operativo calculado. |
| `EstadoPublicacion` | Estado de publicación de la operación. |
| `ObservacionValidacion` | Advertencias, inconsistencias o situaciones que requieren revisión. |
| `FechaUltimaModificacionDetectada` | Fecha y hora del último cambio significativo detectado. |

Los nombres de los campos son nombres funcionales. Durante la implementación podrán definirse nombres técnicos compatibles con SharePoint, manteniendo una correspondencia clara con los campos aquí especificados.

### 6.3. Tipos de datos

Como criterio inicial:

- Los campos originales de ISA deberán conservarse como texto, incluso cuando representen números o fechas.
- `PKey` deberá ser de tipo texto y tener valores únicos.
- `PKeyBase` deberá ser de tipo texto.
- `IdInstancia` deberá almacenar un identificador único.
- `Cantidad_Normalizada` deberá ser numérico.
- `CantidadClave` deberá ser texto.
- `UnidadCantidad` deberá utilizar valores normalizados.
- `AnioReferenciaOperacion` deberá ser numérico.
- Los campos normalizados ETA, ETB y ETS deberán ser de tipo fecha.
- Los campos de estado deberán utilizar valores controlados.
- Los campos de fecha y hora de detección deberán almacenar fecha y hora.
- Las observaciones y valores anteriores/nuevos deberán permitir conservar información textual suficiente para su auditoría.

La unidad de `Quantity` deberá verificarse antes de interpretar o presentar los valores como toneladas.

No se deberá asumir que la cantidad publicada representa toneladas sin validar previamente el significado y la unidad utilizados por ISA.

---

## 7. Dashboard de Power BI

La información de `LineUpActual` será utilizada para construir un dashboard que permita consultar las operaciones de descarga de fertilizantes en puertos argentinos.

### 7.1. Indicadores principales

El dashboard deberá incluir, como mínimo:

- Cantidad de buques.
- Cantidad de operaciones.
- Cantidad total informada, una vez validada su unidad.
- Cantidad de operaciones por puerto.
- Cantidad por producto.
- Cantidad por Shipper.
- Cantidad por estado operativo.
- Cantidad de operaciones publicadas y su evolución.

### 7.2. Dimensiones de análisis

La información deberá poder analizarse por:

- Puerto.
- Muelle.
- Buque.
- Producto o Cargo.
- Shipper.
- Tipo de operación.
- Cantidad.
- Estado operativo.
- Año de referencia de la operación.
- ETA.
- ETB.
- ETS.

### 7.3. Criterios de cálculo

Se deberán distinguir correctamente los siguientes conceptos:

- **Buques:** contar buques distintos, no registros.
- **Operaciones:** contar instancias únicas identificadas por PKey.
- **Cantidad:** sumar cantidades normalizadas de registros únicos, siempre que la unidad y el significado del campo estén validados.
- **Shipper:** conservarlo como dimensión independiente, sin consolidar registros de distintos Shippers por el hecho de corresponder al mismo buque.
- **Año de referencia:** utilizar `AnioReferenciaOperacion` para agrupar cronológicamente las operaciones, sin utilizarlo como identificador único.

No se deberán duplicar cantidades por errores de identificación o por agregaciones incorrectas.

El historial deberá permitir distinguir dos instancias de una misma PKeyBase que se hayan publicado en momentos diferentes.

### 7.4. Calidad de la información

El dashboard deberá permitir identificar situaciones que afecten la calidad de los datos, tales como:

- Fechas pendientes de confirmación (`TBC`).
- Fechas que no pudieron inferirse (`NOINF`).
- Cantidades pendientes de confirmación o interpretación.
- Inconsistencias cronológicas.
- Cantidades cuya unidad esté pendiente de validación.
- Colisiones de PKeyBase que requieran revisión.

Los indicadores de operaciones actuales deberán basarse en `LineUpActual`. El historial de cambios podrá utilizarse para análisis de evolución y trazabilidad.

---

## 8. Alcance del MVP

### 8.1. Incluido

El MVP incluirá:

1. Consulta diaria de ISA Independent.
2. Identificación de operaciones de descarga de fertilizantes en puertos argentinos.
3. Conservación de los campos originales.
4. Normalización de Quantity para la construcción de claves.
5. Construcción de PKeyBase.
6. Generación y persistencia de IdInstancia.
7. Construcción de PKey definitiva.
8. Detección de nuevas apariciones de combinaciones previamente registradas.
9. Detección de desapariciones y bajas.
10. Normalización de fechas ETA, ETB y ETS.
11. Clasificación del estado operativo.
12. Comparación contra la última información almacenada.
13. Detección de altas, modificaciones, cambios de estado y bajas.
14. Almacenamiento de información actual en SharePoint.
15. Registro histórico de cambios en SharePoint.
16. Dashboard de Power BI.
17. Registro técnico de ejecuciones y control de consultas incompletas o fallidas.

### 8.2. Fuera del MVP

No se incluirán inicialmente:

- Consulta en tiempo real.
- Confirmación física de la llegada, atraque o descarga de los buques.
- Proyecciones de importaciones o consumo.
- Integración con sistemas privados de operadores portuarios.
- Incorporación automática de múltiples fuentes externas.
- Análisis automático de noticias del mercado.
- Construcción de una plataforma pública de consulta.
- Automatización de decisiones comerciales.

---

## 9. Evolución futura

Una vez consolidado el MVP, la solución podrá ampliarse incorporando nuevas fuentes de información y funcionalidades analíticas.

Entre las posibles evoluciones se consideran:

- Incorporación de otros Line Up públicos.
- Comparación entre fuentes para identificar diferencias en la información publicada.
- Consulta de estadísticas públicas de importación de fertilizantes.
- Seguimiento de noticias relevantes para el mercado.
- Identificación de nuevas operaciones y modificaciones entre fuentes.
- Incorporación de datos históricos de importaciones.
- Análisis de evolución de volúmenes por producto, puerto y empresa.
- Integración de información con otros indicadores del mercado de fertilizantes.

Estas funcionalidades deberán tratarse como etapas posteriores y no deberán ampliar el alcance del MVP sin una definición específica.

---

## 10. Tecnologías y herramientas

La arquitectura tecnológica definitiva se determinará durante el desarrollo, considerando las restricciones de acceso, facilidad de implementación y herramientas disponibles.

Como punto de partida se consideran:

| Componente | Tecnología / herramienta | Función |
|---|---|---|
| Fuente de datos | ISA Independent | Publicación de Line Up. |
| Almacenamiento | Microsoft SharePoint | Información actual e historial de cambios. |
| Visualización | Microsoft Power BI | Dashboard de seguimiento y análisis. |
| Automatización | Por definir | Consulta diaria, procesamiento y actualización de SharePoint. |
| Desarrollo | Herramientas de Vibe Coding y programación asistida por IA | Construcción y prueba de los componentes del proyecto. |
| Documentación y control de versiones | GitHub | Conservación de documentación, código y contexto del proyecto. |

La utilización de Power Automate, scripts u otras herramientas de automatización deberá evaluarse durante el desarrollo.

La selección deberá considerar especialmente la posibilidad de consultar la fuente, procesar sus datos, comparar registros y actualizar SharePoint de forma confiable.

---

## 11. Consideraciones técnicas y validaciones pendientes

Los siguientes puntos deberán verificarse durante el desarrollo antes de dar por terminada la implementación.

### 11.1. Acceso y estructura de ISA

- Verificar cómo se obtiene la información publicada.
- Determinar si la consulta requiere algún mecanismo especial.
- Confirmar cómo se identifica el conjunto completo de registros.
- Verificar si existen páginas, secciones o bloques adicionales de información.
- Identificar qué sucede cuando la fuente no responde o modifica su estructura.
- Determinar si es posible detectar una consulta completa y exitosa.

No deberá asumirse que una respuesta sin error visible representa necesariamente la totalidad de la información.

### 11.2. Integridad de las consultas

Antes de utilizar una consulta para reconciliar registros, el proceso deberá verificar:

- Que se pudo acceder a la fuente.
- Que se obtuvo la estructura esperada.
- Que se recuperaron los registros disponibles.
- Que no quedaron páginas o bloques pendientes de lectura.
- Que se identificaron los campos necesarios.
- Que no existen problemas de integridad que impidan identificar las operaciones.

Si no se puede verificar la integridad de la consulta, no se deberán generar bajas.

### 11.3. Validación de filtros

Deberán validarse los valores que ISA utiliza para identificar:

- Puertos argentinos.
- Categoría de fertilizantes.
- Operaciones de descarga.

Los criterios deberán quedar documentados y ser modificables sin alterar las reglas de identificación de operaciones.

### 11.4. Validación de Quantity y CantidadClave

Se deberá comprobar:

- El significado exacto del campo `Quantity`.
- La unidad de medida utilizada por ISA.
- Si la cantidad representa toneladas métricas u otra unidad.
- Si la fuente utiliza diferentes formatos numéricos.
- Cómo se representan los separadores de miles y decimales.
- Si existen cantidades vacías, TBC u otros valores no numéricos.
- Si las cantidades se informan por línea de operación o por buque.

La normalización deberá garantizar que dos representaciones diferentes de una misma cantidad produzcan la misma CantidadClave.

No se deberán realizar conversiones ni redondeos que modifiquen la identidad de la operación.

Si ISA utiliza unidades diferentes, deberá definirse una unidad común o incluir la unidad normalizada como parte de CantidadClave.

### 11.5. Validación de PKeyBase e IdInstancia

Se deberá comprobar que la combinación:

`Ops. + Vessel + Cargo + Port + Shipper + Quantity`

identifique correctamente las combinaciones de negocio de las operaciones.

También deberá verificarse si ISA publica simultáneamente más de una fila con la misma PKeyBase.

Para ello:

- Se analizarán los demás campos originales de ISA.
- Se verificará si existe algún identificador adicional publicado por la fuente.
- Se comprobará si las filas representan operaciones distintas o registros duplicados.
- No se deberán eliminar ni fusionar registros automáticamente cuando la identificación no sea confiable.

Si se detecta una colisión de PKeyBase que no pueda resolverse:

- Se marcará el grupo en `ObservacionValidacion`.
- Se evitarán actualizaciones automáticas ambiguas para ese grupo.
- Se conservará el último estado válido almacenado.
- Se registrará la situación para su análisis.

El tratamiento de un grupo ambiguo no deberá impedir necesariamente que se procesen las demás operaciones que sí puedan identificarse de manera confiable.

### 11.6. Persistencia de IdInstancia

El sistema deberá conservar el mismo IdInstancia mientras la operación continúe apareciendo en consultas completas y exitosas consecutivas.

Cuando desaparezca de una consulta completa y exitosa:

- Se registrará la baja.
- Se cerrará el ciclo de publicación de esa instancia.
- Se retirará de `LineUpActual`.

Si vuelve a aparecer posteriormente con la misma PKeyBase, deberá generarse un nuevo IdInstancia.

El nuevo identificador no deberá depender del año ni de las fechas estimadas de la operación.

### 11.7. Persistencia de fechas inferidas

Se deberá garantizar que las fechas inferidas se conserven entre consultas cuando los valores originales ETA, ETB y ETS no hayan cambiado.

Cuando cualquiera de los valores originales cambie, deberá ejecutarse nuevamente la normalización conjunta de las tres fechas, según las reglas del punto 5.2.

La clasificación del estado operativo, en cambio, deberá recalcularse diariamente, independientemente de que las fechas originales hayan cambiado.

### 11.8. Cantidades y unidades para el dashboard

Se deberá verificar:

- Qué representa exactamente el campo `Quantity`.
- Cuál es su unidad de medida.
- Si las cantidades están informadas por línea de operación o por buque.
- Si existen registros en los que la cantidad se repita entre distintos Shippers.
- Cómo deben interpretarse valores vacíos o no numéricos.

Hasta completar estas validaciones, no deberán presentarse las cantidades como toneladas ni utilizarse agregaciones que puedan duplicar volúmenes.

### 11.9. Almacenamiento y actualización de SharePoint

Se deberán definir los tipos de datos definitivos, los nombres técnicos de las columnas y la estructura de las listas.

También deberá verificarse que el proceso pueda actualizar una instancia sin duplicarla y registrar el historial correspondiente.

La lógica de actualización deberá contemplar posibles fallas parciales. Por ejemplo, que se registre un evento en el historial, pero no llegue a actualizarse la lista actual.

Las operaciones de escritura deberán poder reintentarse sin generar eventos duplicados. Para ello se recomienda identificar cada ejecución y cada evento con un identificador único.

La columna `PKey` deberá configurarse para impedir valores duplicados.

### 11.10. Registro de ejecuciones

Se deberá definir dónde se conservará el resultado de cada ejecución diaria.

Como mínimo, el registro deberá permitir conocer:

- Identificador de ejecución.
- Fecha y hora de inicio y finalización.
- Fecha de referencia utilizada para clasificar estados.
- Resultado de la consulta.
- Cantidad de registros leídos.
- Cantidad de operaciones incluidas.
- Cantidad de altas, modificaciones y bajas.
- Cantidad de errores y advertencias.
- Cantidad de PKeyBase con colisiones.
- Motivo de una ejecución fallida o incompleta.

Este registro será independiente del historial de cambios de las operaciones.

### 11.11. Control de cambios en las reglas

Cuando se modifiquen las reglas de normalización, identificación o clasificación, deberá revisarse el impacto sobre los datos existentes.

No se deberán modificar silenciosamente resultados históricos por el simple hecho de cambiar una regla de procesamiento.

Cualquier reprocesamiento de información ya almacenada deberá estar identificado y dejar trazabilidad.

---

## 12. Casos de prueba y criterios de aceptación

Antes de considerar terminado el MVP, deberán validarse como mínimo los siguientes escenarios.

| Caso | Situación | Resultado esperado |
|---|---|---|
| 1 | Aparece una nueva PKeyBase que no tiene una instancia activa previa. | Se genera un nuevo IdInstancia, una PKey y un evento `ALTA`. |
| 2 | Una PKeyBase continúa apareciendo en consultas completas y exitosas consecutivas. | Se conserva el mismo IdInstancia y la misma PKey. |
| 3 | Cambian ETA, ETB o ETS, pero la PKeyBase continúa siendo la misma. | Se conserva el IdInstancia y se procesan los cambios como `MODIFICACION` o `CAMBIO_CALCULADO`. |
| 4 | Cambian las fechas estimadas y la operación pasa de un año a otro. | Se conserva la PKey mientras la operación continúe publicada. Se actualiza `AnioReferenciaOperacion` cuando corresponda. |
| 5 | Una operación de 30.000 con Shipper TBC se desagrega en tres líneas de 10.000. | Se genera `BAJA` para el registro de 30.000 y tres eventos `ALTA` para las nuevas líneas. |
| 6 | La misma PKeyBase reaparece después de una baja, dentro del mismo año. | Se genera un nuevo IdInstancia, una nueva PKey y un evento `ALTA`. |
| 7 | La misma PKeyBase reaparece después de una baja, en otro año. | Se genera un nuevo IdInstancia, una nueva PKey y un evento `ALTA`. |
| 8 | Cambia la cantidad normalizada y los demás componentes de PKeyBase se mantienen. | Se genera `BAJA` de la instancia anterior y `ALTA` de la nueva. |
| 9 | Cambia el Shipper y la cantidad se mantiene. | Se genera `BAJA` de la instancia anterior y `ALTA` de la nueva. |
| 10 | Cambia uno de los demás componentes de PKeyBase y la nueva combinación sigue dentro del alcance. | Se genera `BAJA` de la instancia anterior y `ALTA` de la nueva. |
| 11 | Una operación deja de cumplir los filtros, pero continúa publicada en ISA. | Se registra `FUERA_DE_ALCANCE` y se retira de `LineUpActual`. |
| 12 | Una operación vuelve a cumplir los filtros después de quedar fuera del alcance. | Se registra `REINGRESO_ALCANCE` y se genera un nuevo IdInstancia. |
| 13 | ISA publica simultáneamente dos filas con la misma PKeyBase. | Se analiza la información adicional y, si no es posible distinguirlas, se marca la colisión sin fusionar ni eliminar registros automáticamente. |
| 14 | Una operación desaparece de una consulta completa y exitosa. | Se genera `BAJA` y se retira la instancia de `LineUpActual`. |
| 15 | Una operación desaparece de una consulta incompleta o fallida. | No se genera ninguna baja automática. |
| 16 | Una consulta no presenta diferencias. | No se modifican `LineUpActual` ni `LineUpHistorialCambios`. |
| 17 | Cambia un campo que no forma parte de PKeyBase, como cantidad de observaciones o muelle. | Se genera `MODIFICACION` y se conservan el valor anterior y el nuevo. |
| 18 | Una operación pasa de `EN CURSO` a `FINALIZADA` por el paso del tiempo. | Se actualiza el estado y se genera `CAMBIO_ESTADO`. |
| 19 | Las tres fechas están completas y son anteriores a la fecha de referencia. | Se clasifica como `FINALIZADA`. |
| 20 | Existe una fecha TBC. | Se conserva TBC, la fecha normalizada queda vacía y el motivo es `TBC`. |
| 21 | Una fecha no puede interpretarse. | La fecha normalizada queda vacía y el motivo es `NOINF`. |
| 22 | Las fechas completas contradicen ETA ≤ ETB ≤ ETS. | Se registra la inconsistencia y el estado queda `PENDIENTE`. |
| 23 | Una fecha cambia y produce una nueva inferencia para las otras fechas. | Se recalculan las tres fechas y se registran los cambios correspondientes. |
| 24 | Se intenta incorporar una PKey ya existente en `LineUpActual`. | El proceso evita la duplicación y actualiza la instancia correspondiente. |
| 25 | ISA cambia únicamente la representación textual de Quantity, pero el valor normalizado es el mismo. | Se conserva la PKeyBase y no se genera una baja ni un alta. |
| 26 | Quantity está vacía o no puede normalizarse y existen registros con los mismos demás componentes. | Se identifica la posible colisión y no se fusionan registros automáticamente. |

---

## 13. Principios de funcionamiento

El desarrollo deberá respetar los siguientes principios:

1. **Conservar el origen:** los datos publicados por ISA no se sobrescriben con información normalizada o inferida.

2. **Separar datos originales y calculados:** las transformaciones deben realizarse en campos adicionales.

3. **No inventar información:** cuando una fecha o cantidad no pueda determinarse de manera confiable, deberá quedar identificada como pendiente o no inferible.

4. **Mantener trazabilidad:** todo cambio significativo deberá poder explicarse a partir de los valores anteriores, nuevos y la fecha de detección.

5. **Evitar falsas bajas:** una consulta incompleta o fallida nunca podrá utilizarse para concluir que una operación desapareció.

6. **Separar estados:** el estado operativo de una operación no determina si continúa publicada por ISA.

7. **Actualizar solamente ante diferencias:** las listas operativas no deben modificarse innecesariamente en cada consulta.

8. **Distinguir apariciones:** una misma PKeyBase puede tener diferentes instancias históricas, cada una con su propio IdInstancia y PKey.

9. **No utilizar fechas estimadas como identidad:** las fechas pueden cambiar durante la vida de una operación. La identidad debe mantenerse estable mientras la instancia continúe publicada.

10. **Utilizar Quantity como componente de identidad:** un cambio en la cantidad normalizada genera una nueva PKeyBase y, por lo tanto, una baja y un alta.

11. **Evitar duplicados en el estado actual:** `LineUpActual` debe contener una sola fila por instancia activa.

12. **Diseñar para evolucionar:** la solución deberá permitir incorporar nuevas fuentes y funcionalidades sin tener que reconstruir el modelo de datos desde cero.

---

## 14. Glosario

| Concepto | Definición |
|---|---|
| Line Up | Listado de buques y operaciones portuarias publicado por una fuente de información. |
| ETA | Estimated Time of Arrival. Fecha estimada de llegada al puerto. |
| ETB | Estimated Time of Berthing. Fecha estimada de atraque en el muelle. |
| ETS | Estimated Time of Sailing. Fecha estimada de salida del muelle. |
| Shipper | Empresa o entidad identificada por la fuente en relación con una línea de operación. |
| Quantity | Cantidad informada por ISA para una línea de operación. |
| Cantidad_Normalizada | Valor numérico obtenido a partir del campo Quantity. |
| CantidadClave | Representación normalizada de Quantity utilizada para construir PKeyBase. |
| PKeyBase | Combinación normalizada de Ops., Vessel, Cargo, Port, Shipper y Quantity. |
| IdInstancia | Identificador único generado por el sistema para cada aparición continua de una operación. |
| PKey | Clave definitiva construida a partir de PKeyBase e IdInstancia. |
| AnioReferenciaOperacion | Año correspondiente a la fecha normalizada cronológicamente más antigua disponible. |
| TBC | To Be Confirmed. Valor pendiente de confirmación según ISA. |
| NOINF | No inferible. Valor que no pudo determinarse de manera confiable. |
| EstadoOperacion | Clasificación del estado temporal estimado de la operación. |
| EstadoPublicacion | Clasificación de la presencia de la operación en la fuente y su pertenencia al alcance. |
| Alta | Incorporación de una nueva instancia de operación al conjunto de registros. |
| Modificación | Cambio en uno o más campos de una instancia existente que no forman parte de PKeyBase. |
| Baja | Retiro de una instancia que dejó de aparecer en una consulta completa y exitosa de la fuente o cuya combinación de identificación dejó de estar vigente. |
| Fuera de alcance | Operación que continúa publicada, pero dejó de cumplir los criterios del proyecto. |
| Reingreso al alcance | Operación que vuelve a cumplir los criterios después de haber quedado fuera del alcance. |

---

**Fin del documento.**
