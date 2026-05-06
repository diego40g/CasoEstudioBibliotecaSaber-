# Entregable 04: Calidad y Pruebas

**Unidad 3 — Temas 5 y 6 | Valor: 10% de la nota final**  
**Fecha de entrega:** Fin de semana 5 (según calendario del curso)

---

## 📖 Lectura Previa Obligatoria

- [Caso de Estudio: Biblioteca "Saber+"](../Caso_Estudio.md) — Reglas de negocio (sección Reglas de negocio actuales)
- [Entregables 01, 02 y 03](../) (deben estar completados)
- [Tema 5: Calidad de Software y Testing](../../Unidad_03_Implementacion_Calidad/Tema_05_Calidad_Testing_Proyecto.md)
- [Tema 6: DevOps Básico y CI/CD](../../Unidad_03_Implementacion_Calidad/Tema_06_DevOps_CICD.md)

---

## 🎯 Objetivo

Aplicar prácticas de aseguramiento de calidad al proyecto "Saber+": implementar pruebas unitarias para la lógica de negocio crítica, configurar un pipeline de CI/CD y generar un reporte de calidad del código.

---

## 📋 Tareas

### Tarea 1 — Pruebas Unitarias (4.0 puntos)

Implementa pruebas unitarias para la **lógica de negocio crítica** del sistema usando **Jest** (o Vitest si el equipo lo prefiere).

#### Módulo obligatorio: Cálculo de Multas

El caso de estudio define las siguientes reglas para multas:

```
- $0.25 por día de retraso, por ejemplar
- Días de préstamo: 7 (estudiante), 15 (docente), 3 (usuario externo)
- Bloqueo si multa acumulada ≥ $5.00
- Máximo 2 renovaciones consecutivas
- Una renovación reinicia el contador de días desde la nueva fecha
```

**Implementa y prueba la siguiente función:**

```typescript
// src/lib/multas.ts
export function calcularMulta(
  fechaPrestamo: Date,
  fechaDevolucion: Date,
  rolUsuario: "estudiante" | "docente" | "externo",
): number;

export function estaBloquedo(multaAcumulada: number): boolean;

export function calcularFechaVencimiento(
  fechaPrestamo: Date,
  rolUsuario: "estudiante" | "docente" | "externo",
  esRenovacion?: boolean,
): Date;
```

**Casos de prueba requeridos (mínimo 12 tests):**

| #   | Caso de prueba                                                    |
| --- | ----------------------------------------------------------------- |
| 1   | Devolución a tiempo → multa = $0                                  |
| 2   | Devolución 1 día tarde, estudiante → multa = $0.25                |
| 3   | Devolución 5 días tarde, estudiante → multa = $1.25               |
| 4   | Devolución 3 días tarde, docente → multa = $0.75                  |
| 5   | Devolución 10 días tarde, externo → multa = $2.50                 |
| 6   | Multa acumulada $4.99 → NO bloqueado                              |
| 7   | Multa acumulada $5.00 → bloqueado                                 |
| 8   | Multa acumulada $8.50 → bloqueado                                 |
| 9   | Fecha vencimiento estudiante = fechaPrestamo + 7 días             |
| 10  | Fecha vencimiento docente = fechaPrestamo + 15 días               |
| 11  | Fecha vencimiento externo = fechaPrestamo + 3 días                |
| 12  | Caso edge: devolución exactamente en la fecha límite → multa = $0 |

#### Módulo adicional (elige 1 de los siguientes, +2 puntos de profundidad):

**Opción A: Gestión de Reservas**

```typescript
// Prueba las reglas:
// - Un usuario puede tener máximo 2 reservas activas
// - Una reserva expira si no se recoge en 48 horas de disponibilidad
// - No se puede reservar un libro que ya se tiene prestado
```

**Opción B: Validación de Préstamos**

