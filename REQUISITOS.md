# Artefactos a Solicitar al Área de Investigación

## Contexto

El área de investigación debe transformar su output en entregables útiles para la adopción. Este documento lista exactamente qué artefactos pedir, en qué formato, y con qué contenido mínimo para que tengan valor real.

---

## Artefactos Estratégicos

### 1. Matriz de Priorización de Proyectos

**¿Qué es?** Documento que mapea todos los proyectos de la empresa y los prioriza según potencial de mejora con IA.

**Contenido mínimo requerido:**
```
| Proyecto | Tecnología | Complejidad | Equipo | Impacto ROI | Prioridad |
|----------|------------|-------------|--------|-------------|-----------|
| API Core | Java | Alta | 15 devs | $150K/año | 1 |
| Frontend | React | Media | 10 devs | $80K/año | 2 |
```

**Por qué lo necesitas:** Para justificar el roadmap y saber dónde empezar el piloto.

**Formato:** Excel/CSV + Presentación ejecutiva

---

### 2. Informe de Viabilidad Técnica

**¿Qué es?** Análisis de compatibilidad de Copilot/Claude con la infraestructura actual.

**Contenido mínimo requerido:**
- IDEs utilizados (VS Code, IntelliJ, etc.)
- Versiones de Git
- Políticas de red/firewall
- Storage y datos procesados
- Conflictos con políticas de seguridad existentes

**Por qué lo necesitas:** Para evitar bloqueos técnicos en la implementación.

**Formato:** PDF técnico + checklist de requisitos

---

### 3. Análisis Comparativo Herramientas

**¿Qué es?** Estudio detallado de Copilot vs Claude Code para la empresa.

**Contenido mínimo requerido:**
```
| Feature | Copilot | Claude Code | Recomendación |
|---------|---------|-------------|---------------|
| Code completion | ✅ | ✅ | Copilot |
| Code review | ⚠️ Limitado | ✅ Avanzado | Claude |
| Refactoring | ✅ Básico | ✅ Avanzado | Claude |
| Security scanning | ✅ | ✅ | Ambos |
| Price/user/month | $10 | $20+ | Copilot |
```

**Por qué lo necesitas:** Para decidir estrategia de licencias y uso.

**Formato:** PDF + spreadsheet con análisis

---

### 4. Business Case con ROI

**¿Qué es?** Documento financiero para presentar a executives.

**Contenido mínimo requerido:**
- Costos (licencias, formación, implementación)
- Beneficios cuantificados (horas ahorradas, bugs evitados)
- ROI proyectado
- Payback period
- Riesgo de no adoptar

**Por qué lo necesitas:** Para obtener aprobación de presupuesto.

**Formato:** Presentación ejecutiva (10-15 slides) + Excel con proyecciones

---

## Artefactos de Formación

### 5. Curriculum de Capacitación

**¿Qué es?** Programa estructurado de formación por niveles.

**Contenido mínimo requerido:**
```
Nivel 1: Fundamentos (4 horas)
├── Módulo 1: Introducción a IA Generativa (30 min)
├── Módulo 2: GitHub Copilot Basics (1 hora)
├── Módulo 3: Claude Code Basics (1 hora)
├── Módulo 4: Mejores Prácticas (1 hora)
└── Módulo 5: hands-on Lab (30 min)
```

**Por qué lo necesitas:** Para estandarizar la formación y medir progreso.

**Formato:** Slides + Labs + Videos

---

### 6. Material Didáctico por Herramienta

**¿Qué es?** Contenido específico para cada herramienta.

**Para GitHub Copilot:**
- Quick start guide
- Shortcuts y tips
- Configuración recomendada
- Casos de uso por lenguaje
- Troubleshooting común

**Para Claude Code:**
- Quick start guide
- CLI commands reference
- Integration guides
- Best practices
- Troubleshooting

**Por qué lo necesitas:** Para que los devs tengan referencia rápida.

**Formato:** PDFs + Cheat sheets (1 página)

---

### 7. Laboratorio Práctico

**¿Qué es?** Ejercicios prácticos para hands-on.

**Contenido mínimo requerido:**
```
Lab 1: Primeros pasos
- Task: Completar función de login
- Goal: 80% completado con IA
- Time: 30 minutos

Lab 2: Code Review Asistido
- Task: Review de PR con Claude
- Goal: Identificar 3 issues
- Time: 20 minutos
```

**Por qué lo necesitas:** Para validar aprendizaje en formación.

**Formato:** Repositorio Git con ejercicios + solución

---

## Artefactos de Métricas

