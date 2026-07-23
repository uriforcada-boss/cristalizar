# Cristalizar contenido

Skill de Claude Code para convertir cualquier reel/vídeo (IA, marketing, tendencias) en una **nota de conocimiento verificada** — separando la verdad del hype, que es el 90% del contenido de IA en redes.

No solo resume el vídeo: **contrasta cada afirmación con búsqueda web** y la marca ✅ verdad / ⚠️ media verdad / ❌ falso, con el dato que lo respalda. El resultado es un archivo curado y *cierto*, no un montón de resúmenes de humo.

## Qué necesitas
- **Claude Code**.
- **`uv`** instalado (para `uvx`): https://docs.astral.sh/uv/
- El resto (`yt-dlp`, `whisper-ctranslate2`) se ejecuta al vuelo con `uvx`, no hace falta instalarlo a mano.

## Instalar
Copia la carpeta `cristalizar-contenido/` dentro de tu directorio de skills:
```
~/.claude/skills/cristalizar-contenido/
```

## Configurar
Abre `SKILL.md` y ajusta `{NOTAS}` a donde guardes tú el conocimiento (vault de Obsidian, Notion, una carpeta de Markdown…). Es el único cambio necesario.

## Usar
Pásale un enlace: *"cristaliza esto: <url>"*. Descarga, transcribe, destila, verifica y te deja la nota lista.

---
*Hecha por Oriol. Si le das caña y la mejoras, me cuentas.*
