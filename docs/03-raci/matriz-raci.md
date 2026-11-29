# 👥 Matriz RACI

> **R** = Responsable (ejecuta) · **A** = Aprobador (único por paquete) · **C** = Consultado · **I** = Informado  
> Los roles se basan en la estructura de la Tarea 2 y los paquetes corresponden a los 26 paquetes de la EDT de la Tarea 3.

## Roles del proyecto y personas

El proyecto opera como una **empresa integradora de tecnología y seguridad electrónica**: el equipo diseña la ingeniería, gestiona las compras, dirige y controla a los contratistas, configura y calibra los sistemas y conduce las pruebas y la transferencia al cliente. El zanjeo, la fabricación de sensores y la programación del software enlatado corresponden a actores externos.

Por su tipo, es una organización **basada en proyectos**; por su estructura, es **matricial fuerte**. Los integrantes pertenecen a áreas de la empresa y se asignan a la obra; el líder tiene autoridad sobre los recursos asignados, que entre tareas pueden atender otros proyectos.

| Rol / columna | Persona asignada | Responsabilidades principales | Cambio respecto de la Tarea 2 |
|---|---|---|---|
| **LP — Líder de proyecto** | Renzo | Planificación y línea base, compras y proveedores, seguimiento semanal, control de cambios (Nivel 3) e interlocución con la gerencia del cliente. | Sin cambios. |
| **INF — Infraestructura y redes** | Gabriel S. | Relevamiento, ingeniería de red y energía, contratación y supervisión de la cuadrilla, rack, UPS, conexionado y planos. | Sin cambios en el rol; la supervisión de la cuadrilla (2 h diarias) ahora figura con horas propias. |
| **SIS — Sistemas, software y documentación** | Lucía | Licencias y activación del software enlatado, aplicación y perfiles, manuales, capacitación y consolidación de la documentación del proyecto. | Ajustado: suma la consolidación de documentos de ingeniería y el traspaso de licencias y soporte para equilibrar la carga. |
| **DET — Detección, calibración y enlace** | Gabriel N. | Diseño de detección y cobertura, coordinación técnica con la central, calibración, pruebas de punta a punta y simulacro. | Se unificó el nombre del rol; en la Tarea 2 también aparecía como «calibración y seguridad». |
| **GER — Sponsor / gerencia del cliente** | Lic. Carlos Arismendi, director de seguridad del cliente | Aprueba los compromisos contractuales: plan (6.1), ingeniería y compras (1.7) y acta de recepción (5.2). Es consultado en zonas críticas, perfiles de usuario y simulacro. | Actor externo incorporado a la matriz. |
| **CUA — Cuadrilla de obra** | Capataz y cuatro operarios del contratista | Ejecuta zanjeo, cableado y montaje (2.2 a 2.4). El capataz recibe las órdenes de Gabriel S. y responde por los plazos. | Actor externo incorporado a la matriz. |
| **PSW — Proveedor del software** | Ingeniero de soporte técnico del proveedor | Soporte de la plataforma enlatada. Consultado en licencias (1.4), activación (3.1) y manuales (4.2); informado en compras y en el traspaso de soporte. | Actor externo incorporado a la matriz. |
| **PHW — Proveedor de hardware** | Responsable de logística y despacho del proveedor | Cadena de suministro. Consultado en ingeniería de energía (1.3) y recepción de equipos (2.1); informado de órdenes de compra y garantía. | Actor externo incorporado a la matriz. |
| **CEN — Central de monitoreo** | Jefe de operaciones de la central | Coordinación del enlace. Consultado en el protocolo (1.5), pruebas de punta a punta (3.4) y simulacro (5.1). | Actor externo incorporado a la matriz. |
| **USR — Usuarios del cliente** | Sereno y personal de administración del cliente | Consultados en zonas críticas, perfiles, manuales y simulacro; informados de la capacitación. | Actores externos incorporados a la matriz. |

Los cuatro roles internos mantienen una dedicación del **100 % durante los días en que trabajan en el proyecto**. Los actores externos participan según el régimen de cada paquete: la cuadrilla trabaja 8 h diarias durante la Fase 2; el sponsor tiene disponibilidad ejecutiva; el proveedor de software interviene a demanda; el proveedor de hardware coordina entregas; la central actúa como enlace técnico y los usuarios participan según el cronograma.

