# 🤖 IA Adoption Framework - Aplicación Web

## Resumen

Aplicación web que gestiona el workflow completo de adopción de IA:
**Investigación → Arquitectura → Ejecución**

---

## Cómo usar esta aplicación

### Flujo del proceso:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  INVESTIGACIÓN  │────▶│  ARQUITECTURA   │────▶│   PLANIFICACIÓN │────▶│   EJECUCIÓN     │
│                 │     │                 │     │                 │     │                 │
│ • Intake        │     │ • Revisa docs   │     │ • Genera plan   │     │ • Piloto        │
│ • Baseline      │     │ • Aprueba/Rech  │     │ • Fechas        │     │ • Mide          │
│ • ROI análisis  │     │ • Feedback      │     │ • Recursos      │     │ • Escala        │
└─────────────────┘     └─────────────────┘     └─────────────────┘     └─────────────────┘
```

---

## Archivos del Proyecto

### Aplicación Principal
| Archivo | Descripción |
|---------|-------------|
| `ia-adoption-app.html` | **Aplicación web principal** - Abre en cualquier navegador |

### Artefactos para Investigación
| Archivo | Cuándo usarlo |
|---------|---------------|
| `artefactos/intake-dolores.html` | **PRIMERO** - Lo llena líder de investigación |
| `artefactos/baseline-medicion.html` | Para medir estado actual antes de adoptar |
| `artefactos/auditoria-dolores.md` | Template de auditoría de problemas |

### Documentación del Framework
| Archivo | Descripción |
|---------|-------------|
| `DOLORES.md` | Enfoque dolor-primero |
| `ROADMAP-PRACTICO.md` | Timeline realista |
| `USO-PRACTICO.md` | Quién usa qué y para qué |
| `REQUISITOS.md` | Artefactos a solicitar |

---

## Workflow Detallado

### Fase 1: Investigación
**Responsable:** Equipo de Investigación

**Entregables:**
1. **INTAKE** (`intake-dolores.html`)
   - Área/equipo afectado
   - Proceso específico a mejorar
   - Problema de negocio cuantificado
   - Métricas de éxito propuestas

2. **BASELINE** (`baseline-medicion.html`)
   - Productividad actual (velocity, código)
   - Calidad (bugs, code review)
   - Tiempo por actividad
   - Costos mensuales

3. **ROI Preliminar**
   - Costo anual del dolor
   - Inversión propuesta
   - ROI proyectado

---

### Fase 2: Revisión
**Responsable:** Arquitectura/Engineering

**Actividades:**
- Revisar documentación de Investigación
- Validar datos y cálculos
- Aprobar o rechazar con feedback
- Si aprueba → Generar Plan

---

### Fase 3: Planificación
**Responsable:** Arquitectura

**Entregables:**
- Plan detallado con fechas
- Cantidad de licencias
- Recursos necesarios (champions, formación)
- Métricas a medir
- Timeline de piloto

---

### Fase 4: Ejecución
**Responsable:** AI Adoption Lead + Champions

**Actividades:**
- Setup técnico
- Piloto controlado (8-10 devs)
- Medición diaria/semanal
- Iteración y ajustes
- Evaluación final
- Decisión de escala

---

## Reglas del Proceso

```
┌─────────────────────────────────────────────────────────────────┐
│  1. Sin INTAKE lleno → No hay análisis                         │
│  2. Sin BASELINE medido → No hay piloto                        │
│  3. Sin ROI > 50% → No hay adopción                           │
│  4. Sin métricas post-piloto → No hay escala                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Métricas de Éxito

| Fase | Métrica | Target |
|------|---------|--------|
| Piloto | Adoption rate | >70% |
| Piloto | Acceptance rate | >25% |
| Piloto | Satisfaction | >7/10 |
| Final | Productivity gain | >20% |
| Final | Bug reduction | >25% |
| Final | ROI real | >100% |

---

## Cómo ejecutar localmente

```bash
# Opción 1: Abrir directamente en navegador
# Doble click en ia-adoption-app.html

# Opción 2: Servidor local (Python)
python3 -m http.server 8000

# Opción 3: Servidor local (Node)
npx serve
```

---

## Estructura de archivos

```
ia-adoption-framework/
├── ia-adoption-app.html          # App principal
├── README.md                     # Este archivo
├── DOLORES.md                    # Enfoque dolor-primero
├── ROLES.md                      # Roles y responsabilidades
├── METRICS.md                    # KPIs y métricas
├── USO-PRACTICO.md               # Quién usa qué
├── ROADMAP-PRACTICO.md           # Timeline
├── REQUISITOS.md                 # Artefactos
└── artefactos/
    ├── intake-dolores.html       # Template INTKTE
    ├── baseline-medicion.html    # Template BASELINE
    ├── auditoria-dolores.md     # Auditoría
    ├── champion-nomination.md   # Nominación champions
    ├── champion-onboarding.md   # Onboarding
    ├── weekly-report-template.md # Reporte semanal
    └── post-training-survey.md  # Encuesta
```

---

**Versión:** 1.0
**Fecha:** Marzo 2026
**Estado:** Producción
