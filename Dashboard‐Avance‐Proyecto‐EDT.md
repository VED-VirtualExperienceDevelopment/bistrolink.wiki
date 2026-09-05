# 🚀 Dashboard de Avance del Proyecto (EDT)

> **Nota de Control:** Este tablero se gestiona de forma manual en base al seguimiento de la planilla interna del proyecto. Todos los campos marcados con ✏️ deben actualizarse manualmente al cierre de cada Sprint (retrospectiva), tomando los datos desde la planilla interna y desde Linear.
>
> **Última actualización:** ✏️ `23/08/2026` — por: ✏️ `Daiana`

---

## 📊 Estado General del Proyecto

### Resumen ejecutivo

| Métrica | Valor |
|---|---|
| Período del proyecto | 03/08/2026 – 10/12/2026 |
| Sprints planificados | 9 Sprints (2 semanas c/u) + ciclo de cierre |
| Historias de Usuario totales | 26 (Anexo 5 — Product Backlog) |
| Paquetes de trabajo totales (EDT) | 51 (Anexo 4 — Diccionario EDT) |
| Story Points totales | 202 pts (120 Must + 38 Should + 44 Could) |
| **Sprint actual** | ✏️ *3* |
| **Story Points completados a la fecha** | ✏️ *(actualizar)* |
| **% Avance global** | ✏️ *(actualizar)* |

### Avance por Capa

| Capa | Sprints | HU totales | Story Points | HU completadas | % Avance |
|---|---|---|---|---|---|
| 🟩 Núcleo | 1–5 | 12 | 76 (65 Must + 11 Should) | ✏️ | ✏️ |
| 🟦 Integración | 6–8 | 10 | 82 (55 Must + 27 Should) | ✏️ | ✏️ |
| 🟪 Valor Agregado (cond.) | 9 | 4 | 44 (Could) | ✏️ | ✏️ |
| **Total** | **1–9** | **26** | **202** | ✏️ | ✏️ |

### Avance por Área EDT (Anexo 4 — Diccionario de la EDT)

| Área | Nombre | Paquetes totales | Completados | En progreso | Pendientes | % Avance | Responsable principal |
|---|---|:---:|:---:|:---:|:---:|:---:|---|
| 1.1 | Gestión del Proyecto | 6 | ✏️ | ✏️ | ✏️ | ✏️ | Scrum Master |
| 1.2 | Arquitectura, Infraestructura y Datos | 11 | ✏️ | ✏️ | ✏️ | ✏️ | DevOps Engineer |
| 1.3 | Núcleo — Experiencia del Comensal | 6 | ✏️ | ✏️ | ✏️ | ✏️ | Equipo de desarrollo |
| 1.4 | Núcleo — Operación de Sala y Cocina | 4 | ✏️ | ✏️ | ✏️ | ✏️ | Equipo de desarrollo |
| 1.5 | Pagos y Facturación Electrónica (CFE) | 8 | ✏️ | ✏️ | ✏️ | ✏️ | Equipo de desarrollo |
| 1.6 | Integración con POS y Reportes | 3 | ✏️ | ✏️ | ✏️ | ✏️ | Equipo de desarrollo |
| 1.7 | Administración y Backoffice | 3 | ✏️ | ✏️ | ✏️ | ✏️ | Full-Stack Developer |
| 1.8 | Calidad y Seguridad | 6 | ✏️ | ✏️ | ✏️ | ✏️ | QA / Security Engineer |
| 1.9 | Valor Agregado (condicional) | 4 | ✏️ | ✏️ | ✏️ | ✏️ | Equipo de desarrollo |
| | **Total** | **51** | ✏️ | ✏️ | ✏️ | ✏️ | |

> ℹ️ Los paquetes del área **1.9** son condicionales — su ejecución depende de la velocidad acumulada del equipo al cierre del Sprint 8 (retrospectiva de decisión sobre el Sprint 9).

---

## 📈 Gráficos y Esquemas de Avance

### Cronograma general (Anexo 7 — Diagrama de Gantt)

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
  'primaryColor': '#2b6cb0',
  'primaryTextColor': '#ffffff',
  'primaryBorderColor': '#63b3ed',
  'lineColor': '#a0aec0',
  'secondaryColor': '#805ad5',
  'tertiaryColor': '#1a202c',
  'textColor': '#f0f0f0',
  'taskTextColor': '#ffffff',
  'taskTextOutsideColor': '#f0f0f0',
  'activeTaskBkgColor': '#e05263',
  'activeTaskBorderColor': '#ffffff',
  'doneTaskBkgColor': '#38a169',
  'doneTaskBorderColor': '#ffffff',
  'critBkgColor': '#e53e3e',
  'critBorderColor': '#ffffff',
  'sectionBkgColor': '#2d3748',
  'sectionBkgColor2': '#1a202c',
  'gridColor': '#4a5568',
  'todayLineColor': '#f56565'
}}}%%
gantt
    title BistroLink — Cronograma del Proyecto (03/08 – 10/12/2026)
    dateFormat  YYYY-MM-DD
    axisFormat  %d/%m
    todayMarker on

    section Núcleo (Sprints 1-5)
    Sprint 1 · Setup + Menú QR/web         :s1, 2026-08-03, 2026-08-14
    Hito H1                                :milestone, h1, 2026-08-14, 0d
    Sprint 2 · Auth Keycloak + Pedido      :s2, 2026-08-17, 2026-08-28
    Hito H2                                :milestone, h2, 2026-08-28, 0d
    Sprint 3 · KDS + Seguimiento           :s3, 2026-08-31, 2026-09-11
    Hito H3                                :milestone, h3, 2026-09-11, 0d
    Sprint 4 · Carta + Mapa de mesas       :s4, 2026-09-14, 2026-09-25
    Hito H4                                :milestone, h4, 2026-09-25, 0d
    Sprint 5 · Gestión de sala             :s5, 2026-09-28, 2026-10-09
    Hito H5                                :milestone, h5, 2026-10-09, 0d

    section Integración (Sprints 6-8)
    Sprint 6 · Pagos Plexo/MP/Handy        :s6, 2026-10-12, 2026-10-23
    Hito H6                                :milestone, h6, 2026-10-23, 0d
    Sprint 7 · CFE + POS Add-on            :s7, 2026-10-26, 2026-11-06
    Hito H7                                :milestone, h7, 2026-11-06, 0d
    Sprint 8 · Reportes + pruebas finales  :s8, 2026-11-09, 2026-11-20
    Hito H8                                :milestone, h8, 2026-11-20, 0d

    section Valor Agregado (condicional)
    Sprint 9 · Voz PoC + Stock + Docs      :s9, 2026-11-23, 2026-12-04
    Hito H9                                :milestone, h9, 2026-12-04, 0d

    section Cierre
    Estabilización + defensa               :crit, cierre, 2026-12-07, 2026-12-10
    Entrega final                          :milestone, entrega, 2026-12-10, 0d
