# Métricas y KPIs - Framework de Adopción IA

## Resumen

Este documento define el sistema de métricas para medir el éxito de la adopción de GitHub Copilot y Claude Code. Las métricas están organizadas por dimensión y fase del proyecto.

---

## Dimensiones de Medición

### 1. Adopción (Adoption)
Mide qué tan rápido y ampliamente se usa la herramienta.

### 2. Productividad (Productivity)
Mide el impacto en la velocidad de desarrollo.

### 3. Calidad (Quality)
Mide el impacto en la calidad del código.

### 4. Negocio (Business)
Mide el ROI y valor de negocio.

### 5. Satisfacción (Satisfaction)
Mide el sentiment de los usuarios.

---

## KPIs Principales

### Adoption Rate
```
Adoption Rate = (Developers activos / Total developers) × 100

Targets:
- Fin de piloto (Sem 12): >80%
- Fin de formación (Sem 18): >90%
- Fin de escala (Sem 30): >95%

Activos = Usan la herramienta ≥3 días/semana
```

### Acceptance Rate
```
Acceptance Rate = (Sugerencias aceptadas / Total sugerencias) × 100

Benchmark industria: 25-40%
Targets:
- Mes 1: >20%
- Mes 3: >30%
- Mes 6: >35%
```

### Productivity Gain
```
Productivity Gain = (Tiempo con IA / Tiempo sin IA - 1) × 100

Medido mediante:
- Time tracking en proyectos comparables
- Encuestas de auto-reporte
- Velocity en sprints

Target: >25% mejora en tiempo de desarrollo
```

---

## Métricas por Fase

### Fase 1: Investigación

| Métrica | Target | Método |
|---------|--------|--------|
| Proyectos mapeados | 100% | Inventario |
| Viabilidad técnica | Confirmada | Technical review |
| Presupuesto aprobado | 100% del solicitado | Finance sign-off |
| Licencias requeridas | Calculado | Tool de pricing |

### Fase 2: Piloto

| Métrica | Target | Método |
|---------|--------|--------|
| Developers en piloto | 20-30 | Asignación |
| Adoption rate | >80% | Dashboard Copilot |
| Acceptance rate | >25% | Analytics |
| Satisfaction score | >7/10 | Survey |
| Bugs en código IA | <5% increase | Code review |
| velocity improvement | >20% | Sprint data |
| Incidentes seguridad | 0 | Security logs |

### Fase 3: Formación

| Métrica | Target | Método |
|---------|--------|--------|
| Nivel 1 completado | 100% | LMS tracking |
| Nivel 2 completado | >80% | LMS tracking |
| Nivel 3 completado | >20% | LMS tracking |
| NPS formación | >50 | Survey post-training |
| Training engagement | >85% | Attendance |

### Fase 4: Escala

| Métrica | Target | Método |
|---------|--------|--------|
| Adoption rate | >95% | Dashboard |
| Líneas con IA | >30% total | Git analytics |
| Productivity gain | >25% | Multiple |
| Bug reduction | >15% | Jira metrics |
| Code review time | >20% reduction | PR analytics |
| Onboarding time | >30% reduction | HR data |

---

## Herramientas de Medición

### GitHub Copilot Analytics
```bash
# Métricas disponibles en GitHub Enterprise:
- acceptanceRate
- linesSuggested
- linesAccepted
- activeUsers
- sessions
```

### Claude Code Metrics
```bash
# Tracking mediante:
- Anthropic Console
- Custom logging
- Integration hooks
```

### Encuestas Periódicas

**Semanal (Durante Piloto):**
- ¿Cuántas horas usaste Copilot/Claude esta semana?
- ¿Qué tan útil fue? (1-10)
- ¿Tuviste algún problema técnico?
- ¿Tienes feedback?

**Mensual (Todas las fases):**
- Net Promoter Score (NPS)
- Product Satisfaction Score
- Barriers to adoption
- Suggested improvements

**Quarterly:**
- Full satisfaction survey
- ROI analysis
- Future planning input

---

## Dashboard de Métricas

### Daily Metrics (automático)
- Active users
- Sessions count
- Total lines suggested/accepted

### Weekly Metrics (automático + survey)
- Acceptance rate trend
- Productivity indicators
- Top used features
- Support tickets

### Monthly Metrics (report)
- Adoption rate by team
- ROI calculation
- Trend analysis
- Recommendations

### Quarterly Metrics (executive)
- Business impact
- Strategic alignment
- Budget status
- Next quarter plan

---

## ROI Calculation

### Costos (Año 1)

| Item | Costo |
|------|-------|
| Licencias Copilot (400 × $10 × 12) | $48,000 |
| Licencias Claude Code | Por definir |
| Programa de formación | $15,000-25,000 |
| Tiempo de implementación | $50,000-80,000 |
| **Total** | **$113,000-153,000** |

### Beneficios

| Beneficio | Estimación |
|-----------|------------|
| Productivity gain (25%) | 2-4 horas/dev/semana |
| Reducción bugs (15%) | 10-20 horas/mes QA |
| Reducción code review (20%) | 5-10 horas/mes/pr |
| Onboarding faster (30%) | 2-4 semanasahorro |

### Valor Generado

```
Asumiendo:
- Salario promedio: $80,000/año
- 400 developers
- 25% productivity gain = 10 horas/mes

Horas ahorradas/año = 400 × 10 × 12 = 48,000 horas
Valor = 48,000 × $40/hora = $1,920,000

ROI = ($1,920,000 - $150,000) / $150,000 = 1180%
```

---

## Alertas y Thresholds

| Métrica | Warning | Critical |
|---------|----------|----------|
| Adoption rate | <70% | <50% |
| Acceptance rate | <20% | <15% |
| Satisfaction | <6/10 | <5/10 |
| Security incidents | 1 | 2+ |
| Budget variance | >10% | >25% |

---

## Reporting Template

### Weekly Status Report

```markdown
## Adoption Weekly Status - [Semana]

### Highlights
- [List key wins]

### Metrics Summary
| Metric | Current | Target | Status |
|--------|---------|--------|--------|
| Adoption | 75% | 80% | 🟡 |
| Acceptance | 28% | 25% | 🟢 |
| Satisfaction | 7.5 | 7.0 | 🟢 |

### Blockers
- [List blockers]

### Next Week
- [Planned activities]
```

### Monthly Executive Summary

```markdown
## Monthly Executive Summary - [Mes]

### Summary
- Adoption: [X]% of [Y] devs
- Productivity gain: [X]%
- ROI: [X]%

### Key Wins
- [Major achievements]

### Challenges
- [Issues being addressed]

### Financial Status
- Spent: $[X] of $[Y] budget
- Forecast: [On track / At risk]

### Next Month Focus
- [Priorities]
```

---

## Accesso a Métricas

| Rol | Dashboards accesibles |
|-----|----------------------|
| Executive Sponsor | Full executive dashboard |
| Adoption Lead | Full operational dashboard |
| Managers de equipo | Team-level metrics |
| Champions | Team + personal metrics |
| Developers | Personal metrics only |

---

## Próximas Acciones

1. **Semana 1:** Configurar GitHub Copilot Analytics
2. **Semana 2:** Crear dashboard inicial
3. **Semana 4:** Baseline de métricas pre-piloto
4. **Semana 12:** Análisis de piloto completo
5. **Mensual:** Review y ajustes

---

**Versión:** 1.0
**Última actualización:** Marzo 2026
