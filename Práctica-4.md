# Práctica 4: Auditoría de Calidad y Seguridad en el Servicio de Usuarios

## 1. Introducción

La presente documentación expone, con rigor técnico y trazabilidad, las acciones emprendidas para elevar la calidad y seguridad del servicio de usuarios conforme a los criterios de SonarCloud y las mejores prácticas de ingeniería de software. El objetivo ha sido alcanzar un entorno robusto, libre de vulnerabilidades críticas y alineado con los estándares universitarios de excelencia.


## 2. Justificación Técnica de los Cambios de Sergio Vázquez Pozo

### 2.1. Eliminación de Vulnerabilidades NoSQL Injection

**Diagnóstico:**  
El análisis de SonarCloud identificó operaciones susceptibles a inyección NoSQL en el acceso a datos (`AccountDAO.js`). La causa raíz residía en la ausencia de validación estricta de los identificadores y la manipulación directa de datos provenientes de fuentes externas.

**Intervención:**  
- Se implementó la validación determinista de identificadores mediante `mongoose.Types.ObjectId.isValid()`, garantizando que ninguna consulta se ejecute con datos malformados o manipulados.
- Se diseñó un mecanismo de saneado en el controlador (`AccountController.js`), restringiendo las actualizaciones de perfil a un conjunto explícito de campos permitidos. Esta medida previene la inyección de operadores maliciosos y la alteración de atributos sensibles como `password`.
- Se reforzó la defensa en profundidad con respuestas HTTP 400 ante entradas inválidas, asegurando la idempotencia y la integridad de las operaciones.

**Evidencia:**  
La vulnerabilidad fue reproducida y neutralizada mediante pruebas unitarias y análisis estático, confirmando la eliminación del vector de ataque.

### 2.2. Protección de Datos Sensibles

**Diagnóstico:**  
El archivo `accounts.json` contenía hashes de contraseñas, lo que constituye una violación de las políticas de seguridad y confidencialidad. SonarCloud clasificó este hallazgo como un riesgo crítico.

**Intervención:**  
- Se sustituyeron todos los valores de `password` por el marcador `"changeme"`, eliminando cualquier rastro de información sensible y asegurando la conformidad con los estándares de protección de datos.
- Se recomendó la inclusión del archivo en `.gitignore` y la revisión periódica de los dumps para evitar futuras exposiciones.

**Evidencia:**  
El escaneo posterior de SonarCloud no detectó secretos ni hashes comprometidos, validando la efectividad de la remediación.

## 3. Dificultades y Consideraciones Técnicas

- **Validación exhaustiva:**  
  La principal complejidad residió en garantizar la validación de todos los puntos de entrada sin afectar la funcionalidad legítima del sistema. Se optó por una estrategia de whitelisting y control de tipos, minimizando el riesgo de regresión.
- **Saneado selectivo:**  
  La definición del conjunto de campos actualizables requirió un análisis detallado del modelo de datos y los flujos de negocio, evitando la exposición de atributos críticos.
- **Gestión de datos de ejemplo:**  
  La presencia de datos sensibles en archivos de desarrollo planteó un dilema entre utilidad y seguridad. Se priorizó la trazabilidad y la conformidad normativa, optando por el saneado en vez de la exclusión.

## 4. Recomendaciones de Mejora Continua

- Mantener la validación y el saneado de entradas como principio inmutable en todos los endpoints que interactúan con la base de datos.
- Segregar los flujos de actualización de perfil y cambio de contraseña, aplicando validaciones y hashing en endpoints dedicados.
- Automatizar el saneado de archivos de datos antes de cada commit y establecer controles CI/CD para prevenir la inclusión de secretos.
- Realizar auditorías periódicas con herramientas de análisis estático y dinámico, asegurando la vigencia de las medidas de seguridad.

## 5. Conclusión

Las acciones emprendidas han elevado el rigor y la robustez del servicio de usuarios, eliminando vulnerabilidades críticas y alineando el proyecto con los estándares de referencia en ingeniería de software. Se recomienda mantener una cultura de mejora continua y revisión sistemática para preservar la excelencia alcanzada.

