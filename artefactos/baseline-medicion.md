# Template Baseline - Medir ANTES de Adoptar IA

## ¿Por qué este documento?

Este template sirve para que el área de investigación capture datos REALES del equipo antes de dar licencias de IA. Sin baseline, no hay forma de medir si la IA funciona.

**Deadline:** [COMPLETAR - 1 semana]
**Equipo:** [COMPLETAR]
**Responsable:** [COMPLETAR]

---

## Datos del Equipo

| Campo | Valor |
|-------|-------|
| Nombre del equipo | |
| Líder técnico | |
| Cantidad de devs | |
| Proyectos activos | |
| Tech stack principal | |
| Repo principal | |

---

## Sección 1: Productividad (Lo que medimos HOY)

### Velocity

| Métrica | Valor | Cómo se midió |
|---------|-------|---------------|
| User stories completadas/sprint | | |
| Promedio horas por US | | |
| Sprint velocity (Story points) | | |
| % de sprint completado | | |

### Output de código

| Métrica | Valor | Cómo se midió |
|---------|-------|---------------|
| Líneas de código/mes (total equipo) | | |
| Líneas de código/mes por dev (promedio) | | |
| % código duplicado (SonarQube) | | |
| PRs merged/semana | | |

---

## Sección 2: Calidad (Lo que medimos HOY)

### Bugs

| Métrica | Valor | Cómo se midió |
|---------|-------|---------------|
| Bugs encontrados en code review | | |
| Bugs encontrados en testing | | |
| Bugs en producción (último release) | | |
| Bugs críticos en producción | | |

### Code Review

| Métrica | Valor | Cómo se midió |
|---------|-------|---------------|
| Tiempo promedio por PR review | | |
| Rounds de review por PR | | |
| PRs con +3 comentarios | | |
| PRs rechazados | | |

---

## Sección 3: Tiempo (Lo que medimos HOY)

### Distribución de tiempo (estimación por dev/semana)

| Actividad | Horas/semana | % |
|-----------|-------------|---|
| Coding (implementación) | | |
| Code review (propio + ajeno) | | |
| Testing | | |
| Reuniones | | |
| Debug/fix | | |
| Investigación/learning | | |
| Documentación | | |
| Administración | | |

**Total horas trabajo/semana:** 

---

## Sección 4: Dolor (Lo que el equipo SIENTE)

### Top 3 problemas del equipo (encuesta)

| # | Problema | Impacto (1-10) |
|---|----------|----------------|
| 1 | | |
| 2 | | |
| 3 | | |

### Encuesta rápida al equipo (responder cada dev):

```
DEV: [Nombre]

1. ¿Qué te toma más tiempo? 
2. ¿Qué haces manualmente que quisieras automatizar?
3. ¿Cuántas horas/semana gastas en code review?
4. ¿Cuántas horas/semana gastas en debugging?
5. ¿Qué % de tu código es "boilerplate" (repetitivo)?
```

---

## Sección 5: Costos (Lo que pagamos HOY)

### Costos del equipo/mes

| Concepto | Costo/mes | Notas |
|----------|-----------|-------|
| Salarios (loaded) | | |
| Herramientas (licencias) | | |
| Infraestructura | | |
| Externos/contratistas | | |
| OT/horas extra | | |
| Bug fixing | | |
| **TOTAL** | | |

---

## Sección 6: Baseline Consolidado

### Resumen de métricas clave (PARA COPIAR A EXCEL)

| Métrica | Valor Actual | Target con IA | % Mejora Esperada |
|---------|--------------|---------------|-------------------|
| Horas/US | | | -20% |
| Bugs en review | | | -30% |
| Code review hrs/PR | | | -40% |
| Líneas/mes/dev | | | +30% |
| % código duplicado | | | -40% |
| Bugs en producción | | | -25% |

---

## Sección 7: Cálculo de ROI

### Costos actuales del dolor

| Dolor | Horas/mes | Costo/hora | Costo/mes | Costo/año |
|-------|-----------|------------|-----------|-----------|
| Code review lento | | | | |
| Bugs en prod | | | | |
| Rework | | | | |
| Boilerplate | | | | |
| Onboarding | | | | |
| **TOTAL** | | | | |

### Inversión IA propuesta

| Item | Costo |
|------|-------|
| Licencias Copilot (X devs × $10 × 12) | |
| Formación | |
| Implementación | |
| **Total año 1** | |

### ROI

```
Costo actual del dolor: $XXX,XXX/año
Inversión IA: $XX,XXX/año
Ahorro estimado (40%): $XX,XXX/año
ROI: XX%
```

---

## Sección 8: Checklist de Baseline

- [ ] Velocity últimas 12 semanas
- [ ] Promedio líneas de código (últimos 3 meses)
- [ ] % código duplicado (SonarQube)
- [ ] Bugs en producción (último release)
- [ ] Tiempo promedio code review
- [ ] Encuesta de dolor al equipo
- [ ] Costos mensuales del equipo

---

## Decisión

| Pregunta | Respuesta |
|----------|-----------|
| ¿Tenemos datos suficientes para baseline? | |
| ¿El dolor está cuantificado? | |
| ¿El ROI estimado es > 50%? | |
| ¿Recomendamos proceder con piloto? | |

