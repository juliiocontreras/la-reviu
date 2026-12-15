# Espejo de videos de redes → sitio (procedimiento permanente)

Instrucción de Julio (2026-12-15): **cada video que suba a Instagram, TikTok o
Facebook de La Reviú se sube igual, con la misma calidad, al sitio**
https://la-reviu.pages.dev/. «Misma calidad» = **sin recomprimir**: se guarda
la mejor copia que entregue la red y solo se hace remux con stream copy.

## Dónde mirar (vigilancia)

- **Instagram** @lareviu.mx:
  `instagram-cli posts --account-id 17841423567288873`
  (leer antes `/opt/hatch/connectors/instagram/CONNECTOR.md`).
- **Facebook** página La Reviu (`page_id 102009969661146`):
  `facebook-cli pages posts --page-id 102009969661146`
  (leer antes `/opt/hatch/connectors/facebook_cli/CONNECTOR.md` y
  `references/pages.md`).
- **TikTok**: usuario aún no confirmado por Julio; no buscarlo ni inventarlo.
  Cuando lo diga, se añade aquí.
- Las **stories efímeras no se espejan**. Si el mismo video está en IG y FB,
  se espeja una sola vez (la mejor copia entre ambas).

## Descargar la mejor copia

`yt-dlp` vive en `~/workspace/.venv-ytdlp/bin/yt-dlp` (el pip del sistema es
PEP 668). Primero listar formatos y elegir el mejor video + mejor audio:

```sh
~/workspace/.venv-ytdlp/bin/yt-dlp --no-playlist -F "<URL del reel/post>"
~/workspace/.venv-ytdlp/bin/yt-dlp --no-playlist -f "bv*+ba/b" \
  --merge-output-format mp4 -o "<nombre>.%(ext)s" "<URL>"
```

- En Facebook suele haber VP9 1080×1920 (video solo) + AAC aparte, y h264
  720×1280 con audio. En Instagram, h264 720×1280.
- Verificar con `ffprobe` códec, resolución, duración y tamaño de cada copia.
- Límite de Cloudflare Pages: **25 MB por archivo**. Si la mejor copia lo
  supera, no recomprimir sin preguntar a Julio.

## Archivos en el repo (`videos/`)

Convención de nombres (la usa el frontend, ver `reviewVideoHtml` en
`index.html`):

- `videos/<slug>-1080.mp4` — mejor copia (VP9 1080) si existe.
- `videos/<slug>.mp4` — respaldo h264 720 (universal, iPhone).
- `videos/<slug>.jpg` — póster (frame representativo del propio video).

Mux/remux **sin re-encode** y con `faststart` para reproducción progresiva:

```sh
ffmpeg -i video-1080.mp4 -i audio.m4a -map 0:v -map 1:a -c copy \
  -movflags +faststart videos/<slug>-1080.mp4
ffmpeg -i copia-h264.mp4 -c copy -movflags +faststart videos/<slug>.mp4
ffmpeg -ss <segundo> -i videos/<slug>.mp4 -frames:v 1 -q:v 3 videos/<slug>.jpg
```

En D1, `reviews.video` guarda la URL del sitio: la `-1080.mp4` si existe
(el frontend deriva el respaldo quitando el sufijo y el navegador elige por
códecs; iPhone cae al h264) o la `.mp4` simple si solo hay una copia.
`reviews.photo` guarda la URL del póster.

## Datos (D1)

- Tabla `reviews` en D1 `la-reviu` (`e85f2197-22ce-4b98-9a7a-1d82302a9458`),
  servida por `GET /api/reviews` (solo `status='publicado'`).
- Crear por `/admin` exige la sesión de Julio (nunca pedirle credenciales);
  la vía de agente es insertar directo en D1 por la API de Cloudflare con el
  surrogate `custom.cloudflare` (solo en el entorno del proceso, nunca en
  archivos ni en el reporte):
  `POST /accounts/<account_id>/d1/database/<db_id>/query` con `sql`+`params`.
- **Nada inventado**: sin calificación ni precio si Julio no los dio
  (`rating NULL`), dirección solo la que él diga en el video/caption.
  `summary`/`body` con sus palabras. `created_at` = fecha del video en
  redes, para que el orden sea el de publicación original.
- Registrar también la reseña en `reviews-schema.json` con `fuente_url`
  (URL del reel/post original).
- Un video que no es reseña de un lugar (p. ej. el intro) entra igual en la
  parrilla Revius como entrada honesta: `category='Otro'`, sin lugar ni
  calificación inventados.

## Deploy y verificación

1. Añadir los archivos nuevos a la lista `FILES` de
   `~/workspace/la-reviu-deploy.py` (staging explícito; si no está en la
   lista, no se despliega).
2. `python3 ~/workspace/la-reviu-deploy.py` (wrangler + surrogate
   `custom.cloudflare`). Ojo: los deploys desde sesiones en segundo plano
   pueden fallar con `policy_denied`; desplegar desde el chat principal.
3. Verificar en vivo con `curl`: home 200; cada video/póster 200 con
   `content-type` y tamaño exactos; `GET /api/reviews` devuelve la reseña.
   El sandbox no alcanza pages.dev desde Chromium: el render se verifica en
   local a 390 px (harness `~/workspace/.qa-render/la-reviu-videos-390.mjs`,
   API interceptada) y se dice plainly qué quedó solo local. El render real
   en iPhone solo lo confirma Julio.
4. GitHub `main` directo, sin ramas: texto con el conector `push_files`;
   binarios (mp4/jpg) no caben ahí — van por la web de GitHub con la sesión
   de Julio. Nunca dejar el repo detrás del sitio en vivo.

## Ya espejados

- **Pecado SLW** (primera reseña real): IG 2026-12-14 15:50
  https://www.instagram.com/reel/Dg8q09WRSfX/ y FB el mismo día 17:39 y
  18:02 CST (mismo video). Archivos: `videos/pecado-slw-1080.mp4`
  (VP9 1080×1920 + AAC, stream copy), `videos/pecado-slw.mp4`
  (h264 720×1280), `videos/pecado-slw.jpg`.
- **Intro «¿Qué negocio debo reseñar ahora?»**: IG 2026-12-08 17:48
  https://www.instagram.com/reel/Dgtb03Yu7b0/. Archivos:
  `videos/intro-que-negocio.mp4` (h264 720×1280, mejor copia que da IG),
  `videos/intro-que-negocio.jpg`.
- Story IG 2026-12-14: efímera, no espejada.
