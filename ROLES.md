# Roles y Responsabilidades - Framework de Adopción IA

## Estructura de Gobernanza

Este documento define los roles necesarios para ejecutar el framework de adopción de IA, inspirados en modelos de Stanfond y adaptados a una organización de ~400 desarrolladores.

---

## Roles de Liderazgo

### 1. AI Adoption Executive Sponsor

**Responsabilidades:**
- Patrocinador ejecutivo del proyecto
- Asegurar presupuesto y recursos
- Remover bloqueos organizacionales
- Comunicar visión a alta dirección

**Perfil:**
- VP de Ingeniería o CTO
- 10+ años en la industria
- Capacidad de decisión de presupuesto

**Tiempo requerido:** 2-4 horas/semana

---

### 2. AI Adoption Lead (Technical Lead)

**Responsabilidades:**
- Líder técnico del programa
- Definición de estrategia técnica
- Coordinación entre equipos
- Reporting de métricas al sponsor
- Toma de decisiones técnicas diarias

**Perfil:**
- Senior Staff Engineer o Engineering Manager
- Conocimiento profundo de CI/CD y DevOps
- Habilidad para influir sin autoridad directa

**Tiempo requerido:** 20+ horas/semana (durante piloto)

---

### 3. Product Owner - IA Tools

**Responsabilidades:**
- Definición de roadmap de adopción
- Priorización de features/use cases
- Gestión del backlog de adopción
- Definición de éxito del producto

**Perfil:**
- Product Manager con experiencia en Developer Tools
- Entendimiento de workflows de desarrollo

**Tiempo requerido:** 10+ horas/semana

---

## Roles de Ejecución

### 4. Infrastructure Engineer

**Responsabilidades:**
- Configuración de licencias y accesos
- Integración con sistemas existentes
- Monitoreo de uso y salud del sistema
- Troubleshooting técnico

**Perfil:**
- DevOps/SRE con experiencia en SaaS
- Conocimiento de seguridad empresarial

**Cantidad recomendada:** 2 personas

---

### 5. Security & Compliance Lead

**Responsabilidades:**
- Evaluación de riesgos de seguridad
- Políticas de uso de datos
- Compliance con regulaciones
- Auditorías periódicas

**Perfil:**
- Security Engineer o Compliance Officer
- Certificaciones relevantes (CISSP, CISM)

**Tiempo requerido:** 5-10 horas/semana

---

### 6. Training Program Manager

**Responsabilidades:**
- Diseño del programa de formación
- Coordinación de sesiones
- Gestión de materiales
- Tracking de completion

**Perfil:**
- Learning & Development professional
- Experiencia en developer training

**Tiempo requerido:** 15+ horas/semana durante Fase 3

---

## Roles de Soporte

### 7. AI Champion

**Responsabilidades:**
- Primer adoptante en su equipo
- Mentor y soporte para compañeros
- Recopilación de feedback
- Identificación de blockers
- Celebración de wins

**Perfil:**
- Desarrollador influyente en su equipo
- Habilidades blandas desarrolladas
- Entusiasmo por nuevas tecnologías

**Cantidad recomendada:** 1 por cada 20-30 desarrolladores
(15-20 champions para 400 devs)

**Compensación sugerida:**
- Recognition formal
- Acceso temprano a features
- Participación en decisiones

---

### 8. Documentation Lead

**Responsabilidades:**
- Creación de documentación interna
- Mantenimiento de wiki/guides
- Actualización de mejores prácticas
- QA de contenido generado

**Perfil:**
- Desarrollador con habilidades de escritura
- Conocimiento de la herramienta

**Cantidad recomendada:** 1-2 personas

---

## Matrix de Responsabilidades (RACI)

