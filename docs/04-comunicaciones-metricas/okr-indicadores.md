# 🎯 OKR e Indicadores (Parte C)

> Este documento toma como línea base la EDT de 26 paquetes, los 5 entregables (E1–E5), la matriz RACI de la Tarea 4 y el Plan de Comunicaciones de la Tarea 5. Los OKR describen resultados; los indicadores permiten seguir su cumplimiento. Las horas se utilizan para controlar esfuerzo y evitar exponer valores comerciales.

## Línea base del proyecto

| Elemento | Línea base |
|----------|------------|
| Período de trabajo | 01/03/2027 al 11/05/2027 |
| Fecha comprometida con el cliente | 18/05/2027 |
| Esfuerzo estimado | 888 h |
| Reserva de contingencia | 90 h |
| Presupuesto total de esfuerzo | 978 h |
| EDT | 26 paquetes |
| Entregables | 5 entregables (E1 a E5) |
| Hitos | H1: 12/03 (ingeniería aprobada); H2: 20/04 (montaje terminado); H3: 05/05 (calibración sin falsas alarmas); H4: 10/05 (recepción). |

## OKR del proyecto

### O1 – Entregar un perímetro que el cliente pueda confiar desde el primer día

| ID | Resultado clave | Valor inicial | Meta | Periodicidad | Fuente | Responsable | Indicador |
|----|-----------------|:-------------:|:----:|--------------|--------|-------------|-----------|
| KR1.1 | Días corridos seguidos sin falsas alarmas al cierre de la observación (paquete 3.5). | 0 | 7 días | Diaria durante la Fase 3 | Registro de eventos del VMS y reporte de la central. | Gabriel N. | I7 |
| KR1.2 | Tiempo entre la detección y el aviso a la central, en todas las pruebas. | A determinar en pruebas iniciales | ≤ 30 segundos en el 100 % de las pruebas | En cada prueba (3.4 y 5.1) | Planilla de pruebas firmada con la central. | Gabriel N. | I7 |
| KR1.3 | Zonas críticas verificadas en el simulacro (5.1). | 0 % | 100 % | Una vez | Guion y acta del simulacro. | Gabriel N. | I6 |
| KR1.4 | Autonomía del sistema ante un corte de energía (prueba de UPS, 2.6). | A determinar en prueba inicial | ≥ 8 horas | Una vez | Acta de montaje con la prueba de la UPS. | Gabriel S. | I6 |

### O2 – Cumplir lo prometido en plazo y en esfuerzo

| ID | Resultado clave | Valor inicial | Meta | Periodicidad | Fuente | Responsable | Indicador |
|----|-----------------|:-------------:|:----:|--------------|--------|-------------|-----------|
| KR2.1 | Hitos aprobados con acta en la fecha de la línea base o antes. | 0 de 4 | 4 de 4 | En cada hito | Actas de hito. | Renzo | I2, I6 |
| KR2.2 | Acta de recepción firmada. | Sin acta | Acta firmada antes del 18/05/2027 (fecha comprometida). | Una vez (5.2) | Acta de recepción. | Renzo | I2 |
| KR2.3 | Horas totales consumidas. | 0 h | ≤ 978 h (888 h estimadas + 90 h de reserva). | Semanal | Partes de horas y parte de obra. | Renzo | I3, I4 |

### O3 – Dejar al cliente autónomo para operar el sistema

| ID | Resultado clave | Valor inicial | Meta | Periodicidad | Fuente | Responsable | Indicador |
|----|-----------------|:-------------:|:----:|--------------|--------|-------------|-----------|
| KR3.1 | Usuarios capacitados con acta. | 0 % | 100 % de los usuarios previstos (sereno y administración). | Una vez (4.3) | Planilla de asistencia y acta. | Lucía | I6 |
| KR3.2 | Satisfacción de los usuarios capacitados. | Sin medición | ≥ 8 sobre 10 | Una vez, al terminar la capacitación | Encuesta anónima. | Lucía | I10 |
| KR3.3 | Licencias y soporte del software a nombre del cliente. | No | Sí, antes del cierre. | Una vez (6.3) | Confirmación del proveedor del software. | Lucía | I6 |

