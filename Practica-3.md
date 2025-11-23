# Informe del Tercer Trabajo Práctico de Gestión de Proyectos Software - GA04-GPS25

## 1. Introducción

El presente informe documenta la fase de **Ejecución y Monitorización** del proyecto **GA04-GPS25** (Plataforma UnderSounds). Tras la planificación inicial en JIRA (Práctica 2), este periodo se centró en el desarrollo de los microservicios, la integración del Frontend y la adaptación ágil ante desafíos técnicos imprevistos.

El objetivo principal fue validar la capacidad del equipo para gestionar cambios arquitectónicos significativos (migración de servicios) y resolver deuda técnica sin perder la trazabilidad en la herramienta de gestión.

## 2. Ejecución del Sprint y Gestión del Cambio

Durante la ejecución de los Sprints planificados, el equipo se enfrentó a la necesidad de reestructurar componentes clave de la arquitectura. La gestión en JIRA reflejó estos cambios mediante la creación de nuevas Historias de Usuario y la re-priorización del Backlog.

### 2.1. Evolución de la Arquitectura (Microservicios)

| Servicio | Estado Inicial (Planificado) | Estado Final (Ejecutado) | Motivo del Cambio |
| :--- | :--- | :--- | :--- |
| **User-Service** | Node.js / Express | Node.js / Express | Se mantuvo para gestión de sesiones y JWT. |
| **Content-Service** | Node.js / Express | Node.js / Express | Núcleo estable para gestión de música y pagos. |
| **Stats-Service** | Node.js / Express | **Python / FastAPI** | **Cambio Mayor:** Se migró para aprovechar librerías de análisis de datos y preparar el sistema para futuros algoritmos de recomendación. |

### 2.2. Gestión de Incidencias Técnicas en JIRA

Se introdujeron nuevas tareas de tipo "Deuda Técnica" y "Refactorización" para abordar los problemas surgidos durante la integración:

1.  **Persistencia de Datos:** Migración de la lógica de "Likes" y "Follows" desde `localStorage` (Frontend) a persistencia real en MongoDB (user-service), requiriendo modificaciones en el Modelo de Datos (Account.js).
2.  **Optimización de Rendimiento:** Refactorización del controlador de estadísticas (`ArtistKPIController`) para eliminar llamadas HTTP síncronas entre microservicios, adoptando un modelo de **Eventos Autocontenidos** (denormalización de datos).

## 3. Desafíos Técnicos y Soluciones Implementadas

Durante el desarrollo, el equipo encontró bloqueos críticos que requirieron "Spikes" (tareas de investigación) en JIRA.

### 3.1. Problemas de Integración Frontend-Backend

| Problema Detectado | Impacto | Solución Aplicada |
| :--- | :--- | :--- |
| **Race Conditions en Pagos** | El evento `order.paid` se enviaba antes de que el `AuthContext` restaurara la sesión del usuario, resultando en `userId: null`. | Implementación de lógica de espera basada en el flag `loading` del Contexto y uso de `useRef` para garantizar idempotencia. |
| **Errores de Tipado en API** | El endpoint de `Trending` devolvía un objeto complejo en lugar de un Array, causando el error `map is not a function` en React. | Simplificación del DTO de respuesta en Python para devolver listas planas consumibles directamente por el componente `TrendingSection`. |
| **Validación Estricta (Pydantic)** | Error 500 en stats-service al recibir IDs numéricos cuando se esperaban Strings. | Ajuste en `EventFactory.py` y statsService.js para forzar el casteo de tipos (`String()`) antes del envío. |

### 3.2. Optimización de Recursos (Green Computing)

Se detectó que el cálculo de "Artistas Similares" y "Top Trending" consumía excesivos recursos al realizar múltiples peticiones internas al content-service.
*   **Acción:** Se reescribió la lógica para almacenar metadatos (título, portada, género) directamente en el evento de estadísticas.
*   **Resultado:** Los endpoints de lectura ahora consultan una sola colección local en MongoDB, reduciendo la latencia y la carga de red.

## 4. Análisis de Métricas y Seguimiento (JIRA)

### 4.1. Informe de Burn-down

El gráfico de Burn-down del Sprint actual muestra una **meseta (línea plana)** a mitad del periodo, seguida de una caída abrupta.
*   **Causa:** La decisión de migrar stats-service a Python detuvo el cierre de tareas de "Implementación" durante 3 días mientras se configuraba el nuevo entorno (FastAPI/Uvicorn).
*   **Recuperación:** Una vez establecido el esqueleto en Python, las tareas de "Creación de Endpoints" se cerraron rápidamente en bloque.

