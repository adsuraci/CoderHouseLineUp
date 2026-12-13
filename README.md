# LineUp - Puertos Argentinos

## 1. Descripción del proyecto

Desarrollo de una herramienta para automatizar la consulta, el procesamiento y el seguimiento de operaciones de descarga de fertilizantes en puertos argentinos.

El proyecto utilizará información pública de **ISA Independent – Line Up** para identificar buques y operaciones, detectar cambios entre publicaciones y mantener una base de información actualizada e histórica que permita analizar la evolución de las operaciones.

La información procesada se almacenará en SharePoint y estará disponible para su consulta y análisis mediante un dashboard de Power BI.

## 2. Problema que busca resolver

La información sobre buques y cargas de fertilizantes se encuentra publicada en fuentes externas y requiere tareas manuales de consulta, recopilación, organización y seguimiento.

Esta modalidad dificulta mantener una visión consolidada y actualizada de las operaciones, así como detectar oportunamente cambios en fechas estimadas, cantidades, productos y empresas involucradas.

Además, una misma embarcación puede contener diferentes líneas de operación asociadas a distintos Shippers, lo que requiere mecanismos de identificación que eviten duplicaciones y permitan conservar la trazabilidad de cada operación.

El proyecto busca automatizar estas tareas, centralizar la información y facilitar su análisis para mejorar el seguimiento de los movimientos de fertilizantes en los puertos argentinos.

## 3. Objetivos del proyecto

### 3.1. Objetivo general SMART

Desarrollar, al finalizar la capacitación, una solución automatizada que obtenga diariamente información pública sobre operaciones de descarga de fertilizantes en puertos argentinos, procese y clasifique las operaciones según sus fechas estimadas de arribo, atraque y salida, actualice una lista de SharePoint conservando el estado actual y el historial de cambios, y permita visualizar y analizar la información mediante un dashboard de Power BI.

### 3.2. Desglose SMART

| Criterio | Aplicación al proyecto |
|---|---|
| **S – Específico** | Automatizar el seguimiento de operaciones de descarga de fertilizantes en puertos argentinos, utilizando información pública de ISA Independent. |
| **M – Medible** | Verificar la consulta, el filtrado, el procesamiento y la clasificación de las operaciones; la actualización de SharePoint y la visualización de resultados en Power BI. |
| **A – Alcanzable** | Utilizar una fuente pública de información y herramientas tecnológicas disponibles, desarrollando la solución de manera incremental. |
| **R – Relevante** | Centralizar información del movimiento de fertilizantes y facilitar su seguimiento, consulta y análisis. |
| **T – Temporal** | Alcanzar un MVP funcional al finalizar la capacitación de Vibe Coding. |

### 3.3. Objetivos específicos

1. Obtener diariamente los registros de operaciones publicados por ISA Independent.
2. Filtrar exclusivamente puertos argentinos, operaciones de descarga y categoría fertilizantes.
3. Interpretar y normalizar las fechas ETA, ETB y ETS, contemplando valores pendientes de confirmación (TBC).
4. Clasificar las operaciones según su estado: EN CURSO, FINALIZADA o PENDIENTE.
5. Automatizar la actualización diaria de SharePoint, conservando los campos originales.
6. Registrar altas, modificaciones, cambios de estado y desapariciones de operaciones.
7. Construir un dashboard de Power BI con indicadores de operaciones, buques y cantidades por puerto, producto, Shipper y estado.

## 4. Alcance del MVP

La primera versión del proyecto contempla:

- **Ámbito geográfico:** puertos argentinos.
- **Categoría:** fertilizantes.
- **Tipo de operación:** descarga.
- **Fuente inicial:** ISA Independent – Line Up.
- **Frecuencia de consulta:** diaria.
- **Almacenamiento:** SharePoint.
- **Visualización y análisis:** Power BI.

El proceso deberá conservar los datos originales de la fuente, normalizar las fechas y cantidades necesarias para su análisis, identificar cada operación y detectar diferencias entre consultas.

Se utilizarán dos estructuras principales de almacenamiento:

- `LineUpActual`: información de las operaciones que continúan publicadas y dentro del alcance.
- `LineUpHistorialCambios`: registro histórico de altas, modificaciones, cambios de estado y bajas.

La actualización de estas estructuras se realizará únicamente cuando existan diferencias en los datos originales o calculados.

