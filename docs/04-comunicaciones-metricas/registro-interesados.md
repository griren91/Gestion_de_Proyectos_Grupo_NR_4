# 📇 Registro de Interesados (Parte A)

> Registro elaborado a partir de los roles y actores definidos en `matriz-raci.md`. Se consideran interesados internos y externos que pueden influir en el proyecto, verse afectados por sus resultados o aportar información necesaria.

| ID | Interesado (nombre / rol) | Influencia (A/M/B) | Interés (A/M/B) | Información que necesita | Propósito (para qué la necesita) | Estrategia de comunicación |
|----|---------------------------|:------------------:|:---------------:|--------------------------|----------------------------------|----------------------------|
| S1 | **Lic. Carlos Arismendi — Sponsor / director de seguridad del cliente** | A | A | Estado general, hitos, desvíos de plazo y esfuerzo, riesgos relevantes, decisiones pendientes y resultados de pruebas. | Asegurar que el proyecto cumpla los objetivos del cliente y aprobar el plan, las órdenes de compra y la recepción final. | Gestionar de cerca. Informe quincenal y comunicación inmediata ante desvíos que requieran decisión; participación en los hitos de aprobación y recepción. |
| S2 | **Renzo — Líder de proyecto** | A | A | Avance de paquetes EDT, cronograma, esfuerzo consumido, riesgos, compras, cambios, dependencias y estado de los entregables. | Coordinar el trabajo, tomar decisiones operativas, anticipar desvíos y mantener informado al sponsor. | Gestionar de cerca. Seguimiento diario propio, reunión semanal con el equipo y contacto directo con responsables y proveedores cuando haya impedimentos. |
| S3 | **Gabriel S. — Infraestructura y redes** | M | A | Ingeniería de red y energía, especificaciones y fechas de entrega de equipos, permisos de acceso, secuencia de obra, avances de la cuadrilla y criterios de instalación. | Ejecutar la ingeniería, coordinar y supervisar la obra física, y asegurar que la infraestructura quede lista para la integración. | Mantener informado y coordinar de cerca durante montaje. Reunión diaria de 15 minutos con el capataz durante la obra y reunión semanal del equipo. |
| S4 | **Lucía — Sistemas, software y documentación** | M | A | Versión y licencias del VMS, requisitos de instalación, perfiles de usuario, incidencias, criterios de documentación y fechas de capacitación y traspaso. | Configurar y documentar la solución, preparar a los usuarios y facilitar la continuidad operativa. | Mantener informada. Coordinación semanal con el líder y contacto puntual con el proveedor de software; revisión de manuales y capacitación con usuarios. |
| S5 | **Gabriel N. — Detección, calibración y enlace** | M | A | Diseño de cobertura, ubicación de sensores y cámaras, parámetros de calibración, protocolo de central, resultados de pruebas y registro de falsas alarmas. | Configurar y calibrar el sistema, validar la integración y demostrar el funcionamiento mediante pruebas y simulacro. | Mantener informado y consultar en decisiones técnicas. Reunión semanal y coordinación específica con la central durante integración, observación y simulacro. |
| S6 | **Capataz y cuatro operarios — Cuadrilla contratista** | M | A | Planos y especificaciones de montaje, frentes habilitados, prioridades, condiciones de seguridad, secuencia de trabajo y criterios de aceptación de la instalación. | Ejecutar zanjeo, canalizaciones, tendido de cableado y montaje de postes, cámaras y sensores conforme al alcance contratado. | Mantener informados y coordinar diariamente. Instrucciones de Gabriel S. y reunión diaria de 15 minutos durante la Fase 2; registrar avances e impedimentos. |
| S7 | **Responsable de logística y despacho — Proveedor de hardware** | M | M | Especificaciones, cantidades, órdenes de compra, dirección y ventana de entrega, recepción y requisitos de garantía. | Preparar y entregar los equipos requeridos en tiempo y forma, y atender faltantes o reclamos de garantía. | Mantener satisfecho e informado en los hitos de compra y entrega. Comunicación por orden de compra y confirmación de despacho; escalar demoras al líder. |
| S8 | **Ingeniero de soporte — Proveedor del software** | M | M | Versión contratada, licencias, datos del entorno, requisitos de activación, incidencias y resultados de las pruebas de integración. | Proveer licencias y asistencia técnica para la activación y el funcionamiento de la plataforma. | Mantener satisfecho. Contacto técnico a demanda en licencias, activación y resolución de incidencias; informar avances y cierre de cada solicitud. |
| S9 | **Jefe de operaciones — Central de monitoreo** | M | A | Protocolo de comunicación, configuración del enlace, eventos y alarmas esperados, ventanas de prueba y resultados de integración. | Asegurar que la solución se comunique correctamente con la central y que los eventos sean recibidos y gestionados. | Mantener informado y consultar de cerca en integración. Coordinación técnica antes de las pruebas, durante las pruebas de punta a punta y en el simulacro. |
| S10 | **Sereno y personal de administración — Usuarios del cliente** | B | A | Funciones de la aplicación, perfiles y permisos, uso cotidiano, respuesta ante alarmas, manuales, capacitación y canales de soporte. | Utilizar correctamente el sistema, aportar necesidades operativas y validar que la solución responda al uso real. | Mantener informados e involucrar en las instancias pertinentes. Consulta sobre zonas y perfiles, revisión de manuales, capacitación y participación en el simulacro. |

> **Criterio de clasificación:** A = alto, M = medio, B = bajo. La influencia refiere a la capacidad de afectar decisiones o resultados; el interés, al grado en que el proyecto afecta al interesado o requiere su participación. La estrategia se adapta por fase: por ejemplo, la cuadrilla tiene influencia e interés especialmente altos durante el montaje.

## Matriz poder / interés

```mermaid
quadrantChart
    title Matriz poder / interés
    x-axis Bajo interés --> Alto interés
    y-axis Bajo poder --> Alto poder
    quadrant-1 Gestionar de cerca
    quadrant-2 Mantener satisfechos
    quadrant-3 Monitorear
    quadrant-4 Mantener informados
    S1 Sponsor: [0.95, 0.95]
    S2 Líder de proyecto: [0.95, 0.90]
    S3 Infraestructura y redes: [0.90, 0.65]
    S4 Sistemas y documentación: [0.85, 0.55]
    S5 Detección y enlace: [0.90, 0.60]
    S6 Cuadrilla contratista: [0.90, 0.55]
    S7 Proveedor de hardware: [0.55, 0.55]
    S8 Proveedor de software: [0.55, 0.55]
    S9 Central de monitoreo: [0.85, 0.60]
    S10 Usuarios del cliente: [0.85, 0.25]
```

> Los valores del gráfico son una representación cualitativa aproximada, no una medición objetiva. Se ubica al sponsor y al líder en «gestionar de cerca»; los responsables técnicos, la cuadrilla y la central requieren coordinación activa; los proveedores deben mantenerse satisfechos e informados; y los usuarios deben mantenerse informados e involucrados en las validaciones.

---

*Área de Posgrado · Gestión de Proyectos · Especializaciones FIUNER · 2026*
