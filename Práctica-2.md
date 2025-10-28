# Informe del Segundo Trabajo Práctico de Gestión de Proyectos Software (GPS) - GA04-GPS25

---

## 1. Introducción

El presente informe documenta la implementación y configuración del proyecto **GA04-GPS25** en **JIRA**, como parte del Segundo Trabajo Práctico de Gestión de Proyectos Software. El objetivo principal fue trasladar la planificación inicial del proyecto (basada en requisitos) a la herramienta JIRA, utilizando la metodología **Scrum** y cumpliendo con el requisito de detallar el trabajo hasta el nivel de **Subtarea** para garantizar la gestión del progreso individual.

---

## 2. Configuración del Proyecto en JIRA (Metodología Scrum)

La práctica se centró en establecer la estructura ágil adecuada para la gestión del proyecto de software.

### 2.1. Creación de la Estructura Organizacional

| Elemento de JIRA | Nombre Asignado | Propósito |
| :--- | :--- | :--- |
| **Organización** | `GA04-GPS25` | Contenedor principal para la gestión de usuarios y licencias. |
| **Proyecto** | `GA04-GPS25` | Proyecto de tipo **Scrum** para habilitar el *Backlog*, *Sprints* y reportes ágiles. |

### 2.2. Jerarquía de Incidencias (Scrum Adaptado)

La planificación se estructuró de forma jerárquica para permitir una gestión detallada y la asignación individual del trabajo.

| Nivel de JIRA | Tipo de Incidencia en JIRA | Rol en Scrum / Propósito | Responsabilidad |
| :--- | :--- | :--- | :--- |
| **Nivel 1** | **Épica** | Agrupación de Alto Nivel | Define la Visión del Producto (e.g., Módulo de Usuarios). |
| **Nivel 2** | **Historia** | Unidad de Valor (Requisito Funcional) | El principal elemento del *Backlog*. Será completada en un Sprint. |
| **Nivel 2** | **Tarea** / **Gestión** | **Actividad Transversal / No funcional** | Utilizada para trabajo que no genera valor de negocio directo (e.g., **Grooming, planning, review, retrospective**). |
| **Nivel 3** | **Subtarea** | Unidad mínima de trabajo | **Unidad mínima de trabajo, asignada a un solo miembro** (se usa para desglosar Historias o Tareas de Gestión). |

---

## 3. Proceso de Traslado y Asignación de la Planificación

La lista de requisitos (Historias de Usuario) se introdujo en el *Product Backlog* y se estructuró, documentó y asignó al equipo:

### 3.1. Asignación de Roles de Tarea

| Miembros del Equipo | Tareas/Funciones Específicas Realizadas | Énfasis en el Proceso |
| :--- | :--- | :--- |
| **Leonardo, Victor y Manuel** | Introdujeron todas las **Historias de Usuario**, las desglosaron completamente en **Subtareas** (ej. Análisis, Diseño, Implementación, Pruebas), y las distribuyeron entre los **Sprints** planificados. | **Refinamiento del Backlog** y **Ejecución del Sprint** (Producción funcional). |
| **Sergio y Jose Luis** | Introdujeron **Tareas de Gestión** (o tipo **Tarea** en JIRA, ej. Grooming, planning, review, retrospective). Incluyeron la **Codificación** y **Labels** de las tareas funcionales. Se enfocaron en la gestión de **Precedencias** (Vínculos entre tareas). | **Garantía de Estructura y Trazabilidad** (Gestión de Dependencias e Impedimentos). |

### 3.2. Estándares de Documentación Aplicados

Para asegurar la claridad y trazabilidad, se cumplió con la siguiente documentación en cada incidencia de JIRA:

* **Codificación en los Nombres para Ordenar y Agrupar Tareas:** Se usó un prefijo estructurado para facilitar el rastreo (ej. `HX.i` ).
* **Uso de Labels para Agrupar Tareas:** Etiquetas como `Épicas` y `Gestión-X`, se usaron para segmentar el trabajo y mejorar los reportes.
* **Inclusión de Descripciones de Tareas:** Se detalló el objetivo, la lógica de negocio o los pasos técnicos necesarios para completar la incidencia.
* **Gestión de Vínculos/Precedencias:** Se establecieron enlaces de dependencia entre Historias o Tareas de Gestión.
* **Creación de Épicas y Sprints:** La totalidad del *backlog* fue organizado bajo Épicas y distribuido en los **Sprints** definidos.