Los tres objetivos responden a necesidades distintas del cliente: O1 asegura que el sistema funcione de manera confiable; O2 controla el cumplimiento contractual de plazo y esfuerzo; O3 procura que el cliente pueda utilizar y sostener la solución después de la recepción. Los KR miden resultados verificables y no la mera realización de actividades.

## Indicadores de seguimiento

Los umbrales se interpretan como semáforo: verde (situación controlada), amarillo (requiere atención) y rojo (alerta y acción correctiva).

| ID | Dimensión | Indicador | Fórmula / criterio de cálculo | Fuente | Frecuencia | Verde | Amarillo | Rojo (alerta) | Responsable | Se informa en |
|----|-----------|-----------|-------------------------------|--------|:----------:|:-----:|:--------:|---------------|-------------|----------------|
| I1 | Cronograma | Índice de cumplimiento del cronograma (SPI en horas). | Horas estimadas del trabajo realizado ÷ horas planificadas a la fecha según la línea base. | Tablero (avance por paquete) y línea base de la Tarea 4. | Semanal | ≥ 0,95 | 0,90 a 0,94 | < 0,90 | Renzo | C2, C4, C7 |
| I2 | Cronograma | Desvío de hitos. | Fecha prevista del hito − fecha de la línea base, en días hábiles. | Cronograma actualizado y actas de hito. | Semanal | ≤ 0 días | 1 a 3 días | ≥ 4 días (consume casi toda la reserva de plazo de 5 días). | Renzo | C4, C5, C7 |
| I3 | Esfuerzo | Índice de esfuerzo (CPI en horas). | Horas estimadas del trabajo realizado ÷ horas reales consumidas. | Parte semanal de horas del equipo y parte diario de obra. | Semanal | ≥ 0,95 | 0,85 a 0,94 | < 0,85 | Renzo | C2, C7 |
| I4 | Esfuerzo | Consumo de la reserva de contingencia. | Horas de reserva usadas ÷ 90 h, comparado con el avance (I5). | Registro de uso de la reserva en el seguimiento semanal. | Semanal | Consumo ≤ avance | Consumo > avance | Consumo > 75 % antes del Hito 3. | Renzo | C4, C7, C17 |
| I5 | Entregables | Avance de paquetes. | Paquetes aprobados por su Aprobador RACI ÷ paquetes que debían estar cerrados a la fecha. | Tablero: estado «Aprobado» de los 26 paquetes. | Semanal | 100 % | 90 a 99 % | < 90 % o un paquete crítico abierto. | Renzo | C2, C4 |
| I6 | Entregables | Entregables aceptados. | Entregables E1 a E5 con acta firmada ÷ entregables con fecha vencida. | Actas de hito y de recepción. | En cada hito | 100 % | Acta con observaciones menores | Entregable sin acta 5 días después de su fecha. | Renzo | C4, C5, C17 |
| I7 | Calidad (O1) | Calidad de detección. | Falsas alarmas por día durante la observación y tiempo de aviso a la central. | Registro de eventos del VMS y reporte de la central. | Diaria en la Fase 3 | 0 falsas alarmas y aviso ≤ 30 s | 1 falsa alarma (reinicia el conteo de 7 días). | > 1 por día o aviso > 30 s. | Gabriel N. | C2, C4, C11 |
| I8 | Recursos | Pico de asignación por persona. | Máximo de horas asignadas en un día ÷ 8 h, por persona. | Planilla de asignación de la Tarea 4. | Semanal | ≤ 100 % | 101 a 115 % en un solo día | > 115 % o más de 2 días seguidos. | Renzo | C2, C7, C8 |
| I9 | Riesgos | Riesgos de exposición alta abiertos. | Cantidad de riesgos con probabilidad × impacto ≥ 13 (escala 1 a 25) que permanecen abiertos. | Registro de riesgos en el tablero. | Semanal | 0 | 1, con plan y responsable | ≥ 2, o 1 sin plan o sin responsable. | Renzo (cada riesgo tiene su responsable). | C2, C4, C7 |
| I10 | Calidad (O3) | Satisfacción de usuarios. | Promedio de la encuesta de 1 a 10 al terminar la capacitación. | Encuesta anónima. | Una vez (4.3) | ≥ 8 | 6 a 7,9 | < 6 | Lucía | C13, C17 |

### Lectura de los indicadores I1 e I3

