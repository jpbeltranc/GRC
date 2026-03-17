# Solución para identificar, analizar y evaluar riesgos de ciberseguridad y seguridad de la información (ISO/IEC 27005:2022)

## 1) Objetivo
Diseñar e implantar una solución práctica y trazable para gestionar riesgos de seguridad de la información y ciberseguridad, alineada con ISO/IEC 27005:2022, integrada con el SGSI (ISO/IEC 27001) y orientada a la toma de decisiones de negocio.

---

## 2) Principios de diseño
- **Contexto de negocio primero**: el riesgo se evalúa sobre procesos críticos, activos de información y objetivos estratégicos.
- **Trazabilidad end-to-end**: cada riesgo debe vincularse a activos, amenazas, vulnerabilidades, controles y decisión de tratamiento.
- **Repetibilidad**: método estándar para toda la organización con criterios homogéneos.
- **Priorización por impacto real**: financiera, operativa, legal/regulatoria, reputacional y de seguridad física cuando aplique.
- **Mejora continua**: ciclo permanente de monitoreo, revisión y revaloración del riesgo.

---

## 3) Alcance de la solución
La solución cubre:
1. Gobierno y modelo operativo del riesgo.
2. Inventario y clasificación de activos/procesos.
3. Identificación de escenarios de riesgo.
4. Análisis de riesgo (probabilidad e impacto).
5. Evaluación y priorización contra criterios de aceptación.
6. Tratamiento del riesgo y plan de implementación.
7. Monitoreo, KRIs, reporting ejecutivo y mejora continua.

---

## 4) Modelo operativo (roles y responsabilidades)
### Roles mínimos
- **Comité de Riesgos/Seguridad**: aprueba criterios de riesgo, apetito y excepciones.
- **CISO / Responsable de Seguridad**: custodio del método, coordinación global.
- **Dueños de proceso (Business Owners)**: validan impactos y aceptación.
- **Dueños de activos / servicios TI**: aportan contexto técnico y controles.
- **Riesgo y Cumplimiento / Auditoría interna**: revisión independiente y seguimiento.

### RACI resumido
- Definir metodología: CISO (R), Comité (A).
- Identificar riesgos: Dueños de proceso y activos (R), CISO (C).
- Evaluar/aprobar tratamiento: Comité (A), CISO + negocio (R).
- Seguimiento de planes: Dueños de plan (R), CISO (C), Comité (I/A para críticos).

---

## 5) Método ISO/IEC 27005:2022 adaptado (paso a paso)

## Paso 0: Establecer contexto
Definir antes de evaluar:
- Unidades de negocio y procesos en alcance.
- Obligaciones legales/regulatorias/contractuales.
- Dependencias de terceros, cloud y cadena de suministro.
- Criterios de impacto y probabilidad.
- Escala de valoración y umbrales de aceptación.

**Entregables**:
- Documento de contexto.
- Matriz de criterios de riesgo.
- Declaración de apetito/tolerancia al riesgo.

## Paso 1: Identificación de riesgos
Usar enfoque por **escenarios de riesgo**:
- **Activo/proceso afectado** (qué importa).
- **Amenaza** (qué puede ocurrir).
- **Vulnerabilidad/condición** (por qué podría ocurrir).
- **Evento** (cómo se materializa).
- **Consecuencia** (qué daño genera).

Fuentes recomendadas:
- Inventario de activos, BIA, incidentes históricos, auditorías, pentests, threat intel, proveedores.

**Plantilla breve de escenario**:
- ID riesgo
- Proceso/activo
- Descripción del escenario
- Causas y vulnerabilidades
- Controles existentes
- Consecuencias potenciales

## Paso 2: Análisis de riesgos
Analizar cada escenario con dos dimensiones:
1. **Probabilidad** (p. ej. 1–5): muy baja a muy alta.
2. **Impacto** (p. ej. 1–5): financiero, operativo, legal, reputacional, clientes.

Calcular:
- **Riesgo inherente** = Probabilidad × Impacto (sin considerar controles).
- **Eficacia de controles** (porcentaje o escala cualitativa).
- **Riesgo residual** = Riesgo inherente ajustado por controles.

Recomendación:
- Combinar análisis **cualitativo** (inicio) con **cuantitativo** para riesgos críticos (pérdida anual esperada, rangos de pérdida, simulaciones sencillas).

## Paso 3: Evaluación de riesgos
Comparar riesgo residual con criterios definidos:
- **Aceptable** (dentro de tolerancia).
- **Requiere tratamiento** (excede tolerancia).
- **Escalamiento ejecutivo** (riesgo crítico/no aceptable).

Salida clave:
- Ranking priorizado de riesgos por criticidad y urgencia.

