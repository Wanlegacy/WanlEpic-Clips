# WanlEpic Clips — starter backend

Plataforma inicial para importar videos propios, detectar segmentos y exportar clips en formato vertical, cuadrado u horizontal.

## Requisitos
- Node.js 20+
- FFmpeg y FFprobe instalados y disponibles en PATH
- (Opcional) clave de OpenAI para transcribir audio con marcas de tiempo y puntuar momentos a partir del texto

## Ejecutar localmente
```bash
npm install
cp .env.example .env
# Añade OPENAI_API_KEY en .env para análisis basado en transcripción
npm start
```
Abre http://localhost:3000.

## Qué funciona en esta base
- Subida multipart de MP4, MOV, WEBM y MKV.
- Cola de trabajos en memoria y consulta de progreso.
- Lectura de duración/resolución mediante FFprobe.
- Transcripción opcional con Whisper (`whisper-1`) y detección heurística de momentos.
- Render de clips H.264/AAC con FFmpeg en 9:16, 1:1 o 16:9.
- Biblioteca en la sesión del servidor con enlaces de descarga.
- Endpoints de estado y de conexiones previstas.

## Lo que requiere configuración externa antes de producción
- **Persistencia/escala:** sustituir la cola en memoria por Redis + BullMQ y la biblioteca por PostgreSQL; mover medios a S3/R2.
- **Autenticación:** añadir cuentas, sesiones seguras, autorización por propietario, cuotas y protección contra abuso.
- **Importación por URL:** el endpoint se mantiene bloqueado por defecto. Implementar un proxy/worker con protección SSRF, allowlist de dominios y validación DNS. Para URLs de plataformas, usar OAuth/API oficial y respetar derechos, privacidad y términos; no intentar eludir DRM, restricciones o controles de acceso.
- **Publicación:** implementar OAuth por plataforma y revisión/aprobación del usuario. YouTube, TikTok, Instagram, Facebook y Threads tienen permisos, elegibilidad y límites distintos. Twitch y Kick se consideran fuentes, no destinos genéricos de publicación de Reels.
- **Subtítulos quemados/edición:** incorporar editor de subtítulos, estilos, zona segura y detección/reencuadre de sujeto.
- **Producción:** HTTPS, almacenamiento privado, antivirus, límites de duración/tamaño, limpieza programada y monitorización.

## API
- `GET /api/health`
- `POST /api/jobs/upload` — multipart `video`, opcional `aspect` y `length`
- `GET /api/jobs`
- `GET /api/jobs/:id`
- `POST /api/jobs/url` — desactivado por seguridad salvo que se implemente el proxy; no habilitar a ciegas
- `GET /api/connections`
- `POST /api/publish` — placeholder hasta implementar OAuth oficial

**Aviso:** esta entrega es una base funcional local, no un SaaS desplegado. No hay credenciales de redes sociales conectadas y no se publica contenido automáticamente.

## Despliegue en Railway (Docker)
1. Sube esta carpeta a un repositorio privado de GitHub.
2. En Railway crea un proyecto: **New Project → Deploy from GitHub Repo** y elige el repositorio.
3. Railway detectará `railway.json` y construirá la imagen usando `Dockerfile` (Node 22 + FFmpeg/FFprobe).
4. En **Variables**, configura `OPENAI_API_KEY` si deseas transcripción automática. No pegues claves en el repositorio.
5. Añade un **Volume** montado en `/app/data`; es necesario para conservar archivos entre despliegues/reinicios. El almacenamiento local no es adecuado para escalar múltiples réplicas.
6. Genera un dominio público en **Settings → Networking → Generate Domain**.
7. Comprueba `https://TU-DOMINIO/api/health`.

### Limitaciones antes de producción
Esta configuración despliega el prototipo de procesamiento. No implementa todavía autenticación multiusuario, cola persistente, importación desde URLs de YouTube/Twitch/Kick ni publicación social. El endpoint de publicación permanece desactivado (501) y la importación URL permanece protegida. Para producción se necesita almacenamiento de objetos, base de datos/cola, OAuth y permisos aprobados por cada plataforma. Nunca compartas claves API en el chat ni en GitHub.
