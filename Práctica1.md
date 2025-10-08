## Definición de la empresa software

La empresa de desarrollo es Undersounds, una empresa orientada en la venta y reproducción de música online, aunque permite la descarga de la misma una vez se compre en un formato sin compresión. Además, permite a los artistas vender contenido adicional a la música, como merchandising. La web servirá también como un foro de noticias, donde aparecerán las noticias más relevantes del mundo de la música y como portal para notificar las giras y conciertos que hagan los artistas en la plataforma.


## Definición del equipo de trabajo

El equipo será organizado en cinco diferentes roles. Estos roles serán asignados a cada miembro de manera que nos organicemos mejor, aprovechemos mejor el tiempo y cumplamos determinadas funciones específicas asignadas a cada integrante del grupo.  

Product Owner: Leonardo Toro Reyman

Scrum Master: José Luis Blázquez Muñoz

Tech Leader: Víctor Serrano Pérez

DevOps/QA: Manuel Alonso González

Developer: Sergio Vázquez Pozo

## Team charter

### Conexión y frecuencia
- Frecuencia de conexión: diariamente (o cada dos días como máximo).  
- Reuniones conjuntas: fines de semana para trabajo más extenso si hace falta.

### Respuesta a mensajes
- Responder mensajes por WhatsApp diariamente; objetivo 0–4 h.  
- En cualquier caso no superar 2 días sin respuesta.

### Ausencias y falta de implicación
- Si un miembro desaparece muchos días sin motivo o abandona el trabajo:
  - Se informará a los profesores y, tras evaluación, se procederá a la expulsión del grupo de trabajo si procede.
  - La persona expulsada deberá aprobar la asignatura por otra modalidad.
- Ausencias planeadas >3–4 días:
  - Avisar por el grupo de WhatsApp.
  - Adelantar trabajo y dejar tareas documentadas para liberar carga al resto.

### Comunicación con el profesorado
- Preferible vía reuniones semanales con el profesor.
- Tutorías y videollamadas cuando sea necesario; en ausencia, contactar por correo universitario.

### Entorno para intercambio de información
- Canal principal: grupo de WhatsApp creado para el proyecto.

## Qué necesitamos para trabajar bien

### Reuniones
- Una reunión semanal en los laboratorios para decisiones importantes.
- Comunicación diaria continua por WhatsApp.

### Horarios / disponibilidad
- Sergio Vázquez Pozo:
  - L: 13:30–14:50, 20:00–22:00
  - M: 12:00–14:30, 20:00–22:00
  - X: 13:30–14:50, 20:00–22:00
  - J: 13:30–14:50, 20:00–22:00
  - V/S/D: disponibilidad total
- José Luis Blázquez Muñoz:
  - L y X: 4:30–21:00
  - M, V y S: 9:00–14:00
- Víctor Serrano Pérez:
  - L: 14:00–22:00
  - M: 11:30–14:00, 20:00–22:00
  - X: 14:00–22:00
  - J: 20:00–22:00
  - V y D: disponibilidad total
- Manuel Alonso González:
  - L, X, V: 16:00–21:00
  - M: 9:00–13:30
  - S y D: disponibilidad total
- Leonardo Toro Reyman:
  - L, X, J: 13:30–21:00
  - M: 11:30–14:00
  - V/S/D: 16:00–20:00

### Decisiones
- Se tomarán en reuniones tras debate y acuerdo de todos los miembros.

### Conflictos / feedback
- Resolver en reuniones plenarias.
- Feedback continuo por revisiones internas, reuniones y tutorías.

### Calidad técnica
- Revisiones: mínimo 2 revisores por PR.
- Tamaño máximo de PR recomendado: ≤ 400 LOC.
- Pruebas: unitarias e integración.
- Estándares: guía de estilo y límites de complejidad.

### Flow (WIP / timeboxing)
- Marco: Scrum, sprints de 1 semanas. Tres sprints para el desarrollo.
- Timeboxing:
  - Daily: 15 min
  - Planning: 2 h por sprint
  - Refinement: 1 h/semana
  - Review: 1 h
  - Retrospectiva: 1 h
- Políticas de entrada: Definition of Ready; historias ≤ 1–2 días; swarming antes de comenzar tareas nuevas.

### Herramientas
- Código: GitHub (modelo de ramas acordado: trunk-based o GitFlow).
- Gestión de trabajo: Jira (workflow y estados definidos).

