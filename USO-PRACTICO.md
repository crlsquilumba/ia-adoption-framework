# Plan de Uso Práctico - ¿Quién usa qué y para qué?

## Tu Contexto: 5 Líneas de Negocio

| Línea | Tecnologías | Usuarios | Dolor Principal |
|-------|-------------|-----------|-----------------|
| Power BI | DAX, M, Power Query | 30-40 analysts | Modelos lentos, DAX complejo |
| Power Automate | Flows, RPA | 15-20 devs | Flows rotos, mantenimiento |
| Copilot Studio | Agents, Azure | 10-15 devs | Agentes no funcionan |
| Low-code (.NET/React) | .NET, Angular | 50-60 devs | Código espaghetti |
| Staff Augmentation | Java, Node, Angular | 250-300 devs | Código repetitivo, reviews lentos |

---

## Matriz de Asignación: Quién usa qué

### GitHub Copilot - ¿Para quién?

| Rol / Área | Caso de Uso | Frecuencia |
|------------|-------------|------------|
| Staff Augmentation (Java) | Autocompletar código, boilerplate | Daily |
| Staff Augmentation (Node) | Autocompletar código, boilerplate | Daily |
| Low-code .NET | Autocompletar, refactorizar | Daily |
| Low-code Angular | Componentes, services | Daily |
| Power Automate | Expressions, connectors | Daily |

**Total usuarios Copilot: ~350 developers**

---

### Claude Code - ¿Para quién?

| Rol / Área | Caso de Uso | Frecuencia |
|------------|-------------|------------|
| Power BI Analysts | DAX complejo, M queries | 3-4x/semana |
| Power Automate devs | Debug flows, complex logic | 2-3x/semana |
| Staff Augmentation (Senior) | Code review asistido | Daily |
| Staff Augmentation (Lead) | Architecture decisions | 2-3x/semana |
| Copilot Studio devs | Agentes, Azure Foundry | Daily |
| Low-code seniors | Refactoring, technical debt | 3-4x/semana |

**Total usuarios Claude Code: ~80-100 usuarios (seniors + áreas específicas)**

---

## Detalle por Línea de Negocio

### 1. Power BI Reports (~30-40 analysts)

**Herramienta principal:** Claude Code

**Casos de uso específicos:**

| Caso | Qué hace Claude | Ejemplo |
|------|-----------------|---------|
| DAX complejo | Escribe formulas complejas | `CALCULATE(SUM...), FILTER(...` |
| Debug de modelo | Encuentra errores en relaciones | "Why is my measure returning blank?" |
| Optimización | Mejora performance | "Make this DAX faster" |
| M Code | Escribe Power Query | Extracciones, transformaciones |
| Documentación | Explica el modelo | "Explain this data model" |

**Métricas a medir:**
```
- Tiempo promedio por reporte nuevo: Antes 16hrs → Target 10hrs (37% reducción)
- Errores en modelos publicados: Antes 15% → Target 5%
- Tickets de "no funciona el reporte": Antes 45/mes → Target 15/mes
```

---

### 2. Power Automate / RPA (~15-20 devs)

**Herramienta principal:** Claude Code + Copilot

**Casos de uso específicos:**

| Caso | Herramienta | Qué hace |
|------|-------------|----------|
| Debug de flows rotos | Claude | "This flow fails at step 5, why?" |
| Expresiones complejas | Copilot | Compose, condition, apply to each |
| Diseño de arquitectura | Claude | "Design a flow that does X" |
| Migración de flujos | Claude | Convert to new environment |
| Documentación | Claude | "Document this flow" |

**Métricas a medir:**
```
- Flows rotos/mes: Antes 12 → Target 4 (67% reducción)
- Tiempo en mantenimiento/mes: Antes 80hrs → Target 30hrs
- Flows nuevos/día: Antes 0.5 → Target 1.5
```

---

### 3. Copilot Studio + Azure Foundry (~10-15 devs)

**Herramienta principal:** Claude Code

**Casos de uso específicos:**

| Caso | Qué hace Claude |
|------|-----------------|
| Diseño de agents | Architecture de agent |
| Debug de agents | "Why is agent giving wrong response?" |
| Prompt engineering | Optimizar prompts |
| Integración Azure | Connectors, API calls |
| Testing | Generate test cases |

