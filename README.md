# LineUp – Puertos Argentinos

## Descripción

Proyecto de desarrollo de una herramienta para automatizar la consulta, el procesamiento y el seguimiento de operaciones de descarga de fertilizantes en puertos argentinos.

La solución utilizará información pública de **ISA Independent – Line Up** para identificar buques y operaciones, detectar cambios entre publicaciones y mantener una base de información histórica que permita analizar la evolución de las operaciones.

## Problema

La información sobre buques y cargas de fertilizantes se encuentra distribuida en fuentes externas y requiere tareas manuales de consulta, recopilación y seguimiento.

Esta modalidad dificulta mantener una visión actualizada de las operaciones y detectar cambios en fechas estimadas, cantidades, productos y empresas involucradas.

El proyecto busca automatizar esas tareas, centralizar la información y facilitar su análisis.

## Objetivo del MVP

Desarrollar un proceso automatizado que:

1. Consulte diariamente la información publicada por ISA Independent.
2. Identifique operaciones de descarga de fertilizantes en puertos argentinos.
3. Conserve los datos originales y normalice la información necesaria para su análisis.
4. Compare cada consulta con la información previamente almacenada.
5. Detecte nuevas operaciones, modificaciones, cambios de estado y desapariciones.
6. Mantenga una base con las operaciones actualmente publicadas y otra con el historial de cambios.
7. Actualice la información únicamente cuando existan diferencias.
8. Permita consultar los resultados mediante un dashboard de Power BI.

## Alcance funcional

El MVP contempla:

- **Ámbito geográfico:** puertos argentinos.
- **Categoría:** fertilizantes.
- **Tipo de operación:** descarga.
- **Fuente inicial:** ISA Independent – Line Up.
- **Frecuencia de consulta:** diaria.
- **Almacenamiento previsto:** SharePoint.
- **Visualización y análisis:** Power BI.

Se prestará especial atención a la identificación de operaciones por buque, producto, puerto, Shipper y cantidad, para distinguir correctamente las distintas líneas de una misma embarcación.

## Funcionamiento general

El flujo previsto es:

1. **Consulta:** obtención diaria de los datos publicados por ISA.
2. **Filtrado:** selección de las operaciones incluidas en el alcance.
3. **Procesamiento:** normalización de fechas, cantidades y datos necesarios para identificar cada operación.
4. **Comparación:** detección de diferencias respecto de la última consulta válida.
5. **Actualización:** registro de las operaciones vigentes y de los cambios detectados.
6. **Análisis:** disponibilidad de la información para su visualización en Power BI.

## Indicadores previstos

El dashboard permitirá analizar, entre otros indicadores:

- Cantidad de buques y operaciones.
- Cantidades informadas.
- Distribución por puerto.
- Distribución por producto.
- Distribución por Shipper.
- Estado operativo de las operaciones.
- Evolución de las altas, modificaciones y bajas.

Las unidades de medida y los criterios de consolidación de cantidades deberán validarse durante el desarrollo para evitar interpretaciones incorrectas o duplicaciones.

## Fuente de información

[ISA Independent – Line Up](https://www.isa-agents.com.ar/info/line_up_mndrn.php?lang=en)

Esta será la fuente inicial del proyecto. La posibilidad de incorporar otras fuentes públicas se contempla como una evolución futura.

## Tecnologías previstas

La arquitectura funcional contempla:

- **SharePoint:** almacenamiento de información actual e histórica.
- **Power BI:** visualización y análisis de datos.
- **Automatización:** consulta periódica, procesamiento y actualización de información.
- **HTML, CSS y JavaScript:** tecnologías a evaluar e incorporar durante el desarrollo, de acuerdo con los objetivos de aprendizaje del proyecto.

La selección e integración definitiva de las herramientas de automatización y procesamiento forman parte de las decisiones técnicas pendientes.

## Estado del proyecto

**Etapa actual: definición funcional y preparación del desarrollo.**

El alcance funcional se encuentra documentado en su versión 1.9. Las reglas de identificación de operaciones, normalización de fechas y cantidades, detección de cambios y conservación del historial constituyen la referencia para la implementación.

## Documentación

La especificación funcional completa se encuentra en:

[**Documento de alcance del proyecto – Versión 1.9**](docs/alcance.md)

Este documento describe en detalle las reglas de negocio, los criterios de identificación, las estructuras de almacenamiento, los estados de las operaciones y los casos de prueba previstos.

## Evolución futura

Una vez implementado y validado el MVP, se podrán evaluar nuevas funcionalidades:

- Incorporación de otras fuentes públicas de información.
- Comparación de datos entre distintas fuentes.
- Integración de estadísticas públicas de importación de fertilizantes.
- Seguimiento de noticias relevantes para el mercado.
- Desarrollo de nuevos indicadores y análisis de mercado.

Estas funcionalidades no forman parte del alcance inicial.

---

*Proyecto desarrollado en el marco de la formación en Vibe Coding de Coderhouse.*