| Actividad | Executive Sponsor | Adoption Lead | Infra Engineer | Security Lead | Training PM | Champion |
|-----------|-------------------|---------------|----------------|---------------|-------------|----------|
| Aprobar presupuesto | A | R | C | C | I | I |
| Configurar licencias | I | A | R | C | I | I |
| Seleccionar pilotos | A | R | C | C | I | C |
| Ejecutar piloto | I | A | R | C | R | R |
| Diseñar training | C | A | I | C | R | C |
| Capacitar usuarios | I | A | C | C | R | R |
| Monitorear métricas | I | R | R | C | I | R |
| Reportar progreso | A | R | I | I | I | I |

**R:** Responsible, **A:** Accountable, **C:** Consulted, **I:** Informed

---

## Skills Requeridos por Rol

### AI Adoption Lead

**Technical Skills:**
- [ ] Experiencia con GitHub Copilot o Claude Code
- [ ] Conocimiento de CI/CD pipelines
- [ ] Capacidad de análisis de datos
- [ ] Skills de integración de APIs

**Soft Skills:**
- [ ] Comunicación ejecutiva
- [ ] Gestión de stakeholders
- [ ] Resolución de conflictos
- [ ] Influence sin autoridad

---

### AI Champion

**Technical Skills:**
- [ ] Experiencia avanzada en al menos un stack
- [ ] Capacidad de teaching técnico
- [ ] Conocimiento de debugging

**Soft Skills:**
- [ ] Empatía
- [ ] Paciencia
- [ ] Habilidades de presentación
- [ ] Adaptabilidad

---

### Infrastructure Engineer

**Technical Skills:**
- [ ] Administración de GitHub Enterprise
- [ ] Conocimiento de OAuth/SAML
- [ ] Experiencia con SaaS integrations
- [ ] Scripting (Bash, Python)

**Soft Skills:**
- [ ] Atención al detalle
- [ ] Documentación
- [ ] Trabajo bajo presión

---

## Criteria de Selección - AI Champions

### Requisitos Obligatorios
- [ ] Mínimo 2 años en la empresa
- [ ] Evaluación de performance en top 30%
- [ ] Currículum de colaboración demostrado
- [ ] Interesse genuino en IA

### Requisitos Deseables
- [ ] Experiencia previa con Copilot/Claude
- [ ] Participación en iniciativas de tech leadership
- [ ] Habilidades de mentoring
- [ ] Comunidad interna activa

---

## Proceso de Selección de Champions

```
1. Nomination (Semana 1)
   ├── Self-nomination
   └── Manager nomination

2. Screening (Semana 2)
   ├── Review de performance
   └── Entrevista con Adoption Lead

3. Selección (Semana 3)
   ├── Confirmación de disponibilidad
   └── Asignación a equipos

4. Onboarding (Semana 4)
   ├── Training intensivo
   └── Asignación de projects piloto
```

---

## Compensación y Reconocimiento

### Para Champions
- **Monetario:** Bonus de $500-1000 al completar programa
- **Career:** Prioridad en promociones
- **Acceso:** Early access a nuevas features
- **Visibilidad:** Reconocimiento en all-hands
- **Learning:** Presupuesto para cursos ($500/año)

### Para Adoption Lead
- **Monetario:** Incluye en package salarial
- **Career:** Camino hacia Technical Fellow o Engineering Manager
- **Visibilidad:** Reporte directo a VP/CTO

---

## Governance y Decisiones

### daily Standups (Primer mes de piloto)
- 15 minutos
- Participation: Adoption Lead, Champions

### Weekly Review
- 1 hora
- Participation: Todos los roles de ejecución

### Bi-weekly Steering
- 1 hora
- Participation: Executive Sponsor, Adoption Lead, Product Owner

### Monthly Executive Update
- 30 minutos
- Participation: CTO, VP Eng, Adoption Lead

---

## Documentos de Referencia

- **Template de Champions:** `artefactos/champion-nomination.md`
- **Checklist de onboarding:** `artefactos/champion-onboarding.md`
- **Feedback form:** `artefactos/champion-feedback.md`

---

**Versión:** 1.0
**Última actualización:** Marzo 2026
