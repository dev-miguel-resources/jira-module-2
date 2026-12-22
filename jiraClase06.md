🛒 Portal de Ventas Online (PVO) — Gestión Ágil, Gobernanza y Automatizaciones DevOps en Jira Cloud

Documentación técnica y funcional completa de la implementación del proyecto Portal de Ventas Online (PVO) bajo el marco de trabajo Scrum en Jira Cloud, integrando reglas de calidad (Definition of Done), gobernanza de flujo de trabajo, automatizaciones de QA e integración continua con GitLab.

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
	Task	Configuración de base de datos y entorno inicial del portal	Gestión de Usuarios	1	Vinculada a MR #1 en GitLab (feat/PVO-23-db)
PVO-24
	Error	El formulario de registro no valida contraseñas cortas	Gestión de Usuarios	1	Etiquetada con reabierto-qa
PVO-25
	Error	El formulario de registro no me deja enviar los datos	Gestión de Usuarios	1	Pendiente en Backlog
PVO-30
	Error	Ejemplo automatización (Bug crítico de prueba)	—	—	Prioridad Highest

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

Configuradas sobre el flujo de trabajo para garantizar el cumplimiento de la Definition of Done (DoD) e impedir transiciones inválidas:
Mostrar código
Descargar SVG del diagrama
1. Exigir Responsable antes de Desarrollar: En la transición hacia DEVELOPMENT, se restringe el paso mediante Persona asignada != [Vacío].
2. Prohibir Saltar la Etapa de QA: Se eliminó la transición global Cualquiera → DONE, dejando únicamente el camino explícito TESTING → DONE (Finalizar QA).
3. Cierre Condicionado a Subtareas: En la transición TESTING → DONE (Finalizar QA), se exige que todas las subtareas asociadas estén en estado Done (Finalizada).

🔗 5. Integración DevOps con GitLab y Convenciones Git

• Aplicación Conectada: GitLab for Jira Cloud (GitLab.com SaaS)
• Grupo Vinculado: Txalcala Group (gitlab.com/txalcala-group/portal-ventas-online)
• Requisitos de Permisos en Atlassian Admin: El administrador de sitio debe pertenecer al grupo site-admins con acceso habilitado a Jira.

Convención Obligatoria de Nomenclatura (Smart Commits / Branches)

Para que Jira vincule automáticamente el código y dispare las reglas DevOps, toda rama, commit y Merge Request debe incluir la clave de la incidencia en mayúsculas (PVO-XX):
• Commit message: feat: PVO-23 configuracion inicial
• Commit to a new branch: feat/PVO-23-db
• Título del Merge Request (MR): feat: PVO-23 configuracion inicial

⚡ 6. Catálogo Completo de Automatizaciones (Jira Automation)


A. Automatizaciones de Calidad y Flujo Interno (6 Reglas)

1. Avanzar Historia a QA (Pruebas) + Alerta por Correo al Cerrar Subtareas
	• Disparador: Transición de actividad realizada → Hacia: Finalizada (Done) | Condición: Tipo de incidencia = Subtask.
	• Rama (Principal): Si todas las subtareas coinciden con status = Done → Desplazar actividad a Pruebas (TESTING) + Enviar correo electrónico personalizado (HTML).
2. Notificación de Éxito al Completar Historia (Done)
	• Disparador: Transición de actividad realizada → Hacia: Finalizada (Done) | Condición: Tipo de incidencia = Story.
	• Acción: Enviar correo electrónico personalizado (HTML) con resumen de entrega y enlace al ticket.
3. Bloqueo Automático (Flagged) al Crear un Bug Crítico
	• Disparador: Actividad creada | Condiciones: Tipo de incidencia = Error Y Prioridad = Highest.
	• Acciones: Editar tema (Marcada / Flagged = Impediment) + Comentar sobre actividad.
4. Bloqueo Automático al Escalar un Bug Existente a Prioridad Crítica
	• Disparador: Valor del campo modificado (Prioridad, al crear o editar) | Condiciones: Tipo de incidencia = Error Y Prioridad = Highest.
	• Acciones: Editar tema (Marcada / Flagged = Impediment) + Comentar sobre actividad.
5. Control de Retrabajo en QA (Pruebas → DEVELOPMENT)
	• Disparador: Transición de actividad realizada (Desde Pruebas hacia DEVELOPMENT) | Condición: Tipo de incidencia = Error.
	• Acciones: Editar tema (elevar Prioridad a High y añadir etiqueta reabierto-qa) + Comentar sobre actividad.
6. Aviso Automático de Desbloqueo por Dependencia
	• Disparador: Transición de actividad realizada → Hacia: Finalizada (Done).
	• Rama (Actividades vinculadas): Enlaces blocks e is blocked by → Comentar sobre actividad avisando que la historia dependiente ya está desbloqueada.

B. Automatizaciones de Integración Continua con GitLab (2 Reglas)

7. GitLab: Mover a CODE REVIEW al Crear Merge Request
	• Disparador (DevOps): Solicitud de incorporación de cambios creada (Pull request created).
	• Condición: Estado es igual a DEVELOPMENT.
	• Acciones: Desplazar actividad a CODE REVIEW + Comentar sobre actividad ({{pullRequest.title}} y {{pullRequest.url}}).
8. GitLab: Avanzar a QA (TESTING) al Fusionar Merge Request
	• Disparador (DevOps): Solicitud de incorporación de cambios fusionada (Pull request merged).
	• Condición: Estado es igual a CODE REVIEW.
	• Acciones: Desplazar actividad a Pruebas (TESTING) + Comentar sobre actividad confirmando la integración en rama principal.

📊 7. Próxima Etapa: Cierre de Sprint y Métricas Ágiles

• Cierre de PVO - Sprint 1: Finalización de historias entregadas y traslado de pendientes al Backlog.
• Análisis de Indicadores: Revisión de Burndown Chart (Trabajo pendiente), Velocity Chart (Velocidad) y Cumulative Flow Diagram (CFD) desde la pestaña Informes (Reports).