No se incorporan roles Scrum (Product Owner o Scrum Master): la Tarea 2 definió un ciclo híbrido sin esos roles. El cliente valida por hitos y la fase iterativa de calibración es conducida por DET. En esa fase, el líder actúa como líder servicial y remueve impedimentos con la central y el proveedor del software.

## Matriz

Columnas: **LP** Renzo · **INF** Gabriel S. · **SIS** Lucía · **DET** Gabriel N. · **GER** sponsor · **CUA** cuadrilla · **PSW** proveedor del software · **PHW** proveedor de hardware · **CEN** central de monitoreo · **USR** usuarios.  
**Esf. (h)** corresponde a las horas de esfuerzo de la Tarea 3; en los paquetes 2.2 a 2.4 se consideran las horas de la cuadrilla.

| ID (EDT) | Paquete de trabajo | Esf. (h) | LP | INF | SIS | DET | GER | CUA | PSW | PHW | CEN | USR | 1 A / ≥1 R |
|---|---|---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1.1 | Relevamiento del predio y zonas críticas | 16 | A | R | I | R | C | — | — | — | — | C | ✓ |
| 1.2 | Diseño de detección y cobertura de cámaras | 24 | A | C | C | R | I | — | — | — | — | — | ✓ |
| 1.3 | Ingeniería de red, canalizaciones y energía | 24 | A | R | C | C | — | — | — | C | — | — | ✓ |
| 1.4 | Confirmación de versión y compra de licencias | 8 | A | I | R | C | — | — | C | — | — | — | ✓ |
| 1.5 | Coordinación técnica con la central de monitoreo | 8 | A | — | C | R | I | — | — | — | C | — | ✓ |
| 1.6 | Pliego de montaje y contratación de la cuadrilla | 16 | A | R | — | I | — | C | — | — | — | — | ✓ |
| 1.7 | Presupuesto final, aprobación y órdenes de compra | 16 | R | C | R | C | A | — | I | I | — | — | ✓ |
| 2.1 | Recepción de equipos y licencias | 16 | R | A | I | I | — | — | I | C | — | — | ✓ |
| 2.2 | Zanjeo y canalizaciones | 192 | I | A | — | — | — | R | — | — | — | — | ✓ |
| 2.3 | Tendido de cableado exterior | 128 | I | A | — | — | — | R | — | — | — | — | ✓ |
| 2.4 | Postes y montaje de cámaras y sensores | 160 | I | A | — | C | — | R | — | — | — | — | ✓ |
| 2.5 | Instalación de rack y UPS | 8 | A | R | C | — | — | — | — | — | — | — | ✓ |
| 2.6 | Conexionado y prueba de comunicación | 16 | A | R | C | C | I | — | — | — | — | — | ✓ |
| 3.1 | Instalación y activación del VMS | 16 | I | C | R | A | — | — | C | — | — | — | ✓ |
| 3.2 | Configuración de app y perfiles de usuario | 16 | I | — | R | A | C | — | — | — | — | C | ✓ |
| 3.3 | Calibración de sensores en sitio | 32 | A | C | I | R | — | — | — | — | — | — | ✓ |
| 3.4 | Integración y pruebas con la central | 16 | A | — | C | R | I | — | — | — | C | — | ✓ |
| 3.5 | Observación de 7 días corridos sin falsas alarmas | 10 | A | — | I | R | I | — | — | — | I | — | ✓ |
| 4.1 | Planos conforme a obra | 8 | I | R | A | — | I | — | — | — | — | — | ✓ |
| 4.2 | Manuales de usuario y guía administrativa | 16 | A | C | R | C | — | — | C | — | — | C | ✓ |
| 4.3 | Capacitación de usuarios | 16 | A | — | R | C | I | — | — | — | — | I | ✓ |
| 5.1 | Simulacro de intrusión y prueba de autonomía | 16 | A | R | C | R | C | — | — | — | C | C | ✓ |
| 5.2 | Acta de recepción, garantía y traspaso de soporte | 8 | R | C | R | C | A | — | I | I | I | — | ✓ |
| 6.1 | Planificación del proyecto | 16 | R | C | C | C | A | — | — | — | — | — | ✓ |
| 6.2 | Seguimiento y control | 48 | R/A | I | I | I | I | — | — | — | — | — | ✓ |
| 6.3 | Cierre del proyecto | 8 | R/A | I | I | I | I | — | — | — | — | — | ✓ |

