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


## 4. Dificultades y Consideraciones Técnicas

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

## 5. Recomendaciones de Mejora Continua

- Mantener la validación y el saneado de entradas como principio inmutable en todos los endpoints que interactúan con la base de datos.
- Segregar los flujos de actualización de perfil y cambio de contraseña, aplicando validaciones y hashing en endpoints dedicados.
- Automatizar el saneado de archivos de datos antes de cada commit y establecer controles CI/CD para prevenir la inclusión de secretos.
- Realizar auditorías periódicas con herramientas de análisis estático y dinámico, asegurando la vigencia de las medidas de seguridad.
- Extender el patrón de sanitización implementado en `AlbumDAO.js` a otros DAOs del proyecto (`ArtistDAO.js`, `MerchandisingDAO.js`, `NewsDAO.js`) para garantizar consistencia en la defensa contra inyecciones NoSQL.
- Implementar validación centralizada de rutas en un middleware dedicado para operaciones de descarga de archivos.

## 6. Conclusión

Las acciones emprendidas han elevado el rigor y la robustez tanto del servicio de usuarios como del servicio de contenidos, eliminando vulnerabilidades críticas de inyección NoSQL y path injection. El proyecto queda alineado con los estándares de referencia en ingeniería de software seguro. Se recomienda mantener una cultura de mejora continua y revisión sistemática para preservar la excelencia alcanzada.