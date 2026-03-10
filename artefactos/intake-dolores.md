# INTAKE - Identificación de Oportunidad IA

## ¿Para qué sirve este documento?

Este documento es el PRIMERO que debe completar el área de investigación. 
**Sin este documento lleno, no hay adopción.**

El objetivo es responder:
1. ¿A qué área/equipo aplican las herramientas de IA?
2. ¿Qué proceso específico vamos a mejorar?
3. ¿Por qué necesitamos mejorar esto? (negocio, no moda)
4. ¿Cuánto nos cuesta el problema actual?

---

## Datos del Area Solicitante

**Línea de negocio:** [COMPLETAR]

| Campo | Respuesta |
|-------|-----------|
| Nombre del líder de área | |
| Cantidad de personas en el equipo | |
| Proyectos activos actualmente | |
| Tecnología principal del equipo | |
| Objetivo del área este año | |

---

## Pregunta 1: ¿A qué proceso aplican IA?

**No decir:** "Mejorar productividad del equipo"
**Sí decir:** "Automatizar la creación de tests unitarios en proyectos Java"

### Tu respuesta:

```
Proceso específico al que queremos aplicar IA:

1. Proceso: _________________________________
   - Descripción: ____________________________
   - Frecuencia: _____________________________
   - Quién lo hace: __________________________

2. Proceso: _________________________________
   - Descripción: ____________________________
   - Frecuencia: _____________________________
   - Quién lo hace: __________________________

3. Proceso: _________________________________
   - Descripción: ____________________________
   - Frecuencia: _____________________________
   - Quién lo hace: __________________________
```

---

## Pregunta 2: ¿Por qué necesitan mejorar esto? (NEGOCIO)

**No aceptar:** "Porque está de moda"
**No aceptar:** "Porque la competencia lo hace"
**Sí aceptar:** "Porque nuestros clientes se quejan de X"

### Tu respuesta:

```
Problema de NEGOCIO que queremos resolver:

1. Problema:
   - Qué pasa: ________________________________
   - Cuánto nos cuesta: $_____________________/año
   - Cómo afecta al cliente: _________________

2. Problema:
   - Qué pasa: ________________________________
   - Cuánto nos cuesta: $_____________________/año
   - Cómo afecta al cliente: _________________

3. Problema:
   - Qué pasa: ________________________________
   - Cuánto nos cuesta: $_____________________/año
   - Cómo afecta al cliente: _________________
```

---

## Pregunta 3: ¿Qué han intentado antes?

### Tu respuesta:

```
Soluciones intentadas anteriormente:

| Solución | Resultado | Por qué no funcionó |
|----------|-----------|---------------------|
| | | |
| | | |
| | | |
```

---

## Pregunta 4: ¿Cómo medirían el éxito?

**No aceptar:** "Medir si usan la herramienta"
**Sí aceptar:** "Medir si los bugs en producción bajan 30%"

### Tu respuesta:

```
Métricas de éxito (deben ser medibles y relevantes para negocio):

| Métrica actual | Target con IA | Cómo se mide |
|---------------|---------------|---------------|
| | | |
| | | |
| | | |
```

---

## Pregunta 5: ¿Cuántas personas se beneficiarían?

### Tu respuesta:

```
Cantidad de personas que usarían esto directamente:

- Desarrolladores/analistas: _______
- Técnicos: _______
- Otros: _______
Total: _______ personas
```

---

## Pregunta 6: ¿Cuál es la urgencia?

### Tu respuesta:

```
| Factor | Nivel (1-5) | Explicación |
|--------|-------------|-------------|
| Impacto en revenue | | |
| Presión del cliente | | |
| Competencia lo tiene | | |
| Problema se empeora | | |
```

---

## Pregunta 7: ¿Hay budget disponible?

### Tu respuesta:

```
Presupuesto disponible para este initiative:

$_________________ (año 1)

Incluye:
[ ] Licencias
[ ] Formación
[ ] Horas de implementación
[ ] Otras: ____________
```

---

## Resumen: Antes de aprobar adopción

| Pregunta | Respuesta requerida |
|----------|---------------------|
| ¿Tenemos un proceso específico? | Sí/No + descripción |
| ¿Tenemos un problema de negocio cuantificado? | Sí/No + $ |
| ¿Tenemos métricas de éxito? | Sí/No + targets |
| ¿Hay urgencia justificada? | Sí/No +理由 |
| ¿Hay budget? | Sí/No + $ |

---

## Para uso del área de investigación

**Este documento debe ser completado por el líder del área ANTES de cualquier análisis de IA.**

Si el líder no puede responder estas preguntas con datos concretos, NO hay caso de adopción.

---

## Ejemplo completado:

### Datos del Area Solicitante