```typescript
// Prueba las reglas:
// - Máximo 3 libros simultáneos para estudiante
// - Máximo 5 libros para docente
// - No se puede prestar si hay multa ≥ $5.00
// - No se puede renovar más de 2 veces
// - No se puede renovar si hay reserva activa del libro
```

**Estructura mínima de cada test (patrón AAA):**

```typescript
describe("calcularMulta", () => {
  it("debe retornar $0 cuando la devolución es a tiempo", () => {
    // Arrange
    const fechaPrestamo = new Date("2026-05-01");
    const fechaDevolucion = new Date("2026-05-07"); // exactamente 7 días

    // Act
    const resultado = calcularMulta(
      fechaPrestamo,
      fechaDevolucion,
      "estudiante",
    );

    // Assert
    expect(resultado).toBe(0);
  });
});
```

---

### Tarea 2 — Pipeline CI/CD (3.0 puntos)

Configura un **pipeline de GitHub Actions** en el repositorio del proyecto.

#### Pipeline mínimo requerido: `.github/workflows/ci.yml`

El pipeline debe ejecutarse en cada `push` a las ramas `main` y `develop`, y en cada Pull Request hacia `main`.

**Jobs requeridos:**

```
CI Pipeline
├── lint          → Verificar estilo de código (ESLint)
├── type-check    → Verificar tipos TypeScript (tsc --noEmit)
└── test          → Ejecutar suite de pruebas con Jest/Vitest
    └── (condicional) coverage-report → Si los tests pasan, generar reporte de cobertura
```

**Requisitos del pipeline:**

1. Usar **Node.js 20** como runtime.
2. Cachear `node_modules` para acelerar la ejecución.
3. El job `test` debe fallar si la **cobertura cae por debajo del 70%**.
4. Generar y subir el reporte de cobertura como **artefacto** de la ejecución.
5. El pipeline completo debe ejecutarse en **menos de 3 minutos**.

**Configuración mínima esperada:**

```yaml
name: CI - Biblioteca Saber+

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    # ...configurar ESLint

  type-check:
    # ...configurar TypeScript

  test:
    needs: [lint, type-check]
    # ...configurar Jest con cobertura mínima del 70%
```

#### Badge de estado (obligatorio)

Agrega el badge del pipeline al `README.md` del proyecto:

```markdown
[![CI](https://github.com/[usuario]/[repo]/actions/workflows/ci.yml/badge.svg)](...)
```

#### Extra: Pre-commit hooks con Husky (+0.5 puntos)

Configura `husky` + `lint-staged` para que antes de cada commit se ejecute automáticamente:

- ESLint con auto-fix
- Prettier para formateo
- Los tests del módulo modificado (si aplica)

---

### Tarea 3 — Reporte de Calidad (3.0 puntos)

Genera un **reporte de calidad del código** del proyecto al cierre del entregable.

#### Parte A: Reporte de Cobertura de Tests (1.5 puntos)

Ejecuta el comando de cobertura y documenta los resultados:

```bash
npm run test -- --coverage
```

En el archivo `reporte_calidad.md` incluye:

- **Captura o tabla** con el reporte de cobertura (statements, branches, functions, lines) para cada archivo del módulo testeado.
- **Análisis:** ¿Qué partes del código tienen baja cobertura y por qué?
- **Plan de mejora:** ¿Qué tests agregarías si tuvieras más tiempo?

**Objetivo de cobertura:**

| Módulo           | Mínimo esperado |
| ---------------- | --------------- |
| `lib/multas.ts`  | 90%             |
| Módulo adicional | 80%             |
| General proyecto | 70%             |

#### Parte B: Análisis Estático con ESLint (1.0 punto)

Ejecuta ESLint en el proyecto y documenta:

```bash
npx eslint src/ --format json > eslint-report.json
```

En el reporte incluye:

- Número de **errores** y **advertencias** encontrados
- Los **3 errores o advertencias más frecuentes** con su explicación
- Correcciones aplicadas (si ESLint puede auto-corregirlos, muestra el antes/después)