> ⚠️ **Verificación obligatoria:** los 26 paquetes tienen exactamente **1 A** y al menos **1 R**. Ningún paquete quedó sin Responsable y ningún paquete tiene dos Aprobadores.

### Criterio de asignación del Aprobador

Cada entregable tiene un dueño, que aprueba los paquetes que no ejecuta él mismo. Cuando el dueño también es Responsable, aprueba el líder de proyecto. Los tres compromisos contractuales los aprueba la gerencia del cliente.

| Entregable | Dueño | Quién aprueba |
|---|---|---|
| E1 — Ingeniería de detalle | Líder de proyecto | LP los paquetes 1.1 a 1.6; GER el 1.7 (ingeniería y órdenes de compra). |
| E2 — Infraestructura física | Infraestructura y redes | INF la obra de la cuadrilla (2.2 a 2.4) y la recepción de equipos (2.1); LP lo que ejecuta INF (2.5 y 2.6). |
| E3 — Sistema lógico | Detección y calibración | DET la activación del VMS y la app (3.1 y 3.2); LP lo que ejecuta DET (3.3 a 3.5). |
| E4 — Documentación | Sistemas y documentación | SIS los planos (4.1); LP lo que ejecuta SIS (4.2 y 4.3). |
| E5 — Recepción | Líder de proyecto | LP el simulacro (5.1); GER el acta de recepción (5.2). |
| Gestión | Líder de proyecto | GER el plan (6.1); LP el seguimiento y el cierre (R/A). |

## Análisis de carga de responsabilidades

| Rol | R | A | C | I | R + A | Horas de trabajo |
|---|---:|---:|---:|---:|---:|---:|
| LP — Líder de proyecto (Renzo) | 6 | 16 | 0 | 6 | 22 | 100 h |
| INF — Infraestructura y redes (Gabriel S.) | 7 | 4 | 7 | 3 | 11 | 118 h |
| SIS — Sistemas, software y documentación (Lucía) | 7 | 1 | 8 | 6 | 8 | 84 h |
| DET — Detección, calibración y enlace (Gabriel N.) | 7 | 2 | 9 | 4 | 9 | 106 h |
| GER — Sponsor (gerencia del cliente) | 0 | 3 | 3 | 9 | 3 | — |
| CUA — Cuadrilla de obra | 3 | 0 | 1 | 0 | 3 | 480 h |
| PSW — Proveedor del software | 0 | 0 | 3 | 3 | 0 | — |
| PHW — Proveedor de hardware | 0 | 0 | 2 | 2 | 0 | — |
| CEN — Central de monitoreo | 0 | 0 | 3 | 2 | 0 | — |
| USR — Usuarios del cliente | 0 | 0 | 4 | 1 | 0 | — |

```mermaid
xychart-beta
    title "Cantidad de paquetes por rol y por letra de la matriz"
    x-axis ["LP", "INF", "SIS", "DET", "GER", "CUA", "PSW", "PHW", "CEN", "USR"]
    y-axis "Cantidad de paquetes" 0 --> 25
    bar [22, 11, 8, 9, 3, 3, 0, 0, 0, 0]
```

- **El líder concentra las aprobaciones.** Renzo es Aprobador en 16 de los 26 paquetes. En la primera versión aprobaba todo lo interno (23 paquetes). Para evitar un cuello de botella, se delegó la aprobación en el dueño de cada entregable: Gabriel S. aprueba la obra de la cuadrilla y la recepción de equipos; Gabriel N., la activación del software y la app; y Lucía, los planos. Las aprobaciones rutinarias se tratan juntas en la reunión semanal.
- **La ejecución está pareja.** Los tres responsables técnicos tienen 7 paquetes como Responsable cada uno. Nadie concentra la ejecución.
- **El conteo de letras no mide el esfuerzo.** Renzo tiene más letras (R + A = 22), pero aprobar un paquete lleva minutos. En horas, la carga de los integrantes internos queda entre 84 y 118 horas durante el proyecto; por eso el análisis de dedicación considera horas por día y no solo la cantidad de letras.
- **Lucía tenía la menor carga.** Con 72 horas era la menos ocupada y no tenía tareas durante todo el período de calibración. Se le asignó la consolidación del documento de ingeniería (1.7) y el traspaso de licencias y soporte del software (5.2), tareas coherentes con su rol. Pasó a 84 horas.
- **Los actores externos tienen responsabilidades delimitadas.** La gerencia aprueba solo los tres compromisos contractuales y está informada en los hitos. La cuadrilla es Responsable de la obra pesada. Los proveedores, la central y los usuarios no ejecutan ni aprueban: se los consulta donde su conocimiento modifica el resultado.

