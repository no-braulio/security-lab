# authscan — explicación del script

> Análisis del escáner `~/authscan`. Documento en progreso: el desglose de archivos
> se irá completando. Escrito por Braulio; formato por Claude.

## Qué es
`authscan` es un escáner que realiza **auditorías web introductorias de forma activa**:
convierte el proceso manual de meter comandos uno por uno en unas pocas líneas en la
terminal. Nació para escanear mi propia web, **laboratorio-delcarmen.com**, con modos de
escaneo **básico** y **completo (full)**, pero sirve para cualquier sitio.

> ⚠️ **Es activo**, así que requiere **permiso explícito** del dueño del sitio antes de
> ejecutarse. Usarlo sin autorización puede ser ilegal.

## Fases del escaneo

| Fase | Nombre | Qué hace | Modo |
| --- | --- | --- | --- |
| 0 | Preparación | DNS, descarga `/home`, línea base para mitigar ruido, detecta la plataforma | Todos |
| 1 | Cabeceras | HTTPS, TLS, cabeceras de seguridad, cookies, CORS, OPTIONS | Todos |
| 2 | Contenido | Comentarios, formularios y análisis de JavaScript | Todos |
| 2b | Crawl (rastreo) | Recorre las páginas del sitio | Solo full |
| 2c | Librerías | Busca librerías viejas | Solo full |
| 3 | Archivos y rutas | `robots.txt`, `sitemap`, `security.txt`, rutas potencialmente sensibles | Todos |
| 3b | APIs | `swagger`/`openapi` y GraphQL | Solo full |

Tras recolectar los hallazgos, el script los **valida contra una lista predefinida** para
encontrar coincidencias, y luego **redacta** (inglés y español) y **almacena** el resultado
en la bitácora.

## Siglas
- **DNS:** Domain Name System
- **TLS:** Transport Layer Security
- **CORS:** Cross-Origin Resource Sharing
- **JS:** JavaScript

## Desglose de archivos

| Archivo | Qué hace |
| --- | --- |
| `mask.py` | Si el escáner encuentra una llave o contraseña, la devuelve censurada en el reporte: `****` (4 asteriscos al inicio y al final), o totalmente censurada si mide menos de 12 caracteres. |
| `findings.py` | Maneja los hallazgos (identificador, nivel de confianza y evidencia). Trabaja con funciones que invocan listas y código ya almacenado. |
| `scope.py` | Carga y valida el archivo de alcance (*scope*): comprueba que el objetivo esté autorizado y dentro del horario permitido. |
| `baseline.py` | Solicita 2 rutas completamente aleatorias, que claramente no existen, para guardar la respuesta y establecer la línea base de páginas que no existen, evitando falsos positivos con 200 OK que aparecen por defecto. |

> El análisis se detuvo aquí; se continuará con el resto de los archivos.

## Pendiente
- Seguir el hallazgo más relevante del escaneo.
- Completar el desglose de los archivos restantes.