#### Parte C: Code Review Estructurado (0.5 punto)

Realiza un **code review interno** del Pull Request de alguna de las funciones implementadas:

- Usa la checklist disponible en [`/Recursos/checklist_code_review.md`](../../Recursos/checklist_code_review.md)
- Llena al menos las secciones: Funcionalidad, Código Limpio, Complejidad y Testing
- Documenta mínimo 2 hallazgos reales (positivos o de mejora)

---

## 📁 Estructura de Entrega

```
Entregable_04/
├── tests/
│   ├── multas.test.ts           ← Tests del módulo de multas
│   └── [modulo_adicional].test.ts
├── .github/
│   └── workflows/
│       └── ci.yml               ← Pipeline de CI/CD
├── reporte_calidad.md           ← Tarea 3: reporte completo
├── eslint-report.json           ← Reporte de ESLint
└── screenshots/
    ├── pipeline_exitoso.png     ← Captura del pipeline verde en GitHub
    └── cobertura.png            ← Captura del reporte de cobertura
```

> 💡 Los archivos de código (`multas.ts`, `multas.test.ts`) deben estar en el repositorio del proyecto (`biblioteca-saber-plus`), no copiados aquí. En este folder solo van el reporte y las evidencias.

---

## ✅ Criterios de Evaluación

| Criterio                                                         | Puntos   |
| ---------------------------------------------------------------- | -------- |
| **Tarea 1:** Los 12 tests obligatorios implementados y pasando   | 2.0      |
| **Tarea 1:** Módulo adicional con tests corretos y pasando       | 1.5      |
| **Tarea 1:** Tests siguen el patrón AAA con nombres descriptivos | 0.5      |
| **Tarea 2:** Pipeline funcional ejecutándose en GitHub Actions   | 1.5      |
| **Tarea 2:** Jobs de lint, type-check y test configurados        | 1.0      |
| **Tarea 2:** Badge en README y cobertura mínima configurada      | 0.5      |
| **Tarea 2:** Pre-commit hooks con Husky (EXTRA)                  | +0.5     |
| **Tarea 3:** Reporte de cobertura con análisis                   | 1.5      |
| **Tarea 3:** Reporte de ESLint con correcciones                  | 1.0      |
| **Tarea 3:** Code Review con checklist completada                | 0.5      |
| **TOTAL**                                                        | **10.0** |

> ⚠️ Si el pipeline no se ejecuta o tiene errores, la Tarea 2 completa se evalúa sobre la configuración (no sobre ejecución). Muestra el YAML y explica qué haría.

---

## 💡 Preguntas Guía

1. ¿Cómo se prueba una función que usa `new Date()` internamente? (Pista: inyección de dependencias o mocking)
2. ¿Qué diferencia hay entre cobertura de líneas y cobertura de ramas? ¿Cuál importa más para el módulo de multas?
3. ¿Por qué es valioso que el pipeline falle si los tests no pasan, en lugar de solo reportarlo?
4. ¿Qué ventaja tiene tener el lint antes de los tests en el pipeline?
5. ¿Qué métricas de calidad adicionales podrían medirse más allá de la cobertura de tests?

---

## 📚 Recursos de Apoyo

- [Tema 5: Calidad de Software y Testing](../../Unidad_03_Implementacion_Calidad/Tema_05_Calidad_Testing_Proyecto.md)
- [Tema 6: DevOps Básico y CI/CD](../../Unidad_03_Implementacion_Calidad/Tema_06_DevOps_CICD.md)
- [Checklist de Code Review](../../Recursos/checklist_code_review.md)
- [Soluciones de referencia](../../Unidad_03_Implementacion_Calidad/soluciones/) ← Ver DESPUÉS de intentarlo
- [Jest — jestjs.io](https://jestjs.io)
- [GitHub Actions — docs.github.com](https://docs.github.com/actions)
