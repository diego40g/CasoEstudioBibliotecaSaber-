# Entregable 01: Documentación Inicial de Requisitos

**Unidad 1 — Temas 1 y 2 | Valor: 10% de la nota final**  
**Fecha de entrega:** Fin de semana 2 (según calendario del curso)

---

## 📖 Lectura Previa Obligatoria

Antes de iniciar este entregable, el equipo debe leer completamente el **[Caso de Estudio: Biblioteca "Saber+"](../Caso_Estudio.md)**.

---

## 🎯 Objetivo

Aplicar las técnicas de análisis de requisitos y documentación vistas en los Temas 1 y 2 para transformar la información del caso de estudio en artefactos formales de ingeniería de software.

---

## 📋 Tareas

### Tarea 1 — Identificación de Actores y Alcance (2.5 puntos)

**Basándose en el caso de estudio:**

1. **Identifica y documenta** todos los actores del sistema (primarios y secundarios), describiendo:
   - Su rol dentro del sistema.
   - Sus necesidades principales.
   - Su frecuencia de uso estimada.

2. **Define el alcance del MVP** (Producto Mínimo Viable) respondiendo:
   - ¿Qué módulos estarán en el MVP? Justifica con base en las prioridades del caso.
   - ¿Qué módulos quedan fuera del MVP para versiones futuras? ¿Por qué?
   - ¿Cuáles son los límites del sistema? (¿Qué hace el sistema y qué NO hace?)

3. **Elabora la Matriz de Influencia-Interés** de los stakeholders identificados en el caso.

> 💡 **Pista:** El caso de estudio ya lista los stakeholders; tu trabajo es analizarlos, clasificarlos y representarlos visualmente.

---

### Tarea 2 — Historias de Usuario (5.0 puntos)

**Redacta mínimo 8 Historias de Usuario** para el sistema "Saber+", cubriendo al menos los módulos de alta prioridad.

**Requisitos de cada Historia de Usuario:**

- Seguir el formato: `Como [actor], quiero [acción], para [beneficio]`
- Incluir **mínimo 3 criterios de aceptación** por historia (formato Gherkin: Dado/Cuando/Entonces)
- Incluir **reglas de negocio** asociadas (referenciadas desde el caso de estudio)
- Evaluar y documentar el criterio **INVEST** para cada historia
- Asignar **prioridad** (Alta/Media/Baja) y **estimación** en puntos de historia

**Distribución mínima sugerida:**

| Actor         | Mínimo de HUs |
| ------------- | ------------- |
| Estudiante    | 3             |
| Bibliotecario | 3             |
| Docente       | 1             |
| Administrador | 1             |

> 📄 Usa la plantilla disponible en [`/Recursos/plantilla_historia_usuario.md`](../../Recursos/plantilla_historia_usuario.md)

---

### Tarea 3 — Especificación de Requisitos SRS (2.5 puntos)

**Elabora un documento SRS preliminar** que incluya:

1. **Sección 1 - Introducción:**
   - Propósito del documento
   - Alcance del sistema (basado en la Tarea 1)
   - Glosario con mínimo 10 términos del dominio

2. **Sección 3.1 - Requisitos Funcionales:** Documenta al menos **10 RF** distribuidos entre los módulos de alta prioridad, con:
   - ID (RF-001, RF-002...)
   - Descripción
   - Prioridad
   - Criterios de aceptación

3. **Sección 3.2 - Requisitos No Funcionales:** Documenta al menos **5 RNF** con métricas medibles (rendimiento, seguridad, usabilidad, disponibilidad).

4. **Sección 4 - Matriz de Trazabilidad:** Vincula al menos 5 RF con sus HUs correspondientes.

> 📄 Usa la plantilla disponible en [`/Recursos/plantilla_srs.md`](../../Recursos/plantilla_srs.md)

---

## 📁 Estructura de Entrega

```
Entregable_01/
├── actores_y_alcance.md          ← Tarea 1
├── historias_de_usuario/
│   ├── HU-001_[titulo].md
│   ├── HU-002_[titulo].md
│   └── ... (mínimo 8 HUs)
└── SRS_v1.0.md                   ← Tarea 3
```

---

## ✅ Criterios de Evaluación

| Criterio                                                              | Puntos                |
| --------------------------------------------------------------------- | --------------------- |
| **Tarea 1:** Actores bien identificados y justificados                | 1.0                   |
| **Tarea 1:** Alcance del MVP definido con justificación               | 0.75                  |
| **Tarea 1:** Matriz de Influencia-Interés completa                    | 0.75                  |
| **Tarea 2:** HUs con formato correcto (Como/Quiero/Para)              | 1.0                   |
| **Tarea 2:** Criterios de aceptación en Gherkin claros y verificables | 1.5                   |
| **Tarea 2:** Evaluación INVEST documentada                            | 0.75                  |
| **Tarea 2:** Reglas de negocio referenciadas correctamente            | 0.75                  |
| **Tarea 3:** SRS con estructura correcta y glosario                   | 0.75                  |
| **Tarea 3:** RF con descripción completa y criterios                  | 1.0                   |
| **Tarea 3:** RNF con métricas medibles                                | 0.75                  |
| **Tarea 3:** Matriz de trazabilidad RF↔HU                             | 0.0 (incluido en RNF) |
| **General:** Redacción clara, consistencia y presentación             | 0.0 (transversal)     |
| **TOTAL**                                                             | **10.0**              |

> ⚠️ Las HUs que no tengan criterios de aceptación verificables se considerarán incompletas.

---

## 💡 Preguntas Guía para el Análisis

Antes de escribir, responde estas preguntas en equipo:

1. ¿Qué problema concreto resuelve el sistema para cada actor?
2. ¿Qué pasaría si no existiera el nuevo sistema? (ayuda a definir el valor)
3. ¿Qué reglas de negocio del caso son restricciones inamovibles? ¿Cuáles son negociables?
4. ¿Hay conflictos de intereses entre stakeholders? (ej: lo que quiere el estudiante vs. lo que puede gestionar el bibliotecario)
5. ¿Qué información del caso falta y necesitaría aclararse con el cliente?

---

## 📚 Recursos de Apoyo

- [Tema 1: Introducción al Análisis de Requisitos](../../Unidad_01_Fundamentos_Analisis/Tema_01_Introduccion_Analisis_Requisitos.md)
- [Tema 2: Técnicas de Levantamiento y Documentación](../../Unidad_01_Fundamentos_Analisis/Tema_02_Tecnicas_Levantamiento_Documentacion.md)
- [Plantilla Historia de Usuario](../../Recursos/plantilla_historia_usuario.md)
- [Plantilla SRS](../../Recursos/plantilla_srs.md)
