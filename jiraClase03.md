# 🛒 Portal de Ventas Online (PVO) - Gestión Ágil en Jira Cloud

Documentación técnica y funcional de la implementación, configuración y estructura ágil del proyecto **Portal de Ventas Online (PVO)** bajo el marco de trabajo **Scrum** en Jira Cloud.

---

## 📋 1. Configuración Base del Proyecto

* **Nombre del Proyecto:** Portal de Ventas Online
* **Clave (Key):** `PVO`
* **Plantilla:** Scrum (Gestionado por el equipo / *Team-managed*)
* **Tipos de Incidencias Habilitados:** `Epic`, `Historia`, `Tarea`, `Error (Bug)` y `Subtarea`.

---

## 🏗️ 2. Estructura del Backlog y Jerarquía

Se organizó el alcance funcional del producto en **3 Épicas principales**, desglosando historias de usuario, tareas técnicas, subtareas, bugs y dependencias.

### Épicas del Producto
1. **`PVO-5` | Gestión de Usuarios y Autenticación:** Registro, inicio de sesión, seguridad y configuración de entorno base.
2. **`PVO-6` | Catálogo y Búsqueda de Productos:** Visualización de productos, stock y disponibilidad.
3. **`PVO-7` | Carrito de Compras y Checkout:** Selección de productos, cálculo de totales y flujo de compra.

### Ítems del Backlog (Historias, Tareas y Bugs)

| Clave | Tipo | Resumen | Épica | Estimación | Estado / Asignación |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **PVO-8** | Historia | Como usuario, quiero registrarme en el portal para poder comprar | Gestión de Usuarios | 2 pts | Sprint 1 (Con 3 subtareas) |
| **PVO-9** | Historia | Como cliente, quiero navegar por el catálogo de productos para ver disponibilidad | Catálogo y Búsqueda | 5 pts | Sprint 1 |
| **PVO-10** | Historia | Como cliente, quiero agregar productos al carrito y calcular el total | Carrito y Checkout | 3 pts | Backlog (*Bloqueada por PVO-9*) |
| **PVO-11** | Tarea | Configuración de base de datos y entorno inicial del portal | Gestión de Usuarios | 2 pts | Sprint 1 |
| **PVO-13** | Error (Bug) | El formulario de registro no valida contraseñas cortas | Gestión de Usuarios | 1 pt | Sprint 1 |
| **PVO-14** | Error (Bug) | El formulario de registro no me deja enviar los datos | Gestión de Usuarios | 1 pt | Backlog |

### Desglose Técnico y Dependencias
* **Subtareas (`PVO-8`):**
  1. Diseño de interfaz y validaciones en formulario.
  2. Desarrollo de endpoint de registro y persistencia.
  3. Pruebas unitarias y de regresión del flujo.
* **Dependencia Registrada:** La historia **`PVO-10`** (*Carrito de Compras*) está vinculada con la relación `is blocked by` hacia **`PVO-9`** (*Catálogo de Productos*).

---

## ⚙️ 3. Flujo de Trabajo y Reglas de Calidad (QA)

### Flujo de Trabajo Personalizado (Workflow)
Se adaptó el ciclo de vida de las incidencias para incorporar etapas de revisión técnica y aseguramiento de calidad:

```text
[ TO DO ] ──▶ [ DEVELOPMENT ] ──▶ [ CODE REVIEW ] ──▶ [ TESTING ] ──▶ [ DONE ]
```

### Validación Obligatoria en Bugs
* En el tipo de incidencia **Error (Bug)** se creó e incorporó el campo personalizado de tipo párrafo **`Pasos para reproducir el error`** con carácter **Obligatorio** (*Required*), asegurando que todo reporte técnico incluya evidencia reproducible antes de su creación.

---

## 🔍 4. Personalización del Tablero Scrum

* **Codificación Visual:** Las tarjetas del tablero heredan automáticamente el color identificador de su **Épica** asociada y muestran el nivel de prioridad y progreso de subtareas.
* **Filtros Personalizados (Quick Filters / JQL):**
  * **Solo Errores / Bugs:** `issuetype = Error`
  * **Mis Tareas Activas:** `assignee = currentUser() AND status != Done`
  * **Tareas Bloqueadas:** `Flagged = Impediment`
  * **Alta Prioridad:** `priority IN (Highest, High) AND status != Done`

---

## 🚀 5. Ejecución Actual: SCRUM Sprint 1

* **Duración:** 2 semanas (14/12/2026 – 30/12/2026)
* **Compromiso del Sprint:** 10 Story Points (`PVO-8`, `PVO-9`, `PVO-11`, `PVO-13`).
* **Estado Actual:** Activo en tablero con las 5 columnas operativas.

---
