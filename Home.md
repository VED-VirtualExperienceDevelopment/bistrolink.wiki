🚀 Dashboard de Avance del Proyecto (EDT)
Nota de Control: Este tablero se gestiona de forma manual en base al seguimiento de la planilla interna del proyecto.
📊 Estado General del Proyecto
📈 Gráficos y Esquemas de Avance
pie title Distribución de Tareas de la EDT
    "Completadas" : 0
    "En Progreso" : 0
    "Pendientes" : 39



graph LR
    %% Definición de Estilos para los bloques (done=verde, progress=amarillo, todo=rojo)
    classDef done fill:#a3e635,stroke:#4d7c0f,stroke-width:2px,color:#000;
    classDef progress fill:#fde047,stroke:#a16207,stroke-width:2px,color:#000;
    classDef todo fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#000;

    %% Bloques del Esquema de Áreas
    A[1.1 Gestión] :::todo
    B[1.2 Arquitectura] :::todo
    C[1.3 Núcleo Comensal] :::todo
    D[1.4 Sala y Cocina] :::todo
    E[1.5 Pagos y CFE] :::todo
    G[1.7 Backoffice] :::todo
    H[1.8 Calidad y Seg.] :::todo
    I[1.9 Valor Agregado] :::todo

    %% Flujo visual
    A --> B --> C
    C --> D
    C --> E
    B --> G
    B --> H
    H --> I



