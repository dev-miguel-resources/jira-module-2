🛒 Portal de Ventas Online (PVO) — Gestión Ágil, Gobernanza y Automatizaciones en Jira Cloud

Documentación técnica y funcional completa de la implementación del proyecto Portal de Ventas Online (PVO) bajo el marco de trabajo Scrum en Jira Cloud, incorporando reglas de calidad (Definition of Done), control de flujo de trabajo y automatizaciones de QA.

📋 1. Configuración General del Espacio

• Nombre del Proyecto: Portal de Ventas Online
• Clave (Key): PVO
• Plantilla: Scrum (Gestionado por el equipo / Team-managed)
• Tipos de Incidencias Activos: Epic, Story, Task, Error (Bug) y Subtask
• Campos Personalizados:
	• Pasos para reproducir el error (Tipo: Párrafo, Obligatorio en Error)
	• Prioridad habilitada en pantallas de Story, Task, Error y Subtask

🏗️ 2. Arquitectura del Backlog y Jerarquía


Épicas del Producto

1. PVO-5 | Gestión de Usuarios y Autenticación: Registro, validación de seguridad, autenticación y entorno base.
2. PVO-6 | Catálogo y Búsqueda de Productos: Visualización de productos, stock y disponibilidad.
3. PVO-7 | Carrito de Compras y Checkout: Selección de ítems, cálculo de totales y flujo de compra.

Ítems del Backlog, Subtareas y Dependencias


Clave	Tipo	Resumen	Épica	Puntos	Detalles / Relaciones
PVO-19
	Story	Como usuario, quiero registrarme en el portal para poder comprar	Gestión de Usuarios	2	Contiene 3 subtareas (PVO-26, PVO-27, PVO-28)
PVO-20
	Story	Como cliente, quiero navegar por el catálogo de productos para ver disponibilidad	Catálogo y Búsqueda	5	Bloquea a PVO-21
PVO-21
	Story	Como cliente, quiero agregar productos al carrito y calcular el total	Carrito y Checkout	3	is blocked by → PVO-20
PVO-23
	Task	Configuración de base de datos y entorno inicial del portal	Gestión de Usuarios	2	Tarea técnica de infraestructura
PVO-24
	Error	El formulario de registro no valida contraseñas cortas	Gestión de Usuarios	1	Incluye campo obligatorio de pasos
PVO-25
	Error	El formulario de registro no me deja enviar los datos	Gestión de Usuarios	1	Pendiente en Backlog
PVO-30
	Error	Ejemplo automatización (Bug crítico de prueba)	—	—	Creado con prioridad Highest

Ítems del Backlog, Subtareas y DependenciasExportar a Hojas de cálculo
• Desglose de Subtareas (PVO-19):
	1. PVO-26: Diseño de interfaz y validaciones en formulario.
	2. PVO-27: Desarrollo de endpoint de registro y persistencia.
	3. PVO-28: Pruebas unitarias y de regresión del flujo.

🔍 3. Personalización del Tablero y Filtros JQL

• Columnas del Tablero Activo: To Do | DEVELOPMENT | CODE REVIEW | TESTING (Pruebas) | Done (Finalizada).
• Filtros Personalizados (Quick Filters):
	• Solo Errores / Bugs: issuetype = Error
	• Mis Tareas Activas: assignee = currentUser() AND status != Done
	• Tareas Bloqueadas: Flagged = Impediment
	• Alta Prioridad: priority IN (Highest, High) AND status != Done

🛡️ 4. Reglas de Gobernanza en el Flujo de Trabajo (Workflow Rules)

Configuradas sobre el flujo de trabajo para garantizar el cumplimiento de la Definition of Done (DoD) e impedir movimientos inválidos entre columnas:
Mostrar código
Descargar SVG del diagrama
1. Exigir Responsable antes de Desarrollar: En la transición hacia DEVELOPMENT, se restringe el paso mediante Persona asignada != [Vacío].
2. Prohibir Saltar la Etapa de QA: Se eliminó la transición global Cualquiera → DONE, dejando únicamente el camino explícito TESTING → DONE (Finalizar QA).
3. Cierre Condicionado a Subtareas: En la transición TESTING → DONE (Finalizar QA), se exige que todas las subtareas asociadas estén en estado Done (Finalizada).

⚡ 5. Automatizaciones de Calidad Implementadas (Jira Automation)


1. Avanzar Historia a QA (Pruebas) + Alerta por Correo al Cerrar Subtareas

• Disparador: Transición de actividad realizada → Hacia estado: Finalizada (Done).
• Condición: Tipo de incidencia = Subtask.
• Rama (Principal / Parent):
	• Condición: Subtareas → Todas coinciden con status = Done.
	• Acción 1: Desplazar actividad → Estado destino: Pruebas (TESTING).
	• Acción 2: Enviar correo electrónico personalizado (HTML) notificando al responsable que la historia está lista para validación de QA.

2. Notificación de Éxito al Completar Historia (Done)

• Disparador: Transición de actividad realizada → Hacia estado: Finalizada (Done).
• Condición: Tipo de incidencia = Story.
• Acción: Enviar correo electrónico personalizado (HTML) con resumen de entrega, responsable y enlace directo al ticket.

3. Bloqueo Automático (Flagged) al Crear un Bug Crítico

• Disparador: Actividad creada (Issue created).
• Condiciones: Tipo de incidencia = Error Y Prioridad = Highest.
• Acciones: Editar tema (Marcada / Flagged = Impediment) + Comentar sobre actividad alertando la criticidad.

4. Bloqueo Automático al Escalar un Bug Existente a Prioridad Crítica

• Disparador: Valor del campo modificado → Campo: Prioridad (al crear o editar).
• Condiciones: Tipo de incidencia = Error Y Prioridad = Highest.
• Acciones: Editar tema (Marcada / Flagged = Impediment) + Comentar sobre actividad dejando trazabilidad del escalamiento.

5. Control de Retrabajo en QA (Pruebas → DEVELOPMENT)

• Disparador: Transición de actividad realizada → Desde Pruebas hacia DEVELOPMENT.
• Condición: Tipo de incidencia = Error.
• Acciones: Editar tema (elevar Prioridad a High y añadir etiqueta reabierto-qa) + Comentar sobre actividad registrando la devolución de QA.

6. Aviso Automático de Desbloqueo por Dependencia

• Disparador: Transición de actividad realizada → Hacia estado: Finalizada (Done).
• Rama (Actividades vinculadas): Tipos de enlace blocks e is blocked by.
• Acción: Comentar sobre actividad con Smart Values ({{triggerIssue.key}} y {{triggerIssue.summary}}) avisando que la historia dependiente ya está desbloqueada.