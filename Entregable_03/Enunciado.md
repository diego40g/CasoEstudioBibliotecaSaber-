# Entregable 03: Modelado del Sistema

**Unidad 2 — Tema 4 | Valor: 10% de la nota final**  
**Fecha de entrega:** Fin de semana 4 (según calendario del curso)

---

## 📖 Lectura Previa Obligatoria

- [Caso de Estudio: Biblioteca "Saber+"](../Caso_Estudio.md)
- [Entregables 01 y 02](../) (deben estar completados)
- [Tema 4: Modelado UML Avanzado](../../Unidad_02_Diseno_Software/Tema_04_Modelado_UML_Avanzado.md)

---

## 🎯 Objetivo

Representar visualmente el sistema "Saber+" mediante diagramas UML que comuniquen el diseño a cualquier miembro del equipo o stakeholder, e identificar patrones de diseño aplicables a los problemas encontrados.

---

## 📋 Tareas

### Tarea 1 — Diagrama de Clases / Modelo de Dominio (5.0 puntos)

#### Parte A: Modelo de Dominio (1.5 puntos)

Crea el **modelo de dominio** del sistema identificando:

- Las **entidades principales** del negocio (Libro, Ejemplar, Préstamo, Usuario, Reserva, Multa, etc.)
- Sus **atributos relevantes** con tipos de datos
- Las **relaciones** entre entidades: asociación, composición, herencia
- Las **multiplicidades** correctas (1..\*, 0..1, etc.)
- Las **restricciones de negocio** más importantes anotadas en el diagrama

> 💡 **Dato del caso:** Distingue bien entre `Libro` (el título, ej: "Clean Code") y `Ejemplar` (la copia física con su código de barras). Esta distinción es clave para el modelo.

#### Parte B: Diagrama de Clases de Diseño (3.5 puntos)

Evoluciona el modelo de dominio hacia un **diagrama de clases de diseño** que incluya:

- **Clases con métodos relevantes** (no solo atributos)
- **Interfaces o clases abstractas** donde corresponda
- **Relaciones de dependencia** hacia servicios o repositorios
- Aplicación del patrón **Repository** para al menos 3 entidades (Libro, Préstamo, Usuario)
- Tipado consistente (usa tipos de TypeScript/JavaScript si aplica)

**Entidades mínimas que debe incluir el diagrama:**

| Entidad         | Atributos mínimos requeridos                                           |
| --------------- | ---------------------------------------------------------------------- |
| `Usuario`       | id, nombre, cedula, email, rol, estado, multaPendiente                 |
| `Libro`         | id, titulo, autor, isbn, categoria, editorial, anio, tieneDigital      |
| `Ejemplar`      | id, codigoBarras, libroId, estado (disponible/prestado/dañado)         |
| `Prestamo`      | id, ejemplarId, usuarioId, fechaInicio, fechaVencimiento, renovaciones |
| `Reserva`       | id, libroId, usuarioId, fechaSolicitud, estado, fechaExpiracion        |
| `Multa`         | id, prestamoId, diasRetraso, monto, estado (pendiente/pagada)          |
| `LibroDigital`  | id, libroId, rutaArchivo, tamañoMB                                     |
| `AccesoDigital` | id, libroDigitalId, usuarioId, fechaAcceso, fechaExpiracion            |

---

### Tarea 2 — Diagramas de Comportamiento (3.0 puntos)

Elige **2 de los siguientes 4 flujos** y crea un diagrama para cada uno:

#### Opción A: Diagrama de Secuencia — Proceso de Préstamo (recomendado)

Modela el flujo completo desde que el bibliotecario inicia el préstamo hasta que el sistema confirma y actualiza el estado del ejemplar. Incluir:

- Validación de límite de préstamos del usuario
- Validación de multas pendientes (bloqueo si ≥ $5.00)
- Actualización del estado del ejemplar
- Generación de la fecha de vencimiento según rol del usuario

#### Opción B: Diagrama de Secuencia — Proceso de Reserva y Notificación

Modela el flujo desde que un estudiante reserva un libro hasta que recibe la notificación de disponibilidad. Incluir:

- Verificación de disponibilidad
- Registro en lista de espera
- Trigger de notificación al devolver el libro
- Expiración de reserva si no se recoge en 48h

#### Opción C: Diagrama de Estados — Ciclo de Vida del Ejemplar

Modela todos los estados posibles de un ejemplar (`disponible`, `prestado`, `reservado`, `en_reparacion`, `perdido`, `dado_de_baja`) y las transiciones entre ellos con sus condiciones guardas.

#### Opción D: Diagrama de Casos de Uso — Módulo de Préstamos