### Visibilidad y seguimiento
- Métricas: DORA (freq. despliegue, lead time, tasa fallo, MTTR), CFD, burndown/burnup, throughput, defectos, cobertura.
- Riesgos / decisiones: mantener risk log y ADRs; responsables asignados.
- Compromisos: actualizar estado de historias diariamente; políticas para bloqueo/expedite.

### Compromisos operativos
- Actualizar la wiki y DECISIONS tras cambios arquitectónicos o de contrato.
- Registrar ausencias y delegación de tareas en el grupo de WhatsApp.
- Mantener comunicación activa y respetar los timeboxes establecidos.

## Definición del producto a desarrollar

El objetivo es transformar la aplicación monolítica UnderSounds (desarrollada en la asignatura de Programación en Internet) en una plataforma basada en microservicios para mejorar escalabilidad, mantenibilidad y despliegue independiente. Se propone dividir la funcionalidad en tres servicios principales: Usuarios, Contenido y Estadísticas.

### Servicio de gestión de usuarios

Responsabilidades:
- Gestión de cuentas: registro, creación, edición de perfil.
- Autenticación/autorización: inicio de sesión, verificación de credenciales, emisión y renovación de tokens (access + refresh), cierre de sesión.
- Recuperación de contraseña y soporte OAuth.
- Gestión de roles y relaciones: usuario, artista, discográfica; asociación de cuentas a entidades artista.
- Exposición de endpoints REST para autenticación y gestión de perfiles.
- Centralización de verificación de tokens y estrategias de auth para otros microservicios.
- Emisión de eventos relevantes: registro, login, cambios críticos, compras asociadas a la cuenta.
- Documentar variables de entorno, secretos y requisitos de sesión.
- Soporte para verificación de tokens por parte de otros servicios.

### Servicio de contenido

Responsabilidades:
- Gestión del catálogo: artistas, álbumes, pistas, noticias, conciertos y merchandising.
- Almacenamiento y entrega de ficheros asociados: portadas, pistas, imágenes de merchandising.
- APIs públicas para listar, buscar, visualizar y descargar contenido (consumidas por el frontend).
- Procesamiento de uploads: validaciones (tipo, tamaño), almacenamiento y generación de URLs públicas.
- Conversión de formatos de audio delegada a jobs en background (reutilizando lógica de AudioConverterService).
- Migración de controladores/servicios del monolito (ej. AlbumController, AudioConverterService) y traslado de factories, DAOs y modelos relacionados.
- Emisión de eventos (p. ej. track_subido, album_publicado) para que el servicio de estadísticas los consuma.
- Validación de permisos consultando al servicio de usuarios cuando sea necesario.

### Servicio de estadísticas

Responsabilidades:
- Ingesta de eventos generados por los demás servicios (reproducciones, likes, compras, publicaciones).
- Normalización y enriquecimiento de eventos cuando proceda.
- Detección y evitación de duplicados.
- Procesamiento para generar series temporales, agregados y vistas preparadas para consulta (KPIs, rankings, tendencias).
- Gestión de retención y caducidad de datos, y trazabilidad del origen de cada dato.
- Exposición de APIs para consulta eficiente de métricas y dashboards.

### Resumen y conclusiones

- Se propone extraer tres dominios autónomos del monolito: usuarios, contenido y estadísticas.
  - Usuarios: centraliza identidad y autorización.
  - Contenido: gestiona catálogo, ficheros y operaciones sobre artistas/álbumes/merch.
  - Estadísticas: agrega eventos y expone métricas para dashboards.
- Cada servicio será autónomo, con su propia responsabilidad para facilitar escalado y permitir que la aplicación siga operando aunque alguno de los servicios esté degradado.
- Comunicación entre servicios mediante REST para consultas y un bus de eventos (o cola) para notificaciones/consistencia eventual.
- Documentar en la wiki: contratos API, eventos, variables .env y plan de migración desde el monolito.

## Identificación del modelo del proceso de desarrollo a seguir

- Modelo: Scrum (iterativo e incremental).
- Sprint length: 1 semana (establecido).
- Roles (asignados):
  - Product Owner: responsable de la visión, valor de negocio y priorización del Product Backlog.
  - Scrum Master: facilita ceremonias, protege el timebox y mejora el flujo del equipo.
  - Tech Leader: define dirección técnica, arquitectura y gestión de deuda/riesgos.
  - DevOps / QA: estrategia de pruebas (unitarias, integración, e2e) y entrega continua (CI/CD).
  - Developer: implementación, modelado y tareas de ingeniería.

## Definición del proceso de desarrollo

