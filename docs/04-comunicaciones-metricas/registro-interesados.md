# 📇 Registro de Interesados (Parte A)

> Registro basado en la matriz RACI de la Tarea 4 y ampliado con los actores internos y externos identificados en la Tarea 5. Se incluyen interesados que ejecutan o aprueban paquetes, asignan recursos, reciben información o pueden verse afectados por la obra y por la operación del sistema.

## Criterios de valoración

| Nivel | Influencia (poder sobre el proyecto) | Interés (cuánto lo afecta el resultado) |
|:-----:|--------------------------------------|-----------------------------------------|
| **A – Alto** | Puede aprobar, rechazar o detener un entregable, o participa en el camino crítico. | El resultado cambia su trabajo diario o su responsabilidad. |
| **M – Medio** | Puede demorar una tarea o condicionar cómo se realiza. | Lo afecta en una parte acotada o durante un período limitado. |
| **B – Bajo** | No puede cambiar el resultado del proyecto. | Lo afecta poco o de manera indirecta. |

La estrategia se determina por el cruce de influencia e interés: **A/A: gestionar de cerca; influencia A e interés menor: mantener satisfecho; influencia menor e interés A: mantener informado; el resto: monitorear**. Se ajusta la intensidad según la fase y la participación concreta del interesado.

## Registro

