# FFmpeg Reference — Máxima Calidad de Codificación

> Fuente: https://ffmpeg.org/documentation.html  
> Versión de referencia: FFmpeg 7.x  
> Propósito: Contexto para Claude Code. Prioridad: calidad perceptual sobre tamaño.

---

## Índice

- [NIVEL BÁSICO](#nivel-básico)
- [NIVEL MEDIO](#nivel-medio)
- [NIVEL AVANZADO](#nivel-avanzado)
- [NIVEL EXPERTO](#nivel-experto)
- [REFERENCIA RÁPIDA](#referencia-rápida)

---

## NIVEL BÁSICO

### 1. Conversión simple entre formatos con preservación de calidad

La conversión más directa re-encoda audio y video al codec por defecto del contenedor destino.

```bash
# MP4 → MKV sin pérdida de calidad adicional (usa los defaults del contenedor)
ffmpeg -i input.mp4 output.mkv

# Forzar codecs explícitos para control total
ffmpeg -i input.mp4 -c:v libx264 -crf 18 -preset slow -c:a aac -b:a 256k output.mkv

# MOV (ProRes) → MP4 (H.264) preservando calidad máxima
ffmpeg -i input.mov -c:v libx264 -crf 16 -preset veryslow -c:a libfdk_aac -vbr 5 output.mp4
```

**Flags anotados:**
| Flag | Significado |
|------|-------------|
| `-c:v libx264` | Codec de video: H.264 con encoder x264 |
| `-crf 18` | Calidad visualmente sin pérdida (18-23 rango normal) |
| `-preset slow` | Más tiempo = mejor compresión mismo CRF |
| `-c:a aac` | Codec audio: AAC nativo de FFmpeg |
| `-b:a 256k` | Bitrate audio 256 kbps |

**Advertencias:**
- Nunca omitir `-c:v` y `-c:a` explícitos en producción; los defaults varían por contenedor.
- La conversión siempre introduce degradación generacional; usar CRF bajo (≤18) para masters.

---

### 2. Remuxing sin re-encoding (`-c copy`)

Cambia el contenedor sin tocar los datos comprimidos. Instantáneo y sin pérdida de calidad.

```bash
# MKV → MP4 sin re-encoding
ffmpeg -i input.mkv -c copy output.mp4

# Extraer solo el audio sin re-encoding
ffmpeg -i input.mp4 -vn -c:a copy output.aac

# Extraer video sin audio
ffmpeg -i input.mp4 -an -c:v copy output.mp4

# Cambiar contenedor preservando todos los streams (video, audio, subtítulos)
ffmpeg -i input.mkv -c copy -map 0 output.mp4
```

**Advertencias:**
- `-c copy` falla si el codec del stream es incompatible con el contenedor destino (ej: HEVC en AVI).
- Seek con `-ss` + `-c copy` puede producir frames corruptos al inicio; ver sección 5 para solución.
- MP4 no soporta algunos codecs (Opus, VP9); usar MKV como contenedor universal.

---

### 3. Inspección con ffprobe

```bash
# Información completa en JSON (streams + format)
ffprobe -v quiet -print_format json -show_streams -show_format input.mp4

# Solo streams en JSON
ffprobe -v quiet -print_format json -show_streams input.mp4

# Mostrar solo campos específicos
ffprobe -v quiet -print_format json -show_streams \
  -show_entries stream=codec_name,codec_type,width,height,r_frame_rate,bit_rate \
  input.mp4

# Duración, bitrate total y formato
ffprobe -v quiet -print_format json -show_format \
  -show_entries format=duration,bit_rate,format_name \
  input.mp4

# Detectar HDR (color_transfer, color_primaries, color_space)
ffprobe -v quiet -print_format json -show_streams \
  -show_entries stream=color_transfer,color_primaries,color_space,pix_fmt \
  input.mp4

# Mostrar todos los frames (pesado; útil para análisis de keyframes)
ffprobe -v quiet -print_format json -show_frames \
  -show_entries frame=pkt_pts_time,key_frame,pict_type \
  -select_streams v:0 input.mp4 | head -100
```

**Campos clave en la salida:**
| Campo | Significado |
|-------|-------------|
| `codec_name` | Nombre del codec (h264, hevc, av1, aac, flac) |
| `pix_fmt` | Formato de pixel (yuv420p, yuv420p10le para 10-bit) |
| `color_transfer` | bt709, smpte2084 (PQ = HDR10), arib-std-b67 (HLG) |
| `color_primaries` | bt709, bt2020 (HDR) |
| `r_frame_rate` | Frame rate como fracción (30000/1001 = 29.97) |
| `bit_rate` | Bitrate en bits/s |

---

### 4. Parámetros fundamentales

```bash
# Codec de video y audio
-c:v libx264        # encoder de video
-c:a aac            # encoder de audio
-c:v copy           # pass-through sin re-encoding

# Bitrate
-b:v 4000k          # bitrate video 4 Mbps
-b:a 192k           # bitrate audio 192 kbps

# Resolución
-s 1920x1080        # resize (equivale a -vf scale=1920:1080)

# Frame rate
-r 24               # forzar 24 fps en output
-r 30000/1001       # 29.97 fps

# Audio
-ar 48000           # sample rate 48 kHz
-ac 2               # 2 canales (stereo)

# Calidad
-crf 23             # CRF (x264/x265/libaom)
-preset slow        # preset de velocidad/calidad

# Pixel format (siempre especificar para compatibilidad)
-pix_fmt yuv420p    # compatibilidad máxima (8-bit)
-pix_fmt yuv420p10le # 10-bit para HEVC/AV1

# Ejemplo completo con todos los fundamentales
ffmpeg -i input.mov \
  -c:v libx264 -crf 20 -preset slow -pix_fmt yuv420p \
  -c:a aac -b:a 192k -ar 48000 -ac 2 \
  -movflags +faststart \
  output.mp4
```

---

### 5. Corte preciso: seekado rápido vs frame-accurate

```bash
# ─── SEEKADO RÁPIDO (antes del input) ───────────────────────────────────────
# Salta al keyframe más cercano ANTES del timestamp. Muy rápido.
# El output empieza en el keyframe más cercano, no en el segundo exacto.
# Correcto para cortar segmentos largos donde el inicio exacto no importa.
ffmpeg -ss 00:01:30 -i input.mp4 -t 60 -c copy output.mp4

# ─── FRAME-ACCURATE (después del input) ──────────────────────────────────────
# Decodifica desde el inicio (o desde el keyframe anterior) hasta llegar al
# timestamp exacto. Más lento, pero inicio de frame perfecto.
# Requerido cuando necesitas el frame exacto o cuando haces burn-in de subs.
ffmpeg -i input.mp4 -ss 00:01:30 -t 60 -c:v libx264 -crf 18 -c:a copy output.mp4

# ─── HÍBRIDO (mejor práctica para archivos largos) ───────────────────────────
# -ss antes del input para seek rápido al keyframe cercano
# -ss después del input para refinamiento frame-accurate desde ahí
ffmpeg -ss 00:01:25 -i input.mp4 -ss 5 -t 60 -c:v libx264 -crf 18 -c:a copy output.mp4

# Cortar por timestamp de fin con -to
ffmpeg -i input.mp4 -ss 00:01:30 -to 00:03:00 -c:v libx264 -crf 18 -c:a copy output.mp4
```

**Diferencia crítica:**
| Método | Velocidad | Precisión | Uso |
|--------|-----------|-----------|-----|
| `-ss` antes del `-i` | Muy rápido | ±GOP size | Segmentos largos, `-c copy` |
| `-ss` después del `-i` | Lento | Frame perfecto | Edición precisa, con re-encode |
| Híbrido | Rápido | Frame perfecto | Archivos grandes con re-encode |

---

## NIVEL MEDIO

### 6. H.264 (libx264) — Configuración óptima por uso

```bash
# ─── ARCHIVO / MASTER LOCAL ──────────────────────────────────────────────────
ffmpeg -i input.mov \
  -c:v libx264 \
  -crf 16 \                    # Visualmente lossless para masters
  -preset veryslow \           # Máxima compresión para el CRF dado
  -tune film \                 # Optimiza para contenido de película (psnr/ssim)
  -profile:v high \            # Perfil High para máxima eficiencia
  -level:v 4.1 \               # Compatible con BluRay / players modernos
  -pix_fmt yuv420p \           # 8-bit, compatibilidad universal
  -movflags +faststart \       # Mover moov atom al inicio para web
  -c:a libfdk_aac -vbr 5 \     # AAC VBR máxima calidad
  output_master.mp4

# ─── STREAMING / DELIVERY ────────────────────────────────────────────────────
ffmpeg -i input.mov \
  -c:v libx264 \
  -crf 23 \                    # Balance calidad/tamaño para streaming
  -preset slow \               # Buen balance tiempo/calidad
  -tune film \
  -profile:v high \
  -level:v 4.0 \               # Compatible con la mayoría de dispositivos
  -pix_fmt yuv420p \
  -movflags +faststart \       # CRÍTICO para streaming web (progressive download)
  -c:a aac -b:a 192k \
  output_web.mp4

# ─── ANIMACIÓN ───────────────────────────────────────────────────────────────
ffmpeg -i input.mov \
  -c:v libx264 \
  -crf 18 \
  -preset slow \
  -tune animation \            # Mejor compresión de áreas planas y bordes duros
  -pix_fmt yuv420p \
  output_animation.mp4

# ─── CONTENIDO CON GRAIN ─────────────────────────────────────────────────────
ffmpeg -i input.mov \
  -c:v libx264 \
  -crf 20 \
  -preset slow \
  -tune grain \                # Preserva grain, evita over-smoothing
  output_grain.mp4
```

**Presets x264 — Impacto real:**
| Preset | Velocidad relativa | Tamaño (mismo CRF) | Cuándo usar |
|--------|--------------------|--------------------|-------------|
| ultrafast | 30x | +70% | Tests rápidos únicamente |
| superfast | 15x | +55% | |
| veryfast | 8x | +40% | Streaming live |
| faster | 5x | +25% | |
| fast | 3x | +15% | Delivery rápido |
| medium | 1x (referencia) | referencia | Default razonable |
| slow | 0.5x | -10% | Producción |
| slower | 0.25x | -15% | Alta calidad |
| veryslow | 0.1x | -20% | Masters / archivo |

**Tune options:**
| Tune | Óptimo para |
|------|-------------|
| `film` | Contenido live action, mejora SSIM |
| `animation` | Anime, cartoons, flat colors |
| `grain` | Película con grain real |
| `stillimage` | Slideshows, fotos |
| `fastdecode` | Playback en hardware limitado |
| `zerolatency` | Streaming de baja latencia |

**`-movflags +faststart`:** Mueve el atom `moov` al inicio del archivo MP4. Sin esto, el browser debe descargar todo el archivo antes de empezar a reproducir. **Siempre usar en archivos para web.**

---

### 7. H.265/HEVC (libx265) — CRF, presets y params avanzados

```bash
# ─── ARCHIVO 10-BIT HDR PASSTHROUGH ──────────────────────────────────────────
ffmpeg -i input_hdr.mov \
  -c:v libx265 \
  -crf 20 \                    # ~CRF 18 en x264 equivalente perceptual
  -preset slow \
  -pix_fmt yuv420p10le \       # 10-bit OBLIGATORIO para HDR passthrough
  -color_primaries bt2020 \
  -color_trc smpte2084 \       # PQ transfer = HDR10
  -colorspace bt2020nc \
  -x265-params "hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:colormatrix=bt2020nc:master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,1):max-cll=1000,400" \
  -c:a copy \
  output_hdr.mp4

# ─── SDR ALTA CALIDAD ─────────────────────────────────────────────────────────
ffmpeg -i input.mov \
  -c:v libx265 \
  -crf 20 \
  -preset slow \
  -pix_fmt yuv420p \
  -tag:v hvc1 \                # Tag para compatibilidad con Apple/iOS
  -c:a libfdk_aac -vbr 5 \
  output.mp4

# ─── PARAMS AVANZADOS ────────────────────────────────────────────────────────
ffmpeg -i input.mov \
  -c:v libx265 \
  -crf 22 \
  -preset slow \
  -x265-params "\
    psy-rd=2.0:\         # Distorsión psicovisual (default 2.0; rango 0-5)
    psy-rdoq=1.0:\       # Psy-RDO cuantización (default 0; 1.0 aumenta detail)
    aq-mode=3:\          # Adaptive quantization: 0=off,1=variance,2=auto,3=auto+edge
    aq-strength=1.0:\    # Fuerza de AQ (default 1.0; 0.5-1.5 rango útil)
    deblock=-1,-1:\      # Deblocking: strength,threshold (-3 a 3 cada uno)
    rc-lookahead=60:\    # Frames de look-ahead para decisiones RC
    bframes=8:\          # B-frames máximos
    b-adapt=2:\          # Adaptación de B-frames (2=máxima)
    ref=6\               # Frames de referencia
  " \
  output_advanced.mp4
```

**CRF equivalencias x264 vs x265:**
| Calidad objetivo | x264 CRF | x265 CRF | Notas |
|-----------------|----------|----------|-------|
| Visualmente lossless | 16-18 | 20-22 | x265 produce ~50% menos bits |
| Alta calidad | 19-23 | 23-27 | |
| Streaming | 23-28 | 27-32 | |
| Web comprimido | 28-32 | 32-36 | |

---

### 8. AAC de alta calidad: libfdk_aac vs native aac

```bash
# ─── libfdk_aac (mejor calidad, requiere compilación con --enable-libfdk-aac) ──
# VBR 1-5 (1=mínima, 5=máxima)
ffmpeg -i input.wav -c:a libfdk_aac -vbr 5 output.m4a     # ~256kbps stereo
ffmpeg -i input.wav -c:a libfdk_aac -vbr 4 output.m4a     # ~192kbps
ffmpeg -i input.wav -c:a libfdk_aac -vbr 3 output.m4a     # ~128kbps
# HE-AAC v1 (High Efficiency): ~64kbps con calidad aceptable
ffmpeg -i input.wav -c:a libfdk_aac -profile:a aac_he -b:a 64k output.m4a
# HE-AAC v2 (con SBR + PS): ~32kbps estéreo
ffmpeg -i input.wav -c:a libfdk_aac -profile:a aac_he_v2 -b:a 32k output.m4a

# ─── AAC nativo de FFmpeg (fallback si no hay libfdk_aac) ────────────────────
ffmpeg -i input.wav -c:a aac -b:a 256k output.m4a
# q:a controla calidad VBR (0.1-2.0)
ffmpeg -i input.wav -c:a aac -q:a 1.5 output.m4a          # ~192-256kbps

# ─── VERIFICAR si libfdk_aac está disponible ─────────────────────────────────
ffmpeg -codecs 2>/dev/null | grep fdk
```

**Cuándo usar cada uno:**
| Codec | Bitrate mínimo aceptable | Latencia | Caso de uso |
|-------|--------------------------|----------|-------------|
| libfdk_aac VBR 5 | ~256kbps | Normal | Delivery, masters |
| libfdk_aac VBR 3 | ~128kbps | Normal | Streaming |
| aac_he | 64kbps | Normal | Baja banda |
| aac_he_v2 | 24-32kbps | Normal | Muy baja banda |
| AAC nativo | ~192kbps | Normal | Cuando no hay libfdk |

---

### 9. Audio lossless: FLAC, ALAC, PCM

```bash
# ─── FLAC (lossless comprimido, open source) ─────────────────────────────────
ffmpeg -i input.wav -c:a flac -compression_level 12 output.flac
# compression_level: 0=fastest/bigger, 12=slowest/smallest (default 5)
# Nivel 8 es buen balance; 12 puede ser 10-20% más pequeño que 5 con 10x más tiempo

# ─── ALAC (lossless de Apple, nativo en iTunes/macOS) ────────────────────────
ffmpeg -i input.wav -c:a alac output.m4a
# No hay parámetros de compresión configurables; Apple define el nivel

# ─── PCM (sin compresión, máxima fidelidad, máximo tamaño) ───────────────────
ffmpeg -i input.flac -c:a pcm_s24le output.wav   # 24-bit little-endian
ffmpeg -i input.flac -c:a pcm_s32le output.wav   # 32-bit (para DAW workflows)
ffmpeg -i input.flac -c:a pcm_f32le output.wav   # 32-bit float
ffmpeg -i input.flac -c:a pcm_s16le output.wav   # 16-bit CD standard

# ─── CUÁNDO USAR CADA UNO ────────────────────────────────────────────────────
# FLAC: archivo a largo plazo, distribución lossless, Linux/Windows
# ALAC: ecosistema Apple (iPhone, iPad, iTunes, Logic Pro)
# PCM s24le: interfaz con DAWs (Pro Tools, Logic, Ableton), masters de producción
# PCM s32le/f32le: procesamiento intermedio en pipelines de audio
```

---

### 10. Filtros de video esenciales

```bash
# ─── SCALE con algoritmo de alta calidad ────────────────────────────────────
# Lanczos: mejor calidad, algo más lento
ffmpeg -i input.mp4 -vf "scale=1920:1080:flags=lanczos" output.mp4

# Preservar aspect ratio (auto-calcular una dimensión)
ffmpeg -i input.mp4 -vf "scale=1920:-2:flags=lanczos" output.mp4  # -2 = múltiplo de 2

# Downscale solo si es más grande (no upscale)
ffmpeg -i input.mp4 -vf "scale='min(1920,iw)':'min(1080,ih)':flags=lanczos:force_original_aspect_ratio=decrease" output.mp4

# ─── CROP ────────────────────────────────────────────────────────────────────
ffmpeg -i input.mp4 -vf "crop=1280:720:320:180" output.mp4  # w:h:x:y

# ─── PAD (añadir barras negras para letterbox/pillarbox) ──────────────────────
ffmpeg -i input.mp4 -vf "pad=1920:1080:(1920-iw)/2:(1080-ih)/2:black" output.mp4

# ─── SETSAR / SETDAR ─────────────────────────────────────────────────────────
ffmpeg -i input.mp4 -vf "setdar=16/9" output.mp4     # Forza display ratio
ffmpeg -i input.mp4 -vf "setsar=1:1" output.mp4      # Square pixels

# ─── FPS ─────────────────────────────────────────────────────────────────────
ffmpeg -i input.mp4 -vf "fps=24" output.mp4          # Convierte a 24fps (drop/dup frames)
ffmpeg -i input.mp4 -vf "fps=30000/1001" output.mp4  # 29.97fps NTSC

# ─── FORMAT (conversión de pixel format) ────────────────────────────────────
ffmpeg -i input.mp4 -vf "format=yuv420p" output.mp4   # Para compatibilidad H.264

# ─── CADENA COMPLETA EJEMPLO ─────────────────────────────────────────────────
ffmpeg -i input.mov \
  -vf "scale=1920:1080:flags=lanczos,format=yuv420p,fps=24" \
  -c:v libx264 -crf 20 -preset slow \
  output.mp4
```

---

### 11. Filtros de audio esenciales

```bash
# ─── LOUDNORM TWO-PASS (EBU R128, broadcast standard) ───────────────────────
# Paso 1: Medir
ffmpeg -i input.wav \
  -af "loudnorm=I=-23:TP=-1.5:LRA=7:print_format=json" \
  -f null /dev/null 2>&1 | tail -20

# Extraer del output JSON:
# "input_i": "-18.3" → measured_I
# "input_tp": "-1.2" → measured_TP
# "input_lra": "4.5" → measured_LRA
# "input_thresh": "-28.5" → measured_thresh

# Paso 2: Aplicar con los valores medidos
ffmpeg -i input.wav \
  -af "loudnorm=I=-23:TP=-1.5:LRA=7:\
       measured_I=-18.3:\
       measured_TP=-1.2:\
       measured_LRA=4.5:\
       measured_thresh=-28.5:\
       linear=true:print_format=summary" \
  output_normalized.wav

# ─── LOUDNORM ONE-PASS (menos preciso pero más rápido) ───────────────────────
ffmpeg -i input.wav -af "loudnorm=I=-23:TP=-1.5:LRA=7" output.wav

# ─── DYNAUDNORM (auto-normalización dinámica, single-pass) ───────────────────
# f: frame length ms, r: max gain factor, n: disable DC bias
ffmpeg -i input.wav -af "dynaudnorm=f=250:r=0.9:n=1" output.wav

# ─── ARESAMPLE (cambiar sample rate) ─────────────────────────────────────────
ffmpeg -i input.wav -af "aresample=48000" output.wav
# O con -ar directamente:
ffmpeg -i input.wav -ar 48000 output.wav

# ─── PAN (remix de canales) ──────────────────────────────────────────────────
# Stereo a mono (downmix -3dB)
ffmpeg -i input.wav -af "pan=mono|c0=0.5*c0+0.5*c1" output.wav
# Mono a stereo
ffmpeg -i input_mono.wav -af "pan=stereo|c0=c0|c1=c0" output.wav
# Extraer canal izquierdo
ffmpeg -i input.wav -af "pan=mono|c0=c0" output_left.wav
```

---

## NIVEL AVANZADO

### 12. AV1 — libaom-av1 y libsvtav1

```bash
# ─── libaom-av1 (referencia, lento pero máxima calidad) ─────────────────────
ffmpeg -i input.mp4 \
  -c:v libaom-av1 \
  -crf 30 \              # AV1 CRF: 0-63, ~CRF 20 x264 ≈ CRF 30-33 AV1
  -b:v 0 \               # CRÍTICO: bitrate 0 activa modo CRF puro
  -cpu-used 4 \          # 0=lentísimo/mejor, 8=rápido/peor (para archive: 2-4)
  -tile-columns 2 \      # 2^n columnas de tiles para threading (1080p→2, 4K→3)
  -tile-rows 1 \         # 2^n filas de tiles
  -row-mt 1 \            # Row-based multi-threading (ACTIVAR SIEMPRE)
  -threads 8 \           # Usar todos los cores disponibles
  -pix_fmt yuv420p10le \ # AV1 nativo es 10-bit; mejor calidad visual
  -c:a libopus -b:a 192k \
  output.webm

# ─── libsvtav1 (10-50x más rápido que libaom, calidad comparable) ────────────
ffmpeg -i input.mp4 \
  -c:v libsvtav1 \
  -crf 30 \              # Mismo rango que libaom
  -preset 4 \            # 0=lento/mejor, 13=rápido (6-8 para producción)
  -svtav1-params "tune=0:film-grain=8" \   # tune=0=VQ(default), film-grain=nivel
  -pix_fmt yuv420p10le \
  -c:a libopus -b:a 192k \
  output.mp4

# ─── AV1 para web (buen balance velocidad/calidad) ───────────────────────────
ffmpeg -i input.mp4 \
  -c:v libaom-av1 -crf 33 -b:v 0 -cpu-used 6 \
  -tile-columns 2 -row-mt 1 \
  -c:a libopus -b:a 128k \
  output_web.webm
```

**CRF AV1 equivalencias aproximadas:**
| Calidad | libaom/libsvtav1 CRF | x264 CRF | x265 CRF |
|---------|---------------------|----------|----------|
| Visualmente lossless | 20-25 | 16-18 | 20-22 |
| Alta calidad | 28-33 | 19-23 | 23-27 |
| Streaming | 33-40 | 23-28 | 27-32 |

---

### 13. VP9 — Two-pass para calidad constante

```bash
# ─── VP9 TWO-PASS (calidad constante, método recomendado) ────────────────────
# Paso 1 (análisis)
ffmpeg -i input.mp4 \
  -c:v libvpx-vp9 \
  -b:v 0 -crf 33 \       # b:v 0 + crf = modo CQ (Constrained Quality)
  -pass 1 \
  -an \                  # Sin audio en pass 1
  -tile-columns 2 \
  -row-mt 1 \
  -threads 8 \
  -f webm /dev/null

# Paso 2 (encoding)
ffmpeg -i input.mp4 \
  -c:v libvpx-vp9 \
  -b:v 0 -crf 33 \
  -pass 2 \
  -tile-columns 2 \
  -row-mt 1 \
  -threads 8 \
  -pix_fmt yuv420p10le \
  -c:a libopus -b:a 192k \
  output.webm

# ─── VP9 BITRATE CONSTANTE (CBR para streaming) ──────────────────────────────
ffmpeg -i input.mp4 \
  -c:v libvpx-vp9 \
  -b:v 2000k -maxrate 2500k -minrate 1500k \
  -tile-columns 2 -row-mt 1 \
  output.webm
```

---

### 14. Two-pass encoding: flujo completo

```bash
# Cuándo usar two-pass sobre CRF:
# ✓ Bitrate objetivo preciso (streaming a bitrate fijo)
# ✓ File size objetivo conocido
# ✗ Archivo local donde el tamaño no importa (usa CRF)
# ✗ Cuando tienes tiempo ilimitado y calidad es lo único

# ─── H.264 TWO-PASS ──────────────────────────────────────────────────────────
# Pass 1
ffmpeg -i input.mp4 \
  -c:v libx264 -b:v 4000k \
  -pass 1 -passlogfile /tmp/ffmpeg2pass \
  -an -f mp4 /dev/null

# Pass 2
ffmpeg -i input.mp4 \
  -c:v libx264 -b:v 4000k \
  -pass 2 -passlogfile /tmp/ffmpeg2pass \
  -c:a aac -b:a 192k \
  output.mp4

# ─── H.265 TWO-PASS ──────────────────────────────────────────────────────────
# Pass 1
ffmpeg -i input.mp4 \
  -c:v libx265 -b:v 3000k \
  -x265-params "pass=1" \
  -passlogfile /tmp/x265pass \
  -an -f mp4 /dev/null

# Pass 2
ffmpeg -i input.mp4 \
  -c:v libx265 -b:v 3000k \
  -x265-params "pass=2" \
  -passlogfile /tmp/x265pass \
  -c:a aac -b:a 192k \
  output.mp4
```

---

### 15. Hardware acceleration en macOS — VideoToolbox

```bash
# ─── DECODIFICACIÓN ACELERADA (siempre seguro usarla) ────────────────────────
ffmpeg -hwaccel videotoolbox -i input.mp4 -c:v libx264 -crf 20 output.mp4

# ─── ENCODING H.264 CON VIDEOTOOLBOX ─────────────────────────────────────────
ffmpeg -i input.mp4 \
  -c:v h264_videotoolbox \
  -b:v 8000k \              # VT solo soporta bitrate-based, NO CRF
  -allow_sw 1 \             # Fallback a software si el HW falla
  -realtime 0 \             # 0=mejor calidad, 1=tiempo real
  output.mp4

# ─── ENCODING HEVC CON VIDEOTOOLBOX ──────────────────────────────────────────
ffmpeg -i input.mp4 \
  -c:v hevc_videotoolbox \
  -b:v 6000k \
  -tag:v hvc1 \             # Tag Apple para compatibilidad iOS/macOS
  -allow_sw 1 \
  output.mp4

# ─── LIMITACIONES CRÍTICAS DE VIDEOTOOLBOX ────────────────────────────────────
# ✗ No soporta CRF — solo bitrate target (calidad inconsistente)
# ✗ Calidad objetiva ~20-30% peor que libx264/libx265 al mismo bitrate
# ✗ No soporta todos los presets/params de software
# ✓ 5-10x más rápido que software
# ✓ Ideal para previews rápidos, transcripción en tiempo real
# → Para calidad de producción: usar siempre libx264/libx265/libaom

# ─── CUÁNDO USAR VT ──────────────────────────────────────────────────────────
# Previews y proxies rápidos, encode en vivo, batch de bajo riesgo
```

---

### 16. HDR: passthrough, tone-mapping HDR→SDR

```bash
# ─── PASSTHROUGH HDR10 SIN MODIFICAR ────────────────────────────────────────
ffmpeg -i input_hdr10.mov \
  -c:v libx265 -crf 22 -preset slow \
  -pix_fmt yuv420p10le \
  -color_primaries bt2020 \
  -color_trc smpte2084 \     # PQ = HDR10
  -colorspace bt2020nc \
  -x265-params "hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:colormatrix=bt2020nc" \
  -c:a copy \
  output_hdr10.mp4

# ─── TONE-MAPPING HDR10 → SDR (BT.709) ──────────────────────────────────────
# Pipeline: zscale (conversión de color space) + tonemap (compresión de rango)
ffmpeg -i input_hdr10.mov \
  -vf "zscale=t=linear:npl=100,\
       format=gbrpf32le,\
       zscale=p=bt709,\
       tonemap=hable:desat=0,\
       zscale=t=bt709:m=bt709:r=tv,\
       format=yuv420p" \
  -c:v libx264 -crf 20 -preset slow \
  -c:a copy \
  output_sdr.mp4

# Pipeline alternativo con mobius (más suave en highlights)
ffmpeg -i input_hdr10.mov \
  -vf "zscale=t=linear:npl=203,format=gbrpf32le,\
       zscale=p=bt709,\
       tonemap=mobius:desat=0.5,\
       zscale=t=bt709:m=bt709:r=tv,\
       format=yuv420p" \
  -c:v libx264 -crf 20 -preset slow output_sdr.mp4

# ─── DOLBY VISION passthrough ────────────────────────────────────────────────
# Solo posible en ciertos contenedores/codecs; usar -c copy para preservar
ffmpeg -i input_dolby_vision.mp4 -c copy -map 0 output_dv.mp4
```

**Tone-mapping algorithms:**
| Algoritmo | Características |
|-----------|----------------|
| `linear` | Sin curva, clipping en highlights |
| `gamma` | Gamma simple |
| `reinhard` | Suave, pierde algo de contraste |
| `hable` | FilmicWorlds curve; buen default |
| `mobius` | Preserva color saturado, suave |
| `aces` | Estándar de cine, saturación aumentada |

---

### 17. filter_complex avanzado

```bash
# ─── MÚLTIPLES INPUTS CON OVERLAY ────────────────────────────────────────────
# Logo en esquina inferior derecha con transparencia
ffmpeg -i video.mp4 -i logo.png \
  -filter_complex "[1:v]scale=200:-2[logo];[0:v][logo]overlay=W-w-20:H-h-20:format=auto" \
  -c:v libx264 -crf 20 -c:a copy \
  output.mp4

# ─── CONCAT A/V (concatenar video+audio de múltiples archivos) ─────────────
ffmpeg -i clip1.mp4 -i clip2.mp4 -i clip3.mp4 \
  -filter_complex "[0:v][0:a][1:v][1:a][2:v][2:a]concat=n=3:v=1:a=1[outv][outa]" \
  -map "[outv]" -map "[outa]" \
  -c:v libx264 -crf 20 -c:a aac -b:a 192k \
  output.mp4

# ─── SPLIT (duplicar stream para procesamiento paralelo) ─────────────────────
ffmpeg -i input.mp4 \
  -filter_complex "[0:v]split[v1][v2];\
                   [v1]scale=1920:1080[hd];\
                   [v2]scale=1280:720[sd]" \
  -map "[hd]" -c:v libx264 -crf 20 output_hd.mp4 \
  -map "[sd]" -c:v libx264 -crf 23 output_sd.mp4

# ─── AMIX (mezclar streams de audio) ─────────────────────────────────────────
ffmpeg -i video.mp4 -i music.mp3 \
  -filter_complex "[0:a][1:a]amix=inputs=2:duration=first:weights=1 0.3[aout]" \
  -map "0:v" -map "[aout]" \
  -c:v copy -c:a aac -b:a 192k \
  output.mp4

# ─── TIMELINE EDITING con enable= ─────────────────────────────────────────────
# Aplicar filtro solo entre t=10 y t=30
ffmpeg -i input.mp4 \
  -vf "hqdn3d=4:3:6:6:enable='between(t,10,30)'" \
  -c:v libx264 -crf 20 output.mp4

# ─── OVERLAY CON FADE IN/OUT usando enable= ──────────────────────────────────
ffmpeg -i video.mp4 -i overlay.png \
  -filter_complex \
    "[1:v]fade=t=in:st=5:d=1,fade=t=out:st=15:d=1[logo];\
     [0:v][logo]overlay=10:10:enable='between(t,5,16)'" \
  -c:v libx264 -crf 20 -c:a copy output.mp4
```

---

### 18. Grain preservation

```bash
# ─── PRESERVAR GRAIN CON x264/x265 ───────────────────────────────────────────
# tune=grain le dice al encoder que preserve ruido/grain en lugar de smooth
ffmpeg -i input_filmic.mov \
  -c:v libx264 -crf 20 -preset slow -tune grain \
  output.mp4

# Con x265 y deblock ajustado (deblock negativo preserva más detalle)
ffmpeg -i input_filmic.mov \
  -c:v libx265 -crf 22 -preset slow \
  -x265-params "deblock=-2,-2:psy-rd=2.5:psy-rdoq=2.0" \
  output.mp4

# ─── AV1 FILM GRAIN SYNTHESIS (libsvtav1) ────────────────────────────────────
# En lugar de comprimir el grain, AV1 lo modela y re-sintetiza en el decoder
# Resultado: mucho menor bitrate para el mismo grain perceptual
ffmpeg -i input_filmic.mov \
  -c:v libsvtav1 -crf 28 -preset 6 \
  -svtav1-params "film-grain=8:film-grain-denoise=1" \
  # film-grain: 0-50, nivel del grain a sintetizar (8-15 para 35mm)
  # film-grain-denoise=1: denoise el input antes de re-sintetizar
  output.mp4

# ─── MEDIR CALIDAD (PSNR y SSIM) ─────────────────────────────────────────────
# PSNR (Peak Signal-to-Noise Ratio)
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -filter_complex "psnr=stats_file=/tmp/psnr_stats.txt" \
  -f null /dev/null

# SSIM (Structural Similarity Index)
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -filter_complex "ssim=stats_file=/tmp/ssim_stats.txt" \
  -f null /dev/null
```

---

### 19. Subtítulos

```bash
# ─── BURN-IN ASS/SSA (subtítulos quemados) ──────────────────────────────────
ffmpeg -i input.mp4 -i subtitles.ass \
  -filter_complex "[0:v][1:s]overlay" \
  -c:v libx264 -crf 20 output.mp4
# Alternativa más simple:
ffmpeg -i input.mp4 \
  -vf "ass=subtitles.ass" \
  -c:v libx264 -crf 20 output.mp4

# ─── BURN-IN SRT ──────────────────────────────────────────────────────────────
ffmpeg -i input.mp4 \
  -vf "subtitles=subtitles.srt" \
  -c:v libx264 -crf 20 output.mp4

# ─── SRT CON force_style (personalizar apariencia) ───────────────────────────
ffmpeg -i input.mp4 \
  -vf "subtitles=subs.srt:force_style='Fontname=Arial,Fontsize=24,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BorderStyle=1,Outline=2,Bold=1'" \
  -c:v libx264 -crf 20 output.mp4

# ─── PASSTHROUGH (sin burn-in, como stream separado) ─────────────────────────
ffmpeg -i video.mp4 -i subtitles.srt \
  -c copy -c:s mov_text \    # mov_text para MP4; srt para MKV
  -metadata:s:s:0 language=spa \
  output.mp4

# ─── EXTRAER SUBTÍTULOS ───────────────────────────────────────────────────────
ffmpeg -i input.mkv -map 0:s:0 -c:s srt output.srt
ffmpeg -i input.mkv -map 0:s:0 -c:s ass output.ass

# ─── CONVERTIR ENTRE FORMATOS ────────────────────────────────────────────────
ffmpeg -i input.srt output.ass
ffmpeg -i input.vtt output.srt
```

---

## NIVEL EXPERTO

### 20. Tuning perceptual: psy-rd, psy-rdoq, aq-strength, mbtree, rc-lookahead

```bash
ffmpeg -i input.mov \
  -c:v libx265 -crf 22 -preset slow \
  -x265-params "\
    psy-rd=2.0:\
    psy-rdoq=1.0:\
    aq-mode=3:\
    aq-strength=1.0:\
    mbtree=1:\
    rc-lookahead=60:\
    bframes=8:\
    deblock=-1,-1\
  " output.mp4
```

| Parámetro | Qué hace | Rango óptimo | Efecto de subir |
|-----------|----------|--------------|-----------------|
| `psy-rd` | Penaliza distorsión psicovisual (energía de AC) | 0.5–3.0 | +bitrate, +detalle en texturas |
| `psy-rdoq` | Psy durante cuantización RDO | 0–5.0 | +nitidez, riesgo de ringing |
| `aq-mode=3` | AQ adaptativo con detección de bordes | 0,1,2,3 | 3 = mejor distribución de bits |
| `aq-strength` | Fuerza de redistribución AQ | 0.5–1.5 | +valor = más bits en zonas oscuras |
| `mbtree` | Propaga información de motion para mejorar bitrate allocation | 0/1 | Activo: -5% bitrate mismo SSIM |
| `rc-lookahead` | Frames analizados antes de encodear | 30–250 | +tiempo, mejores decisiones de bitrate |
| `deblock` | Strength y threshold del deblocking filter | -3,-3 a 3,3 | Negativo = más nitidez, riesgo de blocking |

**Para x264 los mismos params existen via `-x264-params`:**
```bash
ffmpeg -i input.mov \
  -c:v libx264 -crf 18 -preset slow \
  -x264-params "psy-rd=1.0:psy-rdoq=0:aq-mode=3:aq-strength=1.0:mbtree=1:rc-lookahead=60" \
  output.mp4
```

---

### 21. VBR vs CBR vs CRF vs CQP

| Modo | Flag | Cuándo usar | Implicancias |
|------|------|-------------|--------------|
| **CRF** | `-crf N` | Archivo local, calidad constante perceptual | Tamaño variable, imposible predecir size |
| **VBR** | `-b:v N -maxrate M` | Streaming con cap de bitrate | Calidad varía, tamaño controlable |
| **CBR** | `-b:v N -maxrate N -minrate N -bufsize 2N` | Broadcasting, live stream | Bitrate fijo, quality dips posibles |
| **CQP** | `-qp N` | Testing, cuando no quieres RC | No psicovisual, solo quantizer fijo |
| **2-pass** | `-pass 1/2 -b:v N` | File size objetivo exacto | Mejor distribución que 1-pass VBR |

```bash
# CRF — para archivo, mejor opción
ffmpeg -i in.mp4 -c:v libx264 -crf 20 out.mp4

# VBR con cap (streaming con límite)
ffmpeg -i in.mp4 -c:v libx264 -b:v 4000k -maxrate 6000k -bufsize 8000k out.mp4

# CBR estricto (broadcast)
ffmpeg -i in.mp4 -c:v libx264 -b:v 5000k -maxrate 5000k -minrate 5000k -bufsize 10000k out.mp4

# CQP (testing únicamente)
ffmpeg -i in.mp4 -c:v libx264 -qp 22 out.mp4
```

---

### 22. Calidad objetiva vs subjetiva: VMAF, SSIM, PSNR

```bash
# ─── PSNR ─────────────────────────────────────────────────────────────────────
# PSNR >40 dB = muy buena calidad; <35 = visible degradación
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -lavfi "psnr=stats_file=/tmp/psnr.log" \
  -f null /dev/null

# ─── SSIM ─────────────────────────────────────────────────────────────────────
# SSIM 0.98+ = excelente; 0.95 = aceptable; <0.90 = visible
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -lavfi "ssim=stats_file=/tmp/ssim.log" \
  -f null /dev/null

# ─── VMAF (mejor correlación con percepción humana) ──────────────────────────
# Requiere FFmpeg compilado con --enable-libvmaf
# Score 93+ = transparente; 80-93 = buena calidad; <70 = notable

# VMAF básico
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -lavfi "[0:v][1:v]libvmaf=log_path=/tmp/vmaf.json:log_fmt=json:n_threads=8" \
  -f null /dev/null

# VMAF con modelo 4K (más preciso para alta resolución)
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -lavfi "[0:v][1:v]libvmaf=model=version=vmaf_4k_v0.6.1:log_path=/tmp/vmaf.json:log_fmt=json" \
  -f null /dev/null

# VMAF + SSIM + PSNR en un solo pass
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -lavfi "[0:v][1:v]libvmaf=log_path=/tmp/vmaf.json:log_fmt=json:ssim=1:psnr=1" \
  -f null /dev/null

# Leer score del JSON
python3 -c "import json; d=json.load(open('/tmp/vmaf.json')); print('VMAF:', d['pooled_metrics']['vmaf']['mean'])"
```

---

### 23. VMAF-guided encoding

```bash
#!/bin/bash
# Script: binary search de CRF para score VMAF objetivo

REFERENCE="input.mp4"
TARGET_VMAF=93
CRF_LOW=16
CRF_HIGH=35
TOLERANCE=0.5

while (( CRF_HIGH - CRF_LOW > 1 )); do
  CRF_MID=$(( (CRF_LOW + CRF_HIGH) / 2 ))
  
  ffmpeg -i "$REFERENCE" -c:v libx264 -crf "$CRF_MID" -preset slow \
    -pix_fmt yuv420p /tmp/test_vmaf.mp4 -y 2>/dev/null
  
  ffmpeg -i /tmp/test_vmaf.mp4 -i "$REFERENCE" \
    -lavfi "[0:v][1:v]libvmaf=log_path=/tmp/vmaf_result.json:log_fmt=json:n_threads=8" \
    -f null /dev/null 2>/dev/null
  
  SCORE=$(python3 -c "import json; d=json.load(open('/tmp/vmaf_result.json')); print(d['pooled_metrics']['vmaf']['mean'])")
  echo "CRF $CRF_MID → VMAF $SCORE"
  
  if (( $(echo "$SCORE < $TARGET_VMAF - $TOLERANCE" | bc -l) )); then
    CRF_HIGH=$CRF_MID
  else
    CRF_LOW=$CRF_MID
  fi
done

echo "CRF óptimo para VMAF $TARGET_VMAF: $CRF_LOW"
```

---

### 24. Encoding de alto rango dinámico para masters

```bash
# ─── 10-BIT H.265 (master de distribución) ───────────────────────────────────
ffmpeg -i input.mov \
  -c:v libx265 -crf 18 -preset veryslow \
  -pix_fmt yuv420p10le \
  -c:a flac \
  output_master_10bit.mkv

# ─── ProRes 4444 (master de post-producción, alpha channel) ──────────────────
ffmpeg -i input.mov \
  -c:v prores_ks \
  -profile:v 4 \          # 0=proxy, 1=lt, 2=standard, 3=hq, 4=4444, 5=4444xq
  -pix_fmt yuva444p10le \ # RGBA 10-bit con alpha
  -c:a pcm_s24le \
  output_prores4444.mov

# ─── ProRes HQ (master sin alpha) ────────────────────────────────────────────
ffmpeg -i input.mov \
  -c:v prores_ks -profile:v 3 \
  -pix_fmt yuv422p10le \  # 10-bit 4:2:2
  -vendor apl0 \          # Compatibilidad Apple
  -c:a pcm_s24le \
  output_prores_hq.mov

# ─── DNxHR HQX (Avid, 12-bit) ────────────────────────────────────────────────
ffmpeg -i input.mov \
  -c:v dnxhd \
  -profile:v dnxhr_hqx \ # Variants: lb, sq, hq, hqx, 444
  -pix_fmt yuv422p12le \ # 12-bit para HQX
  -c:a pcm_s24le \
  output_dnxhr_hqx.mxf

# ─── 12-bit para máxima fidelidad en pipeline ────────────────────────────────
ffmpeg -i input.mov \
  -c:v libx265 -crf 12 -preset medium \
  -pix_fmt yuv420p12le \  # 12-bit si el codec lo soporta
  output_12bit.mkv
```

**Comparativa de formatos master:**
| Formato | Bits | Chroma | Compresión | Uso |
|---------|------|--------|------------|-----|
| ProRes 4444 XQ | 12 | 4:4:4 | Ligera (~2400 Mbps 4K) | VFX, compositing |
| ProRes 4444 | 12 | 4:4:4+α | Ligera | Keying, alpha |
| ProRes HQ | 10 | 4:2:2 | Ligera (~1800 Mbps 4K) | Edición broadcast |
| DNxHR HQX | 12 | 4:2:2 | Ligera | Avid workflows |
| H.265 10-bit CRF 16 | 10 | 4:2:0 | Fuerte | Distribución |

---

### 25. Scene detection y keyframes

```bash
# ─── FORZAR KEYFRAMES EN CADA ESCENA NUEVA ───────────────────────────────────
ffmpeg -i input.mp4 \
  -c:v libx264 -crf 20 -preset slow \
  -vf "select='eq(pict_type,I)',showinfo" \   # Solo para debug
  -force_key_frames "expr:gte(t,n_forced*2)" \ # Keyframe cada 2 segundos mínimo
  output.mp4

# ─── SCDET FILTER (detectar cortes de escena) ────────────────────────────────
# Detectar y logear timestamps de scene changes (threshold 0-100, default 10)
ffmpeg -i input.mp4 \
  -vf "scdet=threshold=10:sc_pass=1" \
  -f null /dev/null 2>&1 | grep "Parsed_scdet"

# ─── KEYFRAMES EN TIMESTAMPS ESPECÍFICOS ────────────────────────────────────
ffmpeg -i input.mp4 \
  -c:v libx264 -crf 20 -preset slow \
  -force_key_frames "00:00:05,00:00:15,00:01:00" \
  output.mp4

# ─── FORZAR KEYFRAMES PARA SEGMENTACIÓN HLS ──────────────────────────────────
# Keyframe cada 2 segundos (múltiplo del segment duration)
ffmpeg -i input.mp4 \
  -c:v libx264 -crf 20 -preset slow \
  -g 48 -keyint_min 48 -sc_threshold 0 \    # GOP fijo, desactivar scene cut
  # -g 48: GOP de 48 frames (2s @ 24fps)
  # -sc_threshold 0: no insertar keyframe extra en scene cuts
  output.mp4
```

---

### 26. Multi-threading y performance

```bash
# ─── CONTROL DE THREADS ──────────────────────────────────────────────────────
# Threads globales (encoding/decoding)
ffmpeg -threads 0 ...    # 0 = auto (usa todos los cores disponibles)
ffmpeg -threads 8 ...    # Explícito

# Threads por stream
ffmpeg -i input.mp4 -c:v libx264 -threads:v 8 -c:a aac -threads:a 2 output.mp4

# Filter threads (para filtros paralelos)
ffmpeg -filter_threads 8 -i input.mp4 -vf "hqdn3d" output.mp4

# ─── SEGMENT ENCODING PARALELO (bash) ────────────────────────────────────────
#!/bin/bash
# Dividir en segmentos y encodear en paralelo
DURATION=$(ffprobe -v quiet -show_entries format=duration -of csv=p=0 input.mp4)
SEGMENT_DURATION=60
JOBS=4

for i in $(seq 0 $((JOBS-1))); do
  START=$((i * SEGMENT_DURATION))
  ffmpeg -ss "$START" -i input.mp4 -t "$SEGMENT_DURATION" \
    -c:v libx264 -crf 20 -preset slow \
    /tmp/segment_$i.mp4 &
done
wait

# Concatenar segmentos
printf "file '/tmp/segment_%d.mp4'\n" $(seq 0 $((JOBS-1))) > /tmp/concat_list.txt
ffmpeg -f concat -safe 0 -i /tmp/concat_list.txt -c copy final_output.mp4

# ─── SLICE THREADING vs FRAME THREADING ──────────────────────────────────────
# Frame threading: múltiples frames en paralelo, ligero delay de latencia
# Slice threading: divide cada frame en slices paralelos
# Para x264/x265: frame threading es default y más eficiente
# slice-max-size puede reducir latencia en live streaming
```

---

### 27. Streaming adaptativo: HLS y DASH

```bash
# ─── HLS MULTI-BITRATE LADDER ─────────────────────────────────────────────────
ffmpeg -i input.mp4 \
  -filter_complex \
    "[0:v]split=3[v1][v2][v3];\
     [v1]scale=1920:1080:flags=lanczos[v1out];\
     [v2]scale=1280:720:flags=lanczos[v2out];\
     [v3]scale=854:480:flags=lanczos[v3out]" \
  \
  -map "[v1out]" -c:v:0 libx264 -crf 20 -preset fast \
    -g 48 -keyint_min 48 -sc_threshold 0 \
    -b:v:0 5000k -maxrate:v:0 5350k -bufsize:v:0 7500k \
  -map "[v2out]" -c:v:1 libx264 -crf 22 -preset fast \
    -g 48 -keyint_min 48 -sc_threshold 0 \
    -b:v:1 2800k -maxrate:v:1 2996k -bufsize:v:1 4200k \
  -map "[v3out]" -c:v:2 libx264 -crf 24 -preset fast \
    -g 48 -keyint_min 48 -sc_threshold 0 \
    -b:v:2 1400k -maxrate:v:2 1498k -bufsize:v:2 2100k \
  \
  -map 0:a -map 0:a -map 0:a \
  -c:a:0 aac -b:a:0 192k \
  -c:a:1 aac -b:a:1 128k \
  -c:a:2 aac -b:a:2 96k \
  \
  -f hls \
  -hls_time 6 \              # Duración de cada segmento en segundos
  -hls_playlist_type vod \   # vod o event
  -hls_flags independent_segments \
  -hls_segment_filename "stream_%v/segment_%03d.ts" \
  -master_pl_name master.m3u8 \
  -var_stream_map "v:0,a:0 v:1,a:1 v:2,a:2" \
  stream_%v/playlist.m3u8

# ─── DASH BÁSICO ─────────────────────────────────────────────────────────────
ffmpeg -i input.mp4 \
  -c:v libx264 -crf 20 -preset fast \
  -c:a aac -b:a 128k \
  -f dash \
  -seg_duration 6 \
  -use_timeline 1 \
  -use_template 1 \
  output.mpd
```

---

### 28. Concat sin re-encoding: protocolo concat

```bash
# ─── CONCAT CON LISTA DE ARCHIVOS (más común) ────────────────────────────────
# Crear concat_list.txt
cat > /tmp/concat_list.txt << 'EOF'
file '/path/to/clip1.mp4'
file '/path/to/clip2.mp4'
file '/path/to/clip3.mp4'
EOF

ffmpeg -f concat -safe 0 -i /tmp/concat_list.txt -c copy output.mp4

# ─── CONCAT CON TIMESTAMPS AJUSTADOS (soluciona discontinuidades) ─────────────
# Si los clips tienen timestamps que no empiezan en 0:
ffmpeg -f concat -safe 0 \
  -i /tmp/concat_list.txt \
  -c copy \
  -reset_timestamps 1 \      # Resetea timestamps en cada segmento
  output.mp4

# ─── CONCAT CON FILTER_COMPLEX (re-encoda, pero más flexible) ─────────────────
ffmpeg -i clip1.mp4 -i clip2.mp4 \
  -filter_complex "[0:v:0][0:a:0][1:v:0][1:a:0]concat=n=2:v=1:a=1[v][a]" \
  -map "[v]" -map "[a]" \
  -c:v libx264 -crf 20 \
  output.mp4

# ─── CONCAT CON CLIPS DE DIFERENTE RESOLUCIÓN (normalizar primero) ────────────
ffmpeg -i clip1_1080p.mp4 -i clip2_720p.mp4 \
  -filter_complex \
    "[0:v]scale=1920:1080:flags=lanczos,setsar=1[v0];\
     [1:v]scale=1920:1080:flags=lanczos,setsar=1[v1];\
     [v0][0:a][v1][1:a]concat=n=2:v=1:a=1[v][a]" \
  -map "[v]" -map "[a]" \
  -c:v libx264 -crf 20 output.mp4
```

---

### 29. Filtros de restauración: denoising sin destruir detalle

```bash
# ─── HQDN3D (rápido, buen balance calidad/velocidad) ─────────────────────────
# luma_spatial:chroma_spatial:luma_tmp:chroma_tmp
ffmpeg -i input.mp4 \
  -vf "hqdn3d=3:2:6:5" \    # Moderado: spatial luma=3, temporal luma=6
  -c:v libx264 -crf 20 output.mp4

# Valores de referencia:
# Ligero (grain fino): hqdn3d=2:1:4:3
# Moderado (film):     hqdn3d=4:3:6:5
# Agresivo (digital ruido): hqdn3d=8:6:12:10

# ─── NLMEANS (mejor calidad, mucho más lento) ─────────────────────────────────
# s=strength, p=patch_size (radio), r=research_size (radio)
ffmpeg -i input.mp4 \
  -vf "nlmeans=s=1:p=3:r=3" \    # Ligero, rápido
  -c:v libx264 -crf 20 output.mp4

# nlmeans=s=3:p=7:r=9     # Fuerte, muy lento
# nlmeans por plano:
ffmpeg -i input.mp4 \
  -vf "nlmeans=s=3:p=3:r=3:m=1" \    # Solo luma (m=1)
  output.mp4

# ─── ATADENOISE (temporal adaptativo) ────────────────────────────────────────
# Bueno para ruido temporal (flickering) preservando bordes
ffmpeg -i input.mp4 \
  -vf "atadenoise=0a=0.02:0b=0.04:1a=0.02:1b=0.04:2a=0.02:2b=0.04:s=9" \
  -c:v libx264 -crf 20 output.mp4

# ─── PIPELINE DE RESTAURACIÓN COMPLETO ───────────────────────────────────────
# Denoising ligero → upscale → sharpen
ffmpeg -i input.mp4 \
  -vf "hqdn3d=2:1:4:3,\
       scale=1920:1080:flags=lanczos,\
       unsharp=5:5:0.8:5:5:0.4" \
  -c:v libx264 -crf 20 output.mp4
```

---

### 30. Debugging y análisis

```bash
# ─── REPORT COMPLETO ─────────────────────────────────────────────────────────
# Genera ffmpeg-YYYYMMDD-HHMMSS.log con todo el log detallado
ffmpeg -report -i input.mp4 -c:v libx264 -crf 20 output.mp4

# ─── SHOWINFO (info de cada frame) ───────────────────────────────────────────
ffmpeg -i input.mp4 -vf "showinfo" -f null /dev/null 2>&1 | head -50
# Output: n (frame#), pts, pts_time, type (I/P/B), key_frame, pict_type

# ─── CODECVIEW (visualizar motion vectors y particiones) ─────────────────────
# Requiere encode previo con información embebida
ffmpeg -flags2 +export_mvs -i input.mp4 \
  -vf "codecview=mv=pf+bf+bb" \      # pf=forward, bf=back-forward, bb=backward
  -c:v libx264 -crf 20 output_mvs.mp4

# ─── MOTION VECTORS COMO OVERLAY ─────────────────────────────────────────────
ffmpeg -flags2 +export_mvs -i encoded.mp4 \
  -vf "split[a][b];[a]codecview=mv=pf+bf+bb[vis];[b][vis]overlay" \
  output_debug.mp4

# ─── ANÁLISIS DE FRAMES TIPO/KEYFRAME ────────────────────────────────────────
ffprobe -v quiet -print_format json -show_frames \
  -show_entries frame=pkt_pts_time,key_frame,pict_type,pkt_size \
  -select_streams v:0 input.mp4 | python3 -c "
import json, sys
data = json.load(sys.stdin)
keyframes = [(f['pkt_pts_time'], f['pkt_size']) for f in data['frames'] if f['key_frame']==1]
print(f'Total keyframes: {len(keyframes)}')
for t, s in keyframes[:10]:
    print(f'  t={float(t):.2f}s  size={int(s)/1024:.1f}KB')
"

# ─── LOGLEVEL VERBOSE PARA DIAGNÓSTICO ───────────────────────────────────────
ffmpeg -loglevel verbose -i input.mp4 -c:v libx264 -crf 20 output.mp4 2>&1 | grep -E "(Error|Warning|frame=)"

# ─── PROGRESO LEGIBLE EN TIEMPO REAL ─────────────────────────────────────────
ffmpeg -i input.mp4 -c:v libx264 -crf 20 \
  -progress pipe:1 \
  -nostats output.mp4 | grep -E "^(frame|fps|speed|out_time)="
```

---

## REFERENCIA RÁPIDA

### Tabla de CRF recomendados por codec y uso

| Uso | libx264 | libx265 | libaom-av1 | libsvtav1 | VP9 |
|-----|---------|---------|------------|-----------|-----|
| Visualmente lossless | 16–18 | 20–22 | 22–25 | 22–25 | 20–25 |
| Master de distribución | 18–20 | 22–24 | 25–28 | 25–28 | 25–30 |
| Alta calidad | 20–23 | 24–27 | 28–33 | 28–33 | 28–33 |
| Streaming | 23–26 | 27–30 | 33–38 | 33–38 | 33–38 |
| Web / bajo bitrate | 26–30 | 30–35 | 38–45 | 38–45 | 38–45 |

### Tabla de presets y su impacto

| Preset (x264/x265) | Tiempo relativo | Tamaño vs medium | SSIM vs medium |
|--------------------|-----------------|------------------|----------------|
| ultrafast | 0.03x | +70% | –1.5 dB |
| superfast | 0.06x | +55% | –1.2 dB |
| veryfast | 0.12x | +40% | –0.8 dB |
| faster | 0.20x | +25% | –0.5 dB |
| fast | 0.35x | +15% | –0.3 dB |
| **medium** | **1x** | **referencia** | **referencia** |
| slow | 2x | –10% | +0.3 dB |
| slower | 4x | –15% | +0.5 dB |
| veryslow | 10x | –20% | +0.7 dB |

### One-liners para los 20 casos de uso más frecuentes

```bash
# 1. Convertir a MP4 web-compatible (H.264 baseline)
ffmpeg -i input.mov -c:v libx264 -crf 23 -preset slow -pix_fmt yuv420p -movflags +faststart -c:a aac -b:a 192k output.mp4

# 2. Comprimir video manteniendo calidad visual
ffmpeg -i input.mp4 -c:v libx265 -crf 28 -preset slow -tag:v hvc1 -c:a copy output_hevc.mp4

# 3. Extraer audio en máxima calidad
ffmpeg -i input.mp4 -vn -c:a flac output.flac

# 4. Resize a 1080p manteniendo aspect ratio
ffmpeg -i input.mp4 -vf "scale=1920:-2:flags=lanczos" -c:v libx264 -crf 20 -c:a copy output.mp4

# 5. Remux MKV → MP4 sin pérdida
ffmpeg -i input.mkv -c copy -map 0 output.mp4

# 6. Cortar segmento (sin re-encode, rápido)
ffmpeg -ss 00:01:00 -i input.mp4 -to 00:02:30 -c copy segment.mp4

# 7. Normalizar audio a -23 LUFS (EBU R128)
ffmpeg -i input.mp4 -af "loudnorm=I=-23:TP=-1.5:LRA=7" -c:v copy output_normalized.mp4

# 8. Quitar audio de un video
ffmpeg -i input.mp4 -vn output_audio_only.aac
ffmpeg -i input.mp4 -an -c:v copy output_no_audio.mp4

# 9. Añadir audio a video
ffmpeg -i video.mp4 -i audio.mp3 -c:v copy -c:a aac -b:a 192k -shortest output.mp4

# 10. Convertir imagen a video (slideshow)
ffmpeg -loop 1 -i image.jpg -c:v libx264 -t 5 -pix_fmt yuv420p output.mp4

# 11. Gif animado a MP4
ffmpeg -i input.gif -c:v libx264 -pix_fmt yuv420p -movflags +faststart output.mp4

# 12. Capturar frame específico
ffmpeg -ss 00:00:05 -i input.mp4 -vframes 1 -q:v 2 frame.jpg

# 13. Generar thumbnails cada 10 segundos
ffmpeg -i input.mp4 -vf "fps=1/10" -q:v 2 thumbnail_%04d.jpg

# 14. Burn-in subtítulos SRT
ffmpeg -i input.mp4 -vf "subtitles=subs.srt" -c:v libx264 -crf 20 -c:a copy output.mp4

# 15. Concatenar archivos sin re-encode
printf "file '%s'\n" clip1.mp4 clip2.mp4 clip3.mp4 > list.txt && ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4

# 16. Generar video desde imágenes (timelapse)
ffmpeg -framerate 24 -pattern_type glob -i '*.jpg' -c:v libx264 -pix_fmt yuv420p timelapse.mp4

# 17. Recortar a cuadrado (center crop)
ffmpeg -i input.mp4 -vf "crop=min(iw\,ih):min(iw\,ih)" -c:v libx264 -crf 20 output_square.mp4

# 18. Acelerar/ralentizar video
ffmpeg -i input.mp4 -vf "setpts=0.5*PTS" -af "atempo=2.0" output_2x.mp4    # 2x velocidad
ffmpeg -i input.mp4 -vf "setpts=2.0*PTS" -af "atempo=0.5" output_half.mp4  # 0.5x velocidad

# 19. Espejo horizontal / flip
ffmpeg -i input.mp4 -vf "hflip" -c:v libx264 -crf 20 -c:a copy output_mirror.mp4

# 20. Rotar 90° (para videos grabados en vertical)
ffmpeg -i input.mp4 -vf "transpose=1" -c:v libx264 -crf 20 -c:a copy output_rotated.mp4
# transpose: 0=CCW+vflip, 1=CW, 2=CCW, 3=CW+vflip
```

### Errores comunes y sus soluciones exactas

```bash
# ERROR: "codec not currently supported in container"
# → El codec no es compatible con el formato de contenedor
# Solución: cambiar contenedor (MKV acepta casi todo)
ffmpeg -i input.mp4 -c copy output.mkv

# ERROR: "Encoder libx264 not found" o "libfdk_aac not found"
# → FFmpeg compilado sin ese encoder
# Solución: instalar versión con todos los encoders
brew install ffmpeg  # macOS: incluye libx264, libfdk_aac, etc.
# O verificar encoders disponibles:
ffmpeg -encoders 2>/dev/null | grep -E "(264|265|aac|fdk)"

# ERROR: "height not divisible by 2" o "width not divisible by 2"
# → H.264/H.265 requieren dimensiones pares
# Solución: forzar dimensión par
ffmpeg -i input.mp4 -vf "scale=trunc(iw/2)*2:trunc(ih/2)*2" output.mp4

# ERROR: "Invalid data found when processing input" con -ss
# → Timestamps corruptos o seek inválido
# Solución: usar -ignore_editlist o genpts
ffmpeg -i input.mp4 -c:v copy -an -ignore_editlist 1 output.mp4
# O reconocer timestamps:
ffmpeg -fflags +genpts -i input.mp4 -c copy output.mp4

# ERROR: "Too many packets buffered for output stream" (muxing)
# → Diferencia grande de timestamps entre streams
# Solución: aumentar el muxing queue size
ffmpeg -i video.mp4 -i audio.mp3 -max_muxing_queue_size 9999 -c copy output.mp4

# ERROR: "Application provided invalid, non monotonically increasing dts"
# → Timestamps de entrada no son monotónicos
# Solución:
ffmpeg -i input.mp4 -c:v copy -c:a copy -fflags +igndts output.mp4

# ERROR: Video sin audio en output MP4
# → Codecs de audio incompatibles con MP4 (ej: PCM, some Opus)
# Solución: re-encodar audio a AAC
ffmpeg -i input.mkv -c:v copy -c:a aac -b:a 192k output.mp4

# ERROR: "moov atom not found" al reproducir MP4 incompleto
# → Archivo no cerrado correctamente o faststart no aplicado
# Solución: reparar con qt-faststart o re-encodar con faststart
ffmpeg -i input.mp4 -c copy -movflags +faststart output_fixed.mp4
```

### Flags que nunca deben omitirse en producción

```bash
# 1. -movflags +faststart
# Para cualquier MP4 que se servirá por web/streaming
# Sin esto: el browser descarga el archivo completo antes de reproducir

# 2. -pix_fmt yuv420p
# Para H.264 que se reproducirá en dispositivos Apple/móviles
# Sin esto: algunos decoders no soportan yuv444p o yuv422p

# 3. -map 0
# Cuando copias todos los streams (incluyendo subtítulos, varios audios)
# Sin esto: FFmpeg solo copia 1 video + 1 audio por defecto

# 4. -b:v 0 con CRF en VP9 y AV1
# Para activar modo CRF puro (calidad constante)
# Sin -b:v 0: el CRF se convierte en calidad mínima con bitrate target

# 5. -tag:v hvc1
# Para HEVC en MP4 que se reproducirá en iOS/macOS
# Sin esto: QuickTime y muchos players Apple no reconocen el stream

# 6. -c:a copy
# Cuando solo re-encodas video (preserva audio intacto)
# Sin esto: el audio se re-encoda innecesariamente perdiendo calidad

# 7. -g N -sc_threshold 0 para HLS/DASH
# Keyframes fijos para segmentación predecible
# Sin esto: los segmentos tendrán duraciones variables

# 8. -y o -n al inicio del comando
# -y: sobrescribir sin preguntar (para scripts)
# -n: no sobrescribir, salir si existe (para seguridad)
ffmpeg -y -i input.mp4 output.mp4   # Script automatizado
ffmpeg -n -i input.mp4 output.mp4   # Seguro, no sobreescribe
```

---

*Documento generado: 2026-05-12 | Fuente: https://ffmpeg.org/documentation.html*