### Artefactos y su gestión
- Product Backlog
  - Compuesto por historias de usuario derivadas de los requisitos.
  - Priorizar por valor/urgencia/riesgo.
  - Mantener refinado para ≥ 2 sprints futuros (con DoR).
  - Herramienta: Jira (epics, stories, tasks, bugs).
- Sprint Backlog
  - Ítems seleccionados para el sprint con Sprint Goal claro.
  - Desglosar en tareas con estimación y responsable.
- Incremento / Definition of Done (DoD)
  - Código integrado y revisado.
  - Tests unitarios y de integración ejecutados y con cobertura aceptada.
  - Pipeline CI verde (build + tests).
  - Documentación de API y cambios (si aplica).
  - ADRs actualizados si se ha tomado una decisión técnica.
  - Despliegue en entorno de staging o demo funcional.

### Ceremonias y timeboxing (frecuencia y duración)
- Sprint Planning (al inicio de cada sprint)
  - Objetivo: definir Sprint Goal y seleccionar ítems.
  - Duración recomendada: 2 h (ya acordada).
- Daily Scrum (diaria)
  - Formato: 15 min, foco en impedimentos y sincronización.
- Backlog Refinement
  - Cadencia: 1 h/semana; mantener historias con DoR.
- Sprint Review / Demo
  - Duración: 1 h; demo en entorno real y recogida de feedback.
- Retrospective
  - Duración: 1 h; identificar acciones de mejora y responsables.

### Definiciones y checklists útiles
- Definition of Ready (DoR) — mínima para que una historia entre al sprint:
  - Título y descripción claros.
  - Criterios de aceptación definidos.
  - Estimación (story points).
  - Dependencias identificadas.
  - Datos / API / mocks necesarios disponibles.
  - Tamaño ≤ 1–2 días de trabajo (o dividir).
- Definition of Done (DoD) — checklist para considerar terminado:
  - Código implementado y revisado (mín. 2 revisores).
  - Tests unitarios e integración añadidos y pasados.
  - Linter y formato aplicados.
  - Pipeline CI verde.
  - Documentación y cambio en la wiki si cambia el contrato.
  - Despliegue a staging (si aplica) o evidencia de funcionamiento.
  - PR ≤ 400 LOC preferible.
- Plantilla de Historia de Usuario
  - Como [rol] quiero [acción] para [beneficio].
  - Criterios de aceptación (lista).
  - Estimación (story points).
  - Dependencias / notas técnicas.

### Estimación
- Método recomendado: Planning Poker + story points (fibonacci o t-shirt sizing).
- Relative sizing por equipo; recalibrar cada 2 sprints si hay desviaciones.
- Política de WIP: limitar tareas en progreso por persona (swarming recomendado para items críticos).

### Calidad y pruebas
- Tipos de pruebas: unitarias, integración, e2e (CI).
- Coverage mínimo objetivo: definir porcentaje (p. ej. 70–80% en módulos críticos).
- Pipeline CI: build → lint → tests → deploy a staging (on green).
- QA: criterios de aceptación deben incluir pasos reproducibles para QA.

### Métricas de seguimiento
- Métricas de entrega: DORA (freq. despliegue, lead time, tasa de fallo de cambio, MTTR).
- Métricas de equipo: cycle time, throughput, WIP, burndown/burnup.
- Calidad: defectos abiertos/cerrados, cobertura de tests.
- Seguimiento: dashboards en Jira/CI para visibilidad semanal.

### Gestión de riesgos y decisiones
- Mantener ADRs (Architecture Decision Records) en repo/wiki.
- Risk log con responsables y mitigaciones.
- Revisiones técnicas periódicas (Tech Lead + Devs) para deuda técnica.

### Comunicación y coordinación
- Team Charter vigente: normas de comunicación, respuesta y ausencias.
- Canales: WhatsApp para operación, Jira para tareas, GitHub para código.
- Reuniones de coordinación con profesor: reuniones semanales y tutorías.

### Operativa de releases y despliegue
- Strategy: CI/CD con despliegues a staging por cada merge a main; releases etiquetadas.
- Rollback: procesos definidos y documentación de pasos.
- Entornos: local → staging → production (si aplica en demo).

### Sugerencias adicionales (mejoras prácticas)
- Mantener backlog groomed con historias pequeñas y verticales.
- Usar Definition of Ready estricta para evitar scope creep.
- Automatizar tareas repetitivas (linters, hooks, templates PR).
- Registrar decisiones y razones en ADRs; enlazar ADRs desde issues/PRs relevantes.