| ID | Interesado | Grupo | Rol en el proyecto | RACI | Influencia | Interés | Información que necesita | Propósito | Estrategia | Comunicaciones |
|----|------------|-------|-------------------|------|:----------:|:-------:|--------------------------|-----------|-----------|----------------|
| S1 | **Renzo** | Equipo | Líder de proyecto | LP | A | A | Estado integral: avance, horas, desvíos, riesgos y decisiones pendientes. | Planificar, controlar y decidir; rendir cuentas ante el sponsor y la dirección. | Gestionar de cerca. Centraliza la información y decide en el nivel 2 de escalamiento. | C1, C2, C4–C9, C15, C17 |
| S2 | **Gabriel S.** | Equipo | Infraestructura y redes; supervisa la cuadrilla. | INF | A | A | Ingeniería aprobada, fechas de entrega de equipos y avance diario de obra. | Dirigir la obra del camino crítico (Fase 2) y recibir los equipos. | Gestionar de cerca mediante reunión semanal y coordinación diaria de obra. | C2, C3, C9, C12, C15 |
| S3 | **Lucía** | Equipo | Sistemas, software y documentación. | SIS | M | A | Licencias, cambios de configuración y documentos aprobados. | Activar el software, documentar y capacitar. | Mantener informada mediante reunión semanal y tablero. | C2, C10, C13–C15 |
| S4 | **Gabriel N.** | Equipo | Detección, calibración y enlace. | DET | A | A | Protocolo con la central, resultados de calibración y registro de eventos. | Lograr la calibración sin falsas alarmas (Hito 3). | Gestionar de cerca mediante reunión semanal y seguimiento diario en Fase 3. | C2, C11, C15 |
| S5 | **Dirección de la empresa integradora** | Integradora | Asigna recursos y responde por el contrato. | — | A | M | Avance, esfuerzo frente a lo presupuestado, uso de la reserva y riesgos altos. | Asignar personas, autorizar la reserva de gestión y cuidar la relación con el cliente. | Mantener satisfecha: resumen mensual corto, sin detalle operativo. | C1, C7, C17 |
| S6 | **Jefes de área de la integradora (ingeniería, sistemas e instalación)** | Integradora | Dueños funcionales de las personas en la estructura matricial fuerte. | — | M | A | Qué días trabaja cada persona en el proyecto, cuándo se libera y los picos de carga. | Planificar las otras obras de su área. | Mantener informados mediante coordinación quincenal de asignación. | C8, C17 |
| S7 | **Encargado por parte del cliente (sponsor)** | Cliente | Sponsor; aprueba el plan, la ingeniería y la recepción. | GER | A | A | Avance frente a hitos, decisiones requeridas, cambios y protección de datos. | Aprobar 6.1, 1.7 y 5.2; habilitar accesos y destrabar decisiones del cliente. | Gestionar de cerca: informe quincenal, revisiones de hito y aprobación de cambios. | C1, C4–C6, C12, C14–C17 |
| S8 | **Dirección general de la concesionaria** | Cliente | Contratante; firma el contrato y recibe la obra. | — | A | B | Fecha comprometida, acta de recepción y resultado final. | Confirmar que la inversión se cumple. | Mantener satisfecha a través del sponsor; resumen ejecutivo al cierre. | C5 (Hito 4), C17 |
| S9 | **Sereno** | Cliente | Usuario principal de la aplicación en horario nocturno. | USR | M | A | Cómo operar la app, qué hacer ante una alarma y cambios en su rutina durante la obra. | Operar el sistema y validar el simulacro. | Mantener informado: avisos de obra, capacitación práctica y guía rápida. | C12, C13 |
| S10 | **Administración del cliente** | Cliente | Usuarios de la app; coordinan accesos y proveedores. | USR | B | A | Perfiles de usuario, accesos de la cuadrilla y fechas de capacitación. | Usar la app y coordinar la logística interna. | Mantener informada mediante avisos de obra y capacitación. | C12, C13 |
| S11 | **Personal de taller, patio y servicio técnico** | Cliente | Afectados por la obra; no son usuarios del sistema. | — | B | M | Sectores y días de obra, cortes de energía y circulación restringida. | Organizar su trabajo durante la obra. | Monitorear: avisos breves antes de cada frente o corte. | C12 |
| S12 | **Cuadrilla (capataz y cuatro operarios)** | Proveedores | Ejecuta zanjeo, cableado y montaje; participa en el camino crítico. | CUA | A | M | Órdenes de trabajo, planos, prioridades del día y normas de seguridad. | Cumplir el plazo de la Fase 2. | Mantener satisfecha mediante reunión diaria de obra y parte diario. | C3 |
| S13 | **Proveedor del software (soporte técnico)** | Proveedores | Soporte de la plataforma enlatada. | PSW | M | M | Licencias a activar, incidencias y nuevo titular del soporte. | Activar y sostener la plataforma. | Monitorear y atender a demanda por tickets. | C10 |
| S14 | **Proveedor de hardware (logística y despacho)** | Proveedores | Entrega cámaras, sensores, rack y UPS; participa en el camino crítico. | PHW | A | M | Órdenes de compra, cantidades, fechas y lugar de entrega, garantías. | Entregar a tiempo y cobrar. | Mantener satisfecho: orden de compra formal y seguimiento semanal hasta la entrega. | C9 |
| S15 | **Central de monitoreo (jefe de operaciones)** | Proveedores | Recibe y atiende los eventos del sistema. | CEN | M | A | Protocolo de eventos, zonas, fechas de prueba y simulacro. | Dar de alta al cliente y atender eventos. | Mantener informada mediante coordinación técnica y protocolo firmado. | C11, C18 |
| S16 | **Agencia de Acceso a la Información Pública (AAIP)** | Organismo de control | Autoridad de aplicación de la Ley 25.326. | — | A | B | Base de videovigilancia inscripta, manual de tratamiento y cartel informativo. | Controlar que la captación de imágenes sea lícita. | Mantener satisfecha mediante cumplimiento documentado; el trámite lo realiza el cliente. | C14 |
| S17 | **Aseguradora del cliente** | Otros afectados | Asegura los galpones y la maquinaria. | — | M | B | Descripción general del sistema, acta de recepción y monitoreo contratado. | Actualizar la póliza y el riesgo asegurado. | Monitorear: documentación al cierre, enviada por el cliente. | C16 |
| S18 | **Vecinos y transeúntes** | Otros afectados | Personas que pueden quedar en el campo de las cámaras. | — | B | B | Que existe videovigilancia y quién responde por las imágenes. | Ejercer sus derechos sobre sus datos. | Monitorear: cartel informativo y cámaras orientadas al interior del predio. | C14 |