---

## 4. Análisis de Asignación y Conclusiones

### 4.1. Asignación y Carga de Trabajo (Análisis de Informes de JIRA)

El análisis de la asignación,indica una distribución estratégica de las responsabilidades:

| Miembro del Equipo | Enfoque de la Asignación | Métrica de Asignación Clave |
| :--- | :--- | :--- |
| **Leonardo, Victor, Manuel** | **Ejecución Funcional:** Tareas y Subtareas de la mayor parte de las Historias de Usuario. | Alto número de **Subtareas Asignadas** . |
| **Sergio y Jose Luis** | **Gestión Estructural:** Tareas transversales, documentación y gestión de interdependencias. | Alto número de **Vínculos Creados** y tareas de **Tipo "Gestión"**  asignadas. |


### 4.2. Conclusiones Finales

1.  **Flexibilidad de JIRA con Scrum/UP:** JIRA permitió implementar un marco **Scrum** para las entregas (*Sprints*) cumpliendo así con los requisitos detallados de la planificación.
2.  **Transparencia y Trazabilidad:** Los elementos de documentación obligatorios (Codificación, Labels, Descripciones y Vínculos) hicieron que el *Backlog* fuera completamente **transparente**, permitiendo a cualquier miembro del equipo (o al *Product Owner*) entender la relación entre un Requisito de alto nivel (Épica) y la tarea técnica individual (Subtarea).
3.  **Valor de la Asignación Detallada:** Al asignar el trabajo únicamente a nivel de **Subtarea**, se aseguró que cada tarea tuviera un único responsable, facilitando el seguimiento diario del progreso y la identificación rápida de posibles bloqueos o sobrecargas de trabajo.

---

#Inclusión y análisis de informes de Jira
El gráfico presentado muestra la evolución del número de actividades en diferentes estados dentro del flujo de trabajo: Por hacer, En curso y Listo. En el eje horizontal se representan las fechas, que abarcan del 15 al 28 de octubre, mientras que en el eje vertical se muestra el recuento de actividades registradas en cada estado.

A lo largo del periodo observado, se aprecia que desde el 15 hasta el 26 de octubre el número de tareas en estado Por hacer se mantiene constante alrededor de 18. Sin embargo, a partir del 27 de octubre se produce un incremento abrupto que eleva el total a casi 80 actividades. Este cambio repentino sugiere que durante esa fecha se registró o planificó una gran cantidad de nuevas tareas dentro del proyecto. Por otro lado, los estados En curso y Listo prácticamente no muestran variaciones, lo cual indica que el flujo de trabajo está concentrado principalmente en la fase inicial, sin evidencias de tareas en progreso o finalizadas.

El comportamiento del gráfico puede deberse a distintos factores. Una posibilidad es que se haya realizado una carga masiva de nuevas tareas, que todavía no han comenzado a desarrollarse. Otra opción es que los filtros de fecha o los estados configurados en el informe no estén correctamente definidos, ya que el filtro visible muestra fechas incoherentes (febrero de 1993), lo que sugiere un error de configuración o un valor por defecto.

Desde una perspectiva operativa, el gráfico revela un desequilibrio en el flujo de trabajo, ya que la mayor parte de las actividades se encuentran pendientes y no hay avances visibles en los estados posteriores. Esto podría anticipar un cuello de botella en la ejecución si no se distribuye adecuadamente la carga entre los miembros del equipo.

En conclusión, el informe evidencia un incremento repentino de tareas pendientes y la ausencia de progreso en las fases siguientes. Se recomienda revisar la configuración de los filtros de fecha y los estados del tablero, verificar la correcta asignación de tareas y analizar la capacidad del equipo para abordar el nuevo volumen de trabajo. Además, sería útil complementar este análisis con un gráfico de flujo acumulado que permita observar la evolución real del trabajo completado a lo largo del tiempo.

#  Acta de Reunión de Revisión y Aprobación del Backlog (Jira)

##  Información General

| Campo | Detalle |
| :--- | :--- |
| **Proyecto:** | **GA04-GPS25** (Implementación de Planificación Ágil) |
| **Fecha:** | 28 de Octubre de 2025 |
| **Hora de Inicio:** | 10:00 a.m. |
| **Hora de Finalización:** | 11:15 a.m. |
| **Lugar/Medio:** | Reunión Virtual |
| **Convocada por:** | [Líder de Proyecto/Scrum Master] |