### Compromisos del equipo
- Mantener Product Backlog priorizado y refinado.
- Cumplir timeboxes y asistir a ceremonias.
- Actualizar la wiki y DECISIONS cuando haya cambios relevantes.
- Garantizar revisiones y pruebas antes de merge.

## Requisitos para plataforma de artistas independientes

### 1. Contexto y alcance
- Dominio: plataforma para artistas independientes con catálogo musical, merchandising, noticias, usuarios y pagos.
- Estado del proyecto:
    - Backend: Express + Mongo con módulos separados por dominio.
        - Archivos relevantes:
            ```text
            server.js
            AccountController.js, AccountRoutes.js, Account.js, AccountDAO.js
            ArtistController.js, ArtistRoutes.js, Artistas.js, ArtistDAO.js
            AlbumController.js, AlbumRoutes.js, Album.js, AlbumDAO.js
            MerchandisingController.js, MerchandisingRoutes.js, Merchandising.js, MerchandisingDAO.js
            NewsController.js, NewsRoutes.js, News.js, NewsDAO.js
            AudioConverterService.js
            db.js, passport.js
            ```
    - Frontend: React + Vite con páginas, contextos y servicios API.
        - Páginas: `DiscoverPage.jsx`, `ArtistProfile.jsx`, `AlbumPage.jsx`, `TshirtPage.jsx`, `News.jsx`, `CarritoPage.jsx`
        - Contextos: `AuthContext.jsx`, `AlbumContext.jsx`, `CartContext.jsx`, `PlayerContext.jsx`
        - Servicios HTTP: `authService.js`, `artistService.js`, `merchandisingService.js`, `newsService.js`
- Objetivo pendiente: estadísticas y recomendaciones; refactor a microservicios con BDs separadas (mantener integraciones externas ya existentes).

### 2. Vista de microservicios y BDs (propuesta)
- Servicio de Cuentas (BD: Mongo Accounts): registro, login, roles, métodos de pago referenciados a Stripe.
- Servicio de Catálogo (BD: Mongo Catalog): artistas, álbumes, pistas, metadatos.
- Servicio de Merchandising (BD: Mongo Merch): productos, stock, pedidos (Stripe gestiona pagos).
- Servicio de Noticias (BD: Mongo News): noticias y contenidos editoriales.
- Servicio de Media (BD: Mongo Media o almacenamiento objeto + metadatos): subida y conversión de audio (FFmpeg).
- Servicio de Eventos y Analítica (BD: Mongo Analytics o TS-DB): ingestión de eventos y agregados.
- Servicio de Recomendaciones (BD: Mongo Reco o cache): recomendaciones calculadas sobre Analítica y Catálogo.
- Gateway / API pública: enrutado y auth; puede derivarse del `server.js` actual.

### 3. Requisitos funcionales (RF)

#### RF-1 Contenidos (Catálogo / Media)
- RF-1.1 Alta/edición de artista (bio, géneros, links).
- RF-1.2 Alta/edición de álbum (portada, pistas, metadatos).
- RF-1.3 Subida de pistas y conversión a formatos (MP3, FLAC, WAV).
- RF-1.4 Streaming/preview y descarga post-compra.
- RF-1.5 Búsqueda/filtrado por artista, género, álbum y texto.
- RF-1.6 Noticias y destacados editoriales.

#### RF-2 Usuarios (Cuentas / Merch)
- RF-2.1 Registro/login (email/password, OAuth Google), gestión de perfiles.
- RF-2.2 Roles (admin, artista, fan) y autorización.
- RF-2.3 Carrito, pedidos y pagos con Stripe; facturación.
- RF-2.4 Seguimiento de artistas, likes a pistas/álbumes.

#### RF-3 Estadísticas y recomendaciones (Analítica / Reco)
- RF-3.1 Ingesta de eventos: reproducciones, likes, follows, compras.
- RF-3.2 KPIs: reproducciones por artista/álbum, usuarios activos, conversión, ventas por periodo.
- RF-3.3 Rankings: top artistas/álbumes/tracks por periodo.
- RF-3.4 Recomendaciones personalizadas: “Para ti”, similares, continuar escuchando.
- RF-3.5 Tendencias globales y por género.
- RF-3.6 Exportación de métricas para artistas (panel).

#### RF-4 Front-end
- RF-4.1 Descubrir y explorar con listas “Top”, “Novedades”, “Para ti”.
- RF-4.2 Perfil de artista y álbum con previews.
- RF-4.3 Carrito y checkout Stripe.
- RF-4.4 Panel de usuario/artista con actividad y métricas.
- RF-4.5 Gestión de sesión y estados globales (contexts).