```

### Distribución de Story Points por prioridad (MoSCoW)

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
  'pieOuterStrokeWidth': '2px',
  'pieOpacity': 1,
  'pieSectionTextColor': '#ffffff',
  'pieLegendTextColor': '#e6e6e6',
  'pieTitleTextColor': '#ffffff',
  'pieStrokeColor': '#1a202c',
  'pie1': '#e05263',
  'pie2': '#f2a541',
  'pie3': '#4ea8de'
}}}%%
pie title Story Points por Prioridad (202 pts totales)
    "Must (120 pts)" : 120
    "Should (38 pts)" : 38
    "Could (44 pts)" : 44
```

### Story Points planificados vs. completados por Sprint

> ✏️ Actualizar la fila "Completado" al cierre de cada Sprint con los datos reales de la planilla interna / burndown de Linear.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
  'xyChart': {
    'backgroundColor': '#1a202c',
    'titleColor': '#ffffff',
    'xAxisLabelColor': '#e6e6e6',
    'xAxisTitleColor': '#e6e6e6',
    'xAxisTickColor': '#a0aec0',
    'xAxisLineColor': '#a0aec0',
    'yAxisLabelColor': '#e6e6e6',
    'yAxisTitleColor': '#e6e6e6',
    'yAxisTickColor': '#a0aec0',
    'yAxisLineColor': '#a0aec0',
    'plotColorPalette': '#e05263, #4ea8de'
  }
}}}%%
xychart-beta
    title "Story Points planificados vs. completados por Sprint"
    x-axis [Sprint1, Sprint2, Sprint3, Sprint4, Sprint5, Sprint6, Sprint7, Sprint8, "Sprint9(cond)"]
    y-axis "Story Points" 0 --> 50
    bar "Planificado" [18, 24, 5, 16, 13, 37, 37, 8, 44]
    bar "Completado" [0, 0, 0, 0, 0, 0, 0, 0, 0]
```

> Si tu versión de GitHub no renderiza `xychart-beta`, reemplazá este bloque por la tabla equivalente:
>
> | Sprint | Planificado | Completado |
> |---|:---:|:---:|
> | Sprint 1 | 18 | ✏️ |
> | Sprint 2 | 24 | ✏️ |
> | Sprint 3 | 5 | ✏️ |
> | Sprint 4 | 16 | ✏️ |
> | Sprint 5 | 13 | ✏️ |
> | Sprint 6 | 37 | ✏️ |
> | Sprint 7 | 37 | ✏️ |
> | Sprint 8 | 8 | ✏️ |
> | Sprint 9 (cond.) | 44 | ✏️ |

### Estructura de Desglose de Trabajo (EDT) — Anexo 3/4

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
  'primaryColor': '#2d3748',
  'primaryTextColor': '#ffffff',
  'primaryBorderColor': '#63b3ed',
  'lineColor': '#a0aec0',
  'tertiaryColor': '#1a202c'
}}}%%
flowchart TD
    ROOT["1.0 BistroLink<br/>Plataforma gastronómica"]
    ROOT --> A1["1.1 Gestión del proyecto<br/>6 paquetes"]
    ROOT --> A2["1.2 Arquitectura y datos<br/>11 paquetes"]
    ROOT --> A3["1.3 Núcleo · Comensal<br/>6 paquetes"]
    ROOT --> A4["1.4 Núcleo · Sala y Cocina<br/>4 paquetes"]
    ROOT --> A5["1.5 Pagos y Facturación CFE<br/>8 paquetes"]
    ROOT --> A6["1.6 POS y Reportes<br/>3 paquetes"]
    ROOT --> A7["1.7 Administración<br/>3 paquetes"]
    ROOT --> A8["1.8 Calidad y Seguridad<br/>6 paquetes"]
    ROOT --> A9["1.9 Valor Agregado cond.<br/>4 paquetes"]

    style A9 stroke-dasharray: 5 5,stroke:#63b3ed,color:#ffffff
```