### 4.2. Distribución de Carga

*   **Desarrollo (Sergio, Victor, Manuel):** Alta concentración en tareas de *Refactorización* y *Bugfixing* en la segunda mitad del Sprint.
*   **Gestión (Leo, Jose Luis):** Incremento en la creación de tareas de *Documentación* (Swagger/OpenAPI) para mantener sincronizados los contratos de interfaz entre el Frontend y el nuevo Backend en Python.

## 5. Conclusiones del Periodo

1.  **Adaptabilidad:** El equipo demostró capacidad para pivotar tecnológicamente (Node a Python) sin detener el proyecto, aunque esto impactó en la velocidad inicial del Sprint.
2.  **Importancia de los Contratos de API:** La mayoría de los errores (CORS, errores 404, fallos de parseo) se debieron a discrepancias mínimas entre la especificación OpenAPI (`Estadisticas.yaml`) y la implementación real. Se refuerza la necesidad de "Contract-First Design".
3.  **Gestión del Estado en Frontend:** La complejidad de manejar estados asíncronos (Auth, Carrito, Reproductor) requiere una planificación más detallada en JIRA para las tareas de Frontend, desglosando mejor la lógica de negocio de la interfaz visual.

## 6. Acta de Reunión de Revisión de Sprint y Retrospectiva Técnica

### 6.1 Información General

| Campo | Detalle |
| :--- | :--- |
| **Proyecto:** | **GA04-GPS25** (UnderSounds) |
| **Fecha:** | 20 de Noviembre de 2025 |
| **Hora:** | 16:00 - 17:30 |
| **Tipo de Reunión:** | Sprint Review & Technical Emergency Meeting |

### 6.2 Asistentes

*   **Equipo de Desarrollo:** Leonardo, Victor, Manuel.
*   **Scrum Master / Gestión:** Sergio, Jose Luis.

### 6.3 Puntos de la Agenda

1.  Revisión de la migración del microservicio de Estadísticas (stats-service) a Python.
2.  Análisis del incidente de rendimiento en el endpoint `/stats/trending`.
3.  Solución a los problemas de persistencia de datos de usuario (Likes/Follows).
4.  Demostración de la integración de la pasarela de pagos (Stripe) y la captura de eventos.

### 6.4 Discusión y Problemas Abordados

*   **Tema 1: Migración a Python.**
    *   *Discusión:* Manuel expuso que las librerías de Node.js para futuros algoritmos de recomendación eran limitadas. Se propuso FastAPI por su velocidad y tipado estricto.
    *   *Decisión:* Se aprobó el cambio. Sergio actualizó las tareas en JIRA para reflejar los nuevos requisitos técnicos (pip, uvicorn, requirements.txt).

*   **Tema 2: Latencia en Recomendaciones.**
    *   *Problema:* Victor reportó que cargar la "Home" tardaba más de 2 segundos debido a que stats-service hacía llamadas en bucle a content-service para obtener nombres e imágenes de álbumes.
    *   *Solución Técnica:* Leonardo propuso "denormalizar": guardar el nombre del artista y la portada dentro del evento `track.played`.
    *   *Acuerdo:* Se aprobó la refactorización del ArtistKPIController.py para eliminar dependencias externas en lectura.

*   **Tema 3: Persistencia de Usuario.**
    *   *Problema:* Los "Likes" se perdían al borrar caché del navegador.
    *   *Acción:* Se acordó modificar el esquema de Mongoose en user-service para incluir arrays `likedTracks` y `following`, y actualizar el `AuthContext` en el frontend para sincronizar estos datos al iniciar sesión.

### 6.5 Acuerdos Finales y Próximos Pasos

| Acción | Responsable | Fecha Límite |
| :--- | :--- | :--- |
| **Desplegar stats-service (Python) en puerto 5002** | Manuel | Inmediato |
| **Actualizar statsService.js en Frontend para manejar errores 404/500** | Victor | 21/11/2025 |
| **Refactorizar PaymentSuccess.jsx para evitar duplicidad de eventos** | Leonardo | 22/11/2025 |
| **Actualizar documentación OpenAPI (`Estadisticas.yaml`)** | Sergio | Fin de Sprint |

**Cierre de la reunión:** 17:30. El equipo valida el incremento de software, con la funcionalidad de estadísticas operando bajo la nueva arquitectura.