**Firmas:**
- Tech Lead: 
- Manager: 
- Sponsor: 

---

## Ejemplo completado (Staff Augmentation - Equipo Java)

### Datos del Equipo

| Campo | Valor |
|-------|-------|
| Nombre del equipo | Team Alpha - Client X |
| Líder técnico | Carlos M. |
| Cantidad de devs | 8 |
| Proyectos activos | 2 |
| Tech stack | Java 17, Spring Boot, PostgreSQL |
| Repo principal | client-x-backend |

---

## Sección 1: Productividad

### Velocity

| Métrica | Valor | Cómo se midió |
|---------|-------|---------------|
| User stories completadas/sprint | 12 | Jira |
| Promedio horas por US | 16 hrs | Sprint history |
| Sprint velocity (SP) | 42 | Jira |
| % de sprint completado | 85% | Jira |

### Output de código

| Métrica | Valor | Cómo se midió |
|---------|-------|---------------|
| Líneas de código/mes (total equipo) | 3,600 | SonarQube |
| Líneas de código/mes por dev (promedio) | 450 | SonarQube |
| % código duplicado (SonarQube) | 18% | SonarQube |
| PRs merged/semana | 24 | GitHub |

---

## Sección 2: Calidad

### Bugs

| Métrica | Valor | Cómo se midió |
|---------|-------|---------------|
| Bugs encontrados en code review | 45 | GitHub |
| Bugs encontrados en testing | 23 | Jira |
| Bugs en producción (último release) | 12 | Jira |
| Bugs críticos en producción | 2 | Jira |

### Code Review

| Métrica | Valor | Cómo se midió |
|---------|-------|---------------|
| Tiempo promedio por PR review | 2.5 hrs | GitHub |
| Rounds de review por PR | 2.3 | GitHub |
| PRs con +3 comentarios | 35% | GitHub |
| PRs rechazados | 15% | GitHub |

---

## Sección 3: Tiempo

### Distribución de tiempo

| Actividad | Horas/semana | % |
|-----------|-------------|---|
| Coding (implementación) | 18 | 45% |
| Code review (propio + ajeno) | 8 | 20% |
| Testing | 4 | 10% |
| Reuniones | 3 | 7.5% |
| Debug/fix | 4 | 10% |
| Investigación/learning | 2 | 5% |
| Documentación | 1 | 2.5% |
| **Total** | **40** | **100%** |

---

## Sección 4: Dolor

### Top 3 problemas

| # | Problema | Impacto |
|---|----------|---------|
| 1 | Código repetitivo (boilerplate) | 9 |
| 2 | Code reviews tardan mucho | 8 |
| 3 | Bugs en producción | 7 |

### Encuesta rápida

```
DEV 1 (Senior):
1. Code review - me toma 4 hrs/semana haciendo y recibiendo
2. Tests boilerplate - escribo los mismos tests siempre
3. 6 hrs/semana en code review
4. 3 hrs/semana en debugging
5. 40% es boilerplate

DEV 2 (Mid):
1. Implementar features repetitivos
2. Entender código antiguo
3. 5 hrs/semana en code review
4. 5 hrs/semana en debugging
5. 50% es boilerplate
```

---

## Sección 5: Costos

| Concepto | Costo/mes | Notas |
|----------|-----------|-------|
| Salarios (loaded) | $32,000 | 8 devs × $4,000 |
| Herramientas | $2,000 | Jira, GitHub, etc |
| Externos | $0 | |
| OT | $1,500 | |
| Bug fixing | $2,000 | 20% del tiempo |
| **TOTAL** | **$37,500** | |

---

## Sección 7: Cálculo de ROI

### Costos actuales del dolor

| Dolor | Horas/mes | Costo/hora | Costo/mes | Costo/año |
|-------|-----------|------------|-----------|-----------|
| Code review | 64 hrs | $50 | $3,200 | $38,400 |
| Bugs en prod | 40 hrs | $50 | $2,000 | $24,000 |
| Rework | 60 hrs | $50 | $3,000 | $36,000 |
| Boilerplate | 80 hrs | $50 | $4,000 | $48,000 |
| **TOTAL** | **244 hrs** | | **$8,200** | **$98,400** |

### Inversión IA

| Item | Costo |
|------|-------|
| Licencias Copilot (8 × $10 × 12) | $960 |
| Formación (8 hrs × $50/hr) | $400 |
| Implementación | $500 |
| **Total año 1** | **$1,860** |

### ROI

```
Costo actual del dolor: $98,400/año
Inversión IA: $1,860/año
Ahorro estimado (40%): $39,360/año
ROI: 2,016%
```

---

## Decisión

| Pregunta | Respuesta |
|----------|-----------|
| ¿Tenemos datos suficientes para baseline? | ✅ Sí |
| ¿El dolor está cuantificado? | ✅ Sí - $98K/año |
| ¿El ROI estimado es > 50%? | ✅ Sí - 2,016% |
| ¿Recomendamos proceder con piloto? | ✅ SÍ |

**Firmas:**
- Tech Lead: Carlos M. ✅
- Manager: Maria L. ✅
- Sponsor: CTO ✅