## Asignación y dedicación

Cada integrante interno trabaja al **100 % (8 horas)** los días en que tiene tareas del proyecto. Para detectar sobreasignaciones se sumaron, día por día, las asignaciones de cada persona según el cronograma de la Tarea 3. Se agregó además la supervisión de Gabriel S. sobre la cuadrilla: aproximadamente 2 horas diarias, 30 horas en total.

| Integrante | Rol | Dedicación en días con tareas | Período | Paquetes | Carga promedio | Pico diario | ¿Sobreasignado? | Observaciones |
|---|---|---:|---|---|---:|---:|:---:|---|
| Renzo | LP | 100 % | Ingeniería (01/03 a 12/03) | 1.7, 6.1, 6.2 | 51 % | 113 % | Sí | Sobreasignado el 11/03 y 12/03: aprobación y órdenes de compra (1.7) más 1 h diaria de seguimiento (6.2). |
| Renzo | LP | 100 % | Montaje (15/03 a 20/04) | 2.1, 6.2 | 22 % | 26 % | No | Carga dentro de la capacidad. |
| Renzo | LP | 100 % | Calibración (21/04 a 05/05) | 6.2 | 13 % | 13 % | No | Carga dentro de la capacidad. |
| Renzo | LP | 100 % | Cierre (06/05 a 11/05) | 5.2, 6.2, 6.3 | 60 % | 113 % | Sí | Sobreasignado el 10/05: acta de recepción (5.2) más seguimiento (6.2). |
| Gabriel S. | INF | 100 % | Ingeniería (01/03 a 12/03) | 1.1, 1.3, 1.6 | 60 % | 100 % | No | Carga dentro de la capacidad. |
| Gabriel S. | INF | 100 % | Montaje (15/03 a 20/04) | 2.2, 2.3, 2.4, 2.5, 2.6 | 29 % | 125 % | Sí | Sobreasignado el 12/04: instalación de rack y UPS (2.5) mientras supervisa a la cuadrilla (2 h diarias). |
| Gabriel S. | INF | 100 % | Calibración (21/04 a 05/05) | 4.1 | 9 % | 100 % | No | Carga dentro de la capacidad. |
| Gabriel S. | INF | 100 % | Cierre (06/05 a 11/05) | 5.1 | 25 % | 100 % | No | Carga dentro de la capacidad. |
| Lucía | SIS | 100 % | Ingeniería (01/03 a 12/03) | 1.4 | 10 % | 100 % | No | Una sola tarea en la fase (1.4): subutilizada. |
| Lucía | SIS | 100 % | Montaje (15/03 a 20/04) | 3.1, 3.2, 4.2 | 26 % | 100 % | No | Carga dentro de la capacidad. |
| Lucía | SIS | 100 % | Calibración (21/04 a 05/05) | — | 0 % | 0 % | No | Sin tareas en el período: atiende otras obras de la empresa. |
| Lucía | SIS | 100 % | Cierre (06/05 a 11/05) | 4.3 | 50 % | 100 % | No | Carga dentro de la capacidad. |
| Gabriel N. | DET | 100 % | Ingeniería (01/03 a 12/03) | 1.1, 1.2, 1.5 | 50 % | 100 % | No | Carga dentro de la capacidad. |
| Gabriel N. | DET | 100 % | Montaje (15/03 a 20/04) | — | 0 % | 0 % | No | Sin tareas: espera el montaje para calibrar y atiende otras obras de la empresa. |
| Gabriel N. | DET | 100 % | Calibración (21/04 a 05/05) | 3.3, 3.4, 3.5 | 66 % | 100 % | No | Carga dentro de la capacidad. |
| Gabriel N. | DET | 100 % | Cierre (06/05 a 11/05) | 5.1 | 25 % | 100 % | No | Carga dentro de la capacidad. |