### 4. Requisitos no funcionales (RNF)
- RNF-1 Escalabilidad horizontal por servicio; BD propia por servicio.
- RNF-2 Observabilidad: logs estructurados, métricas, trazas distribuidas.
- RNF-3 Seguridad: JWT, OAuth, RBAC, validación, rate limiting, CORS.
- RNF-4 Rendimiento: p95 < 300 ms en lecturas de catálogo; streaming fluido.
- RNF-5 Consistencia: eventual entre servicios mediante eventos.
- RNF-6 Resiliencia: reintentos idempotentes en colas/eventos; circuit breakers.
- RNF-7 Privacidad: minimización de datos personales; cumplimiento de consentimientos.

### 5. Dependencias entre requisitos
- RF-3.4 depende de RF-3.1 y del Catálogo (RF-1.x).
- RF-1.4 depende de RF-1.3 y RNF-4.
- RF-2.3 depende de Cuentas, Merch y Stripe.
- RF-4.x depende de endpoints de Cuentas, Catálogo, Merch, Analítica y Reco.
- RF-3.2/3.3 dependen de RF-3.1 y de ventanas temporales (RNF-5).
- RF-2.4 alimenta RF-3.4 y RF-3.2.
```mermaid
graph TD;
    RF-3.4-->RF-3.1;
    RF-3.4-->RF-1.x;
    RF-1.4-->RF-1.3;
    RF-1.4-->RNF-4;
    RF-3.2-->RF-3.1;
    RF-3.2-->RNF-5;
    RF-3.3-->RF-3.1;
    RF-3.3-->RNF-5;
    RF-2.4-->RF-3.4;
    RF-2.4-->RF-3.2;
    RF-2.3-->Cuentas,Merch,Stripe;
    RF-4.x-->Cuentas,Catálogo,Merch,Analítica,Reco;
```

### 6. Granularidad: épicas → funcionalidades → historias (actualizada)

- Épica E1: Contenidos (Catálogo / Media)
  - F1: CRUD de artistas y álbumes
    - H1.1: Como sello, creo/edito artista (form, validaciones, persistencia).
    - H1.2: Como artista, edito perfil de artista (bio, géneros, links). 
    - H2.1: Como artista, creo álbum con metadatos (título, fecha, estado). 
    - H2.2: Como artista, asocio portada y pistas a álbum (upload + metadata).
  - F2: Subida y conversión de audio
    - H3.1: Subir pista (endpoint upload + metadata).
    - H3.2: Encolar conversión de formatos y exponer estado del job.
    - H4.2: Control de descarga tras pago (acceso restringido). 
  - F3: Búsqueda y filtros
    - H5.1: Búsqueda por texto (API básica).
    - H5.2: Filtrado por género/álbum/artista (params + UI).

- Épica E2: Usuarios y pagos (Cuentas / Merch)
  - F4: Autenticación y roles
    - H7.1: Registro / login (email/password).
    - H7.2: Editar perfil de usuario (avatar, bio). 
    - H9.1: Modelo + middleware para roles (RBAC). 
    - H9.2: UI admin para asignar roles. 
    - H8.1: OAuth Google (marcar como opcional). 
  - F5: Carrito y checkout
    - H10.1: CRUD de carrito (añadir/editar/quitar). 
    - H10.2: Inicio de checkout con Stripe (cliente). 
    - H10.3: Webhook Stripe → creación de pedido.

- Épica E3: Analítica y recomendaciones
  - F6: Ingesta de eventos
    - H12.1: Endpoint /events (validación y persistencia/cola).
    - H12.2: Envío de eventos desde frontend (play/like/purchase). 
  - F7: Métricas y rankings
    - H13.1: Job de agregación diaria para KPIs básicos. 
    - H13.2: API para consultar KPIs (artista).
    - H17.1: API export CSV métricas por rango. (H17.1)
    - H17.2: Botón en panel para descargar métricas. (H17.2)
  - F8: Recomendaciones básicas
    - H15.1: Sugerencias "más como este" por tags/géneros.
    - H15.2: Lista "Para ti" simple basada en historial.
    - H16.1: Job de tendencias por género.
    - H16.2: Mostrar tendencias en UI.

