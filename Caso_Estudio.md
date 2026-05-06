# Caso de Estudio: Sistema de Gestión para la Biblioteca "Saber+"

> **Documento base para todos los Entregables Prácticos del curso.**  
> Los estudiantes deben leer este caso completo antes de iniciar cualquier entregable.

---

## 🏛️ Contexto de la Organización

**Biblioteca "Saber+"** es una biblioteca universitaria privada con 12 años de operación, ubicada en el campus de la **Universidad Tecnológica del Valle (UTV)**. Atiende a una comunidad de aproximadamente **3,200 estudiantes**, **180 docentes** y está abierta al público externo previo registro.

La biblioteca cuenta con:

- **28,000 títulos físicos** registrados en fichas de papel y hojas de cálculo Excel.
- **1,200 libros digitales** (PDFs) almacenados en carpetas en un servidor local sin indexación.
- **4 bibliotecarios** que trabajan en turnos de mañana y tarde.
- **1 coordinadora general**: Lic. Patricia Salinas.
- Un sistema heredado desarrollado en 2009 que solo registra préstamos físicos y **ya no recibe soporte técnico**.

---

## 📋 Situación Actual y Problemas Identificados

### Problemas reportados por el personal

Durante una reunión inicial con la coordinadora Lic. Patricia Salinas, ella describió la situación:

> "Estamos en un caos. Los estudiantes llegan al mostrador a preguntar si tenemos un libro y el bibliotecario tiene que ir físicamente a revisar los estantes o buscar en el Excel. A veces tardan 10 minutos para decirle al estudiante que el libro no está disponible. Hemos perdido varios libros costosos porque no sabemos quién los tiene. El sistema viejo solo guarda nombre y cédula, pero no manda recordatorios, no genera reportes de multas, nada."

### Problemas reportados por estudiantes (encuesta de 120 estudiantes)

| Problema                                               | % que lo reportó |
| ------------------------------------------------------ | ---------------- |
| No puedo saber si el libro está disponible sin ir      | 87%              |
| El proceso de préstamo tarda demasiado                 | 74%              |
| No recibo avisos cuando el préstamo va a vencercer     | 68%              |
| Nunca sé cuándo vuelve un libro que está prestado      | 61%              |
| No puedo acceder a los libros digitales desde casa     | 55%              |
| El catálogo en línea está desactualizado o no funciona | 91%              |

### Problemas reportados por docentes

- No pueden reservar libros con anticipación para sus clases.
- No existe un mecanismo para solicitar la compra de nuevos títulos.
- Las listas bibliográficas de sus materias no están vinculadas al sistema.

---

## 👥 Stakeholders Identificados

| Stakeholder                   | Rol                     | Interés principal                                             | Nivel de influencia |
| ----------------------------- | ----------------------- | ------------------------------------------------------------- | ------------------- |
| Lic. Patricia Salinas         | Coordinadora / Sponsor  | Modernizar y eficientar la gestión                            | Alto                |
| Bibliotecarios (4)            | Usuarios operativos     | Facilitar su trabajo diario                                   | Alto                |
| Estudiantes                   | Usuarios finales        | Acceso rápido y desde cualquier lugar                         | Medio               |
| Docentes                      | Usuarios especializados | Reservas anticipadas y gestión bibliográfica                  | Medio               |
| TI Universidad (Ing. Ramírez) | Soporte técnico         | Integración con sistemas existentes, bajo costo mantenimiento | Medio               |
| Rectoría                      | Patrocinador financiero | ROI: reducción de pérdidas y mejora de imagen                 | Alto                |
| Usuarios externos             | Usuarios ocasionales    | Acceso simple con registro mínimo                             | Bajo                |

---

## 📝 Transcripción de Entrevistas Clave

### Entrevista 1 — Bibliotecario Carlos Mendoza (10 años de experiencia)

**P:** ¿Cuál es el proceso actual cuando un estudiante quiere hacer un préstamo?

> "El estudiante viene al mostrador, nos dice el libro que quiere. Buscamos en el Excel si está disponible. Si está, vamos al estante, lo traemos, llenamos una ficha de papel con nombre, cédula, libro, fecha. Le damos el libro y guardamos la ficha en una carpeta. Cuando devuelven, buscamos la ficha, la marcamos y ya. El problema es que si la ficha se pierde, no hay registro."

**P:** ¿Cuántos libros se prestan por día aproximadamente?

> "En época normal, entre 30 y 50. En épocas de exámenes puede llegar a 120. Ahí es cuando todo falla."