### 8. Baseline de Productividad Actual

**¿Qué es?** Datos de productividad antes de IA.

**Contenido mínimo requerido:**
- Velocity promedio por equipo
- Tiempo promedio en code review
- Tasa de bugs por release
- Tiempo de onboarding
- Líneas de código por developer/mes

**Por qué lo necesitas:** Para comparar y demostrar mejora post-IA.

**Formato:** Dashboard + Export de Jira/Git

---

### 9. Framework de Métricas

**¿Qué es?** Definición de KPIs a trackear.

**Contenido mínimo requerido:**
- Definición de cada métrica
- Método de cálculo
- Frecuencia de medición
- Dashboard template
- Alerts thresholds

**Por qué lo necesitas:** Para medir éxito consistentemente.

**Formato:** Documento + Templates de dashboard

---

### 10. Template de Reporte Semanal

**¿Qué es?** Formato estándar para status updates.

**Contenido requerido:**
- Adoption rate
- Top features used
- Blockers identificados
- Wins celebrados
- Próxima semana goals

**Por qué lo necesitas:** Para reporting consistente.

**Formato:** Markdown template + Ejemplo

---

## Artefactos de Governance

### 11. Política de Uso de IA

**¿Qué es?** Guidelines de uso responsable.

**Contenido mínimo requerido:**
- Datos que NO pueden enviarse a IA
- Casos de uso permitidos
- Review requirements
- Compliance requirements
- Consequences de misuse

**Por qué lo necesitas:** Para evitar riesgos de seguridad.

**Formato:** PDF + Acknowledgment form

---

### 12. Plan de Comunicación

**¿Qué es?** Estrategia de comunicación del cambio.

**Contenido mínimo requerido:**
- Mensajes clave por audiencia
- Canales de comunicación
- Frecuencia
- Q&A prepared
- Announcement timeline

**Por qué lo necesitas:** Para manejar el cambio efectivamente.

**Formato:** Documento + Calendario

---

## Artefactos Técnicos

### 13. Setup Guide Técnico

**¿Qué es?** Instrucciones de instalación/configuración.

**Contenido mínimo requerido:**
- Requisitos de sistema
- Pasos de instalación
- Configuración de empresa
- Troubleshooting inicial
- Verification steps

**Por qué lo necesitas:** Para deployment consistente.

**Formato:** PDF + Video

---

### 14. Integración con CI/CD

**¿Qué es?** Pipelines para incorporar IA en DevOps.

**Contenido requerido:**
- GitHub Actions workflow
- Pre-commit hooks
- Code quality gates
- Security scanning

**Por qué lo necesitas:** Para embedding en workflows.

**Formato:** Código en repositorio + Documentación

---

## Checklist de Entregables

### Para Aprobación (Semana 4)
- [ ] Matriz de Priorización
- [ ] Informe Viabilidad Técnica
- [ ] Análisis Comparativo
- [ ] Business Case con ROI

### Para Formación (Semana 12)
- [ ] Curriculum
- [ ] Material Didáctico
- [ ] Laboratorios Prácticos

### Para Métricas (Semana 4)
- [ ] Baseline de Productividad
- [ ] Framework de Métricas
- [ ] Template de Reporte

### Para Governance (Semana 8)
- [ ] Política de Uso
- [ ] Plan de Comunicación
- [ ] Setup Guide
- [ ] Integración CI/CD

---

## Formato de Solicitud

### Email Template para Investigación

```
Subject: Solicitud de Artefactos - Proyecto Adopción IA

Hola [Nombre],

Para avanzar con el proyecto de adopción de GitHub Copilot y Claude Code, necesitamos los siguientes artefactos del área de investigación:

[Lista de artefactos con deadline]

Formato esperado: [PDF/Excel/etc]
Deadline: [Fecha]

¿Podemos agendar una reunión para validar los entregables?

Gracias,
[Tu nombre]
```

---

## Valor Agregado que Debe Tener la Investigación

Para que la investigación tenga valor, cada artefacto debe:

1. **Ser específico** - No genérico, adaptado a la empresa
2. **Ser cuantificable** - Números reales, no estimaciones vagas
3. **Ser accionable** - Conclusiones claras y siguientes pasos
4. **Ser aprobado** - Con sign-off de stakeholders

### Preguntas de Validación

Antes de aceptar un artefacto, responde:
- ¿Tiene datos reales de la empresa?
- ¿Las conclusiones son claras?
- ¿Sé qué hacer con esta información?
- ¿Está aprobado por el sponsor?

---

**Versión:** 1.0
**Última actualización:** Marzo 2026