- Épica E4: Front-end y paneles
  - F9: Descubrir / Explorar
    - H18.1: Componentes Discover (Top / Novedades).
    - H18.2: Integración API Discover en frontend. 
  - F10: Perfil de artista / álbum
    - H19.1: Ver perfil de artista (bio, discografía).
    - H19.2: Página de álbum con player y previews.
  - F11: Carrito y checkout (UI)
    - H20.1: UI del carrito (frontend).
    - H20.2: Finalizar compra desde UI (checkout).

- Épica E5: Infra / No funcionales (tareas RNF desglosadas como historias)
  - RNF / Infra
    - H22.1: AuthContext y persistencia sesión + refresh (frontend).
    - H22.2: Contexts Player y Cart (estado global). 
    - H23.1: Documentar separación BD/config para servicios (env). 
    - H23.2: Dockerfile mínimo para contenedorar servicio. 
    - H24.1: Logs estructurados y métricas básicas.
    - H24.2: Integrar trazas básicas (opentelemetry/no-op).
    - H25.1: Middleware JWT + refresh token flow.
    - H25.2: Rate limiting, CORS y validación input.
    - H26.1: Revisar índices y optimizar consultas críticas.
    - H27.1: Esquema de eventos + deduplicación en consumer.
    - H27.2: Consumidores idempotentes.
    - H28.1: Reintentos idempotentes para procesadores de jobs.
    - H28.2: Integrar circuit-breaker en llamadas externas.
    - H29.1: Flujo consentimiento y minimización de datos (UI+store).
    - H29.2: Retención y políticas para datos personales (registros).

### 7. Trazabilidad (arquitectura actual → microservicios)
- Cuentas: extraer desde `AccountController.js`, `AccountRoutes.js`, `Account.js`, `AccountDAO.js`.
- Catálogo: extraer `ArtistController.js`, `AlbumController.js` y modelos asociados.
- Media: convertir `AudioConverterService.js` en Servicio Media con almacenamiento de ficheros.
- Merchandising: extraer `MerchandisingController.js` y módulos.
- Noticias: extraer módulos `News*`.
- Analítica: nuevo servicio con endpoints de ingesta y lectura de KPIs.
- Recomendaciones: nuevo servicio con endpoints cacheables.

### 8. API sugerida (Analítica / Reco)
- POST /events — ingesta de eventos (Analítica)
- GET /analytics/kpis?artistId=&period=... — KPIs
- GET /analytics/top?type=track|album|artist&period=... — rankings
- GET /recommendations/for-user/:userId — “Para ti”
- GET /recommendations/similar?type=artist|album&id=... — similares
- GET /trending?genre=... — tendencias

### 9. Criterios de aceptación clave
- Reproducción registra evento `play` con duración escuchada.
- Recomendaciones disponibles en < 500 ms p95 con caché caliente.
- Top semanales actualizados cada 24 h y reflejan reproducciones únicas.
- Compras confirmadas por webhook Stripe crean pedido “pagado” y habilitan descarga.

### 10. Riesgos y supuestos
- Supuesto: MongoDB por servicio; para Analítica se admite TS-DB si crece volumen.
- Riesgo: duplicación de datos entre servicios; mitigación: eventos y proyecciones denormalizadas.
- Riesgo: latencia entre ingesta y disponibilidad de KPIs; definir SLAs de frescura (p. ej., < 5 min).

### 11. Métricas de calidad
- Disponibilidad por servicio: 99.5% inicial.
- Error rate API: < 0.5%.
- Tiempo de conversión por pista: p95 < 2 min.
- Frescura de KPIs: < 5 min (near-real-time); < 24 h (agregados batch).

### 12. Impacto en el código actual
- Extraer cada dominio a su servicio y BD:
    - Cuentas: desde `AccountController.js`, `Account*`
    - Catálogo: desde `ArtistController.js`, `AlbumController.js`
    - Merchandising: desde `MerchandisingController.js`
    - Noticias: desde `NewsController.js`
    - Media: desde `AudioConverterService.js`
    - Nuevo: Analítica y Recomendaciones (servicios y BDs nuevos)
- Frontend:
    - Añadir servicios API para analítica / reco y estados en context.
    - Integrar secciones “Top”, “Tendencias”, “Para ti” en `DiscoverPage.jsx`, `ExplorePage.jsx`.
    - Panel de métricas en `UserProfile.jsx` para artistas.

## Lote de requisitos descartados

Descripción: conjunto de 10 requisitos funcionales sencillos y acotados que pueden sustituir funcionalidades más ambiciosas si no hay tiempo. Cada requisito incluye una breve descripción, criterio de aceptación y esfuerzo estimado.