**P:** ¿Cómo manejan las multas?

> "Las multas son de $0.25 por día de retraso. Pero para cobrarlas tenemos que llamar al estudiante o esperar a que venga. Muchos simplemente no vienen porque saben que deben multa y no queremos confrontación."

---

### Entrevista 2 — Docente Ing. Sofía Torres (Docente de Ingeniería de Software)

**P:** ¿Qué necesitaría del nuevo sistema que no tiene hoy?

> "Lo más importante: que mis estudiantes puedan reservar los libros que pongo en bibliografía obligatoria ANTES de que empiece el semestre. Ahorita llegan todos a la vez en la primera semana y los 5 ejemplares que hay se van en minutos. Necesito poder crear una lista bibliográfica por materia y que el sistema notifique a mis estudiantes cuándo están disponibles."

---

### Entrevista 3 — Estudiante Andrés Pozo (3er año, Ingeniería)

**P:** ¿Qué mejoraría tu experiencia como usuario de la biblioteca?

> "Que haya una app o web donde pueda buscar, ver si el libro está disponible y reservarlo. Si no está disponible, que me avise cuando alguien lo devuelva. También poder renovar en línea. A veces el libro me lo prestan por 7 días y no puedo ir a renovarlo porque tengo clases todo el día."

---

## 📊 Datos Operacionales (para análisis)

### Volumen de datos estimado

| Entidad           | Cantidad actual | Crecimiento anual  |
| ----------------- | --------------- | ------------------ |
| Libros (títulos)  | 28,000          | ~800 títulos/año   |
| Ejemplares        | 45,000          | ~1,200/año         |
| Usuarios activos  | 2,100           | ~600/año           |
| Préstamos/mes     | ~1,200          | Varía por semestre |
| Multas pendientes | ~340 activas    | —                  |

### Reglas de negocio actuales (no negociables)

1. **Préstamo estándar:** 7 días calendario para estudiantes.
2. **Préstamo docente:** 15 días calendario.
3. **Renovación:** Máximo 2 renovaciones consecutivas, siempre que no haya reserva activa.
4. **Multa:** $0.25 por día de retraso, por ejemplar.
5. **Bloqueo por multa:** Multas acumuladas ≥ $5.00 bloquean nuevos préstamos hasta pago.
6. **Límite de préstamos simultáneos:** 3 libros para estudiantes, 5 para docentes.
7. **Reserva:** Un usuario puede reservar máximo 2 libros a la vez.
8. **Libros digitales:** Solo descargables por usuarios con cuenta activa. Acceso durante 48 horas.

---

## 🖥️ Restricciones Técnicas y de Negocio

### Restricciones técnicas

- El servidor universitario corre en Linux (Ubuntu 22.04). El nuevo sistema debe ser compatible.
- La red interna soporta máximo **200 conexiones concurrentes** sin degradación.
- El departamento de TI no puede gestionar bases de datos Oracle ni Microsoft SQL Server (costos de licencia). Se prefiere PostgreSQL u SQLite.
- No hay presupuesto para infraestructura adicional. Se debe usar **Vercel** (free tier) para despliegue.
- Integración con el sistema de carnets universitarios (solo lectura vía API REST que devuelve: nombre, cédula, carrera, estado de matrícula).

### Restricciones de negocio

- El nuevo sistema **debe estar en producción antes del inicio del próximo semestre** (90 días desde hoy).
- El presupuesto total de desarrollo es **$0** (proyecto académico / voluntario).
- Los 4 bibliotecarios tienen nivel técnico bajo; la interfaz debe ser extremadamente intuitiva.
- El sistema viejo debe seguir funcionando en paralelo durante la transición (mínimo 30 días).
- Los datos históricos de préstamos de los últimos 2 años deben ser migrados.

---

## 🎯 Visión del Nuevo Sistema (declarada por el sponsor)

> "Quiero que cualquier estudiante pueda, desde su celular o computadora, buscar un libro, saber si está disponible, reservarlo o solicitarlo digital, y recibir un correo cuando esté listo. Los bibliotecarios deben poder registrar préstamos y devoluciones en segundos, ver quién debe multas y generar reportes mensuales para presentar a rectoría. El sistema debe ser moderno, bonito y confiable."
> — Lic. Patricia Salinas

---

## 📌 Módulos Funcionales Solicitados (preliminar)

Los siguientes módulos fueron identificados en el taller de levantamiento inicial:

| #   | Módulo               | Descripción general                                                 | Prioridad |
| --- | -------------------- | ------------------------------------------------------------------- | --------- |
| 1   | Catálogo de Libros   | Buscar, filtrar y ver detalle de libros físicos y digitales         | Alta      |
| 2   | Gestión de Préstamos | Registrar préstamo, devolución y renovación                         | Alta      |
| 3   | Reservas             | Reservar un libro disponible o en lista de espera                   | Alta      |
| 4   | Gestión de Multas    | Calcular, registrar y consultar multas por atraso                   | Alta      |
| 5   | Usuarios y Roles     | Registro, autenticación y perfil de usuarios con diferentes roles   | Alta      |
| 6   | Notificaciones       | Emails automáticos: vencimiento próximo, libro disponible, mora     | Media     |
| 7   | Libros Digitales     | Acceso y descarga temporal de PDFs por usuarios autenticados        | Media     |
| 8   | Reportes             | Estadísticas de préstamos, usuarios activos, libros más solicitados | Media     |
| 9   | Lista Bibliográfica  | Docentes vinculan libros a sus materias; estudiantes los consultan  | Baja      |
| 10  | Solicitud de Compra  | Docentes y estudiantes solicitan nuevos títulos                     | Baja      |

---

## 📎 Anexos

### Anexo A: Muestra de Ficha de Préstamo Física (actual)

```
┌──────────────────────────────────────────────────────┐
│           BIBLIOTECA SABER+ — FICHA DE PRÉSTAMO      │
├──────────────────────────────────────────────────────┤
│ Nº Ficha:  ________   Fecha: ___/___/___             │
│ Nombre:    ____________________________________       │
│ Cédula:    ____________________________________       │
│ Carrera:   ____________________________________       │
│ Libro:     ____________________________________       │
│ Código:    ____________  Ejemplar: ____________       │
│ Fecha dev: ___/___/___                               │
│ Firma:     ____________________________________       │
├──────────────────────────────────────────────────────┤
│ DEVOLUCIÓN                                           │
│ Fecha:     ___/___/___   Multa: $________            │
│ Recibido:  ____________________________________       │
└──────────────────────────────────────────────────────┘
```

### Anexo B: Extracto del Excel actual (muestra de 10 registros)

| Código   | Título                             | Autor              | Categoría      | Ejemplares | Disponibles |
| -------- | ---------------------------------- | ------------------ | -------------- | ---------- | ----------- |
| INF-0142 | Ingeniería de Software             | Pressman, R.       | Ingeniería     | 5          | 2           |
| MAT-0031 | Cálculo Diferencial e Integral     | Stewart, J.        | Matemáticas    | 8          | 8           |
| INF-0289 | Clean Code                         | Martin, R.C.       | Programación   | 3          | 0           |
| DER-0054 | Fundamentos de Derecho Empresarial | Torres, A.         | Derecho        | 4          | 3           |
| ADM-0177 | Administración Moderna             | Robbins, S.        | Administración | 6          | 1           |
| INF-0301 | Patrones de Diseño (GoF)           | Gamma et al.       | Programación   | 2          | 0           |
| LIT-0089 | Cien años de soledad               | García Márquez, G. | Literatura     | 10         | 7           |
| INF-0198 | The Pragmatic Programmer           | Hunt, A.           | Programación   | 2          | 2           |
| MAT-0112 | Estadística para Ingenieros        | Walpole, R.        | Matemáticas    | 5          | 4           |
| INF-0345 | Arquitectura Limpia                | Martin, R.C.       | Programación   | 3          | 1           |

### Anexo C: Flujo actual de préstamo (descripción narrativa)

1. El estudiante se acerca al mostrador.
2. El bibliotecario anota manualmente el libro solicitado.
3. El bibliotecario busca en el Excel si hay ejemplares disponibles.
4. Si hay disponibilidad, va físicamente al estante a buscarlo.
5. Llena la ficha de papel con los datos del estudiante y el libro.
6. Archiva la copia de la ficha en la carpeta de préstamos activos.
7. El estudiante se lleva el libro.
8. Al vencimiento, el estudiante regresa el libro al mostrador.
9. El bibliotecario busca la ficha en la carpeta (puede tardar varios minutos).
10. Calcula manualmente si hay multa.
11. Archiva la ficha en la carpeta de préstamos cerrados.
12. Actualiza el Excel de disponibilidad.

---

_Este caso de estudio es ficticio y fue diseñado con fines educativos._  
_Versión 1.0 — Mayo 2026_