**Línea de negocio:** Staff Augmentation - Java

| Campo | Respuesta |
|-------|-----------|
| Nombre del líder de área | Carlos Mendoza |
| Cantidad de personas en el equipo | 8 developers |
| Proyectos activos actualmente | 2 proyectos para cliente X |
| Tecnología principal del equipo | Java 17, Spring Boot |
| Objetivo del área este año | Entregar proyectos a tiempo con calidad |

---

## Pregunta 1: ¿A qué proceso aplican IA?

```
Proceso específico al que queremos aplicar IA:

1. Proceso: Code Review
   - Descripción: Revisión de código de PRs antes de merge
   - Frecuencia: 24 PRs/semana
   - Quién lo hace: Tech lead + seniors (4 personas)

2. Proceso: Creación de tests unitarios
   - Descripción: Writing de unit tests para cada feature
   - Frecuencia: ~60 tests/semana
   - Todos los devs (8 personas)

3. Proceso: Documentación de código
   - Descripción: Javadoc, READMEs, comentarios
   - Frecuencia: Cada PR
   - Todos los devs (8 personas)
```

---

## Pregunta 2: ¿Por qué necesitan mejorar esto? (NEGOCIO)

```
Problema de NEGOCIO que queremos resolver:

1. Problema: Code reviews tardan demasiado
   - Qué pasa: El tech lead pasa 8hrs/semana en code review, bloqueando otros trabajos
   - Cuánto nos cuesta: $4,800/mes ($57,600/año) - tiempo de senior a $50/hr
   - Cómo afecta al cliente: Retrasos en entrega de features

2. Problema: Bugs en producción
   - Qué pasa: Último release tuvo 12 bugs en prod, 2 críticos
   - Cuánto nos cuesta: $24,000/año en hotfixes + insatisfacción cliente
   - Cómo afecta al cliente: Sistema inestable, llamadas de soporte

3. Problema: Developers escriben código repetitivo
   - Qué pasa: 18% de código duplicado según SonarQube
   - Cuánto nos cuesta: $36,000/año en rework y mantenimiento
   - Cómo afecta al cliente: Código difícil de mantener, más bugs futuros
```

---

## Pregunta 3: ¿Qué han intentado antes?

```
| Solución | Resultado | Por qué no funcionó |
|----------|-----------|---------------------|
| Estándares de código | Parcial | No se cumplía, sin enforcement |
| Pair programming | No implementado | Costoso, no hay tiempo |
| SonarQube | Implementado | Detecta pero no previene |
| Training de clean code | Parcial | Gente lo sabe pero no lo aplica |
```

---

## Pregunta 4: ¿Cómo medirían el éxito?

```
| Métrica actual | Target con IA | Cómo se mide |
|---------------|---------------|---------------|
| Tiempo en code review: 8hrs/sem | 4hrs/sem | GitHub analytics |
| Bugs en producción: 12/release | 6/release | Jira |
| Código duplicado: 18% | 10% | SonarQube |
| Tests creados: 30/semana | 60/semana | JUnit count |
```

---

## Pregunta 5: ¿Cuántas personas se beneficiarían?

```
Cantidad de personas que usarían esto directamente:

- Desarrolladores/analistas: 8
- Técnicos: 1 (tech lead)
- Otros: 0
Total: 9 personas
```

---

## Pregunta 6: ¿Cuál es la urgencia?

```
| Factor | Nivel (1-5) | Explicación |
|--------|-------------|-------------|
| Impacto en revenue | 4 | Retrasos afectan facturable |
| Presión del cliente | 3 | Cliente pidió mejor calidad |
| Competencia lo tiene | 2 | No sabemos |
| Problema se empeora | 4 | Deuda técnica crece |
```

---

## Pregunta 7: ¿Hay budget disponible?

```
Presupuesto disponible para este initiative:

$10,000 (año 1)

Incluye:
[x] Licencias (Copilot - 8 devs x $10 x 12 = $960)
[x] Formación ($2,000)
[x] Horas de implementación ($5,000)
[x] Otras: _documentación, tooling_
```

---

## Resumen: Antes de aprobar adopción

| Pregunta | Respuesta |
|----------|-----------|
| ¿Tenemos un proceso específico? | ✅ SÍ - Code review, tests, documentación |
| ¿Tenemos un problema de negocio cuantificado? | ✅ SÍ - $117,600/año en problemas |
| ¿Tenemos métricas de éxito? | ✅ SÍ - 4 métricas con targets |
| ¿Hay urgencia justificada? | ✅ SÍ - Afecta revenue y cliente |
| ¿Hay budget? | ✅ SÍ - $10,000 disponible |

**CONCLUSIÓN: Hay caso de adopción - PROCEDER**