- RF-D1: Top estático / Popularidad básica  
  - Descripción: Página "Top 10" generada a partir de un campo play_count en la BD.  
  - Criterio de aceptación: lista ordenada por play_count que muestra portada, título y artista.  
  - Esfuerzo: Bajo.  
  - Archivos sugeridos: frontend DiscoverPage, servicio artistService / albumService.

- RF-D2: Búsqueda de texto simple  
  - Descripción: Búsqueda básica por nombre de artista o álbum (sin motor avanzado).  
  - Criterio de aceptación: campo de búsqueda devuelve coincidencias parciales en 1s en datos de prueba.  
  - Esfuerzo: Bajo.  
  - Archivos sugeridos: routes de catálogo + frontend ExplorePage.

- RF-D3: Like/Favoritos por usuario  
  - Descripción: Permitir a usuarios marcar pistas/álbumes como favoritos; almacenar relación en Account.  
  - Criterio de aceptación: botón de like funciona con sesión; lista de favoritos en perfil.  
  - Esfuerzo: Bajo.  
  - Archivos sugeridos: AccountController / AuthContext / PlayerContext.

- RF-D4: Preview local de 30s  
  - Descripción: Servir preview de 30 segundos desde ficheros existentes (sin DRM ni pagos).  
  - Criterio de aceptación: preview reproduce 30s en Player y no requiere compra.  
  - Esfuerzo: Bajo‑Medio.  
  - Archivos sugeridos: Media endpoints mínimos + Player components.

- RF-D5: Carrito simulado (sin Stripe)  
  - Descripción: CRUD de carrito y confirmación de pedido en BD con estado "simulado" (no pago real).  
  - Criterio de aceptación: crear pedido con estado pagado=false; vista de historial.  
  - Esfuerzo: Medio.  
  - Archivos sugeridos: merchandising routes + CartContext + CarritoPage.

- RF-D6: Upload de portada (sin conversión de audio)  
  - Descripción: Formulario para subir solo imágenes de portada y asociarlas a álbumes.  
  - Criterio de aceptación: imagen subida accesible vía URL pública y asociada al álbum.  
  - Esfuerzo: Bajo.  
  - Archivos sugeridos: AlbumController, frontend AlbumPage / upload component.

- RF-D7: CRUD de noticias con Markdown  
  - Descripción: Gestión de noticias con contenido en Markdown y renderizado en frontend.  
  - Criterio de aceptación: crear/editar/borrar noticia y mostrar HTML renderizado.  
  - Esfuerzo: Bajo.  
  - Archivos sugeridos: NewsController / NewsPage.

- RF-D8: Perfil de artista editable por admin  
  - Descripción: Interfaz para que un admin actualice bio, links y géneros de artistas.  
  - Criterio de aceptación: formulario protegido por rol admin que persiste cambios.  
  - Esfuerzo: Bajo.  
  - Archivos sugeridos: ArtistController + páginas de administración.

- RF-D9: Recomendaciones simples "Más como este" (basado en tags)  
  - Descripción: Lista de artistas/álbumes similares usando etiquetas/géneros compartidos (heurística).  
  - Criterio de aceptación: al ver un artista, aparecen 5 sugerencias con al menos 1 género en común.  
  - Esfuerzo: Medio.  
  - Archivos sugeridos: catalog service endpoint + frontend ArtistProfile.

- RF-D10: Export CSV de métricas básicas  
  - Descripción: Endpoint que exporta CSV con plays por pista en un rango de fechas (uso para entrega).  
  - Criterio de aceptación: CSV descargable con columnas: trackId, title, artist, plays.  
  - Esfuerzo: Bajo‑Medio.  
  - Archivos sugeridos: nuevo analytics-lite route o controller + util CSV.

## Cálculo del esfuerzo del equipo
<table> 
<tr>
        <th></th>
	<th>Horas por dias</th>
	<th>Otros Proyectos</th>
	<th>Tiempo Personal</th>
	<th>Actividades Scrum</th>
	<th>Horas-Esfuerzo Disponible</th>
</tr>
<tr>
        <th>Manuel</th>
	<th>4</th>
	<th>1</th>
	<th>1</th>
	<th>0.25</th>
	<th>1.75</th>
</tr>
<tr>
        <th>Víctor</th>
	<th>6</th>
	<th>2</th>
	<th>1</th>
	<th>1</th>
	<th>2</th>
</tr>
<tr>
        <th>Sergio</th>
	<th>6</th>
	<th>3</th>
	<th>0.5</th>
	<th>0.5</th>
	<th>2</th>
