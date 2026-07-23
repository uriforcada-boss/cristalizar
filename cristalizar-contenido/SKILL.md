---
name: cristalizar-contenido
description: Convierte un reel de Instagram, vídeo de YouTube/TikTok o similar en una nota de conocimiento VERIFICADA. Úsala cuando pases un enlace de un vídeo/reel (sobre IA, marketing, tendencias…) y quieras "cristalizarlo", guardarlo o extraer su conocimiento separando la verdad del hype. Descarga, transcribe, destila, VERIFICA y crea una nota limpia.
---

# Cristalizar contenido — de reel a conocimiento verificado

Tu trabajo: coger un enlace de vídeo y convertirlo en una nota de conocimiento **verificada**. Lo que diferencia esto de "resumir un vídeo" es la **capa de verificación**: separar lo que es verdad de lo que es hype. El 90% del contenido de IA en redes exagera; el valor está en tener un archivo curado y *cierto*.

**Configura tu salida:** define dónde guardas las notas (tu carpeta de conocimiento / vault de Obsidian / Notion / Markdown suelto). En este skill me refiero a ella como `{NOTAS}`. Ajústalo a tu sistema antes de usarlo.

## Tubería (probada y funcionando)

Trabaja en un temporal: `mkdir -p /tmp/cristalizar && cd /tmp/cristalizar`.

### 1. Descargar + metadatos
Limpia la URL (quita `?utm_...`, `igsh`, etc.). Luego:
```
uvx yt-dlp --no-warnings -o "c.%(ext)s" --write-info-json --write-description "<URL>"
```
Lee `c.description` (el pie/caption) y de `c.info.json` saca `uploader`, `like_count`, `upload_date`.

### 2. Sacar el texto hablado
- **YouTube (lo más rápido):** baja los subtítulos automáticos directamente — texto instantáneo, sin transcribir:
  ```
  uvx yt-dlp --no-warnings --skip-download --write-auto-subs --sub-langs "en.*" --sub-format vtt --write-info-json -o "c.%(ext)s" "<URL>"
  ```
  Limpia el `.vtt` (quita timestamps y líneas duplicadas) con un script Python corto. En YouTube grábate también la **descripción** (`--write-description`): suele traer timestamps y enlaces a repos/tools.
- **Reel de Instagram (vídeo):** yt-dlp baja el mp4 → transcribe (sin ffmpeg, `av` incluido):
  ```
  uvx --from whisper-ctranslate2 whisper-ctranslate2 --model base --language Spanish --output_format txt --output_dir . c.mp4
  ```
- **Carrusel de Instagram (imágenes, NO vídeo):** yt-dlp dará "No video formats found" y no se pueden bajar las imágenes (IG las protege). → pide las capturas de las slides y léelas con visión. Mismo formato de nota.
- **Vídeo largo/curso:** saca el transcript ENTERO (no solo los primeros caracteres) — trocéalo si hace falta.
- Idioma: ajusta `--sub-langs`/`--language` (en/es) según el contenido.

### 3. Destilar
Extrae el **insight accionable**, no el verbatim. ¿Qué herramienta/idea/tendencia presenta? ¿Nombres de repos, productos, cifras?
- **Gancho de engagement:** si el caption es "comenta X y te mando…", el post es solo el anzuelo — el valor real llega por DM/enlace. Dilo, y sugiere conseguir ese material para cristalizar lo bueno.
- Si presenta repos/herramientas, márcalos para evaluarlos aparte antes de fiarte.

### 4. VERIFICAR ⭐ (lo que nadie hace)
Contrasta las afirmaciones con la realidad usando **búsqueda web**. Para cada claim clave:
- ¿Existe de verdad? (el repo/producto/herramienta)
- ¿Las cifras cuadran? (estrellas, precios, "gratis", instalaciones)
- ¿Hay trampa? ("gratis" que en realidad es tier limitado; "modelos de OpenAI" que son abiertos; atribuciones falsas).

Marca cada cosa ✅ verdad / ⚠️ media verdad / ❌ falso, **con el dato que lo respalda**. Esta es la capa que convierte un resumen en conocimiento fiable.

### 5. Crear la nota
En `{NOTAS}/<título claro>.md`, con este formato:
```markdown
---
title: <título>
created: <hoy>
tags: [tipo/recurso, tema/<x>, estado/verificado|dudoso]
sources:
  - <plataforma> @<autor> <url limpia>
---
# <título>

> Cristalizado de un vídeo. <1 frase del qué>.

## Lo que dice
<destilado>

## ✅❌ Verificación (verdad vs hype)
**✅ VERDAD:** <con datos>
**❌ HYPE / MEDIA VERDAD:** <con datos>

## Veredicto y grano real
<✅ verificado / ⚠️ media verdad / ❌ humo> + qué SÍ vale la pena y qué NO repetir.
```
Usa `estado/verificado` si es sólido, `estado/dudoso` si tiene hype.

### 5b. (Opcional) Cosechar para contenido
Si lo cristalizado tiene jugo (dato contraintuitivo, herramienta que probaste de verdad, hype desmontado con números), crea también una idea de contenido en tu sistema, enlazada a la nota. Regla: solo cosechar lo VIVIDO o VERIFICADO — no refritos.

### 5c. (Opcional) Cosechar la ESTRUCTURA del vídeo 🎬
Aunque descartes el contenido, el **formato** de un vídeo que funciona en un nicho es reutilizable. Diseca y guarda aparte: gancho (primeros 3s + qué palanca usa), esqueleto (el andamiaje real: `hook → promesa → lista 1-5 → CTA`, no el contenido), palancas de retención (gate de DM, "guárdalo", números en el título) y qué copiar / qué NO.

### 6. Limpieza y cierre
Borra los temporales (`rm -rf /tmp/cristalizar/c.*`). Guarda/versiona la nota en tu sistema. Reporta con una tarjeta corta: qué es · veredicto (✅/⚠️/❌) · grano real · dónde quedó guardado.

## Notas
- Instagram público funciona sin login. Si un enlace pide login o falla, dilo (no fuerces).
- Es contenido que consumes para tu aprendizaje/negocio → uso personal, ok. No montar scrapers masivos.
- Carruseles (imágenes, no vídeo): no hay audio; pide las capturas y léelas con visión, luego mismo formato.