**Abreviaturas:** RACI identifica la columna correspondiente en la matriz de la Tarea 4; «—» indica que el interesado no figura como columna de la matriz. LP: líder de proyecto; INF: infraestructura; SIS: sistemas; DET: detección; GER: representante del cliente; USR: usuarios; CUA: cuadrilla; PSW: proveedor de software; PHW: proveedor de hardware; CEN: central de monitoreo.

## Matriz poder / interés

```mermaid
quadrantChart
    title Matriz poder / interés de los 18 interesados
    x-axis Bajo interés --> Alto interés
    y-axis Bajo poder --> Alto poder
    quadrant-1 Gestionar de cerca
    quadrant-2 Mantener satisfechos
    quadrant-3 Monitorear
    quadrant-4 Mantener informados
    S1 Renzo: [0.95, 0.95]
    S2 Gabriel S.: [0.95, 0.95]
    S3 Lucía: [0.95, 0.35]
    S4 Gabriel N.: [0.95, 0.95]
    S5 Dirección integradora: [0.35, 0.95]
    S6 Jefes de área: [0.95, 0.35]
    S7 Sponsor: [0.95, 0.95]
    S8 Dirección cliente: [0.15, 0.95]
    S9 Sereno: [0.95, 0.55]
    S10 Administración: [0.95, 0.15]
    S11 Taller y patio: [0.55, 0.15]
    S12 Cuadrilla: [0.55, 0.95]
    S13 Proveedor software: [0.45, 0.45]
    S14 Proveedor hardware: [0.55, 0.95]
    S15 Central: [0.95, 0.45]
    S16 AAIP: [0.15, 0.95]
    S17 Aseguradora: [0.15, 0.55]
    S18 Vecinos: [0.15, 0.15]
```

| Cuadrante | Interesados | Cómo se gestiona |
|-----------|-------------|-----------------|
| Gestionar de cerca | S1 Renzo, S2 Gabriel S., S4 Gabriel N. y S7 sponsor. | Comunicación interactiva y frecuente: reunión semanal, revisiones de hito y aprobación de cambios. El sponsor conoce cada decisión que lo afecta antes de que se tome. |
| Mantener satisfechos | S5 dirección de la integradora, S8 dirección general del cliente, S12 cuadrilla, S14 proveedor de hardware y S16 AAIP. | Información puntual y sin sorpresas: resúmenes, órdenes de compra, partes diarios y documentación en regla. Cuadrilla y proveedor de hardware participan en el camino crítico. |
| Mantener informados | S3 Lucía, S6 jefes de área, S9 sereno, S10 administración y S15 central. | Información regular y práctica, adaptada a lo que cada uno necesita hacer: asignación de personas, avisos, capacitación y protocolo con la central. |
| Monitorear | S11 taller y patio, S13 proveedor del software, S17 aseguradora y S18 vecinos. | Comunicación puntual cuando el proyecto los afecta: avisos de obra, tickets, documentación al cierre y cartel informativo. Revisar semanalmente si alguno cambia de cuadrante. |

## Trazabilidad con la matriz RACI

Las diez columnas de la matriz RACI quedan representadas: LP, INF, SIS y DET corresponden a S1–S4; GER a S7; CUA a S12; PSW a S13; PHW a S14; CEN a S15; y USR se divide en S9 (sereno) y S10 (administración), porque requieren información diferente. Los interesados adicionales S5, S6, S8, S11, S16, S17 y S18 no ejecutan ni aprueban paquetes, pero asignan recursos, condicionan decisiones o pueden verse afectados por el proyecto.

---

*Área de Posgrado · Gestión de Proyectos · Especializaciones FIUNER · 2026*