</tr>
<tr>
        <th>José Luis</th>
	<th>4</th>
	<th>1</th>
	<th>1</th>
	<th>1</th>
	<th>1</th>
</tr>
<tr>
        <th>Leonardo</th>
	<th>4.5</th>
	<th>1</th>
	<th>0.5</th>
	<th>0.5</th>
	<th>2.5</th>
</tr>
<tr>
        <th>TOTAL/Día</th>
	<th>24.5</th>
	<th>8</th>
	<th>4</th>
	<th>3.25</th>
	<th>9.25</th>
</tr>

</table>

## Priorización Requisitos y estimación de los requisitos
<table>

<tr>
        <th>MoSCoW</th>
	<th>Rango en escala 0–10</th>
</tr>
<tr>
        <th>Must have (Imprescindible)</th>
	<th>8-10</th>
</tr>
<tr>
        <th>Should have (Importante) </th>
	<th>5-7</th>
</tr>
<tr>
        <th>Could have (Valor añadido)</th>
	<th>2-4</th>
</tr>
<tr>
        <th>Won’t have (Descartados)</th>
	<th>0-1</th>
</tr>

</table>

| Nombre | Funcional | MoSCoW | Prioridad (0-10) | Estimación (horas-esfuerzo) |
|---|---:|:---:|:---:|---:|
| RF-1.1 Alta/edición de artista | Sí | Must have | 10 | 10 |
| RF-1.2 Alta/edición de álbum | Sí | Must have | 10 | 10 |
| RF-1.3 Subida de pistas y conversión a formatos (MP3, FLAC, WAV) | Sí | Must have | 9 | 2 |
| RF-1.4 Streaming/preview y descarga post-compra | Sí | Must have | 10 | 4 |
| RF-1.5 Búsqueda/filtrado por artista, género, álbum y texto | Sí | Must have | 9 | 7 |
| RF-1.6 Noticias y destacados editoriales | Sí | Could have | 4 | 5 |
| RF-2.1 Registro/login (email/password, OAuth Google), gestión de perfiles | Sí | Must have | 10 | 5 |
| RF-2.2 Roles (admin, artista, fan) y autorización | Sí | Must have | 9 | 5 |
| RF-2.3 Carrito, pedidos y pagos con Stripe; facturación | Sí | Must have | 9 | 5 |
| RF-2.4 Seguimiento de artistas, likes a pistas/álbumes | Sí | Should have | 7 | 4 |
| RF-3.1 Ingesta de eventos: reproducciones, likes, follows, compras | Sí | Should have | 7 | 4 |
| RF-3.2 KPIs: reproducciones por artista/álbum, usuarios activos, conversión, ventas por periodo | Sí | Must have | 9 | 6 |
| RF-3.3 Rankings: top artistas/álbumes/tracks por periodo | Sí | Should have | 6 | 5 |
| RF-3.4 Recomendaciones personalizadas: “Para ti”, similares, continuar escuchando | Sí | Could have | 4 | 4 |
| RF-3.5 Tendencias globales y por género | Sí | Could have | 4 | 4 |
| RF-3.6 Exportación de métricas para artistas (panel) | Sí | Should have | 7 | 6 |
| RF-4.1 Descubrir y explorar con listas “Top”, “Novedades”, “Para ti” | Sí | Should have | 7 | 5 |
| RF-4.2 Perfil de artista y álbum con previews | Sí | Must have | 8 | 6 |
| RF-4.3 Carrito y checkout Stripe | Sí | Must have | 8 | 6 |
| RF-4.4 Panel de usuario/artista con actividad y métricas | Sí | Should have | 7 | 5 |
| RF-4.5 Gestión de sesión y estados globales (contexts) | Sí | Must have | 8 | 6 |
| RNF-1 Escalabilidad horizontal por servicio; BD propia por servicio | No | Must have | 9 | 12 |
| RNF-2 Observabilidad: logs, métricas y trazas distribuidas | No | Should have | 7 | 8 |
| RNF-3 Seguridad: JWT, OAuth, RBAC, validación, rate limiting, CORS | No | Must have | 10 | 6 |
| RNF-4 Rendimiento: p95 < 300 ms en lecturas de catálogo; streaming fluido | No | Must have | 9 | 10 |
| RNF-5 Consistencia eventual entre servicios mediante eventos | No | Should have | 7 | 8 |
| RNF-6 Resiliencia: reintentos idempotentes, circuit breakers | No | Should have | 7 | 8 |
| RNF-7 Privacidad: minimización de datos personales; consentimiento | No | Must have | 9 | 6 |