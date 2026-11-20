# Tesis
# Anticipación de períodos de baja disponibilidad de reservas hidráulicas en Colombia

## Descripción del proyecto

Este proyecto busca analizar si es posible anticipar los períodos de baja disponibilidad de reservas hidráulicas en Colombia mediante el uso de información histórica del sistema eléctrico y variables relacionadas con las condiciones climáticas.

Para desarrollar la investigación se integraron datos históricos de demanda eléctrica, reservas hidráulicas e índice ONI (*Oceanic Niño Index*), con el propósito de estudiar su comportamiento a lo largo del tiempo, identificar patrones y explorar posibles relaciones entre estas variables.

El proyecto se encuentra actualmente en una etapa de integración de datos y análisis exploratorio (EDA). A partir de los resultados obtenidos se definirán las variables predictoras, la metodología y los modelos de aprendizaje automático que se utilizarán posteriormente.

## Pregunta de investigación

**¿Es posible anticipar los períodos de baja disponibilidad de reservas hidráulicas en Colombia a partir del comportamiento histórico de la demanda eléctrica y las condiciones climáticas?**

La investigación busca determinar si el comportamiento pasado de la demanda eléctrica y las condiciones climáticas pueden aportar información útil para anticipar cambios en el nivel de llenado de los embalses.

El propósito es desarrollar un enfoque basado en datos que pueda aportar información complementaria para el análisis y la planificación del sector eléctrico colombiano.

## Objetivo general

Desarrollar un modelo basado en técnicas de análisis de datos y aprendizaje automático que permita anticipar períodos de baja disponibilidad de reservas hidráulicas en Colombia, considerando el comportamiento histórico de la demanda eléctrica y las condiciones climáticas.

## Datos utilizados

Para la investigación se construyó una base de datos integrada con frecuencia diaria, que reúne información de tres componentes principales:

| Fuente / componente | Información | Utilidad en la investigación |
|---|---|---|
| XM - Demanda eléctrica | Comportamiento diario de la demanda de energía del sistema eléctrico colombiano. | Identificar tendencias, variaciones y patrones de consumo que puedan aportar información al análisis de las reservas hidráulicas. |
| XM - Reservas hidráulicas | Volumen útil, capacidad útil, porcentaje de llenado y vertimientos de los embalses. | Analizar la disponibilidad histórica de las reservas y definir la variable que se busca anticipar. |
| Índice ONI | Indicador asociado al comportamiento de las temperaturas superficiales del océano Pacífico y al fenómeno ENSO. | Explorar la relación entre las condiciones climáticas, incluyendo El Niño y La Niña, y el comportamiento de las reservas hidráulicas. |

**Período de la base integrada:** 1 de enero de 2015 al 31 de octubre de 2026.

**Frecuencia:** diaria.

**Tamaño de la base:** 4.322 registros y 16 columnas, incluyendo la fecha.

> Nota: las variables climáticas ONI se originan en una medición de frecuencia mensual, por lo que su integración con información diaria requiere considerar adecuadamente su periodicidad.

## Variables disponibles

La base integrada contiene las siguientes variables:

### Variables de demanda eléctrica


`dem_total_mwh`: Demanda total diaria de energía, expresada en MWh.
`dem_media_mwh_h`: Demanda media por hora durante el día.
`dem_max_mwh_h`: Demanda máxima horaria del día.
`dem_min_mwh_h`: Demanda mínima horaria del día.
`hora_pico`: Hora en la que se presenta el pico de demanda.

Estas variables permiten estudiar cómo cambia la demanda eléctrica y evaluar si sus comportamientos históricos aportan información para anticipar los niveles futuros de las reservas hidráulicas.

### Variables de reservas hidráulicas


 `emb_volumen_util_kwh`: Volumen útil de energía almacenada en los embalses, expresado en kWh. 
 `emb_capacidad_util_kwh`: Capacidad útil de almacenamiento de los embalses, expresada en kWh. 
 `emb_llenado_pct`: Porcentaje de llenado de las reservas hidráulicas.
 `emb_vertimientos_kwh` : Energía asociada a los vertimientos, expresada en kWh.

Estas variables permiten estudiar la evolución de las reservas y construir una referencia para identificar períodos de menor nivel de llenado.

### Variables climáticas

 `oni` ( Valor del índice ONI.): Analizar las condiciones asociadas al fenómeno ENSO y su posible relación con las reservas hidráulicas. |
 `elnino`: Indicador binario asociado a la clasificación de El Niño utilizada en la base.
 `oni_rezago1m` | Variable ONI desplazada un mes.  (Explorar si las condiciones climáticas anteriores pueden aportar información sobre el nivel de llenado posterior.)

## ¿Qué hemos realizado hasta el momento?

### Integración de las fuentes de información

Se reunieron las fuentes de información de demanda eléctrica, reservas hidráulicas e índice ONI en una única base de datos.

Posteriormente, se organizó la información mediante una variable de fecha común, con el propósito de facilitar el análisis conjunto de las variables.

El resultado es el archivo:

`base_diaria_integrada.csv`

### 6.2. Revisión inicial de la calidad de los datos

Se realizó una primera revisión de la estructura de la base, teniendo en cuenta:

- Cantidad de registros y variables.
- Rango de fechas disponible.
- Existencia de fechas faltantes en el calendario.
- Cantidad de valores nulos por variable.
- Identificación de posibles problemas de disponibilidad de información.

En esta revisión se identificaron valores faltantes en algunas variables:

- Variables de reservas hidráulicas: 42 registros sin información.
- Variables relacionadas con el ONI: 31 registros sin información.
- Variables de demanda eléctrica: sin valores faltantes en la base integrada.

Estos registros deben revisarse antes de construir los modelos, ya que no se deben reemplazar automáticamente por cero ni asumir que representan una condición real del sistema.

###  Interpretación y visualización

Se buscará interpretar los resultados para identificar qué variables aportan mayor información al modelo y cómo se comporta su capacidad predictiva.

Como producto complementario, se contempla desarrollar un tablero de visualización que permita consultar:

- Evolución histórica de las reservas hidráulicas.
- Comportamiento de la demanda eléctrica.
- Condiciones climáticas.
- Períodos identificados como de baja disponibilidad.
- Resultados de las predicciones y sus horizontes de anticipación.

## Resultado esperado

Se espera desarrollar un enfoque predictivo que permita analizar y anticipar posibles períodos de baja disponibilidad de reservas hidráulicas en Colombia a partir de la información histórica disponible.

La investigación busca aportar una herramienta complementaria de análisis y apoyo a la toma de decisiones para el sector eléctrico, especialmente en actividades relacionadas con el seguimiento de las reservas y la planificación energética.

El proyecto no pretende reemplazar los modelos operativos de XM, sino explorar el valor que pueden aportar las técnicas de análisis de datos y aprendizaje automático al estudio del comportamiento de las reservas hidráulicas.