I1 (SPI) e I3 (CPI) aplican la lógica del valor ganado, medido en horas y no en pesos. Por ejemplo, si a una fecha el plan preveía 420 h de trabajo terminado y el trabajo realmente terminado equivale a 405 h estimadas, el SPI es 405 ÷ 420 = 0,96. Si para realizar ese trabajo se consumieron 436 h reales, el CPI es 405 ÷ 436 = 0,93: el proyecto está casi en fecha, pero consume más horas de las previstas.

## Relación entre indicadores y comunicaciones

Cada indicador tiene al menos una comunicación definida en `plan-comunicaciones.md`:

| Indicador | Comunicación(es) | Receptor principal / propósito |
|-----------|------------------|--------------------------------|
| I1 – SPI | C2, C4, C7 | Equipo semanal; sponsor quincenal; dirección de la integradora mensual. |
| I2 – Desvío de hitos | C4, C5, C7 | Sponsor y dirección en informes y revisiones de hitos. |
| I3 – CPI | C2, C7 | Equipo y dirección de la integradora. |
| I4 – Reserva | C4, C7, C17 | Sponsor, dirección y cierre final. |
| I5 – Avance de paquetes | C2, C4 | Equipo y sponsor. |
| I6 – Entregables aceptados | C4, C5, C17 | Sponsor, instancias de aceptación y cierre. |
| I7 – Calidad de detección | C2, C4, C11 | Equipo, sponsor y central de monitoreo. |
| I8 – Pico de asignación | C2, C7, C8 | Equipo, dirección y jefes de área. |
| I9 – Riesgos altos abiertos | C2, C4, C7 | Equipo, sponsor y dirección. |
| I10 – Satisfacción de usuarios | C13, C17 | Capacitación de usuarios y cierre del proyecto. |

El equipo revisa los indicadores aplicables cada lunes en **C2**. El sponsor recibe los indicadores de plazo, reserva, entregables y riesgos mediante **C4** y las revisiones de hito **C5**. La dirección de la integradora recibe los indicadores de plazo, esfuerzo, carga y riesgos mediante **C7**. La comunicación **C3** no informa indicadores: aporta datos diarios de obra que alimentan el cálculo de I1 e I3.

## Riesgos que se siguen con I9

Se utiliza una matriz de riesgos de 5 × 5: exposición = probabilidad × impacto (de 1 a 25); baja de 1 a 6, media de 7 a 12 y alta de 13 a 25. Cada riesgo tiene un responsable que lo actualiza en la reunión semanal.

| ID | Riesgo | Prob. | Impacto | P × I | Nivel | Responsable | Respuesta prevista |
|----|--------|:-----:|:-------:|:-----:|:-----:|-------------|--------------------|
| R1 | Demora en la entrega de equipos (camino crítico 2.1). | 3 | 4 | 12 | Medio | Renzo | Orden de compra el 12/03 con fecha comprometida; seguimiento semanal (C9). |
| R2 | Lluvias que detienen el zanjeo. | 3 | 3 | 9 | Medio | Gabriel S. | Ordenar frentes para trabajar bajo techo en días de lluvia; utilizar reserva de esfuerzo si corresponde. |
| R3 | Falsas alarmas que reinician la observación de 7 días. | 3 | 4 | 12 | Medio | Gabriel N. | Tercer ciclo de calibración cubierto por la reserva; revisión diaria del registro de eventos. |
| R4 | Demora del proveedor del software en la activación. | 2 | 3 | 6 | Bajo | Lucía | Licencias pedidas en 1.4 con cinco semanas de anticipación; ticket con prioridad. |
| R5 | Ausencia del líder en un paquete crítico (6.1, 1.7, 5.2). | 2 | 4 | 8 | Medio | Renzo | Lucía como respaldo de la documentación y del seguimiento semanal. |
| R6 | Base de videovigilancia sin inscribir antes de activar la grabación. | 2 | 3 | 6 | Bajo | Lucía | Dossier entregado al sponsor el 09/04 (C14), antes de la activación. |

Al inicio no hay riesgos de nivel alto, por lo que I9 comienza en verde. R1 y R3 tienen exposición 12, en el límite del nivel medio: si la probabilidad aumenta un punto, pasan a nivel alto, I9 cambia a amarillo y se informa al sponsor en el siguiente informe quincenal.

---

*Área de Posgrado · Gestión de Proyectos · Especializaciones FIUNER · 2026*
