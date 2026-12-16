# 🛡️ Gobernanza, Bloqueos y Automatizaciones de Calidad en Jira Cloud

Guía práctica y técnica sobre el control de flujo de trabajo (*Workflow Rules*), gestión de impedimentos y automatizaciones de aseguramiento de calidad (QA) aplicadas al proyecto **Portal de Ventas Online (PVO)**.

---

## 🚦 1. Diferencia entre Bloqueos Visuales y Bloqueos Reales

En Jira Cloud existen dos niveles para gestionar bloqueos en un tablero Scrum:

| Mecanismo | Cómo se aplica | Impacto en el Tablero | Uso Recomendado |
| :--- | :--- | :--- | :--- |
| **Marca de Impedimento** (`Flagged = Impediment`) | Menú `•••` de la tarjeta → *Añadir marca* | **Visual y de reporte:** Pinta la tarjeta de amarillo con bandera roja, guarda historial y activa el filtro JQL `Flagged = Impediment`. **No impide moverla.** | Visibilizar cuellos de botella externos en la *Daily Scrum*. |
| **Dependencia entre Incidencias** (`is blocked by`) | *Vincular actividad* → `is blocked by` | **Planificación:** Muestra el bloqueo en el detalle y dibuja líneas de dependencia en el *Cronograma*. **No impide moverla.** | Planificar Sprints sin subir historias cuya base aún no está lista. |
| **Reglas de Flujo de Trabajo** (*Workflow Rules*) | *Configuración → Tipos de actividad → Editar flujo de trabajo* | **Restrictivo (Físico):** Deshabilita columnas en el tablero y rechaza el movimiento si no se cumple la condición. | Hacer cumplir la *Definition of Done (DoD)* y políticas del equipo. |

---

## 🔒 2. Reglas de Bloqueo en el Flujo de Trabajo (`Story`)

Para evitar cierres prematuros y garantizar trazabilidad técnica, se configuraron **3 reglas de gobernanza** directamente sobre el flujo de trabajo de `Story`:

```text
[ TO DO ] ──(Requiere Assignee)──▶ [ DEVELOPMENT ] ──▶ [ CODE REVIEW ] ──▶ [ TESTING ] ──(Requiere Subtareas DONE)──▶ [ DONE ]
```

### Regla 1: Exigir Responsable antes de Desarrollar
* **Transición:** `Cualquier estado` → `DEVELOPMENT`
* **Configuración:** *Restringir a cuando un campo tenga un valor* → **`Persona asignada` (Assignee)** `No es igual a` *[Vacío]*.
* **Objetivo:** Evitar tarjetas en curso sin un responsable asignado.

### Regla 2: Prohibir Saltar la Etapa de QA
* **Transición:** Se eliminó la transición global `Cualquiera → DONE` y se creó una transición única **`TESTING → DONE`** (*Finalizar QA*).
* **Objetivo:** Garantizar que ninguna historia pase a `DONE` sin haber sido validada previamente en la columna `TESTING`.

### Regla 3: Definition of Done (Subtareas Completadas)
* **Transición:** `TESTING → DONE` (*Finalizar QA*)
* **Configuración:** *Restringir según el estado de las subtareas* → Comprobar que todas estén en **`DONE`**.
* **Objetivo:** Bloquear el cierre de la historia principal (`PVO-19`) mientras existan subtareas técnicas abiertas (`0/3`).

---

## ⚡ 3. Automatizaciones de Calidad (Jira Automation)

Ejemplos prácticos diseñados para reducir tiempos muertos y mejorar la visibilidad de errores sin intervención manual:

1. **Alerta a QA en Slack (`Error` → `TESTING`):**
   * **Trigger:** Incidencia movida hacia `TESTING`.
   * **Condición:** `Tipo de actividad` = `Error`.
   * **Acción:** Enviar mensaje al canal de Slack con Smart Values (`{{issue.key}}`, `{{issue.summary}}`, `{{issue.url}}`).
2. **Bloqueo Automático de Bugs Críticos:**
   * **Trigger:** Incidencia creada.
   * **Condición:** `Tipo de actividad` = `Error` **Y** `Prioridad` = `Highest`.
   * **Acción:** Activar campo `Flagged = Impediment` y añadir comentario automático de alerta.
3. **Cierre o Avance de Historia Padre por Subtareas:**
   * **Trigger:** Subtarea movida hacia `DONE`.
   * **Rama (*For Parent*):** Si **todas las subtareas** están en `DONE` → mover la Historia padre automáticamente a `TESTING`.
4. **Control de Retrabajo en QA (`TESTING` → `DEVELOPMENT`):**
   * **Trigger:** `Error` devuelto desde `TESTING` hacia `DEVELOPMENT`.
   * **Acción:** Subir prioridad a `High`, añadir etiqueta `reabierto-qa` y reasignar al desarrollador.
5. **Notificación de Desbloqueo por Dependencia:**
   * **Trigger:** Incidencia movida hacia `DONE`.
   * **Rama (*Linked issues - blocks*):** Añadir comentario avisando que el bloqueador (`{{triggerIssue.key}}`) finalizó y la historia ya puede iniciarse.

---
