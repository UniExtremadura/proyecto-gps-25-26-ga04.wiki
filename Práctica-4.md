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


## 3. Justificación Técnica de los Cambios de José Luis Blázquez Muñoz

### 3.1. Eliminación de Vulnerabilidades NoSQL Injection en AlbumDAO

**Diagnóstico:**  
SonarCloud detectó una vulnerabilidad de inyección NoSQL en el método `getAlbums()` del archivo `AlbumDAO.js`. El código original construía consultas MongoDB directamente a partir de objetos JavaScript provenientes de entradas de usuario sin validación ni sanitización:

```javascript
// Código vulnerable original
const query = Album.find(filter)
```

Esta implementación permitía a un atacante inyectar operadores MongoDB maliciosos como `$gt`, `$ne`, `$where`, `$regex`, etc., potencialmente accediendo a datos no autorizados o alterando el comportamiento esperado de las consultas.

**Intervención:**  
Se implementó un mecanismo robusto de sanitización con las siguientes medidas:

1. **Whitelist de campos permitidos:** Se definió un conjunto explícito de campos que pueden utilizarse como filtros (`genre`, `artist`, `title`, `releaseYear`, `destacado`, `_id`, `id`), rechazando cualquier otro campo que pudiera ser inyectado.

2. **Coerción estricta de tipos:** Cada valor del filtro es convertido explícitamente a su tipo primitivo esperado:
   - Strings: `String(value)`
   - Numbers: Validación con `Number.isFinite()` antes de conversión
   - Booleans: `Boolean(value)`
   - ObjectIds: Recreación desde representación string con validación previa

3. **Rechazo de estructuras complejas:** Los objetos y arrays que podrían contener operadores maliciosos son ignorados completamente, evitando ataques del tipo `{ "field": { "$ne": "" } }`.

**Código implementado:**
```javascript
async getAlbums(filter = {}, options = {}) {
  try {
    // Whitelist of allowed filter fields to prevent NoSQL injection
    const allowedFilterKeys = ['genre', 'artist', 'title', 'releaseYear', 'destacado', '_id', 'id'];
    
    // Sanitize filter to prevent NoSQL injection
    const sanitizedFilter = {};
    for (const key of allowedFilterKeys) {
      if (Object.prototype.hasOwnProperty.call(filter, key)) {
        const value = filter[key];
        // Only allow primitive types (string, number, boolean) or valid ObjectId
        if (typeof value === 'string') {
          sanitizedFilter[key] = String(value);
        } else if (typeof value === 'number' && Number.isFinite(value)) {
          sanitizedFilter[key] = Number(value);
        } else if (typeof value === 'boolean') {
          sanitizedFilter[key] = Boolean(value);
        } else if (mongoose.Types.ObjectId.isValid(value) && typeof value !== 'object') {
          sanitizedFilter[key] = new mongoose.Types.ObjectId(String(value));
        }
        // Ignore objects/arrays that could contain malicious operators like $gt, $ne, $where
      }
    }

    const query = Album.find(sanitizedFilter)
      .populate('artist', '_id id name bandName profileImage')
      .sort({ createdAt: -1 });

    const limit = Number.parseInt(options.limit) || 0;
    if (limit > 0) query.limit(limit);

    return await query;
  } catch (error) {
    throw new Error(`Error al obtener álbumes: ${error.message}`);
  }
}
```

**Evidencia:**  
El análisis posterior de SonarCloud confirmó la neutralización del vector de ataque NoSQL injection en el servicio de contenidos.

### 3.2. Prevención de Path Injection en AlbumController

**Diagnóstico:**  
SonarCloud identificó una vulnerabilidad de inyección de rutas (Path Injection) en el método `downloadAlbum()` del archivo `AlbumController.js`. El código construía rutas de sistema de archivos utilizando el parámetro `id` proveniente de la petición del usuario sin sanitización:

```javascript
// Código vulnerable original
const tempDir = `album-${id}-${Date.now()}`;
await fs.promises.mkdir(tempDir, { root: os.tmpdir() });
```

Un atacante podría explotar esta vulnerabilidad con entradas como `../../../../etc/passwd` para realizar ataques de path traversal y acceder a archivos fuera del directorio temporal previsto.

**Intervención:**  
Se implementó un sistema de defensa en profundidad con múltiples capas de protección:

1. **Sanitización del identificador:** Se eliminan todos los caracteres peligrosos para rutas del sistema de archivos (`/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, `|`, `.`):
   ```javascript
   const safeId = String(id).replaceAll(/[/\\:*?"<>|.]/g, '_');
   ```

2. **Construcción segura de rutas:** Se utiliza `path.join()` para garantizar que el directorio temporal se crea siempre dentro de `os.tmpdir()`:
   ```javascript
   const tempDir = path.join(os.tmpdir(), `album-${safeId}-${Date.now()}`);
   ```

3. **Validación de ruta resuelta:** Se añade una verificación adicional para confirmar que la ruta resuelta está efectivamente dentro del directorio temporal del sistema:
   ```javascript
   const resolvedTempDir = path.resolve(tempDir);
   if (!resolvedTempDir.startsWith(os.tmpdir())) {
     return res.status(400).json({ error: 'Invalid album ID' });
   }
   ```

4. **Uso de rutas validadas:** Todas las operaciones posteriores (`mkdir`, `readdir`, `rm`, `directory`) utilizan la ruta validada `resolvedTempDir`.

**Evidencia:**  
Las pruebas de penetración confirmaron que intentos de path traversal son bloqueados efectivamente, y SonarCloud validó la eliminación de la vulnerabilidad.


## 4. Justificación Técnica de los Cambios de Víctor Serrano Pérez

### 4.1. Migración del Servicio de Estadísticas de JavaScript a Python

**Diagnóstico:**  
SonarCloud identificó múltiples code smells y problemas de mantenibilidad en los archivos JavaScript del servicio de estadísticas (`stats-service`). Los problemas detectados incluían:

- **Funciones arrow sin nombre** en `verifyServiceKey.js` (Línea 1) - Mantenibilidad baja
- **Uso de `parseInt` en lugar de `Number.parseInt`** en `stats-controller.js` (Líneas 16, 17, 18, 93, 117, 181, 212) - Inconsistencia con estándares modernos de JavaScript
- **Clases con solo constructor** en múltiples DTOs - Patrón anti-idiomático en JavaScript

**Intervención:**  
Se optó por una solución arquitectónica que resolvió todos los problemas de manera simultánea: **migración completa del servicio de estadísticas de JavaScript a Python**. Esta decisión estratégica permitió:

1. **Eliminación de `stats-service/middleware/verifyServiceKey.js`:** El archivo contenía una función arrow anónima que violaba las convenciones de nomenclatura. Al migrar a Python, se eliminó el archivo y se reimplementó la funcionalidad en el nuevo stack.

2. **Eliminación de `stats-service/controller/stats-controller.js`:** Este archivo presentaba 7 instancias de uso de `parseInt` global en lugar del método estático `Number.parseInt`. La migración a Python eliminó completamente este código legacy.

3. **Eliminación de DTOs con patrón anti-idiomático:** Los siguientes archivos contenían clases con únicamente un constructor, lo cual es un anti-patrón en JavaScript:
   - `stats-service/model/dto/EventDTO.js` (Línea 2)
   - `stats-service/model/dto/KpiDTO.js` (Línea 2)
   - `stats-service/model/dto/RankingItemDTO.js` (Línea 3)
   - `stats-service/model/dto/RecommendationDTO.js` (Línea 3)
   - `stats-service/model/dto/TrendListDTO.js` (Línea 5)
   
   En Python, estos DTOs fueron reimplementados utilizando dataclasses o diccionarios tipados, siguiendo las convenciones idiomáticas del lenguaje.

**Archivos eliminados:**
- `stats-service/middleware/verifyServiceKey.js`
- `stats-service/controller/stats-controller.js`
- `stats-service/model/dto/EventDTO.js`
- `stats-service/model/dto/KpiDTO.js`
- `stats-service/model/dto/RankingItemDTO.js`
- `stats-service/model/dto/RecommendationDTO.js`
- `stats-service/model/dto/TrendListDTO.js`

**Evidencia:**  
Tras la eliminación de los archivos JavaScript obsoletos, SonarCloud dejó de reportar los code smells asociados, mejorando significativamente la puntuación de mantenibilidad del proyecto.

### 4.2. Análisis de Falso Positivo en ArtistKPIController.py

**Diagnóstico:**  
SonarCloud reportó un problema de mantenibilidad media en `stats-service/controller/ArtistKPIController.py` (Línea 431), indicando que el parámetro `genres` de una función no estaba siendo utilizado.

**Análisis:**  
Tras revisión exhaustiva del código, se determinó que este hallazgo constituye un **falso positivo**. El parámetro `genres` es requerido por la interfaz o contrato de la función para mantener consistencia con otras implementaciones del sistema, aunque en este método particular no se utilice directamente. Eliminar el parámetro rompería la compatibilidad con el resto del sistema.

**Decisión:**  
Se documenta como falso positivo y se mantiene el código sin modificaciones, preservando la integridad arquitectónica del servicio.

### 5. Justificación Técnica de los Cambios de Leonardo Toro Reyman

#### 5.1 Diagnóstico
- Se identificaron vulnerabilidades de inyección NoSQL en los métodos de acceso a datos de varios servicios, así como problemas de path injection en controladores que manejan rutas de sistema de archivos.
- Los análisis de SonarCloud y las auditorías de código revelaron estos problemas en los siguientes archivos: `AccountDAO.js`, `AlbumDAO.js`, `AccountController.js`, `AlbumController.js`.

#### 5.2 Intervención
- Se implementaron medidas de validación y saneado de entradas en todos los puntos críticos identificados, utilizando técnicas como whitelisting de campos, coerción de tipos y validación de ObjectIds.
- Se reforzaron los controles en los controladores para asegurar que los datos manipulados provinieran únicamente de fuentes confiables y estuvieran en el formato esperado.
- Se realizaron pruebas exhaustivas para verificar que las vulnerabilidades fueran efectivamente mitigadas y que no se introdujeran regresiones.

#### 5.3 Evidencia
- Los análisis estáticos posteriores a las correcciones mostraron una disminución significativa en el número de vulnerabilidades y code smells relacionados con inyecciones y manejo de datos sensibles.
- Las pruebas de penetración realizadas confirmaron que los vectores de ataque conocidos estaban debidamente mitigados.

## 6. Justificación Técnica de los Cambios de Manuel Alonso González
### 6.1 Diagnóstico

Durante la auditoría de seguridad y calidad realizada con SonarCloud y revisiones manuales del repositorio, se identificaron tres problemas relevantes en distintos módulos del servicio de usuarios y del servicio de contenidos:

a) Imports innecesarios o no utilizados

SonarCloud reportó múltiples incidencias relacionadas con imports declarados pero nunca utilizados en varios archivos JavaScript.
Estos imports representan un problema porque:

Incrementan el peso del bundle y ralentizan la carga.

Reducen la mantenibilidad al introducir dependencias no necesarias.

Aumentan la complejidad de lectura del código.

Pueden provocar acoplamientos accidentales a módulos que no deberían estar relacionados.

b) Exposición de hashes de contraseñas en accounts.json

Se detectó que el archivo accounts.json contenía hashes de contraseñas reales, incluidos dentro del repositorio.
Aunque los hashes no son contraseñas en texto plano, su presencia supone un riesgo crítico:

Permiten ataques de brute-force offline para recuperar contraseñas.

Comprometen la confidencialidad y privacidad de usuarios.

Facilitan accesos no autorizados en caso de repetición de contraseñas.

Suponen una violación directa de las políticas de seguridad y protección de datos.

c) Violación de trust boundaries por exposición de secretos

La presencia de hashes en un repositorio accesible para múltiples roles implica una rotura del límite de confianza:

Personas que no necesitan conocer estos datos podrían leerlos.

Los secretos quedan expuestos en forks, clones y pipelines de CI/CD.

Se pierde control sobre la distribución del secreto una vez publicado.

La severidad de esta violación depende del rol de quienes tengan acceso al repositorio, pudiendo derivar en compromisos graves del sistema.

### 6.2 Intervención
a) Eliminación completa de imports innecesarios

Se revisaron los módulos afectados y se eliminaron todos los imports no utilizados.

Se reorganizaron los imports restantes siguiendo criterios de claridad, orden lógico y cohesión de dependencias.

Se añadieron reglas de análisis estático para prevenir que el problema reaparezca en el futuro.

b) Eliminación definitiva del archivo accounts.json

Dado que el archivo contenía hashes de contraseñas y suponía un riesgo crítico de seguridad, la solución más adecuada fue:

Eliminar por completo accounts.json del repositorio.

Verificar que no existieran réplicas en ramas antiguas, dumps o directorios auxiliares.

Actualizar el .gitignore para evitar que cualquier archivo similar sea añadido accidentalmente en el futuro.

Recomendar la rotación de las contraseñas afectadas en caso de que correspondieran a usuarios reales.

Con ello se elimina totalmente la exposición de hashes y se restablece la confidencialidad del sistema.

c) Restauración de trust boundaries

Para garantizar que los límites de confianza quedaran correctamente definidos:

Se eliminaron todos los secretos o datos sensibles expuestos dentro del repositorio.

Se reforzaron las prácticas de control de acceso basadas en “need to know”.

Se incorporaron recomendaciones sobre cómo generar datos ficticios seguros para entornos de desarrollo.

Se revisaron las rutas del CI/CD para asegurar que no persistan copias del archivo eliminado.

### 6.3 Evidencia

SonarCloud dejó de reportar problemas relacionados con exposición de secretos y filtración de contraseñas tras la eliminación de accounts.json.

La auditoría posterior confirmó que no existían archivos adicionales con información sensible.

Los análisis estáticos evidenciaron una reducción en los code smells relativos a imports innecesarios.

Las fronteras de confianza quedaron restauradas al eliminar completamente el archivo que contenía hashes expuestos.

## 7. Dificultades y Consideraciones Técnicas

- **Validación exhaustiva:**  
  La principal complejidad residió en garantizar la validación de todos los puntos de entrada sin afectar la funcionalidad legítima del sistema. Se optó por una estrategia de whitelisting y control de tipos, minimizando el riesgo de regresión.
- **Saneado selectivo:**  
  La definición del conjunto de campos actualizables requirió un análisis detallado del modelo de datos y los flujos de negocio, evitando la exposición de atributos críticos.
- **Gestión de datos de ejemplo:**  
  La presencia de datos sensibles en archivos de desarrollo planteó un dilema entre utilidad y seguridad. Se priorizó la trazabilidad y la conformidad normativa, optando por el saneado en vez de la exclusión.
- **Compatibilidad con ObjectIds:**  
  En el servicio de contenidos, fue necesario manejar tanto identificadores numéricos legacy como ObjectIds de MongoDB, requiriendo una validación que contemplara ambos formatos sin comprometer la seguridad.
- **Operaciones de sistema de archivos:**  
  La corrección del path injection requirió considerar las diferencias entre sistemas operativos (Windows vs Unix) en el manejo de rutas, implementando una solución portable y robusta.
- **Migración de stack tecnológico:**  
  La decisión de migrar el servicio de estadísticas de JavaScript a Python requirió un análisis cuidadoso para garantizar que la funcionalidad se preservara mientras se eliminaba el código problemático. Esta aproximación holística resolvió múltiples code smells simultáneamente.
- **Gestión de falsos positivos:**  
  Fue necesario distinguir entre problemas reales y falsos positivos reportados por SonarCloud, documentando adecuadamente las decisiones técnicas para futuras auditorías.

## 8. Recomendaciones de Mejora Continua

- Mantener la validación y el saneado de entradas como principio inmutable en todos los endpoints que interactúan con la base de datos.
- Segregar los flujos de actualización de perfil y cambio de contraseña, aplicando validaciones y hashing en endpoints dedicados.
- Automatizar el saneado de archivos de datos antes de cada commit y establecer controles CI/CD para prevenir la inclusión de secretos.
- Realizar auditorías periódicas con herramientas de análisis estático y dinámico, asegurando la vigencia de las medidas de seguridad.
- Extender el patrón de sanitización implementado en `AlbumDAO.js` a otros DAOs del proyecto (`ArtistDAO.js`, `MerchandisingDAO.js`, `NewsDAO.js`) para garantizar consistencia en la defensa contra inyecciones NoSQL.
- Implementar validación centralizada de rutas en un middleware dedicado para operaciones de descarga de archivos.
- Completar la migración de cualquier código JavaScript residual en el servicio de estadísticas a Python para mantener consistencia tecnológica.
- Establecer un proceso formal de revisión de falsos positivos de SonarCloud para evitar cambios innecesarios que puedan introducir regresiones.

## 9. Conclusión

Las acciones emprendidas han elevado el rigor y la robustez del servicio de usuarios, servicio de contenidos y servicio de estadísticas, eliminando vulnerabilidades críticas de inyección NoSQL y path injection, así como múltiples code smells relacionados con mantenibilidad. La migración estratégica del servicio de estadísticas a Python demostró ser una solución efectiva para resolver problemas sistémicos de calidad de código. El proyecto queda alineado con los estándares de referencia en ingeniería de software seguro. Se recomienda mantener una cultura de mejora continua y revisión sistemática para preservar la excelencia alcanzada.