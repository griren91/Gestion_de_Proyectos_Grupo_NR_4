# 📣 Plan de Comunicaciones (Parte B)

> Este plan se basa en las necesidades de información identificadas en `registro-interesados.md` y en las responsabilidades definidas en `matriz-raci.md`. Cada comunicación tiene un responsable, receptores, canal y frecuencia o condición de activación.

## Matriz de comunicaciones

| # | Información | Contenido | Formato | Nivel de detalle | Responsable | Receptores | Canal | Herramienta | Frecuencia |
|---|-------------|-----------|---------|:----------------:|-------------|------------|-------|-------------|:----------:|
| 1 | Avance del proyecto | Avance de paquetes EDT, tareas realizadas y pendientes, bloqueos, riesgos, decisiones necesarias y próximos pasos. | Reunión | Alto | Renzo — Líder de proyecto | Equipo interno: Gabriel S., Lucía y Gabriel N. | Interactivo | Reunión presencial o videollamada; cronograma y registro de seguimiento compartidos. | Semanal (45 minutos) |
| 2 | Estado general | Resumen ejecutivo de avance, hitos, desvíos de plazo y esfuerzo, riesgos relevantes, cambios y decisiones requeridas. | Informe | Bajo | Renzo — Líder de proyecto | Lic. Carlos Arismendi — Sponsor | Push | Informe escrito enviado por correo electrónico; respaldo en el repositorio del proyecto. | Quincenal y ante desvíos que requieran decisión |
| 3 | Coordinación diaria de obra | Frente de trabajo, actividades del día, planos y especificaciones aplicables, condiciones de acceso y seguridad, avance, impedimentos y prioridades. | Reunión breve | Medio | Gabriel S. — Infraestructura y redes | Capataz y cuatro operarios de la cuadrilla contratista | Interactivo | Reunión presencial en obra; registro de avances e impedimentos en la bitácora. | Diaria durante la Fase 2 (15 minutos) |
| 4 | Compras, entregas y soporte de proveedores | Órdenes de compra, especificaciones, cantidades, fechas de despacho y recepción, licencias, requisitos de activación, incidencias y garantías. | Correo / llamada / registro de incidencia | Medio | Renzo para compras y proveedores; Lucía para licencias y software | Responsable de logística del proveedor de hardware e ingeniero de soporte del proveedor de software | Push e interactivo | Correo electrónico, órdenes de compra y registro de incidencias; llamada cuando se requiera resolver un bloqueo. | En cada compra, entrega o incidencia; seguimiento hasta el cierre |
| 5 | Coordinación de integración y validación operativa | Protocolo de comunicación, ventanas de prueba, eventos esperados, resultados de pruebas de punta a punta, falsas alarmas y simulacro. | Reunión técnica / acta de prueba | Alto | Gabriel N. — Detección, calibración y enlace | Jefe de operaciones de la central de monitoreo; Gabriel S. y Lucía cuando corresponda | Interactivo y Push | Reunión o llamada técnica; protocolos, registros de prueba y actas compartidos por el repositorio o correo. | Antes y durante la integración, observación y simulacro |
| 6 | Requisitos de uso, capacitación y recepción | Zonas críticas, perfiles y permisos, funcionamiento de la aplicación, manuales, capacitación, resultados del simulacro y observaciones de los usuarios. | Consulta / capacitación / acta | Medio | Lucía para documentación y capacitación; Renzo para recepción | Sereno y personal de administración del cliente; sponsor en los hitos de aceptación | Interactivo y Push | Reunión presencial, material de capacitación, manuales y actas de aceptación. | En relevamiento, configuración de perfiles, capacitación, simulacro y recepción |

> **Nivel de detalle:** Alto para el equipo y las instancias técnicas donde se toman decisiones; Medio para la coordinación operativa y la capacitación; Bajo para el informe ejecutivo al sponsor.  
> **Canal:** *Interactivo* (reuniones y llamadas), *Push* (se envían correos, informes y actas) y *Pull* (consulta de documentos en el repositorio compartido).

## Flujo de comunicación

```mermaid
flowchart TD
    EQ["Equipo interno<br/>LP, INF, SIS y DET"] -->|"Reunión semanal: avance, bloqueos y próximos pasos"| LP["Renzo<br/>Líder de proyecto"]
    LP -->|"Informe quincenal y alertas"| SP["Lic. Carlos Arismendi<br/>Sponsor"]
    SP -->|"Aprobaciones y decisiones"| LP
    INF["Gabriel S.<br/>Infraestructura"] -->|"Coordinación diaria de obra"| CUA["Capataz y cuadrilla"]
    LP -->|"Compras y fechas de entrega"| PHW["Proveedor de hardware"]
    SIS["Lucía<br/>Sistemas y documentación"] <-->|"Licencias, activación e incidencias"| PSW["Proveedor de software"]
    DET["Gabriel N.<br/>Detección y calibración"] <-->|"Protocolo, integración y pruebas"| CEN["Central de monitoreo"]
    SIS -->|"Manuales y capacitación"| USR["Usuarios del cliente"]
    DET -->|"Simulacro y validación operativa"| USR
    LP -->|"Hitos, recepción y actas"| SP
```