## Paso 4: Tratamiento del riesgo
Seleccionar una estrategia por riesgo:
- **Mitigar** (implementar/mejorar controles).
- **Transferir/compartir** (seguros, contratos, outsourcing).
- **Evitar** (dejar de realizar la actividad).
- **Aceptar** (decisión formal con justificación y vigencia).

Cada plan de tratamiento debe incluir:
- Acciones concretas.
- Responsable y presupuesto.
- Fecha objetivo.
- Riesgo objetivo (target residual).
- Dependencias y métricas de avance.

## Paso 5: Aceptación del riesgo
Formalizar aprobaciones por nivel:
- Riesgos bajos/medios: dueño de proceso + seguridad.
- Riesgos altos/críticos: comité/directorio según política.

## Paso 6: Monitoreo y revisión continua
Frecuencia mínima recomendada:
- Riesgos críticos: mensual.
- Riesgos altos: trimestral.
- Resto: semestral/anual.

Eventos gatillo para revaluar:
- Incidentes severos, cambios tecnológicos, fusiones, nuevos proveedores críticos, cambios regulatorios.

---

## 6) Estructura del registro de riesgos (data model mínimo)
Campos recomendados:
- ID, fecha alta, estado.
- Proceso/servicio y activo asociado.
- Dueño del riesgo.
- Escenario de riesgo (amenaza-vulnerabilidad-consecuencia).
- Probabilidad e impacto (inherente/residual).
- Controles existentes y su eficacia.
- Decisión de tratamiento.
- Plan de acción, responsable, vencimiento.
- Fecha de última revisión.
- Evidencias y enlaces a tickets/proyectos.

---

## 7) Escala ejemplo (5x5)
### Probabilidad
1. Rara
2. Improbable
3. Posible
4. Probable
5. Casi cierta

### Impacto
1. Insignificante
2. Menor
3. Moderado
4. Mayor
5. Severo

### Criterio de decisión (ejemplo)
- 1–5: Bajo (aceptable con seguimiento)
- 6–10: Medio (tratamiento según costo-beneficio)
- 11–15: Alto (tratamiento obligatorio)
- 16–25: Crítico (escalamiento inmediato)

---

## 8) Hoja de ruta de implementación (90 días)
### Fase 1 (Semanas 1–3): Diseño
- Aprobar metodología, escalas y apetito de riesgo.
- Definir gobierno, RACI y flujo de aprobación.
- Diseñar plantillas y registro central de riesgos.

### Fase 2 (Semanas 4–7): Línea base
- Levantar activos/procesos críticos.
- Talleres de identificación de escenarios.
- Evaluación inicial y mapa de calor.

### Fase 3 (Semanas 8–10): Tratamiento
- Priorizar top riesgos.
- Definir plan de tratamiento con responsables y presupuesto.
- Alinear con controles del SGSI y plan anual de seguridad.

### Fase 4 (Semanas 11–13): Operación
- Lanzar tablero de KRIs/KPIs.
- Entrenar dueños de riesgo.
- Establecer ciclo de revisión y reporting ejecutivo.

---

## 9) Indicadores (KRIs/KPIs) sugeridos
- % riesgos críticos con plan aprobado.
- % planes vencidos.
- Tiempo medio de cierre de acciones de riesgo.
- % activos críticos sin evaluación vigente.
- Tendencia de riesgo residual por dominio (identidades, endpoint, cloud, terceros, etc.).
- % excepciones de control activas y vencidas.

---

## 10) Stack recomendado (práctico)
- **Registro de riesgos**: inicialmente hoja estructurada o herramienta GRC.
- **Fuente técnica**: integración con vulnerabilidades, SIEM/SOC, CMDB, IAM.
- **Gestión de acciones**: Jira/ServiceNow/Azure DevOps.
- **Dashboard ejecutivo**: Power BI/Tableau/Looker.

Principio clave: comenzar simple y escalar a automatización progresiva.

---

## 11) Entregables mínimos para “go-live”
1. Metodología de evaluación y criterios aprobados.
2. Registro de riesgos con línea base inicial.
3. Top riesgos priorizados y plan de tratamiento firmado.
4. Evidencias de aceptación de riesgo.
5. Tablero de seguimiento para comité.
6. Calendario anual de revisiones.

---

## 12) Recomendaciones de éxito
- No evaluar riesgos “en abstracto”: usar escenarios concretos por proceso.
- Vincular cada riesgo a una decisión ejecutiva (tratar, aceptar, evitar, transferir).
- Evitar sobre-complejidad matemática al inicio; priorizar consistencia.
- Revisar periódicamente efectividad real de controles, no solo su existencia documental.
- Mantener trazabilidad entre riesgo, control, acción y evidencia.

