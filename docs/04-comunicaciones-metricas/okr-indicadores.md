# 🎯 OKR e Indicadores (Parte C)

## OKR del proyecto

> Los objetivos expresan resultados cualitativos que orientan el proyecto. Los resultados clave (KR) permiten verificar con datos si se alcanzaron. Los valores iniciales indicados son la línea base al comienzo del proyecto; deben confirmarse con los registros de ejecución.

### Objetivo 1: Entregar una solución de seguridad electrónica integrada, estable y apta para la operación del cliente.

| Resultado clave | Valor inicial | Meta | Cómo se mide |
|-----------------|:-------------:|:----:|--------------|
| KR1.1 Instalar y dejar operativos todos los componentes incluidos en el alcance (cámaras, sensores, red, rack y UPS). | 0 % instalado y probado | 100 % de los componentes del alcance instalados y probados | Componentes instalados y aprobados / total de componentes del alcance × 100. Verificación contra planos y listas de pruebas. |
| KR1.2 Completar satisfactoriamente las pruebas de integración con la central de monitoreo. | 0 pruebas aprobadas | 100 % de los casos de prueba definidos aprobados | Casos de prueba aprobados / casos de prueba ejecutados × 100; acta o registro de pruebas de punta a punta. |
| KR1.3 Completar siete días corridos de observación sin falsas alarmas atribuibles a la configuración del sistema. | 0 días de observación completados | 7 días corridos consecutivos sin falsas alarmas | Registro diario de eventos durante el período de observación; ante una falsa alarma atribuible al sistema, se analiza la causa y se reinicia el período según el criterio del proyecto. |

### Objetivo 2: Asegurar una puesta en marcha aceptada por el cliente y una transferencia que permita operar y mantener la solución.

| Resultado clave | Valor inicial | Meta | Cómo se mide |
|-----------------|:-------------:|:----:|--------------|
| KR2.1 Entregar y obtener aceptación de todos los entregables comprometidos. | 0 entregables aceptados | 100 % de los entregables aceptados por el responsable correspondiente y el cliente en la recepción | Entregables aceptados / total de entregables definidos en `entregables.md` × 100. Evidencia: revisión y acta de recepción. |
| KR2.2 Capacitar a todos los usuarios previstos y entregar la documentación operativa. | 0 % de usuarios capacitados; documentación no entregada | 100 % de los usuarios previstos capacitados y manuales entregados | Usuarios capacitados / usuarios previstos × 100; lista de asistencia y constancia de entrega de manuales. |
| KR2.3 Formalizar la recepción, garantía y traspaso de soporte. | Sin acta de recepción ni traspaso | Acta firmada y documentación de garantía y soporte entregada | Verificación de firma del acta, registro de garantías y constancia de transferencia de licencias y soporte. |

## Indicadores de seguimiento

> Los indicadores se controlan durante la ejecución. Los umbrales son criterios de alerta propuestos para el seguimiento y deben aplicarse sobre la línea base aprobada.

| ID | Categoría | Indicador | Fórmula | Fuente del dato | Frecuencia | Umbral (alerta) | Responsable | Se informa en (comunicación # del plan) |
|----|-----------|-----------|---------|-----------------|:----------:|-----------------|-------------|:----------------------------------------:|
| I1 | Cronograma | Desvío de cronograma (días hábiles) | Fecha real o pronosticada de fin − fecha planificada de fin. También se controla el desvío por hito: fecha real − fecha base. | `cronograma.md` y registro de seguimiento | Semanal; revisión diaria en actividades críticas | Alerta si un hito crítico se retrasa más de 1 día hábil o si la fecha pronosticada supera el 11/05/2027. | Renzo — Líder de proyecto | Reunión semanal de seguimiento e informe quincenal al sponsor (vincular con los ID del `plan-comunicaciones.md`). |
| I2 | Esfuerzo / costo | Desvío de esfuerzo respecto de la línea base | (Horas reales acumuladas − horas planificadas acumuladas) / horas planificadas acumuladas × 100. | `estimacion.md` y registro de horas reales | Semanal | Alerta si el esfuerzo real supera en más del 10 % al planificado para el mismo corte o si se proyecta consumir la reserva de 90 h. | Renzo — Líder de proyecto; cada responsable registra sus horas | Reunión semanal de seguimiento e informe quincenal al sponsor (vincular con los ID del `plan-comunicaciones.md`). |
| I3 | Avance de entregables | Porcentaje de entregables aceptados | Entregables aceptados / total de entregables planificados × 100. | `entregables.md`, listas de verificación y actas de aceptación | Semanal y en cada hito de aceptación | Alerta si un entregable crítico vence sin aceptación o si el avance aceptado queda por debajo del avance planificado. | Renzo — Líder de proyecto, con validación del dueño de cada entregable | Reunión semanal de seguimiento e informe quincenal al sponsor (vincular con los ID del `plan-comunicaciones.md`). |

## Relación con el plan

Los OKR expresan los resultados que el proyecto busca alcanzar; los indicadores permiten controlar durante la ejecución si el trabajo se mantiene encaminado hacia esos resultados.

- **EDT y entregables:** cada KR se verifica mediante uno o más paquetes de la EDT y los entregables asociados. El KR1.1 se relaciona principalmente con la infraestructura física (paquetes 2.1 a 2.6); el KR1.2, con la integración y pruebas (3.4); el KR1.3, con la observación sin falsas alarmas (3.5); y los KR2.1 a KR2.3, con documentación, capacitación y recepción (4.1 a 5.2).
- **Cronograma:** I1 compara las fechas reales y pronosticadas con la línea base de `cronograma.md`. Permite anticipar demoras en actividades críticas y evaluar si se mantiene la fecha planificada de finalización del 11/05/2027. La fecha comprometida con el cliente contempla la reserva de plazo hasta el 18/05/2027.
- **Esfuerzo:** I2 compara las horas efectivamente utilizadas con las horas previstas en `estimacion.md`. La línea base de trabajo es de 888 horas, con una reserva de contingencia de 90 horas; la reserva se controla por separado y no se considera esfuerzo consumido mientras no se utilice.
- **Avance:** I3 no mide solamente tareas iniciadas o terminadas: considera aceptados los entregables que cuentan con la verificación o aprobación correspondiente. Así evita informar como logrado un resultado que todavía no fue validado.
- **Comunicaciones:** los tres indicadores se revisan en la reunión semanal del equipo. Los desvíos relevantes, riesgos que requieran decisión y estado de hitos se elevan al sponsor en el informe quincenal. Durante el montaje, los avances e impedimentos de obra se coordinan además en la reunión diaria de 15 minutos entre Gabriel S. y el capataz.

> **Pendiente de consistencia documental:** los nombres «reunión semanal», «informe quincenal al sponsor» y «reunión diaria de obra» describen las comunicaciones previstas en la documentación del proyecto. Al completar `plan-comunicaciones.md`, reemplazar esta referencia por el identificador exacto de cada comunicación para que la columna «Se informa en» coincida con dicho plan.

---

*Área de Posgrado · Gestión de Proyectos · Especializaciones FIUNER · 2026*