⏱️ Planificación por Sprints (Vista Rápida)
|
| Sprint | Enfoque Principal | Estado |
| Sprint 0 | Gestión e Inicialización del Proyecto | 🟡 En Curso |
| Sprint 1 | Base de Arquitectura, Docker y CI/CD | 🔴 Pendiente |
| Sprint 2 | Multi-tenancy (RLS) y Menú Digital QR | 🔴 Pendiente |
| Sprint 3 | Ciclo de Pedido, Gestión de Mesas y Backoffice | 🔴 Pendiente |
| Sprint 4 | KDS WebSockets, Pagos Web y Editor de Mesas | 🔴 Pendiente |
| Sprint 5 | POS Físico, Notificaciones de Mozo y Emisión CFE | 🔴 Pendiente |
| Sprint 6 | División de Cuentas, Integración POS y Pruebas API | 🔴 Pendiente |
📂 Estado Detallado por Áreas
📋 1.1 Gestión del Proyecto
| ID | Paquete de Trabajo | Responsable | Sprint | Estado | % |
| 1.1.2001 | Acta de constitución | Scrum Master | Sprint 0 | 🔴 Pendiente | 0% |
| 1.1.2002 | EDT y diccionario aprobados | Product Owner | Sprint 0 | 🔴 Pendiente | 0% |
| 1.1.2003 | Cronograma base | Scrum Master | Sprint 0 | 🔴 Pendiente | 0% |
| 1.1.2004 | Registro de riesgos | Scrum Master | Sprint 0 | 🔴 Pendiente | 0% |
| 1.1.2005 | Informes de avance | Scrum Master | Todos | 🔴 Pendiente | 0% |
| 1.1.2006 | Acta de cierre | Todo el equipo | Último | 🔴 Pendiente | 0% |
🏗️ 1.2 Arquitectura e Infraestructura
| ID | Paquete de Trabajo | Responsable | Sprint | Estado | % |
| 1.2.2001 | Documentación de arquitectura | Equipo de desarrollo | Sprint 1 | 🔴 Pendiente | 0% |
| 1.2.2002 | Entorno local Docker | DevOps Engineer | Sprint 1 | 🔴 Pendiente | 0% |
| 1.2.2003 | Pipeline CI/CD activo | DevOps Engineer | Sprint 1 | 🔴 Pendiente | 0% |
| 1.2.2004 | Entorno de staging activo | DevOps Engineer | Sprint 1 | 🔴 Pendiente | 0% |
| 1.2.2005 | Gestión de secretos | Security Engineer | Sprint 1 | 🔴 Pendiente | 0% |
| 1.2.2006 | Backup 3-2-1 y retención de CFE | DevOps Engineer | Sprint 2 | 🔴 Pendiente | 0% |
| 1.2.2007 | Aislamiento multi-tenant (RLS) | Full-Stack / Security | Sprint 2 | 🔴 Pendiente | 0% |
| 1.2.2008 | Migraciones de esquema versionadas | DevOps Engineer | Sprint 2 | 🔴 Pendiente | 0% |
🍽️ 1.3 Núcleo Funcional — Comensal
| ID | Paquete de Trabajo | Responsable | Sprint | Estado | % |
| 1.3.2001 | Menú digital multicanal (QR/web) | Equipo de desarrollo | Sprint 2 | 🔴 Pendiente | 0% |
| 1.3.2002 | Carrito y confirmación de pedido | Equipo de desarrollo | Sprint 3 | 🔴 Pendiente | 0% |
| 1.3.2003 | Gestión de mesas y sesiones | Equipo de desarrollo | Sprint 3 | 🔴 Pendiente | 0% |
| 1.3.2004 | Llamado al mozo | Equipo de desarrollo | Sprint 4 | 🔴 Pendiente | 0% |
| 1.3.2005 | Observaciones y alergias | Equipo de desarrollo | Sprint 4 | 🔴 Pendiente | 0% |
| 1.3.2006 | Administración de carta y stock | Equipo de desarrollo | Sprint 4 | 🔴 Pendiente | 0% |
🍳 1.4 Operación de Sala y Cocina
| ID | Paquete de Trabajo | Responsable | Sprint | Estado | % |
| 1.4.2001 | Ciclo de vida del pedido | Equipo de desarrollo | Sprint 3 | 🔴 Pendiente | 0% |
| 1.4.2002 | KDS · WebSocket operativo | Equipo de desarrollo | Sprint 4 | 🔴 Pendiente | 0% |
| 1.4.2003 | Notificaciones en tiempo real al mozo | Equipo de desarrollo | Sprint 5 | 🔴 Pendiente | 0% |
| 1.4.2004 | Trazabilidad de estados y datos | Equipo de desarrollo | Sprint 5 | 🔴 Pendiente | 0% |
💵 1.5 Pagos y Facturación (CFE)
| ID | Paquete de Trabajo | Responsable | Sprint | Estado | % |
| 1.5.2001 | Pagos web verificados | Equipo de desarrollo | Sprint 4 | 🔴 Pendiente | 0% |
| 1.5.2002 | Handy · POS físico en mesa | Equipo de desarrollo | Sprint 5 | 🔴 Pendiente | 0% |
| 1.5.2003 | Registro de pago en efectivo | Equipo de desarrollo | Sprint 5 | 🔴 Pendiente | 0% |
| 1.5.2004 | Propina en el pago | Equipo de desarrollo | Sprint 5 | 🔴 Pendiente | 0% |
| 1.5.2005 | División de cuenta | Equipo de desarrollo | Sprint 6 | 🔴 Pendiente | 0% |
| 1.5.2006 | Emisión y gestión de CFE | Equipo de desarrollo | Sprint 5 | 🔴 Pendiente | 0% |
| 1.5.2007 | Reconciliación de CFE pendientes | Equipo de desarrollo | Sprint 6 | 🔴 Pendiente | 0% |
| 1.5.2008 | Cancelación y reembolso de pedidos | Equipo de desarrollo | Sprint 6 | 🔴 Pendiente | 0% |
⚙️ 1.7 Administración y Backoffice
| ID | Paquete de Trabajo | Responsable | Sprint | Estado | % |
| 1.7.2001 | Gestión de cuentas y roles | Full-Stack Developer | Sprint 3 | 🔴 Pendiente | 0% |
| 1.7.2002 | Configuración del establecimiento | Equipo de desarrollo | Sprint 3 | 🔴 Pendiente | 0% |
| 1.7.2003 | Editor visual de mapa de mesas | Equipo de desarrollo | Sprint 4 | 🔴 Pendiente | 0% |
🛡️ 1.8 Calidad y Seguridad
| ID | Paquete de Trabajo | Responsable | Sprint | Estado | % |
| 1.8.2001 | Plan de pruebas (Testiny) | QA Engineer | Todos | 🔴 Pendiente | 0% |
| 1.8.2002 | Suite Jest con cobertura ≥ 80% | QA Engineer | Todos | 🔴 Pendiente | 0% |
| 1.8.2003 | Suite E2E Playwright aprobada | QA Engineer | Todos | 🔴 Pendiente | 0% |
| 1.8.2004 | Reporte SAST sin críticos | Security Engineer | Todos | 🔴 Pendiente | 0% |
| 1.8.2005 | Informe de performance k6 | QA Engineer | Sprint 5 | 🔴 Pendiente | 0% |
| 1.8.2006 | Verificación de aislamiento (RLS) | Security / QA | Todos | 🔴 Pendiente | 0% |
✨ 1.9 Valor Agregado (Condicional)
| ID | Paquete de Trabajo | Responsable | Sprint | Estado | % |
| 1.9.2001 | Bot WhatsApp operativo en sandbox | Equipo de desarrollo | Post-Sprint 6 | 🔴 Pendiente | 0% |
| 1.9.2002 | PoC pedidos por voz (NLP) | Equipo de desarrollo | Post-Sprint 6 | 🔴 Pendiente | 0% |
| 1.9.2003 | Alertas de stock | Equipo de desarrollo | Post-Sprint 6 | 🔴 Pendiente | 0% |
| 1.9.2004 | Analítica predictiva (PoC) | Equipo de desarrollo | Post-Sprint 6 | 🔴 Pendiente | 0% |