**Lectura de la dedicación.** Las cargas promedio son bajas: entre el 19 % (Lucía) y el 31 % (Gabriel S.) del período del proyecto. Esto no significa que sobre gente, sino que el proyecto no ocupa a nadie de forma exclusiva: cada integrante trabaja a tiempo completo en sus paquetes y, entre una tarea y otra, atiende otras obras de la empresa. Es lo esperable en una organización matricial. Lo relevante para el cronograma son los picos: se detectaron tres días por encima del 100 % (Renzo dos veces y Gabriel S. una vez).

## Ajustes al cronograma

| ID (EDT) | Duración original (d) | Duración ajustada (d) | Motivo del ajuste |
|---|---:|---:|---|
| 1.7 | 2 | 2 | Renzo llegaba al 113 % (presupuesto y órdenes de compra más seguimiento diario). Lucía consolida el documento de ingeniería (8 h) y Renzo realiza presupuesto y órdenes de compra (8 h). Sin el reparto, el paquete pasaba a 3 días y atrasaba el camino crítico. |
| 5.2 | 1 | 1 | Mismo caso el 10/05. Lucía realiza el traspaso de licencias y soporte del software (4 h) y Renzo el acta y la garantía (4 h). Sin el reparto, pasaba a 2 días. |
| 2.5 | 1 | 2 | Gabriel S. llegaba al 125 % porque supervisa el montaje de la cuadrilla (2 h por día). Con 6 h disponibles, el rack y la UPS llevan 2 días. Tiene 4 días de holgura, por lo que no mueve la fecha de fin. |
| 3.1, 3.2 y 4.2 | 2, 2 y 2 | 2, 2 y 2 | Sin cambio de duración: empiezan uno a tres días después porque dependen de 2.5. Lo absorben con su holgura (quedan con 5, 5 y 10 días). |
| 2.2, 2.3 y 2.4 | 6, 4 y 5 | 6, 4 y 5 | Sin cambio de duración. La supervisión de Gabriel S. pasa a figurar como horas propias (30 h) dentro de estos paquetes. |
| 6.2 | 45 | 45 | Sin cambio: una hora diaria de Renzo. Se tuvo en cuenta al sumar su carga en 1.7 y 5.2. |

### Comparación de escenarios

| Escenario | Duración | Fecha de fin | Esfuerzo del equipo | Días sobreasignados |
|---|---:|---|---:|---|
| Tarea 3 (sin revisar la dedicación) | 48 días | 10/05/2027 | 378 h | No detectados (sin descontar Jueves Santo). |
| Dedicación real, sin reasignar | 50 días | 13/05/2027 | 408 h | Se corrigen alargando 1.7 y 5.2 (camino crítico). |
| Dedicación real, con reasignación (adoptado) | 48 días | 11/05/2027 | 408 h | Ninguno. |

**Resultado.** La secuencia y el camino crítico no cambian y el proyecto mantiene sus 48 días hábiles. Se agregó el feriado de Jueves Santo (25/03), que la Tarea 3 no había descontado y que cae durante la espera de los equipos (camino crítico): la fecha de fin pasa del 10 al 11 de mayo de 2027. El esfuerzo del equipo sube de 378 a 408 horas porque la supervisión de la cuadrilla ahora figura con horas propias; el total del proyecto pasa de 858 a 888 horas. Como la red no cambió, la red de tareas y el camino crítico de la Tarea 3 siguen vigentes. Se actualizan las fechas a partir del 25/03 y, en particular, las de 2.5 (12/04 a 13/04), 3.1 (14/04 a 15/04), 3.2 (16/04 a 19/04) y 4.2 (20/04 a 21/04).

### Calendario real: feriados y días corridos

El cronograma se calcula en días hábiles: de lunes a viernes, 8 horas por día. Los fines de semana y los feriados no se trabajan, ni el equipo ni la cuadrilla.

| Fecha | Feriado | ¿Cae en día hábil? | Qué tarea interrumpe | En la Tarea 3 |
|---|---|:---:|---|---|
| Miércoles 24/03 | Día de la Memoria por la Verdad y la Justicia | Sí | Recepción de equipos (2.1, crítica) y cableado (2.3). | Ya descontado. |
| Jueves 25/03 | Jueves Santo (día no laborable) | Sí | Recepción de equipos (2.1, crítica) y cableado (2.3). | No estaba: se agrega ahora. |
| Viernes 26/03 | Viernes Santo | Sí | Recepción de equipos (2.1, crítica) y cableado (2.3). | Ya descontado. |
| Viernes 02/04 | Día del Veterano y de los Caídos en la Guerra de Malvinas | Sí | Recepción de equipos (2.1, crítica). | Ya descontado. |
| Sábado 01/05 | Día del Trabajador | No, cae sábado | Ninguna. | Sin efecto. |
| Martes 25/05 | Revolución de Mayo | Sí | Ninguna: el proyecto termina antes. | Sin efecto. |