##  Asistentes

| Nombre | Rol en el Proyecto |
| :--- | :--- |
| **Leonardo** | Ejecución Funcional y Refinamiento |
| **Victor** | Ejecución Funcional y Refinamiento |
| **Manuel** | Ejecución Funcional y Refinamiento |
| **Sergio** | Gestión Estructural y Trazabilidad |
| **Jose Luis** | Gestión Estructural y Trazabilidad |

---

##  Puntos de la Agenda

1.  Presentación y Validación de la Configuración del Proyecto en JIRA.
2.  Aprobación de la Jerarquía de Tareas (Épica, Historia, Tarea, Subtarea).
3.  Revisión de la Asignación de Roles y Carga de Trabajo (Análisis de Informes JIRA).
4.  Acuerdos Finales para el Inicio de Sprints.

---

## Resumen y Discusiones (Con Enfoque en JIRA)

### 1. Presentación de la Estructura Ágil en JIRA

El equipo presentó la configuración del proyecto `GA04-GPS25` bajo la metodología **Scrum** en la herramienta JIRA, cumpliendo con la necesidad de gestionar el progreso individual.

* **Punto Clave (Jira):** Se confirmó que la **Subtarea** será la **unidad mínima de trabajo** asignada, garantizando que "cada tarea tenga un único responsable".
* **Tipos de Incidencia:** Se validó la definición de la jerarquía:
    * **Nivel 1: Épica** (Agrupación de Alto Nivel/Visión).
    * **Nivel 2: Historia** (Unidad de Valor/Funcional) y **Tarea/Gestión** (Actividades Transversales).
    * **Nivel 3: Subtarea** (Unidad de trabajo individual).

### 2. Revisión de Estándares de Documentación y Trazabilidad

Se revisaron los mecanismos implementados para asegurar la calidad y trazabilidad del *Backlog*.

* **Trazabilidad:** Se validó el uso de **Codificación en los Nombres** (ej. `HX.i`) y **Labels** (ej. `Épicas`, `Gestión-X`) para facilitar la clasificación y los reportes de JIRA.
* **Precedencias (Vínculos):** Se confirmó la creación de vínculos de dependencia entre Historias y Tareas de Gestión, asegurando la **trazabilidad** y el orden lógico de ejecución.

### 3. Análisis de la Asignación y Carga de Trabajo

Se presentó el análisis de la asignación estratégica del trabajo, según lo documentado en los informes generados por JIRA:

* **Equipo de Ejecución Funcional (Leonardo, Victor, Manuel):** Se observó una **alta carga de Subtareas asignadas**, enfocadas en la **Ejecución del Sprint** (Análisis, Diseño, Implementación, Pruebas).
* **Equipo de Gestión Estructural (Sergio, Jose Luis):** Se validó su enfoque en **Tareas de Gestión** (planning, review, retrospective) y la creación de un **alto número de Vínculos**, clave para la **Garantía de Estructura y Trazabilidad**.

---

## Decisiones Clave

1.  **Aprobación del Framework JIRA:** Se **aprueba formalmente** la estructura del proyecto `GA04-GPS25` en JIRA, incluyendo la jerarquía de incidencias y los estándares de documentación definidos.
2.  **Validación de Asignación:** Se **valida la distribución de responsabilidades** (Ejecución Funcional vs. Gestión Estructural) como una estrategia efectiva para la transparencia y el seguimiento individual.
3.  **Confirmación de Trazabilidad:** Se considera que el *Backlog* es ahora **completamente transparente**, conectando efectivamente los Requisitos (Épica/Historia) con el trabajo técnico individual (Subtarea).

---

## Tareas y Acciones Asignadas (Próximos Pasos en JIRA)

| Acción/Tarea | Responsable  | Fecha Límite | Observaciones |
| :--- | :--- | :--- | :--- |
| **Iniciar formalmente el primer Sprint** | Leonardo | `30/10/2025` | Se requiere la confirmación en JIRA y la comunicación al equipo. |
| **Monitorear el progreso diario** | **Todos** | Continuo | Enfocarse en actualizar el estado de las **Subtareas** para reflejar el progreso individual. |
| **Generar el primer Informe de *Burn-down*** | Sergio / Jose Luis | Fin de la 1.ª semana | Para revisar la velocidad del equipo con la nueva estructura. |