**Métricas a medir:**
```
- Success rate de agents: Antes 45% → Target 80%
- Tickets de "el agent no funciona": Antes 30/mes → Target 8/mes
- Tiempo de desarrollo por agent: Antes 3 sem → Target 1.5 sem
```

---

### 4. Low-code .NET / Angular (~50-60 devs)

**Herramienta principal:** Copilot

**Casos de uso específicos:**

| Caso | Qué hace Copilot |
|------|------------------|
| Boilerplate code | Models, controllers, services |
| Unit tests | Generar tests |
| CRUD operations | Create, read, update, delete |
| Componentes Angular | Components, services, modules |
| Refactoring | Mejorar código existente |

**Métricas a medir:**
```
- Líneas duplicadas: Antes 22% → Target 12%
- Tiempo por feature: Antes 3 días → Target 2 días
- Bugs en code review: Antes 3.2/PR → Target 1.5/PR
```

---

### 5. Staff Augmentation - Java/Node/Angular (~250-300 devs en cliente)

**Herramientas:** Copilot (todos) + Claude (seniors/leads)

**Copilot - Para todos:**

| Caso | Qué hace |
|------|----------|
| Code completion | Autocompletar código |
| Boilerplate | Crear clases, funciones base |
| Tests unitarios | Generar tests |
| Documentación | Comments, README |

**Claude - Para Seniors/Leads:**

| Caso | Qué hace |
|------|----------|
| Code review | "Review this PR and find issues" |
| Arquitectura | "Design solution for X" |
| Debug | "Why is this NullPointer here?" |
| Refactoring | "Refactor this to use patterns" |
| Legacy code | "Explain this legacy code" |

**Métricas a medir:**
```
- Líneas de código/mes/dev: Antes 450 → Target 600 (33% más)
- Tiempo en code review/PR: Antes 4hrs → Target 2hrs
- Bugs en producción: Antes 45/release → Target 25
- Onboarding time: Antes 6 sem → Target 4 sem
```

---

## Resumen: Cuántas licencias necesitas

| Herramienta | Cantidad | Costo |
|-------------|----------|-------|
| GitHub Copilot Business | 350 | $350 × $10 × 12 = **$42,000/año** |
| Claude Code (pro) | 100 | $100 × $20 × 12 = **$24,000/año** |
| **Total licencias** | 450 | **$66,000/año** |

---

## Cómo medir: Dashboard por Línea

### Weekly Metrics (por área)

```markdown
## Power BI - Semana X
| Métrica | Baseline | Actual | Target | Status |
|---------|----------|--------|--------|--------|
| Tiempo/reporte | 16hrs | 11hrs | 10hrs | 🟡 |
| Errores modelo | 15% | 8% | 5% | 🟡 |
| Tickets soporte | 45 | 20 | 15 | 🟡 |

## Staff Augmentation Java - Semana X
| Métrica | Baseline | Actual | Target | Status |
|---------|----------|--------|--------|--------|
| Líneas/mes | 450 | 520 | 600 | 🟡 |
| Bugs/release | 45 | 32 | 25 | 🟡 |
| Code review hrs | 4 | 2.5 | 2 | 🟢 |
```

---

## Quién paga: Distribución de costo

Si cada línea de negocio tiene su propio P&L:

| Línea | % Uso | Costo/año |
|-------|-------|-----------|
| Power BI | 15% | $9,900 |
| Power Automate | 5% | $3,300 |
| Copilot Studio | 5% | $3,300 |
| Low-code | 15% | $9,900 |
| Staff Augmentation | 60% | $39,600 |
| **Total** | 100% | $66,000 |

---

## Siguiente paso: Tu acción inmediata

1. **Presenta esto al área de investigación:**
   - "Denme datos de los últimos 6 meses por línea"
   - "Cuantifiquen el costo real"
   - "No quiero recomendaciones, quiero números"

2. **Si no tienen datos:**
   - "Entonces no hay caso de adopción"
   - No inviertes en humo

3. **Si tienen datos con ROI > 50%:**
   - Ejecutas la adopción
   - Mides con este framework

---

¿Quieres que cree el template de auditoría específico para cada línea de negocio?
