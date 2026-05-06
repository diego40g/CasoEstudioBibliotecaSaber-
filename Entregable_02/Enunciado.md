# Entregable 02: Definición de Arquitectura

**Unidad 2 — Tema 3 | Valor: 10% de la nota final**  
**Fecha de entrega:** Fin de semana 3 (según calendario del curso)

---

## 📖 Lectura Previa Obligatoria

- [Caso de Estudio: Biblioteca "Saber+"](../Caso_Estudio.md)
- [Entregable 01](../Entregable_01/Enunciado.md) (debe estar completado)
- [Tema 3: Arquitecturas de Software y ADRs](../../Unidad_02_Diseno_Software/Tema_03_Arquitecturas_ADRs.md)

---

## 🎯 Objetivo

Diseñar la arquitectura del sistema "Saber+" tomando decisiones técnicas fundamentadas y documentarlas mediante ADRs, utilizando los requisitos levantados en el Entregable 01.

---

## 📋 Tareas

### Tarea 1 — Diagrama de Arquitectura (4.0 puntos)

**Diseña y documenta la arquitectura del sistema** utilizando el **modelo C4** (mínimo niveles 1 y 2):

#### Nivel 1 — Diagrama de Contexto del Sistema

Muestra:

- El sistema "Saber+" como caja central.
- Los actores externos (usuarios) que interactúan con él.
- Los sistemas externos con los que se integra (API de carnets, servidor de correo, etc.).
- Las relaciones y protocolos entre ellos.

#### Nivel 2 — Diagrama de Contenedores

Desglosa el sistema en sus contenedores principales, incluyendo:

- Aplicación Web (Next.js frontend/backend)
- Base de datos
- Servicio de archivos (para PDFs)
- Servidor de notificaciones (si aplica)
- Integraciones externas

**Para cada contenedor especifica:**

- Tecnología utilizada
- Responsabilidad principal
- Protocolo de comunicación con otros contenedores

#### Diagrama de Arquitectura en Capas (opcional, +0.5 puntos extra)

Si el equipo elige Clean Architecture o arquitectura en capas, incluir un diagrama que muestre la distribución de responsabilidades por capa.

> 💡 Puedes usar **PlantUML**, **draw.io** o **Mermaid** para los diagramas.  
> Incluye el archivo fuente (`.puml`, `.drawio`, `.md` con Mermaid) junto con la imagen exportada.

---

### Tarea 2 — ADRs: Architecture Decision Records (4.0 puntos)

**Documenta mínimo 3 ADRs** para decisiones arquitectónicas clave del proyecto.

**ADRs requeridos (obligatorios):**

#### ADR-001: Selección del Stack Tecnológico

Evalúa y justifica la elección de tecnologías para:

- Framework frontend/backend
- Base de datos
- Hosting/despliegue
- ORM o acceso a datos

Opciones mínimas a comparar:

- Next.js vs. React + Express vs. otro framework
- PostgreSQL vs. SQLite vs. MongoDB

#### ADR-002: Selección del Patrón Arquitectónico

Evalúa y justifica la elección entre:

- Monolito modular vs. Clean Architecture vs. Arquitectura en capas (N-tier)
- Considera las restricciones técnicas del caso de estudio

#### ADR-003: Estrategia de Autenticación y Autorización

Evalúa y justifica:

- NextAuth vs. JWT propio vs. solución de terceros
- Manejo de roles (estudiante, docente, bibliotecario, admin)
- Sesiones vs. tokens

**ADR adicional (libre elección, elige 1):**

- Estrategia de almacenamiento de archivos digitales (PDFs)
- Estrategia de notificaciones por correo
- Estrategia de migración de datos del sistema legado

> 📄 Usa la plantilla disponible en [`/Recursos/plantilla_adr.md`](../../Recursos/plantilla_adr.md)  
> Cada ADR debe incluir: contexto, decisión, opciones comparadas (mín. 3), justificación, consecuencias y riesgos.

---

### Tarea 3 — Estructura del Proyecto (2.0 puntos)

**Inicializa el repositorio** con la estructura de carpetas que refleje la arquitectura elegida:

1. **Crea el repositorio en GitHub** con el nombre `biblioteca-saber-plus` (o similar acordado por el equipo).

2. **Inicializa el proyecto Next.js** con TypeScript y la estructura de carpetas definida en el ADR-002:

```
biblioteca-saber-plus/
├── src/
│   ├── app/              ← App Router de Next.js
│   │   ├── (auth)/
│   │   ├── (dashboard)/
│   │   └── api/
│   ├── components/       ← Componentes reutilizables
│   ├── lib/              ← Lógica de negocio / utilidades
│   ├── types/            ← Tipos TypeScript
│   └── ...
├── docs/
│   ├── adr/              ← Aquí van los ADRs
│   └── diagrams/         ← Aquí van los diagramas
├── .github/
│   └── workflows/        ← (se configurará en Entregable 04)
├── README.md
└── ...
```

3. **Completa el README.md** del proyecto con:
   - Descripción del proyecto
   - Stack tecnológico elegido (vinculado al ADR-001)
   - Instrucciones para correr el proyecto en local (`npm install` y `npm run dev`)
   - Link al deploy en Vercel (puede ser el inicial vacío)

4. **Configura el proyecto en Vercel** y enlázalo al repositorio (deploy automático desde `main`).

---

## 📁 Estructura de Entrega

```
Entregable_02/
├── diagramas/
│   ├── c4_contexto.[png|svg]
│   ├── c4_contenedores.[png|svg]
│   └── fuentes/           ← archivos .puml, .drawio, etc.
├── ADR-001_Stack_Tecnologico.md
├── ADR-002_Patron_Arquitectonico.md
├── ADR-003_Autenticacion.md
├── ADR-004_[Libre].md
└── link_repositorio.txt   ← URL del repo y URL del deploy en Vercel
```

---

## ✅ Criterios de Evaluación

| Criterio                                                        | Puntos   |
| --------------------------------------------------------------- | -------- |
| **Tarea 1:** Diagrama C4 Nivel 1 completo y correcto            | 1.5      |
| **Tarea 1:** Diagrama C4 Nivel 2 con tecnologías especificadas  | 1.5      |
| **Tarea 1:** Diagrama adicional en capas (EXTRA)                | +0.5     |
| **Tarea 2:** ADR-001 con 3 opciones comparadas y justificación  | 1.25     |
| **Tarea 2:** ADR-002 con evaluación de patrones arquitectónicos | 1.25     |
| **Tarea 2:** ADR-003 con análisis de seguridad                  | 1.0      |
| **Tarea 2:** ADR-004 libre con buena justificación              | 0.5      |
| **Tarea 3:** Repositorio creado con estructura correcta         | 0.75     |
| **Tarea 3:** README completo e instrucciones funcionales        | 0.75     |
| **Tarea 3:** Deploy configurado en Vercel                       | 0.5      |
| **TOTAL**                                                       | **10.0** |

> ⚠️ Los ADRs que no comparen al menos 3 opciones o no tengan consecuencias documentadas serán penalizados con el 50% de su puntaje.

---

## 💡 Preguntas Guía para el Diseño

1. ¿Las restricciones técnicas del caso (servidor Linux, sin licencias, Vercel free) eliminan alguna opción arquitectónica?
2. ¿La cantidad de usuarios concurrentes (200 máx.) impacta en la elección de arquitectura?
3. ¿La arquitectura elegida facilita o dificulta la migración de datos del sistema legado?
4. ¿Cómo afecta el nivel técnico bajo de los bibliotecarios al diseño de la API?
5. ¿La regla de "acceso a PDFs por 48 horas" requiere alguna decisión arquitectónica especial?

---

## 📚 Recursos de Apoyo

- [Tema 3: Arquitecturas de Software y ADRs](../../Unidad_02_Diseno_Software/Tema_03_Arquitecturas_ADRs.md)
- [Plantilla ADR](../../Recursos/plantilla_adr.md)
- [Diagramas de arquitectura de referencia](../../Unidad_02_Diseno_Software/contenido/arquitecturas/)
- [C4 Model — c4model.com](https://c4model.com)