**Días hábiles y días corridos.** Todas las tareas se cuentan en días hábiles, salvo el período de observación (3.5): el sistema queda funcionando las 24 horas, todos los días, y los 7 días sin falsas alarmas son corridos, fin de semana incluido (del 29/04 al 05/05). El control lo hace Gabriel N. en forma remota, unas 2 horas por día hábil.

| Plazo del proyecto (01/03 al 11/05/2027) | Días |
|---|---:|
| Días hábiles de trabajo | 48 |
| Fines de semana | 20 |
| Feriados en día laborable (24, 25 y 26/03 y 02/04) | 4 |
| **Total en días corridos** | **72** |

**Efecto del calendario.** Los feriados no cambian la cantidad de días de trabajo (48), pero alargan el plazo calendario. Respecto de la Tarea 3, el Jueves Santo agrega un día: la entrega pasa del 10 al 11 de mayo y el plazo, de 71 a 72 días corridos.

### Reserva de contingencia

Las 888 horas y los 48 días son la estimación más probable: el promedio de Delphi, confirmado con PERT. No incluyen margen para riesgos. Por eso se agrega una reserva de contingencia explícita, separada de las tareas y administrada por el líder de proyecto. Se usa solo si se concreta alguno de los riesgos identificados.

| Reserva | Cuánto | Riesgos que cubre | Resultado |
|---|---|---|---|
| Esfuerzo | 10 % del total: 90 h | Un tercer ciclo de calibración, retrabajos de obra por lluvia y demoras en la activación del software. | 888 h estimadas + 90 h de reserva = **978 h presupuestadas**. |
| Plazo | 5 días hábiles al final del proyecto | Variación en la entrega de los proveedores (PERT: ± 2,7 días) y una falsa alarma que reinicie los 7 días de observación. | Plan de trabajo: fin el 11/05/2027. Fecha comprometida con el cliente: **18/05/2027**. |

La reserva no se reparte entre las tareas, porque así se consume sin que nadie lo note. El equipo planifica con las fechas del cronograma y la reserva queda al final, entre la fecha planificada y la comprometida. Si el líder la usa, lo registra en el seguimiento semanal (6.2) e informa al sponsor.

**Riesgo que queda.** Renzo sigue siendo el recurso más crítico: es Responsable del primer y del último paquete del camino crítico. Si no puede trabajar esos días, el plan se atrasa. Lucía queda como respaldo para la documentación y el seguimiento semanal.

## Conclusiones y articulación con la Tarea 5

- **Rendición de cuentas clara.** Con un único Aprobador por paquete no hay dudas sobre quién responde ante el cliente por cada resultado, y el líder ya no concentra todas las aprobaciones.
- **Base del plan de comunicaciones.** Las columnas C e I de la matriz indican a quién consultar o informar en cada paquete. De ahí surgen los ritmos de comunicación de la Tarea 5: reunión diaria de 15 minutos en obra entre Gabriel S. y el capataz durante la Fase 2, reunión semanal de 45 minutos del equipo e informe quincenal al sponsor.
- **Base del análisis de interesados.** Los actores externos tienen una persona concreta y un grado de participación definido. Involucrar desde el inicio al sponsor y a los usuarios del cliente ayuda a que la recepción final sea un trámite y no una negociación.

## Referencias

- Apuntes de la cátedra: Recursos Humanos (organizaciones, roles y responsabilidades, matriz RACI, líder servicial y equipos Scrum), Interesados y Comunicación; Mapa conceptual de la Unidad III.
- Planilla de referencia de la cátedra: RACI, recursos y replanificación (Sistema de Gestión de Turnos Médicos).
- Ejemplo de lista de roles de un proyecto.
- Asana, «Matriz RACI» y «Roles y responsabilidades».
- Atlassian, «Scrum de scrums».
- Plantilla del repositorio del proyecto: `docs/03-raci/matriz-raci.md`.

---

*Área de Posgrado · Gestión de Proyectos · Especializaciones FIUNER · 2026*