Se prestará especial atención a la identificación de operaciones por tipo de operación, buque, producto, puerto, Shipper y cantidad, para distinguir correctamente las distintas líneas de una misma embarcación.

## 5. Funcionamiento general

El flujo previsto de la solución es:

1. **Consulta:** obtención diaria de los datos publicados por ISA.
2. **Filtrado:** selección de operaciones de descarga de fertilizantes en puertos argentinos.
3. **Procesamiento:** conservación de los datos originales y normalización de fechas, cantidades y campos necesarios para identificar cada operación.
4. **Clasificación:** determinación del estado operativo según las fechas estimadas.
5. **Comparación:** identificación de diferencias respecto de la última consulta completa y exitosa.
6. **Actualización:** registro de las operaciones vigentes y de los cambios detectados.
7. **Análisis:** disponibilidad de la información para su visualización mediante Power BI.

## 6. Indicadores previstos

El dashboard permitirá analizar, entre otros indicadores:

- Cantidad de buques.
- Cantidad de operaciones.
- Cantidades informadas.
- Distribución por puerto.
- Distribución por producto.
- Distribución por Shipper.
- Estado operativo de las operaciones.
- Evolución de las altas, modificaciones y bajas.

Las unidades de medida y los criterios de consolidación de cantidades deberán validarse durante el desarrollo para evitar interpretaciones incorrectas o duplicaciones.

## 7. Tecnologías y herramientas

Las tecnologías previstas para el proyecto son:

| Tecnología / herramienta | Aplicación |
|---|---|
| **ISA Independent** | Fuente pública de información sobre operaciones portuarias. |
| **HTML** | Estructura de los componentes web del proyecto. |
| **CSS** | Presentación y diseño de la interfaz. |
| **JavaScript** | Desarrollo de la lógica de programación y procesamiento de información. |
| **SharePoint** | Almacenamiento de operaciones actuales e historial de cambios. |
| **Power BI** | Visualización, indicadores y análisis de información. |
| **GitHub** | Repositorio del proyecto, documentación y control de versiones. |
| **Herramientas de IA** | Asistencia durante el desarrollo, análisis, programación y revisión del código. |

La herramienta específica para automatizar la consulta diaria y la integración con SharePoint deberá definirse durante el desarrollo, considerando las posibilidades técnicas y las herramientas disponibles.

## 8. Límites del proyecto

### Incluido en el MVP

- Consulta diaria de ISA Independent.
- Seguimiento de operaciones de descarga de fertilizantes en puertos argentinos.
- Normalización de fechas y cantidades.
- Identificación de operaciones y detección de cambios.
- Almacenamiento de información actual e histórica.
- Clasificación del estado operativo.
- Dashboard de seguimiento y análisis en Power BI.

### Fuera del MVP

- Consulta en tiempo real.
- Confirmación física de la llegada, atraque o finalización de descarga de los buques.
- Proyecciones de importaciones o consumo.
- Integración con sistemas privados de operadores portuarios.
- Incorporación automática de múltiples fuentes externas.
- Análisis automático de noticias del mercado.
- Construcción de una plataforma pública de consulta.
- Automatización de decisiones comerciales.

Estas funcionalidades podrán evaluarse como evoluciones futuras, una vez implementado y validado el MVP.

## 9. Fuente de información

[ISA Independent – Line Up](https://www.isa-agents.com.ar/info/line_up_mndrn.php?lang=en)

Esta será la fuente inicial del proyecto. La posibilidad de incorporar otras fuentes públicas se contempla como una evolución posterior.

## 10. Estado del proyecto

**Etapa actual: definición funcional y preparación del desarrollo.**

El alcance funcional se encuentra documentado en su versión 1.9.

Las reglas de identificación de operaciones, normalización de fechas y cantidades, detección de cambios y conservación del historial constituyen la referencia para la implementación.

El siguiente paso es avanzar con la construcción incremental de la solución, validando cada componente durante el desarrollo.

## 11. Documentación del proyecto

La especificación funcional completa se encuentra en:

[**Documento de alcance del proyecto – Versión 1.9**](docs/alcance.md)

Este documento describe en detalle:

- Reglas de negocio.
- Criterios de identificación de operaciones.
- Normalización de fechas y cantidades.
- Clasificación de estados.
- Estructuras de almacenamiento.
- Historial de cambios.
- Casos de prueba y criterios de aceptación.
- Validaciones técnicas pendientes.

---

*Proyecto desarrollado en el marco de la formación en Vibe Coding de Coderhouse.*