Crea el diagrama de casos de uso completo del módulo de préstamos, incluyendo:

- Todos los actores involucrados
- Relaciones `<<include>>` y `<<extend>>` donde corresponda
- El límite del sistema claramente definido

---

### Tarea 3 — Aplicación de Patrones de Diseño (2.0 puntos)

**Identifica y documenta la aplicación de mínimo 2 patrones de diseño** en el contexto del sistema "Saber+":

Para cada patrón incluye:

1. **Nombre del patrón** y categoría (Creacional / Estructural / Comportamiento)
2. **Problema que resuelve** en el contexto del caso
3. **Diagrama de clases** que muestre cómo se aplica (puede ser un fragmento del diagrama principal)
4. **Pseudocódigo o código de ejemplo** en TypeScript (mínimo 10-15 líneas significativas)
5. **Justificación** de por qué este patrón es adecuado aquí y no otro

**Patrones sugeridos (no limitado a estos):**

| Patrón     | Contexto de aplicación sugerido en "Saber+"                              |
| ---------- | ------------------------------------------------------------------------ |
| Repository | Separar lógica de acceso a datos de la lógica de negocio                 |
| Strategy   | Calcular multas con diferentes reglas (estudiante vs docente vs externo) |
| Observer   | Notificar a usuarios en lista de espera cuando un libro es devuelto      |
| Factory    | Crear diferentes tipos de `Prestamo` según el rol del usuario            |
| Decorator  | Añadir funcionalidades a libros (con acceso digital, destacado, etc.)    |
| State      | Gestionar el ciclo de vida del `Ejemplar` o `Préstamo`                   |

---

## 📁 Estructura de Entrega

```
Entregable_03/
├── diagramas/
│   ├── modelo_dominio.[png|svg]
│   ├── diagrama_clases.[png|svg]
│   ├── comportamiento_1.[png|svg]    ← primer diagrama elegido
│   ├── comportamiento_2.[png|svg]    ← segundo diagrama elegido
│   └── fuentes/                     ← archivos .puml, .drawio, etc.
└── patrones_diseño.md               ← Documentación de patrones
```

---

## ✅ Criterios de Evaluación

| Criterio                                                        | Puntos                                                         |
| --------------------------------------------------------------- | -------------------------------------------------------------- |
| **Tarea 1A:** Modelo de dominio correcto con multiplicidades    | 1.5                                                            |
| **Tarea 1B:** Diagrama de clases con métodos e interfaces       | 2.0                                                            |
| **Tarea 1B:** Patrón Repository aplicado correctamente          | 1.5                                                            |
| **Tarea 2:** Diagrama de comportamiento 1 — correcto y completo | 1.5                                                            |
| **Tarea 2:** Diagrama de comportamiento 2 — correcto y completo | 1.5                                                            |
| **Tarea 3:** Patrón 1 con diagrama, código y justificación      | 1.0                                                            |
| **Tarea 3:** Patrón 2 con diagrama, código y justificación      | 1.0                                                            |
| **General:** Consistencia entre diagramas y coherencia con E01  | 0.0 (transversal — penalización si hay inconsistencias graves) |
| **TOTAL**                                                       | **10.0**                                                       |

> ⚠️ Los diagramas deben ser coherentes entre sí. Si el diagrama de clases tiene una entidad `Prestamo` con ciertos atributos, el diagrama de secuencia debe usar esos mismos atributos.

---

## 💡 Preguntas Guía para el Modelado

1. ¿Qué pasa en el modelo cuando un libro tiene 5 ejemplares? ¿Y cuando tiene 0?
2. ¿La "renovación" del préstamo crea un nuevo `Prestamo` o modifica el existente? ¿Cómo impacta eso en el modelo?
3. ¿Dónde se registra históricamente que un usuario tuvo multas? ¿Ese dato importa para el negocio?
4. ¿Un `AccesoDigital` es un tipo de préstamo o es una entidad completamente separada?
5. ¿Cómo el patrón Strategy simplificaría el cálculo de multas considerando que los días de préstamo son diferentes por rol?

---

## 📚 Recursos de Apoyo

- [Tema 4: Modelado UML Avanzado](../../Unidad_02_Diseno_Software/Tema_04_Modelado_UML_Avanzado.md)
- [Tema 4: Patrones de Diseño y UML](../../Unidad_02_Diseno_Software/Tema_04_Patrones_Diseno_UML.md)
- [Diagramas de referencia de la biblioteca](../../Unidad_02_Diseno_Software/contenido/biblioteca/)
- [PlantUML — plantuml.com](https://plantuml.com)