El líder de proyecto centraliza el estado general y las decisiones que requieren coordinación entre áreas. Las comunicaciones técnicas y operativas se realizan directamente entre los responsables de cada paquete y los actores externos involucrados, manteniendo informado al líder cuando afectan plazo, esfuerzo, alcance o aceptación.

## Herramientas

| Herramienta | Uso | Quién tiene acceso |
|-------------|-----|--------------------|
| Correo electrónico corporativo | Envío de informes al sponsor, órdenes de compra, confirmaciones de entrega, comunicaciones formales y actas. | Líder de proyecto, integrantes internos y contactos externos que deban recibir comunicaciones formales. |
| Repositorio compartido del proyecto | Guardar versiones vigentes de cronograma, ingeniería, entregables, manuales, actas y registros de seguimiento. | Equipo interno; acceso externo limitado y autorizado según el documento que corresponda. |
| Reuniones presenciales / videollamadas | Seguimiento semanal, coordinación diaria de obra, reuniones técnicas y capacitación. | Participantes convocados para cada instancia. |
| Teléfono / mensajería instantánea | Resolver consultas operativas urgentes, coordinar accesos y avisar bloqueos que no pueden esperar al siguiente informe. | Líder, responsables técnicos, capataz y contactos de proveedores o central según necesidad. No reemplaza el registro formal. |
| Bitácora y registros de prueba | Registrar avance de obra, incidencias, calibraciones, pruebas, falsas alarmas y acciones correctivas. | Responsables técnicos y líder; extractos pertinentes para central, proveedor o sponsor cuando corresponda. |

## Escalamiento

| Nivel | Quién resuelve | Plazo máximo | Si no se resuelve |
|:-----:|----------------|:------------:|-------------------|
| 1 | Responsable del paquete involucrado: Gabriel S., Lucía o Gabriel N.; en obra, Gabriel S. coordina con el capataz. | 1 día hábil. Los bloqueos de seguridad o que detengan la obra se comunican inmediatamente. | Se informa al líder de proyecto (nivel 2), con descripción del impacto y alternativas. |
| 2 | Renzo — Líder de proyecto. Coordina recursos, prioridades, proveedores y acciones correctivas dentro de su autoridad. | 1 día hábil para definir una respuesta o elevar la decisión. | Se eleva al sponsor (nivel 3) cuando requiere aprobación, cambio contractual, recursos adicionales o afecta un hito comprometido. |
| 3 | Lic. Carlos Arismendi — Sponsor / director de seguridad del cliente. | 2 días hábiles, o antes si la decisión afecta una actividad crítica. | Si no hay decisión dentro del plazo, Renzo registra el bloqueo, comunica su impacto y mantiene suspendida la actividad que requiera autorización; no se ejecutan cambios contractuales sin aprobación. |

> Los incidentes de seguridad, exposición de información sensible o fallas que comprometan la operación se comunican inmediatamente al líder y al contacto responsable del cliente, sin esperar los plazos ordinarios de escalamiento.

## Restricciones de la comunicación

- **Confidencialidad y seguridad:** los planos de ubicación de cámaras y sensores, zonas críticas, credenciales, perfiles de usuario, configuraciones de red y protocolos de seguridad son información restringida. Se comparte únicamente con personas que la necesitan para cumplir sus responsabilidades.
- **Credenciales:** las contraseñas y claves de acceso no deben incluirse en informes, actas ni grupos de mensajería. Se transfieren por un mecanismo seguro y solo a usuarios autorizados.
- **Registro formal:** las decisiones que afecten alcance, plazo, esfuerzo, compras, aceptación o cambios de configuración deben quedar registradas en el repositorio o mediante correo/acta. Una llamada o mensaje instantáneo sirve para alertar, pero no sustituye el registro.
- **Control de versiones:** los documentos técnicos y entregables deben indicar su versión y fecha. El equipo debe trabajar sobre la versión vigente para evitar ejecutar instalaciones o configuraciones con información desactualizada.
- **Idioma:** las comunicaciones y documentos del proyecto se redactan en español. Los términos técnicos o nombres de productos pueden conservar su denominación original cuando sea necesario.
- **Disponibilidad:** las reuniones ordinarias se programan en días hábiles y dentro de los horarios coordinados con el cliente y los contratistas. La observación del sistema durante siete días corridos funciona las 24 horas; las incidencias se registran durante todo el período y se escalan según su criticidad.
- **Destinatarios externos:** proveedores, central de monitoreo, cuadrilla y usuarios reciben únicamente la información necesaria para su intervención. El sponsor recibe información ejecutiva y decisiones relevantes, no datos técnicos o personales que no necesite.
- **Trazabilidad:** se conservan informes, órdenes de compra, confirmaciones de entrega, listas de asistencia, registros de pruebas, incidencias y actas de aceptación como evidencia de las comunicaciones y decisiones.

---

*Área de Posgrado · Gestión de Proyectos · Especializaciones FIUNER · 2026*
