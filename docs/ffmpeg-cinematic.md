# FFmpeg Cinematográfico — LUTs, HDR, Subtítulos ASS, Transiciones, Audio Surround

> Versión de referencia: FFmpeg 7.x  
> Propósito: Postproducción cinematográfica avanzada via CLI. Complementa `ffmpeg-reference`.  
> Trigger: `/ffmpeg-cinematic`  
> Fuentes investigadas: ASWF Encoding Guidelines, codecalamity.com, FFmpeg wiki Xfade, xfade-easing (GitHub), nikse.dk ASS spec, hhsprings ASS examples, film grain gist (GitHub), FFmpeg AudioChannelManipulation wiki, ffmpeg-engineering-handbook, gabor.heja.hu Hald CLUT, Streaming Learning Center scaling, zayne.io vintage filters, ottverse.com

---

## Índice

- [LUTs y Corrección de Color](#luts-y-corrección-de-color)
- [Efectos Visuales Creativos (rgbashift, chromakey, blend)](#efectos-visuales-creativos)
- [sws_flags — Escalado con Precisión de Color](#sws_flags--escalado-con-precisión-de-color)
- [HDR — HDR10, HDR10+, Dolby Vision, Tone-mapping](#hdr--hdr10-hdr10-dolby-vision-tone-mapping)
- [Subtítulos ASS — Referencia Completa](#subtítulos-ass--referencia-completa)
- [Transiciones Cinematográficas — Xfade](#transiciones-cinematográficas--xfade)
- [Audio Multicanal y Surround](#audio-multicanal-y-surround)
- [Grano, Nitidez y Textura de Imagen](#grano-nitidez-y-textura-de-imagen)
- [Escalado Cinematográfico](#escalado-cinematográfico)
- [ProRes y Codecs de Masterización](#prores-y-codecs-de-masterización)
- [Referencia Rápida](#referencia-rápida)

---

## LUTs y Corrección de Color

### 1. Aplicar LUT con lut3d

```bash
# Aplicar LUT .cube básico
ffmpeg -i input.mp4 \
  -vf "lut3d=file=my_lut.cube" \
  -c:v libx264 -crf 18 -preset slow \
  output.mp4

# Shorthand (FFmpeg moderno)
ffmpeg -i input.mp4 -vf "lut3d=my_lut.cube" -c:v libx264 -crf 18 output.mp4

# LUT con intensidad parcial (70%) mezclando con original
ffmpeg -i input.mp4 \
  -filter_complex \
    "[0:v]split[orig][tolut];\
     [tolut]lut3d=file=my_lut.cube[luted];\
     [orig][luted]blend=all_expr='A*0.3+B*0.7'" \
  -c:v libx264 -crf 18 -preset slow \
  output.mp4
```

**Formatos de LUT soportados por lut3d:**
| Extensión | Formato | Origen |
|-----------|---------|--------|
| `.cube` | Adobe/Iridas CUBE | Resolve, Premiere, Speedgrade |
| `.3dl` | Autodesk 3dl | Flame, Lustre |
| `.dat` | DaVinci LUT | DaVinci Resolve |
| `.m3d` | Pandora M3D | Pandora |
| `.mga` | Pandora Magic | Pandora |
| `.spi3d` | SPI / Sony | VFX pipelines |
| `.csp` | Rising Sun CSP | CSP tools |
| `.dlut` | DaVinci | Resolve |

**Diferencia crítica entre filtros:**
| Filtro | Input | Uso |
|--------|-------|-----|
| `lut3d` | `.cube`, `.3dl`, `.dat`, `.m3d`, `.mga`, `.spi3d`, `.csp` | LUTs estándar de herramientas de color |
| `haldclut` | PNG (formato Hald) | Flujo de trabajo Photoshop/GIMP → FFmpeg |
| `curves` | Puntos inline, archivo `.acv`, preset nombrado | Ajuste tonal por canal |

---

### 2. Flujo de trabajo Hald CLUT

```bash
# PASO 1: Generar imagen Hald CLUT fuente (identity — sin cambios de color)
ffmpeg -f lavfi -i haldclutsrc=8 hald_identity.png
# Nivel 8 → 512×512 px (estándar, 8-bit)
# Nivel 12 → 1728×1728 px (alta precisión, usar con rgb48le)

# Variante layout horizontal (CLUT + frame del video)
ffmpeg -f lavfi -i haldclutsrc=8 \
  -i input.mp4 -ss 0:00:04 -frames:v 1 \
  -filter_complex "[1]scale=-1:512[b];[0][b]hstack" \
  haldclut_preview.png

# Variante layout vertical
ffmpeg -f lavfi -i haldclutsrc=8 \
  -i input.mp4 -ss 0:00:04 -frames:v 1 \
  -filter_complex "[1]scale=512:-1[b];[0][b]vstack" \
  haldclut_preview_v.png

# PASO 2: Editar hald_identity.png en Photoshop/GIMP
# Solo ajustes de color (curvas, temperatura, saturación, lift/gamma/gain)
# PROHIBIDO: blur, sharpen, cualquier filtro espacial — corrompe el mapa

# PASO 3: Aplicar al video
ffmpeg -i input.mp4 -i haldclut_graded.png \
  -filter_complex "[0:v][1:v]haldclut" \
  -pix_fmt yuv420p \
  -c:v libx265 -crf 20 -preset slow \
  -c:a copy \
  output_graded.mp4

# PASO 4 (opcional): Flujo de 16-bit para evitar banding
ffmpeg -i input.mp4 -i haldclut_graded.png \
  -filter_complex \
    "[0:v]format=rgb48le[vid];\
     [1:v]format=rgb48le[lut];\
     [vid][lut]haldclut,format=yuv420p" \
  -c:v libx265 -crf 20 -preset slow \
  output_graded_16bit.mp4
```

**Gotchas Hald CLUT (verificados en producción):**
- El borde corto del PNG debe ser exactamente 512 px para nivel 8. FFmpeg lee desde la esquina superior izquierda.
- Editar con filtros espaciales produce efectos artísticos, no corrección de color.
- Añadir `-movflags faststart` para entrega web.
- Usar `haldclutsrc=12` + `rgb48le` para evitar banding en gradaciones suaves.
- La imagen puede tener relleno a la derecha — FFmpeg lo ignora.

---

### 3. Curvas con el filtro curves

```bash
# Preset vintage (built-in, no requiere archivo externo)
ffmpeg -i input.mp4 -vf "curves=vintage" -c:v libx264 -crf 20 output.mp4

# Cargar curvas desde archivo Photoshop .acv
ffmpeg -i input.mp4 -vf "curves=psfile=/path/to/grade.acv" -c:v libx264 -crf 20 output.mp4

# Curvas por canal (formato "entrada/salida" espacios separados, rango 0-1)
# Look teal/orange cinematográfico
ffmpeg -i input.mp4 \
  -vf "curves=r='0/0 0.4/0.3 1/1':g='0/0 0.5/0.5 1/1':b='0/0 0.5/0.65 1/1'" \
  -c:v libx264 -crf 20 output.mp4

# Curva S para más contraste
ffmpeg -i input.mp4 \
  -vf "curves=master='0/0 0.25/0.15 0.5/0.5 0.75/0.85 1/1'" \
  -c:v libx264 -crf 20 output.mp4
```

**Presets built-in de curves:**
| Preset | Efecto |
|--------|--------|
| `vintage` | Levanta negros, baja blancos, tinte sepia cálido |
| `cross_process` | Colores saturados, tinte verde/cyan en sombras |
| `strong_contrast` | Curva S pronunciada |
| `medium_contrast` | Curva S moderada |
| `linear_contrast` | Contraste lineal |
| `increase_contrast` | Mayor contraste general |
| `lighter` | Levanta la imagen |
| `darker` | Baja la imagen |
| `color_negative` | Invierte + ajuste de color |
| `negative` | Inversión simple |

---

### 4. Filtros de balance de color

```bash
# colorbalance: sombras/medios/altas luces por canal RGB (-1.0 a 1.0)
ffmpeg -i input.mp4 \
  -vf "colorbalance=rs=-0.1:gs=0.05:bs=0.2:rm=0:gm=0:bm=-0.1:rh=0.1:gh=-0.05:bh=-0.2" \
  -c:v libx264 -crf 20 output.mp4
# rs/gs/bs=sombras | rm/gm/bm=medios | rh/gh/bh=altas luces

# hue + saturación
ffmpeg -i input.mp4 -vf "hue=h=30:s=1.2" -c:v libx264 -crf 20 output.mp4

# eq: brillo, contraste, saturación, gamma
ffmpeg -i input.mp4 \
  -vf "eq=brightness=0.05:contrast=1.2:saturation=1.1:gamma=0.95" \
  -c:v libx264 -crf 20 output.mp4

# Pipeline cinematográfico completo: eq + colorbalance + lut3d + curves
ffmpeg -i input.mp4 -i cinematic.cube \
  -filter_complex \
    "[0:v]eq=brightness=-0.02:contrast=1.1:saturation=0.9,\
     colorbalance=rs=0.05:bs=0.1,\
     lut3d=file=cinematic.cube,\
     curves=master='0/0.05 0.9/0.95 1/1'" \
  -c:v libx265 -crf 20 -preset slow \
  -pix_fmt yuv420p10le \
  output_cinematic.mp4
```

---

## Efectos Visuales Creativos

### 5. rgbashift — Aberración cromática (efecto VHS/analógico)

```bash
# Aberración cromática básica (canales RGB desplazados)
ffmpeg -i input.mp4 \
  -vf "rgbashift=rh=-6:gh=6" \
  -pix_fmt yuv420p -c:v libx264 -crf 20 output.mp4

# Con desplazamiento vertical también
ffmpeg -i input.mp4 \
  -vf "rgbashift=rh=-4:rv=2:gh=4:gv=-2:bh=-2:bv=0" \
  -pix_fmt yuv420p -c:v libx264 -crf 20 output_aberration.mp4
```

**Parámetros de rgbashift:**
| Parámetro | Descripción |
|-----------|-------------|
| `rh`, `gh`, `bh` | Desplazamiento horizontal del canal R/G/B (negativo = izquierda) |
| `rv`, `gv`, `bv` | Desplazamiento vertical del canal R/G/B |

---

### 6. chromakey — Remoción de fondo verde

```bash
# Eliminar fondo verde de un overlay
ffmpeg -i video.mp4 -stream_loop -1 -i overlay.mp4 \
  -filter_complex \
    "[1]chromakey=0x00a35b:blend=0:similarity=0.15[keyed];\
     [keyed][0]scale2ref[k][v];\
     [v][k]overlay" \
  -t 10 output.mp4
```

**Parámetros de chromakey:**
| Parámetro | Descripción |
|-----------|-------------|
| `0x00a35b` | Color objetivo (hex, prefijo `0x` obligatorio) |
| `blend=0` | Suavizado de bordes (0=borde duro, 0-1) |
| `similarity=0.15` | Tolerancia de color (0-1; mayor=quita más colores) |

---

### 7. scale2ref + blend — Compositing con overlays

```bash
# Overlay de textura con opacidad (grano de película, polvo)
# colorchannelmixer=aa=0.25 → 25% de opacidad del overlay
ffmpeg -i video.mp4 -stream_loop -1 -i grain_texture.mp4 \
  -filter_complex \
    "[1]format=yuva444p,colorchannelmixer=aa=0.25[fg];\
     [fg][0]scale2ref[k][v];\
     [v][k]overlay" \
  -t "$(ffprobe -i video.mp4 -show_entries format=duration -v quiet -of csv='p=0')" \
  output.mp4

# blend mode screen (para scratches/arañazos de película)
ffmpeg -i video.mp4 -stream_loop -1 -i scratches.mp4 \
  -filter_complex \
    "[1]format=yuva444p[fg];\
     [fg][0]scale2ref[k][v];\
     [v][k]blend='screen'" \
  -t 10 output.mp4

# blend mode overlay
ffmpeg -i video.mp4 -i overlay.mp4 \
  -filter_complex \
    "[1]format=yuva444p[fg];\
     [fg][0]scale2ref[k][v];\
     [v][k]blend='overlay'" \
  output.mp4
```

**Gotchas de compositing:**
- `setsar=1:1` es obligatorio después de `scale` cuando se hace compositing — evita artefactos de pixel aspect ratio.
- `colorchannelmixer=aa=` solo funciona correctamente después de `format=rgba` o `format=yuva444p`.
- `-stream_loop -1` en el overlay evita que el video se corte cuando el overlay es más corto.
- El orden de `-i` determina los índices en `filter_complex`. Cambiarlos sin actualizar las etiquetas rompe el comando.

---

### 8. Pipeline de efectos vintage completo

```bash
# Orden de aplicación óptimo para look de película antigua
ffmpeg -i input.mp4 -stream_loop -1 -i grain_overlay.mp4 \
  -filter_complex \
    "[0:v]fps=18,\
     curves=vintage,\
     noise=c0s=15:c0f=t+u,\
     rgbashift=rh=-3:gh=3[video];\
     [1]format=yuva444p,colorchannelmixer=aa=0.2[grain];\
     [grain][video]scale2ref[g][v];\
     [v][g]overlay" \
  -t "$(ffprobe -i input.mp4 -show_entries format=duration -v quiet -of csv='p=0')" \
  -c:v libx264 -crf 20 -c:a copy \
  output_vintage.mp4
```

**Orden recomendado para pipeline vintage:**
1. `fps=` — reducción de frame rate (6, 10, 15, 18, 24)
2. `curves=vintage` o LUT
3. `noise=c0s=N:c0f=t+u` — grano de luminancia
4. `rgbashift=` — aberración cromática
5. `blend='screen'` o `overlay` — textura de polvo/arañazos

---

## sws_flags — Escalado con Precisión de Color

### 9. sws_flags completo

El escalador libswscale de FFmpeg usa `sws_flags` para controlar calidad y comportamiento colorimétrico.

```bash
# Configuración segura para cualquier fuente
ffmpeg -i input.mp4 \
  -sws_flags "spline+full_chroma_int+accurate_rnd+full_chroma_inp" \
  -vf "scale=3840:2160" \
  -c:v libx265 -crf 22 output.mp4

# RGB a Y'CbCr 4:2:2 10-bit con metadatos de color
ffmpeg -i input.mov \
  -sws_flags "accurate_rnd+lanczos+print_info" \
  -pix_fmt yuv422p10le \
  -vf "scale=in_range=full:in_color_matrix=bt709:out_range=tv:out_color_matrix=bt709" \
  -c:v prores_ks -profile:v 3 output.mov

# Lanczos con tamaño de kernel extendido (param0=5 en lugar de default 3)
ffmpeg -i input.mp4 \
  -vf "scale=3840:2160:flags=lanczos:param0=5" \
  -c:v libx265 -crf 22 output.mp4

# Sin dithering (para análisis o formatos que no lo necesitan)
ffmpeg -i input.mp4 \
  -vf "scale=1920:1080:flags=lanczos+accurate_rnd+full_chroma_int:sws_dither=none" \
  output.mp4
```

**Tabla completa de sws_flags:**
| Flag | Función | Impacto en calidad |
|------|---------|-------------------|
| `accurate_rnd` | Redondeo más preciso; desactiva optimizaciones MMX que introducen errores | Alto para 4:2:0/4:2:2 → RGB |
| `full_chroma_int` | Upsampling de chroma antes de la conversión Y'CbCr→RGB; procesa internamente en 4:4:4 | Alto, mínimo impacto en velocidad |
| `full_chroma_inp` | Fuerza al escalador a asumir chroma de entrada completa incluso si es 4:2:2 o 4:2:0 | Solo aplica en fuentes 4:2:2/4:2:0 |
| `bitexact` | Desactiva TODAS las operaciones SIMD; producción idéntica al código C | Similar a accurate_rnd pero más estricto |
| `print_info` | Imprime info de diagnóstico del escalador | Solo debugging |
| `lanczos` | Algoritmo de resampling Lanczos | Mejor para live-action |
| `spline` | Algoritmo Spline | Mejor para conversiones Y'CbCr |
| `bicubic` | Bicúbico | Default razonable |
| `fast_bilinear` | Bilineal rápido, calidad mínima | Solo previews |
| `area` | Promedio de área | Mejor para downscaling de gráficos |

**sws_dither valores:**
| Valor | Comportamiento |
|-------|---------------|
| `auto` | Default; selecciona bayer o error diffusion según otros flags |
| `ed` | Error diffusion |
| `none` | Desactiva dithering completamente |
| `bayer` | Dithering matricial Bayer |

**param0**: Controla el tamaño del kernel del filtro Lanczos. Default: `3` (3 lóbulos). `param0=5` produce mayor nitidez a costa de tiempo de procesamiento.

**Opciones de color dentro de scale:**
```bash
# Opciones disponibles dentro del filtro scale (no en sws_flags)
scale=in_range=full       # full, tv, limited
scale=out_range=tv        # full, tv, limited
scale=in_color_matrix=bt709   # bt709, bt601, bt2020
scale=out_color_matrix=bt709  # bt709, bt601, bt2020
```

**Gotchas:**
- El patrón de barras SMPTE HD produce errores en libswscale y zscale; para este patrón usar `flags=area`.
- `full_chroma_inp` no tiene efecto en fuentes 4:4:4.
- Para fuentes OpenEXR (lineal), escalar **fuera de FFmpeg** evita artefactos de conversión de espacio.
- Evitar `-s` flag para cualquier encode de software; usar siempre `scale` con flags explícitos.

**Guía de selección de algoritmo:**
| Algoritmo | Mejor para | Evitar cuando |
|-----------|-----------|---------------|
| `lanczos` | Live-action, upscaling | — |
| `bicubic` | Balance general | — |
| `spline` | Conversiones Y'CbCr | — |
| `area` | Downscaling de gráficos | Cualquier otro caso |
| `fast_bilinear` | Previews únicamente | Cualquier output final |

---

## HDR — HDR10, HDR10+, Dolby Vision, Tone-mapping

### 10. Extraer metadatos HDR con ffprobe

```bash
# Extraer metadata HDR10 del primer frame
ffprobe -hide_banner -loglevel warning \
  -select_streams v \
  -print_format json \
  -show_frames \
  -read_intervals "%+#1" \
  -show_entries "frame=color_space,color_primaries,color_transfer,side_data_list,pix_fmt" \
  input_hdr.mp4

# Si el stream de video no es el 0, usar -select_streams 0 o el índice correcto
```

**Conversión de coordenadas de cromaticidad:**  
Si ffprobe devuelve fracciones como `red_x: 17/25`:
```
factor = 50000 ÷ denominador
coordenada = numerador × factor
Ejemplo: 17/25 → (50000÷25)×17 = 34000
```

**Decodificación de luminancia en master-display:**  
El valor L en `L(max,min)` está en unidades de `0.0001 cd/m²`:
- `L(40000000,50)` → max=4000 cd/m², min=0.005 cd/m²
- `L(10000000,1)` → max=1000 cd/m², min=0.0001 cd/m²

---

### 11. Codificación HDR10 completa

```bash
# HDR10 con metadatos de masterización para pantalla P3-D65 (DCI)
ffmpeg -i input_hdr.mov \
  -c:v libx265 \
  -crf 20 -preset slow \
  -pix_fmt yuv420p10le \
  -color_primaries bt2020 \
  -color_trc smpte2084 \
  -colorspace bt2020nc \
  -x265-params "\
    hdr-opt=1:\
    repeat-headers=1:\
    colorprim=bt2020:\
    transfer=smpte2084:\
    colormatrix=bt2020nc:\
    master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,1):\
    max-cll=1000,400\
  " \
  -c:a copy \
  output_hdr10.mp4
```

**CRÍTICO — pixel format:**  
`yuv420p10le` = YUV 4:2:0, 10-bit, **little-endian**. El sufijo `le` es obligatorio.  
`yuv420p10be` (big-endian) es un formato diferente que la mayoría de decoders no manejará correctamente.

**Tabla de parámetros HDR10:**
| Parámetro | Valor | Significado |
|-----------|-------|-------------|
| `colorprim=bt2020` | BT.2020 | Primarios de color de amplia gama |
| `transfer=smpte2084` | PQ curve | Curva perceptual HDR10 (NO confundir con HLG = `arib-std-b67`) |
| `colormatrix=bt2020nc` | BT.2020nc | Matriz de luminancia no constante (`nc` = non-constant) |
| `hdr-opt=1` | Activado | Optimización específica HDR |
| `repeat-headers=1` | Activado | SEI en cada keyframe — obligatorio para seeking y broadcast |
| `max-cll=content,avg` | Nits | MaxCLL (max content light level) y MaxFALL (max frame-average light level) |

**Coordenadas por espacio de color:**
| Monitor | G (verde) | B (azul) | R (rojo) | WP (blanco D65) | L (max/min) |
|---------|-----------|----------|----------|-----------------|-------------|
| P3-D65 (DCI) | `(13250,34500)` | `(7500,3000)` | `(34000,16000)` | `(15635,16450)` | `(10000000,1)` |
| BT.2020 (Rec.2020) | `(8500,39400)` | `(6550,2300)` | `(35400,14600)` | `(15635,16450)` | `(10000000,50)` |
| sRGB/BT.709 | `(15000,30000)` | `(7500,3000)` | `(32000,16500)` | `(15635,16450)` | `(4000000,50)` |

---

### 12. HLG — Hybrid Log-Gamma para broadcast

```bash
ffmpeg -i input_hlg.mov \
  -c:v libx265 -crf 22 -preset slow \
  -pix_fmt yuv420p10le \
  -color_primaries bt2020 \
  -color_trc arib-std-b67 \
  -colorspace bt2020nc \
  -x265-params "hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=arib-std-b67:colormatrix=bt2020nc" \
  -c:a copy \
  output_hlg.mp4
```

---

### 13. HDR10+ con metadatos dinámicos

```bash
# Requiere hdr10plus_tool (cargo install hdr10plus_tool) y FFmpeg 5.0+ con HDR10_PLUS

# Paso 1: Extraer metadatos dinámicos a JSON
ffmpeg -loglevel panic -i input_hdr10plus.mkv \
  -c:v copy -vbsf hevc_mp4toannexb -f hevc - \
  | hdr10plus_tool -o hdr10plus_metadata.json -

# Paso 2: Codificar con metadatos dinámicos inyectados
ffmpeg -i input_hdr10plus.mkv \
  -c:v libx265 -crf 20 -preset medium \
  -pix_fmt yuv420p10le \
  -color_primaries bt2020 -color_trc smpte2084 -colorspace bt2020nc \
  -x265-params "hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:\
colormatrix=bt2020nc:master-display=G(8500,39850)B(6550,2300)R(35400,14600)\
WP(15635,16450)L(40000000,50):max-cll=1000,400:hdr10=1:dhdr10-info=hdr10plus_metadata.json" \
  -c:a copy \
  output_hdr10plus.mp4
```

---

### 14. Dolby Vision — Notas de workflow

```bash
# Requiere el archivo RPU original — no puede sintetizarse
# Requiere usar el binario x265 directamente, NO via libx265 de FFmpeg
# El mux final usa tsMuxeR (nightly) o FFmpeg 5.0+

ffmpeg -i input.mp4 -f yuv4mpegpipe -strict -1 -pix_fmt yuv420p10le - | \
x265-10b - \
  --input-depth 10 --output-depth 10 --y4m \
  --preset veryfast --crf 22 \
  --dolby-vision-rpu source.rpu \
  --dolby-vision-profile 8.1 \
  --vbv-bufsize 20000 --vbv-maxrate 20000 \
  output.hevc
```

**Advertencia sobre hardware (NVENC):** Produce menor calidad a mayor bitrate vs libx265 para uso archival. Usar encoding por software para masterización y archivo.

---

### 15. Tone-mapping HDR → SDR

```bash
# Pipeline Hable (default profesional, highlights naturales)
ffmpeg -i input_hdr10.mp4 \
  -vf "zscale=t=linear:npl=100,\
       format=gbrpf32le,\
       zscale=p=bt709,\
       tonemap=hable:desat=0,\
       zscale=t=bt709:m=bt709:r=tv,\
       format=yuv420p" \
  -c:v libx264 -crf 18 -preset slow \
  output_sdr_hable.mp4

# Pipeline Mobius (mejor en colores saturados)
ffmpeg -i input_hdr10.mp4 \
  -vf "zscale=t=linear:npl=203,format=gbrpf32le,\
       zscale=p=bt709,tonemap=mobius:desat=0.5,\
       zscale=t=bt709:m=bt709:r=tv,format=yuv420p" \
  -c:v libx264 -crf 18 output_sdr_mobius.mp4

# Pipeline ACES (estándar cinematográfico, colores vívidos)
ffmpeg -i input_hdr10.mp4 \
  -vf "zscale=t=linear:npl=100,format=gbrpf32le,\
       zscale=p=bt709,tonemap=aces:desat=0,\
       zscale=t=bt709:m=bt709:r=tv,format=yuv420p" \
  -c:v libx264 -crf 18 output_sdr_aces.mp4
```

**Tabla de algoritmos de tone-mapping:**
| Algoritmo | Highlights | Contraste | Caso de uso |
|-----------|-----------|-----------|-------------|
| `hable` | Natural, FilmicWorlds | Bueno | Default profesional |
| `mobius` | Muy suave | Conservador | Colores saturados |
| `aces` | Vívido | Alto | Producción cinematográfica |
| `reinhard` | Suave | Moderado | Procesamiento rápido |
| `linear` | Clipping duro | Sin compresión | Testing / intermedio |

---

## Subtítulos ASS — Referencia Completa

### 16. Estructura del formato ASS/SSA

```
[Script Info]
ScriptType: v4.00+
PlayResX: 1920
PlayResY: 1080
WrapStyle: 0         ; 0=smart, 1=end-of-line, 2=no wrap, 3=smart lower line más ancha
Collisions: Normal   ; cómo manejar subs superpuestos

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour,
        Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle,
        BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding

Style: Default,Montserrat,72,&H00FFFFFF,&H000000FF,&H00000000,&H80000000,-1,0,0,0,100,100,0,0,1,3,0,2,10,10,30,1

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:01.00,0:00:04.00,Default,,0,0,0,,Texto del subtítulo.
```

**CRÍTICO — campos booleanos:** `-1` = true/activado. `0` = false/desactivado. Usar `1` en lugar de `-1` es incorrecto según la especificación ASS.

**Formato de tiempo:** `H:MM:SS.cs` — un solo dígito para horas, centisegundos (no milisegundos).  
Correcto: `0:01:23.45` | Incorrecto: `00:01:23.450`

**Formato de color — BGR invertido:** `&HBBGGRR` (NO RGB)
| Color visual | Código ASS |
|---|---|
| Blanco | `&H00FFFFFF` |
| Negro | `&H00000000` |
| Rojo | `&H000000FF` |
| Azul | `&H00FF0000` |
| 50% transparente negro | `&H80000000` |

**BorderStyle values:**
| Valor | Comportamiento |
|-------|---------------|
| 0 | Sin borde (dependiente del renderer) |
| 1 | Borde + sombra usando OutlineColour y BackColour |
| 3 | Caja de fondo opaca; Outline/Shadow se reinterpretan como padding de caja |
| 4 | Caja opaca (extensión VSFilter, no universal) |

**Effect field (soporte limitado):**
| Efecto | Comportamiento |
|--------|---------------|
| `Scroll up;Y1;Y2;Delay` | Scroll vertical hacia arriba |
| `Scroll down;Y1;Y2;Delay` | Scroll vertical hacia abajo |
| `Banner;Delay[;LeftToRight]` | Ticker horizontal |

**Alignment — teclado numérico:**
```
7 8 9   (superior-izquierda, superior-centro, superior-derecha)
4 5 6   (medio-izquierda, centro, medio-derecha)
1 2 3   (inferior-izquierda, inferior-centro, inferior-derecha)
```

---

### 17. Tags de override — Fuente y estilo

```
{\b1}negrita{\b0}              ; bold on/off. \b700 = peso 700
{\i1}cursiva{\i0}              ; italic
{\u1}subrayado{\u0}            ; underline
{\s1}tachado{\s0}              ; strikeout
{\fnMontserrat}Texto           ; font name, sin espacio entre \fn y el nombre
{\fs48}Texto{\fs}              ; font size en píxeles
{\fscx150}Texto{\fscx100}      ; escala horizontal % (100=normal)
{\fscy80}Texto{\fscy100}       ; escala vertical %
{\fsp3.5}Texto{\fsp0}          ; espaciado entre letras (puede ser negativo)
{\fax0.3}Texto{\fax0}          ; shear/skew eje X (-2 a 2)
{\fay-0.2}Texto{\fay0}         ; shear/skew eje Y
```

---

### 18. Tags de borde, sombra y blur

```
{\bord3.5}                     ; ancho de borde (decimal OK)
{\xbord4}{\ybord2}             ; borde solo horizontal / solo vertical
{\shad2}                       ; distancia de sombra
{\xshad-3}{\yshad5}            ; sombra horizontal/vertical (puede ser negativo)
{\be1}                         ; blur de borde (entero, suave)
{\blur2.5}                     ; blur gaussiano (decimal OK, más fuerte que \be)
```

**Diferencia `\be` vs `\blur`:** `\blur` es más fuerte y acepta decimales. Para efectos cinemáticos, preferir `\blur`.

---

### 19. Tags de color y alpha

```
; Todos los colores en formato &HBBGGRR& (azul-verde-rojo, NO RGB)
; Alpha: &HAA& — 00=opaco, FF=completamente transparente

{\c&H0000FF&}                  ; color primario (fill) — alias de \1c
{\1c&HBBGGRR&}                 ; color de relleno primario
{\2c&HBBGGRR&}                 ; color secundario (karaoke pre-highlight)
{\3c&HBBGGRR&}                 ; color de borde/outline
{\4c&HBBGGRR&}                 ; color de sombra

{\alpha&H80&}                  ; alpha para todos los canales (80=50% transparente)
{\1a&H00&}                     ; alpha del relleno primario
{\2a&HFF&}                     ; alpha secundario (FF=invisible)
{\3a&H40&}                     ; alpha del borde
{\4a&H80&}                     ; alpha de la sombra
```

---

### 20. Tags de posicionamiento y movimiento

```
{\an5}                         ; alignment numpad (1-9)
{\pos(960,540)}                ; posición absoluta en coordenadas PlayRes
{\move(x1,y1,x2,y2)}           ; movimiento lineal durante toda la línea
{\move(x1,y1,x2,y2,t1,t2)}     ; movimiento en ventana de tiempo (ms)
{\fad(300,500)}                ; fade in 300ms / fade out 500ms
{\fade(255,0,255,0,300,1700,2000)}  ; fade complejo: alpha1,alpha2,alpha3,t1,t2,t3,t4
{\frx30}{\fry20}{\frz-15}      ; rotación en ejes X, Y, Z (grados)
{\org(960,540)}                ; origen de rotación (solo UNA vez por línea, no animable)
```

**`\fade` complejo:**  
`\fade(a1,a2,a3,t1,t2,t3,t4)` — alpha en valores decimales 0-255, tiempos en milisegundos.  
`\fade(255,0,255,0,300,1700,2000)` = inicia invisible, fade-in 300ms, visible, fade-out 300ms.

---

### 21. Tags de animación con \t

```
; \t(style) — animar durante toda la línea
; \t(accel, style) — con aceleración
; \t(t1,t2,style) — ventana de tiempo (ms desde inicio de línea)
; \t(t1,t2,accel,style) — ventana + aceleración

; accel: <1 = slow→fast (ease-in), >1 = fast→slow (ease-out), 1 = lineal

{\fscx200\fscy200\t(0,500,\fscx100\fscy100)}  ; efecto pop al aparecer
{\1c&H0000FF&\t(0,2000,\1c&HFFFFFF&)}          ; rojo a blanco en 2s
{\frz0\t(0,4000,\frz360)}                       ; rotación completa
{\bord0\t(0,500,\bord8)\t(500,1000,\bord3)}    ; borde pulse
{\blur20\t(0,800,\blur0)}                        ; aparece desenfocado
{\fscx100\fscy100\t(0,300,1.5,\fscx110\fscy110)\t(300,600,\fscx100\fscy100)}  ; breathe

; Propiedades animables: \c, \1c-\4c, \1a-\4a, \alpha, \fs, \fscx, \fscy, \fsp,
;   \bord, \xbord, \ybord, \shad, \xshad, \yshad, \blur, \be, \frx, \fry, \frz, \fax, \fay

; NO animables: \pos, \move, \org, \clip (forma vectorial), \fn, \an, \r, \q
```

---

### 22. Tags de clip

```
{\clip(x1,y1,x2,y2)}          ; clip rectangular
{\iclip(x1,y1,x2,y2)}         ; clip rectangular inverso (todo excepto el área)
{\clip(m 0 0 l 960 0 960 1080 0 1080)}  ; clip con forma vectorial
{\iclip(m 0 0 l 960 0 960 1080 0 1080)} ; clip vectorial inverso
{\clip(2,m 0 0 l 100 0 100 100)}        ; clip vectorial con escala 2^(n-1) sub-pixel
```

**Nota:** Las formas vectoriales en `\clip` NO pueden animarse con `\t`.

---

### 23. Drawing mode — Formas vectoriales

```
; \p1 activa drawing mode (texto se convierte en comandos vectoriales)
; \p2 = 4x sub-pixel, \p4 = 16x sub-pixel, \p0 desactiva

; Comandos de dibujo:
; m x y  — Move to (cierra sub-path anterior)
; n x y  — Move to (NO cierra sub-path anterior)
; l x y  — Line to
; b x1 y1 x2 y2 x3 y3  — Curva Bézier cúbica (2 control points + endpoint)
; s x1 y1 x2 y2 x3 y3 ...  — B-spline cúbico (mínimo 3 pares)
; p x y  — Extender B-spline con punto de control adicional
; c       — Cerrar B-spline

; Ejemplo: círculo simplificado con Bézier
Dialogue: 0,0:00:01.00,0:00:04.00,Default,,0,0,0,,{\p1}m 50 0 b 78 0 100 22 100 50 b 100 78 78 100 50 100 b 22 100 0 78 0 50 b 0 22 22 0 50 0{\p0}

; \pbo20 — offset del baseline Y para formas dibujadas (píxeles)
```

---

### 24. Tags de texto y reset

```
{\r}                           ; reset todos los overrides a los defaults del estilo
{\rNombreEstilo}               ; reset a un estilo específico por nombre

\n     ; salto de línea suave (solo funciona en WrapStyle 2)
\N     ; salto de línea duro (funciona en todos los wrap styles)
\h     ; espacio duro no-breaking

; \q — wrap style override
{\q0}  ; smart wrap (default)
{\q1}  ; solo end-of-line
{\q2}  ; sin wrap (\n y \N funcionales según spec)
{\q3}  ; smart wrap, línea inferior más ancha
```

---

### 25. Karaoke y subtítulos word-by-word

```
; Duraciones de \k en CENTISEGUNDOS (100 cs = 1 segundo)
; \k  — sweep de color primario a secundario
; \K  — sweep con wipe de izquierda a derecha
; \kf — karaoke con transición fade
; \ko — solo borde (outline highlights)
; \kt N — establecer tiempo base de karaoke (centisegundos desde inicio de línea)

; Karaoke básico (highlight sílabas)
Dialogue: 0,0:00:01.00,0:00:06.00,Default,,0,0,0,,{\k50}Este {\k60}es {\k80}karaoke{\k100}

; Estilo TikTok/Reels: una palabra por línea, centrada, grande
Dialogue: 0,0:00:01.00,0:00:01.50,Default,,0,0,0,,{\an5\pos(960,900)\fscx150\fscy150\bord5}CADA
Dialogue: 0,0:00:01.50,0:00:02.20,Default,,0,0,0,,{\an5\pos(960,900)\fscx150\fscy150\bord5}PALABRA
Dialogue: 0,0:00:02.20,0:00:03.00,Default,,0,0,0,,{\an5\pos(960,900)\fscx150\fscy150\bord5}APARECE
```

---

### 26. Quemar subtítulos ASS en video 4K

```bash
# CRÍTICO: el .ass debe tener PlayResX:3840 PlayResY:2160 para 4K
# Si el .ass está en 1080p, los tamaños de fuente y bordes se verán desproporcionados

ffmpeg -i input_4k.mp4 \
  -vf "ass=subtitles_4k.ass" \
  -c:v libx265 -crf 20 -preset slow \
  -pix_fmt yuv420p10le \
  output_4k_subs.mp4

# Con fuentes personalizadas
ffmpeg -i input_4k.mp4 \
  -vf "ass=subs_4k.ass:fontsdir=/path/to/fonts" \
  -c:v libx265 -crf 20 output.mp4

# SRT con estilo avanzado
ffmpeg -i input.mp4 \
  -vf "subtitles=subs.srt:force_style='Fontname=Montserrat,Fontsize=72,\
PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BorderStyle=1,\
Outline=4,Shadow=2,Bold=-1,MarginV=60'" \
  -c:v libx264 -crf 20 output.mp4

# Softcoded en MKV (ASS nativo)
ffmpeg -i video.mkv -i subtitles.ass \
  -c copy -c:s ass \
  -metadata:s:s:0 language=spa \
  output_with_subs.mkv

# Softcoded en MP4
ffmpeg -i video.mp4 -i subtitles.srt \
  -c copy -c:s mov_text \
  -metadata:s:s:0 language=spa \
  output_with_subs.mp4
```

---

## Transiciones Cinematográficas — Xfade

### 27. Uso básico de xfade

```bash
# Transición dissolve simple
# offset = duración_clip1 - duración_transicion
ffmpeg -i clip1.mp4 -i clip2.mp4 \
  -filter_complex \
    "[0:v][1:v]xfade=transition=dissolve:duration=1.5:offset=8.5[v];\
     [0:a][1:a]acrossfade=d=1.5[a]" \
  -map "[v]" -map "[a]" \
  -c:v libx264 -crf 20 -preset slow \
  output.mp4

# Calcular offset automáticamente desde duración del clip1
CLIP1_DUR=$(ffprobe -v quiet -show_entries format=duration -of csv=p=0 clip1.mp4)
TRANS_DUR=1.5
OFFSET=$(echo "$CLIP1_DUR - $TRANS_DUR" | bc)
```

**Parámetros de xfade:**
| Parámetro | Tipo | Default | Notas |
|-----------|------|---------|-------|
| `transition` | enum | `fade` | -1=custom, 0-57 nombradas |
| `duration` | duración | `1` (1 segundo) | Duración del crossfade |
| `offset` | duración | `0` | Tiempo desde inicio del primer input |
| `expr` | string | — | Solo para `transition=custom` |

---

### 28. Catálogo completo de transiciones xfade (58 + custom)

| ID | Nombre | Descripción | Duración rec. |
|----|--------|-------------|--------------|
| -1 | `custom` | Expresión definida por usuario | variable |
| 0 | `fade` | Mezcla lineal de opacidad | 1-2s |
| 1 | `wipeleft` | Barrido de derecha a izquierda | 0.5-1s |
| 2 | `wiperight` | Barrido de izquierda a derecha | 0.5-1s |
| 3 | `wipeup` | Barrido hacia arriba | 0.5-1s |
| 4 | `wipedown` | Barrido hacia abajo | 0.5-1s |
| 5 | `slideleft` | Primer clip sale izquierda, segundo entra | 0.5-1s |
| 6 | `slideright` | | 0.5-1s |
| 7 | `slideup` | | 0.5-1s |
| 8 | `slidedown` | | 0.5-1s |
| 9 | `circlecrop` | Crop circular | 0.8-1.2s |
| 10 | `rectcrop` | Crop rectangular | 0.8-1.2s |
| 11 | `distance` | Basado en distancia de píxeles | 0.8-1s |
| 12 | `fadeblack` | Fade a través de negro | 0.8-1.5s |
| 13 | `fadewhite` | Fade a través de blanco | 0.8-1.5s |
| 14 | `radial` | Barrido angular desde el centro | 1-1.5s |
| 15 | `smoothleft` | Wipe suave sigmoidal izquierda | 0.6-1s |
| 16 | `smoothright` | | 0.6-1s |
| 17 | `smoothup` | | 0.6-1s |
| 18 | `smoothdown` | | 0.6-1s |
| 19 | `circleopen` | Círculo se expande desde el centro | 0.8-1.5s |
| 20 | `circleclose` | Círculo se contrae hacia el centro | 0.8-1.5s |
| 21 | `vertopen` | Split vertical que se abre | 0.8-1.2s |
| 22 | `vertclose` | Split vertical que se cierra | 0.8-1.2s |
| 23 | `horzopen` | Split horizontal que se abre | 0.8-1.2s |
| 24 | `horzclose` | Split horizontal que se cierra | 0.8-1.2s |
| 25 | `dissolve` | Dissolve aleatorio basado en noise/hash | 1-2s |
| 26 | `pixelize` | Pixelización progresiva | 0.8-1.2s |
| 27 | `diagtl` | Diagonal desde arriba-izquierda | 0.8-1.2s |
| 28 | `diagtr` | Diagonal desde arriba-derecha | 0.8-1.2s |
| 29 | `diagbl` | Diagonal desde abajo-izquierda | 0.8-1.2s |
| 30 | `diagbr` | Diagonal desde abajo-derecha | 0.8-1.2s |
| 31 | `hlslice` | Tiras horizontales izquierda | 0.5-1s |
| 32 | `hrslice` | Tiras horizontales derecha | 0.5-1s |
| 33 | `vuslice` | Tiras verticales hacia arriba | 0.5-1s |
| 34 | `vdslice` | Tiras verticales hacia abajo | 0.5-1s |
| 35 | `hblur` | Desenfoque horizontal | 0.5-0.8s |
| 36 | `fadegrays` | Fade a través de escala de grises | 0.8-1.5s |
| 37 | `wipetl` | Wipe desde esquina superior-izquierda | 0.8-1.2s |
| 38 | `wipetr` | Wipe desde esquina superior-derecha | 0.8-1.2s |
| 39 | `wipebl` | Wipe desde esquina inferior-izquierda | 0.8-1.2s |
| 40 | `wipebr` | Wipe desde esquina inferior-derecha | 0.8-1.2s |
| 41 | `squeezeh` | Compresión horizontal | 0.6-1s |
| 42 | `squeezev` | Compresión vertical | 0.6-1s |
| 43 | `zoomin` | Zoom hacia dentro al salir | 0.8-1.2s |
| 44 | `fadefast` | Fade rápido | 0.3-0.6s |
| 45 | `fadeslow` | Fade lento | 1.5-3s |
| 46 | `hlwind` | Viento horizontal izquierda | 0.5-0.8s |
| 47 | `hrwind` | Viento horizontal derecha | 0.5-0.8s |
| 48 | `vuwind` | Viento vertical arriba | 0.5-0.8s |
| 49 | `vdwind` | Viento vertical abajo | 0.5-0.8s |
| 50 | `coverleft` | Clip 2 cubre moviéndose a la izquierda | 0.5-0.8s |
| 51 | `coverright` | | 0.5-0.8s |
| 52 | `coverup` | | 0.5-0.8s |
| 53 | `coverdown` | | 0.5-0.8s |
| 54 | `revealleft` | Clip 1 se revela moviéndose a la izquierda | 0.5-0.8s |
| 55 | `revealright` | | 0.5-0.8s |
| 56 | `revealup` | | 0.5-0.8s |
| 57 | `revealdown` | | 0.5-0.8s |

**Nota técnica:** `dissolve` (ID 25) NO es lo mismo que `fade` (ID 0). Dissolve usa un umbral pseudo-aleatorio por píxel; fade es interpolación lineal pura.

---

### 29. Expresiones custom en xfade

```bash
# Variables disponibles en expresiones custom
# X, Y    — coordenadas del píxel actual (0 a W-1, 0 a H-1)
# W, H    — dimensiones del frame
# A, B    — valores del píxel del primer y segundo input (en el píxel actual)
# PLANE   — plano de color: 0=G/Y, 1=B/Cb, 2=R/Cr, 3=alpha
# P       — progreso de la transición: 0.0 al inicio → 1.0 al final

# Wipe suave de izquierda a derecha (custom)
ffmpeg -i clip1.mp4 -i clip2.mp4 \
  -filter_complex \
    "[0:v][1:v]xfade=transition=custom:duration=1.5:offset=8.5:\
expr='if(gt(X,W*P),A,B)'" \
  -c:v libx264 -crf 20 output.mp4

# Easing cuadrático ease-in-out
ffmpeg -i clip1.mp4 -i clip2.mp4 \
  -filter_complex \
    "[0:v][1:v]xfade=transition=custom:duration=1.5:offset=8.5:\
expr='st(0,if(lt(P,0.5),2*P*P,1-2*(1-P)*(1-P)));\
      A*(1-ld(0))+B*ld(0)'" \
  -c:v libx264 -crf 20 output.mp4

# Wipe diagonal (top-left a bottom-right)
ffmpeg -i clip1.mp4 -i clip2.mp4 \
  -filter_complex \
    "[0:v][1:v]xfade=transition=custom:duration=1:offset=9:\
expr='if(lt(X/W+Y/H,2*P),B,A)'" \
  -c:v libx264 -crf 20 output.mp4
```

**CRÍTICO — thread safety:**  
Las expresiones que usan `st()` y `ld()` (almacenamiento de estado) NO son thread-safe. Añadir obligatoriamente:
```bash
ffmpeg -filter_complex_threads 1 -filter_complex "[0:v][1:v]xfade=transition=custom..." ...
```
Sin esto, múltiples threads escriben en slots compartidos y producen output corrupto.

**Transiciones `distance` y `hblur`** (IDs 11 y 35) NO pueden usarse con expresiones custom.

---

### 30. Transiciones múltiples en secuencia

```bash
#!/bin/bash
# 3 clips con transiciones diferentes (clip1=10s, clip2=10s, clip3=10s, trans=1.5s)
TRANS=1.5
C1_DUR=10
C2_DUR=10
OFFSET1=$(echo "$C1_DUR - $TRANS" | bc)
OFFSET2=$(echo "$C1_DUR + $C2_DUR - $TRANS" | bc)

ffmpeg -i clip1.mp4 -i clip2.mp4 -i clip3.mp4 \
  -filter_complex \
    "[0:v][1:v]xfade=transition=dissolve:duration=${TRANS}:offset=${OFFSET1}[v01];\
     [v01][2:v]xfade=transition=fadeblack:duration=${TRANS}:offset=${OFFSET2}[vout];\
     [0:a][1:a]acrossfade=d=${TRANS}[a01];\
     [a01][2:a]acrossfade=d=${TRANS}[aout]" \
  -map "[vout]" -map "[aout]" \
  -c:v libx264 -crf 20 -preset slow \
  -c:a aac -b:a 192k \
  output_3clips.mp4
```

---

## Audio Multicanal y Surround

### 31. Detectar layout de audio

```bash
ffprobe -v error -select_streams a:0 \
  -show_entries stream=channel_layout,channels \
  -of default=noprint_wrappers=1 input.mkv
```

---

### 32. Crear mezcla 5.1 desde archivos mono

```bash
# 5.1 desde 6 monos con mapeo explícito
ffmpeg \
  -i fl.wav -i fr.wav -i fc.wav -i lfe.wav -i bl.wav -i br.wav \
  -filter_complex \
    "[0:a][1:a][2:a][3:a][4:a][5:a]join=inputs=6:channel_layout=5.1:\
map=0.0-FL|1.0-FR|2.0-FC|3.0-LFE|4.0-BL|5.0-BR[a]" \
  -map "[a]" \
  -c:a ac3 -b:a 640k \
  output_5_1.ac3

# Embeber 5.1 en MP4 con video
ffmpeg -i video.mp4 \
  -i fl.wav -i fr.wav -i fc.wav -i lfe.wav -i bl.wav -i br.wav \
  -filter_complex \
    "[1:a][2:a][3:a][4:a][5:a][6:a]join=inputs=6:channel_layout=5.1:\
map=0.0-FL|1.0-FR|2.0-FC|3.0-LFE|4.0-BL|5.0-BR[surround]" \
  -map "0:v" -map "[surround]" \
  -c:v copy -c:a eac3 -b:a 640k \
  output.mp4
```

---

### 33. Crear mezcla 7.1

```bash
ffmpeg \
  -i fl.wav -i fr.wav -i fc.wav -i lfe.wav \
  -i bl.wav -i br.wav -i sl.wav -i sr.wav \
  -filter_complex \
    "[0:a][1:a][2:a][3:a][4:a][5:a][6:a][7:a]join=inputs=8:channel_layout=7.1:\
map=0.0-FL|1.0-FR|2.0-FC|3.0-LFE|4.0-BL|5.0-BR|6.0-SL|7.0-SR[a]" \
  -map "[a]" -c:a pcm_s24le \
  output_7_1.wav
```

**Tabla de canales y posicionamiento:**
| Canal | Nombre | Posición |
|-------|--------|----------|
| FL | Front Left | Frente izquierda |
| FR | Front Right | Frente derecha |
| FC | Front Center | Centro frontal (diálogos) |
| LFE | Low Frequency | Subwoofer |
| BL | Back Left | Trasera izquierda |
| BR | Back Right | Trasera derecha |
| SL | Side Left | Lateral izquierda (solo 7.1) |
| SR | Side Right | Lateral derecha (solo 7.1) |
| FLC/FRC | Front Left/Right Center | Frente-centro lateral |
| BC | Back Center | Trasera centro |
| TC | Top Center | Techo centro |

---

### 34. Dividir 5.1 en 6 archivos mono

```bash
ffmpeg -i input_5_1.wav \
  -filter_complex "channelsplit=channel_layout=5.1[FL][FR][FC][LFE][BL][BR]" \
  -map "[FL]" front_left.wav \
  -map "[FR]" front_right.wav \
  -map "[FC]" center.wav \
  -map "[LFE]" lfe.wav \
  -map "[BL]" back_left.wav \
  -map "[BR]" back_right.wav
```

---

### 35. Downmix 5.1 → Estéreo profesional

```bash
# Coeficiente 0.707 = 1/√2 — estándar ITU para fold-down (Dolby Pro Logic)
ffmpeg -i input_5_1.mp4 \
  -af "pan=stereo|\
FL<FL+0.707*FC+0.707*BL+0.5*LFE|\
FR<FR+0.707*FC+0.707*BR+0.5*LFE" \
  -c:v copy -c:a aac -b:a 256k \
  output_stereo.mp4

# CRÍTICO: el operador < en pan normaliza las ganancias para evitar clipping
# El operador = NO normaliza — puede saturar si la suma supera 1.0
# Siempre usar < para mezclas downmix

# Downmix 7.1 → Estéreo
ffmpeg -i input_7_1.mp4 \
  -af "pan=stereo|\
FL<FL+0.707*FC+0.5*BL+0.6*SL+0.4*LFE|\
FR<FR+0.707*FC+0.5*BR+0.6*SR+0.4*LFE" \
  -c:v copy -c:a aac -b:a 256k \
  output_stereo.mp4

# GOTCHA: -ac 2 siempre elimina el canal LFE silenciosamente (especificación AC3)
# Usar pan con +0.5*LFE para retener el subwoofer en el downmix
```

---

### 36. Manipulación avanzada de canales

```bash
# Extraer canal central (diálogos)
ffmpeg -i input_5_1.mp4 -af "pan=mono|c0=FC" -c:a flac dialogs_only.flac

# Ajustar volumen del LFE sin tocar otros canales
ffmpeg -i input_5_1.wav \
  -filter_complex "channelsplit=channel_layout=5.1[FL][FR][FC][LFE][BL][BR];\
     [LFE]volume=6dB[LFE2];\
     [FL][FR][FC][LFE2][BL][BR]join=inputs=6:channel_layout=5.1[a]" \
  -map "[a]" -c:a pcm_s24le output_boosted_lfe.wav

# Reordenar canales en 5.1 (intercambiar BL y BR)
ffmpeg -i input.wav \
  -filter_complex "channelmap=map=FL-FL|FR-FR|FC-FC|LFE-LFE|BL-BR|BR-BL:channel_layout=5.1" \
  output.wav

# Stereo: intercambiar L↔R
ffmpeg -i input.mp3 \
  -filter_complex "channelmap=map=FL-FR|FR-FL:channel_layout=stereo" \
  output.mp3
# Alternativa con pan:
ffmpeg -i input.mp3 -af "pan=stereo|c0=c1|c1=c0" output.wav

# Silenciar canal izquierdo (mute FL, mantener FR)
ffmpeg -i stereo.wav -af "pan=stereo|c1=c1" output.wav

# 2 stereo → 1 stereo (mix de micrófono + sistema)
ffmpeg -i mic.wav -i system.wav \
  -filter_complex "[0:a][1:a]amerge=inputs=2,pan=stereo|c0<c0+c2|c1<c1+c3[a]" \
  -map "[a]" output.mp3

# Binaural HRTF con sofalizer (siempre output estéreo)
ffmpeg -i input_5_1.wav \
  -af "sofalizer=/path/to/sofa_file.sofa" \
  -c:a flac output_binaural.flac
```

**Gotchas de manipulación de canales:**
- `-ac 2` elimina LFE silenciosamente — es el comportamiento esperado por la especificación AC3, no un bug.
- `amerge` se detiene en el input más corto — usar `apad` si los inputs difieren en duración.
- `map_channel` está deprecado en FFmpeg moderno — usar `channelsplit` o `pan`.
- `sofalizer` siempre produce estéreo independientemente del layout de entrada.
- Estéreo fuera de fase colapsa a silencio con `-ac 1` — usar `aphasemeter` para detectar.

---

### 37. Detección de fase y análisis de audio

```bash
# Detectar y corregir estéreo fuera de fase antes del downmix
ffmpeg -i input.wav \
  -af "asplit[a],aphasemeter=video=0,ametadata=select:key=lavfi.aphasemeter.phase:value=-0.005:function=less,pan=1c|c0=c0,aresample=async=1:first_pts=0,[a]amix" \
  output.wav

# Estadísticas de audio por canal (peak, RMS, crest factor)
ffmpeg -i input.wav -af "astats=metadata=1:reset=1" -f null -

# Visualizar forma de onda de todos los canales
ffmpeg -i input.wav \
  -filter_complex "channelsplit,showwavespic=s=1920x1080" \
  waveform_all_channels.png
```

---

### 38. MKV con dual audio (5.1 + estéreo fallback)

```bash
ffmpeg -i video.mkv -i audio_51.wav -i audio_stereo.mp3 \
  -map 0:v -map 1:a -map 2:a \
  -c:v libx264 -crf 18 \
  -c:a:0 ac3 -b:a:0 448k -ac:a:0 6 -ar:a:0 48000 \
  -c:a:1 aac -b:a:1 192k \
  output_dual_audio.mkv
```

---

### 39. Codecs de audio para entrega y layouts completos

**Codecs de entrega:**
| Codec | Flag | Bitrate 5.1 | Uso | Notas |
|-------|------|-------------|-----|-------|
| `ac3` | `-c:a ac3` | 448-640k | Blu-ray, DVD | Máx 5.1 |
| `eac3` | `-c:a eac3` | 192k-1024k | Streaming 4K | Más eficiente |
| `dca` | `-c:a dca` | hasta 1536k | Sistemas DTS | `-b:a 1536k` |
| `pcm_s24le` | `-c:a pcm_s24le` | ~2.5 Mbps | Masterización | Sin pérdida |
| `libopus` | `-c:a libopus` | 128-320k | Web/streaming | Open source |
| `aac` | `-c:a aac` | 256-384k | iOS/web | Universal |

**Layouts de canales estándar (selección):**
| Layout | Canales |
|--------|---------|
| `mono` | FC |
| `stereo` | FL+FR |
| `2.1` | FL+FR+LFE |
| `5.1` | FL+FR+FC+LFE+BL+BR |
| `5.1(side)` | FL+FR+FC+LFE+SL+SR |
| `7.1` | FL+FR+FC+LFE+BL+BR+SL+SR |
| `7.1(wide)` | FL+FR+FC+LFE+BL+BR+FLC+FRC |
| `hexagonal` | FL+FR+FC+BL+BR+BC |
| `octagonal` | FL+FR+FC+BL+BR+BC+SL+SR |
| `22.2` | 24 canales (Dolby Atmos reference) |

---

## Grano, Nitidez y Textura de Imagen

### 40. Grano básico con noise

```bash
# Grano en canal de luminancia (evita grano cromático artificial)
# c0s=intensidad (8-20), c0f=flags
ffmpeg -i input.mp4 \
  -vf "noise=c0s=12:c0f=t+u" \
  -c:v libx264 -crf 20 output.mp4
```

**Flags del filtro noise:**
| Flag | Efecto |
|------|--------|
| `t` | Temporal — varía frame a frame (simula grano de película) |
| `u` | Distribución uniforme |
| `a` | Promediado (suaviza el ruido) |
| `p` | Patrón repetitivo |

`c0f=t+u` = temporal + uniforme → el más similar al grano fotoquímico real.  
Usar `c0s` (solo luma) en lugar de `alls` — el ruido cromático raramente parece grano auténtico.

---

### 41. Grano orgánico avanzado (emula cristales de haluro de plata)

Receta completa extraída del gist de producción:

```bash
ffmpeg \
  -i "input.mp4" \
  -i "input.mp4" \
  -filter_complex "
    color=black:d=DURATION:s=3840x2160:r=FRAMERATE,
    geq=lum_expr=random(1)*256:cb=128:cr=128,
    deflate=threshold0=15,
    dilation=threshold0=10,
    eq=contrast=3,
    scale=1920x1080 [n];

    [0] eq=saturation=0,geq=lum='0.15*(182-abs(75-lum(X,Y)))':cb=128:cr=128 [o];

    [n][o] blend=c0_mode=multiply,negate [a];

    color=c=black:d=DURATION:s=1920x1080:r=FRAMERATE [b];

    [1][a] alphamerge [c];

    [b][c] overlay" \
  -c:a copy \
  -c:v libx264 \
  -tune grain \
  -preset veryslow \
  -crf 12 \
  output_grain.mkv
# Sustituir DURATION y FRAMERATE con los valores exactos del video fuente
```

**Descripción del pipeline por etapas:**

**Etapa 1 — Fuente de ruido (`[n]`):**
- `color=black:s=3840x2160` — canvas 4K (2x resolución final) para más detalle
- `geq=lum_expr=random(1)*256:cb=128:cr=128` — ruido espacial aleatorio en luminancia, chroma neutral
- `deflate=threshold0=15` + `dilation=threshold0=10` — operaciones morfológicas que crean clustering de partículas
- `eq=contrast=3` — agudiza el contraste del ruido
- `scale=1920x1080` — reducir a la resolución final suaviza los bordes (aspecto analógico)

**Etapa 2 — Máscara de luminancia (`[o]`):**  
`geq=lum='0.15*(182-abs(75-lum(X,Y)))'` — máscara en forma de campana centrada en luma=75  
Más grano en los medios tonos, menos en altas luces y sombras (igual que el celuloide real).

**Parámetros ajustables:**
| Parámetro | Rol | Efecto de aumentar |
|-----------|-----|-------------------|
| `75` (centro de luma) | Tono con máximo grano | Desplaza hacia tonos más brillantes/oscuros |
| `0.15` (multiplicador) | Intensidad | Más grano pero oscurece la imagen |
| `deflate threshold0` | Erosión de clusters | Grano más fino |
| `dilation threshold0` | Expansión de clusters | Grano más grueso |
| `eq=contrast=3` | Contraste del ruido | Bordes más duros/nítidos |
| Resolución fuente (4K→1080p) | Suavidad | Cambiar resolución fuente para alterar textura |

**Parámetros de encoding para preservar grano:**
```bash
-crf 12           # Bajo CRF impide que x264 suavice el grano
-tune grain       # Ajusta psychovisual RD, desactiva suavizado de chroma
-preset veryslow  # Máxima compresión al CRF dado
```

**Gotchas críticos:**
1. `d=` y `r=` en los sources `color=` deben coincidir **exactamente** con el video fuente o el grano deriva durante panos.
2. El multiplicador `0.15` oscurece ligeramente la imagen — añadir `eq=brightness=0.02` si es necesario.
3. Velocidad de encode: ~0.7 FPS. Un clip de 45 minutos produce ~17 GB a CRF 12.
4. Para 10-bit: usar `-pix_fmt yuv420p10le` con CRF más bajo para reducir banding.

---

### 42. Nitidez y CAS

```bash
# CAS (Contrast Adaptive Sharpening de AMD) — mejor para 4K
# strength: 0=sin efecto, 1=máximo (rango útil: 0.3-0.7)
ffmpeg -i input_4k.mp4 \
  -vf "cas=strength=0.5" \
  -c:v libx265 -crf 20 -preset slow \
  output_sharpened.mp4

# Unsharp mask (control clásico)
# luma_msize_x:luma_msize_y:luma_amount:chroma_msize_x:chroma_msize_y:chroma_amount
# amount >0=enfoca, <0=desenfoca
ffmpeg -i input.mp4 \
  -vf "unsharp=5:5:1.0:5:5:0.4" \
  -c:v libx264 -crf 20 output.mp4

# Pipeline completo: denoise + upscale 4K + sharpen
ffmpeg -i input_1080p.mp4 \
  -vf "hqdn3d=2:1:4:3,\
       scale=3840:2160:flags=lanczos+accurate_rnd+full_chroma_int,\
       cas=strength=0.5" \
  -c:v libx265 -crf 22 -preset slow \
  -pix_fmt yuv420p10le \
  output_4k.mp4
```

---

## Escalado Cinematográfico

### 43. Escalado Lanczos de alta calidad

```bash
# Upscale 1080p → 4K con flags de máxima precisión
ffmpeg -i input_1080p.mp4 \
  -vf "scale=3840:2160:flags=lanczos+accurate_rnd+full_chroma_int" \
  -c:v libx265 -crf 22 -preset slow \
  output_4k.mp4

# Escalado en cascada (mejor retención de textura, verificado por VMAF)
# Benchmark: Cascade-Lanczos es ~12.89% mejor que bicúbico default
ffmpeg -i input_1080p.mp4 \
  -vf "scale=2560:1440:flags=lanczos,\
       scale=3840:2160:flags=lanczos+accurate_rnd+full_chroma_int" \
  -c:v libx265 -crf 22 -preset slow \
  output_4k_cascade.mp4

# Lanczos con kernel extendido (más nítido, más lento)
ffmpeg -i input.mp4 \
  -vf "scale=3840:2160:flags=lanczos:param0=5" \
  -c:v libx265 -crf 22 output.mp4

# Pipeline con colorspace correcto (para conversiones RGB→YCbCr)
ffmpeg -i input.mov \
  -sws_flags "spline+full_chroma_int+accurate_rnd+full_chroma_inp" \
  -vf "scale=3840:2160:in_color_matrix=bt709:out_color_matrix=bt709" \
  -pix_fmt yuv420p10le \
  -c:v libx265 -crf 22 output.mp4
```

**Tabla de algoritmos de escalado:**
| Algoritmo | Flag | Mejor para |
|-----------|------|-----------|
| Lanczos | `lanczos` | Upscaling a 4K, máxima nitidez |
| Spline | `spline` | Conversiones Y'CbCr, evita ringing |
| Bicubic | `bicubic` | Balance velocidad/calidad |
| Area | `area` | Downscaling sin aliasing |
| Fast bilinear | `fast_bilinear` | Solo previews — nunca en output final |
| Neighbor | `neighbor` | Pixel art, sin suavizado |

**Benchmark de calidad (BD-Rate, métrica VMAF):**
| Método | Calidad relativa |
|--------|-----------------|
| Cascade-Lanczos | Mejor (~12.89% sobre default) |
| Scale con Lanczos | Segundo (~11.24% sobre default) |
| Default bicúbico (-s) | Baseline |
| Cascade fast_bilinear | Peor |

---

## ProRes y Codecs de Masterización

### 44. ProRes con ffmpeg

```bash
# ProRes HQ (perfil 3) — masterización 10-bit
ffmpeg -i input.mov \
  -c:v prores_ks \
  -profile:v 3 \
  -pix_fmt yuv422p10le \
  -vendor apl0 \
  -color_range tv \
  -colorspace bt709 \
  -color_primaries bt709 \
  -color_trc iec61966-2-1 \
  -c:a pcm_s24le \
  output_prores_hq.mov

# ProRes 4444 (perfil 4) — con canal alfa
ffmpeg -i input_rgba.mov \
  -c:v prores_ks \
  -profile:v 4 \
  -pix_fmt yuva444p10le \
  -vendor apl0 \
  -c:a pcm_s24le \
  output_prores4444.mov

# ProRes en macOS con aceleración de hardware (M1+, requiere FFmpeg 5.0+)
# CRÍTICO: NO usar -color_trc iec61966-2-1 con videotoolbox — usar bt709
ffmpeg -i input.mov \
  -c:v prores_videotoolbox \
  -profile:v 3 \
  -pix_fmt yuv422p10le \
  -color_range tv -colorspace bt709 -color_primaries bt709 -color_trc bt709 \
  -c:a pcm_s24le \
  output_prores_hw.mov
```

**Encoders disponibles:**
| Encoder | Descripción |
|---------|-------------|
| `prores` | Legacy, original |
| `prores_ks` | Software, más usado en postproducción |
| `prores_aw` | Software alternativo |
| `prores_videotoolbox` | Hardware macOS M1+, requiere FFmpeg 5+ |

**Perfiles ProRes:**
| Perfil | ID | Chroma | Bitrate 4K@24fps aprox | Uso |
|--------|-----|--------|------------------------|-----|
| proxy | 0 | 4:2:2 | ~220 Mbps | Edición offline |
| lt | 1 | 4:2:2 | ~500 Mbps | Archivo eficiente |
| standard | 2 | 4:2:2 | ~720 Mbps | Producción comercial |
| hq | 3 | 4:2:2 | ~1080 Mbps | Master 10-bit |
| 4444 | 4 | 4:4:4+α | ~1500 Mbps | RGB + Alpha |
| 4444xq | 5 | 4:4:4+α | ~2400 Mbps | VFX máxima fidelidad |

**Gotchas críticos de ProRes:**
- `prores_ks` tiene un tope de 10-bit. El perfil 5 (4444xq) reclama 12-bit pero FFmpeg lo encoda a 10-bit.
- `-vendor apl0` es crítico para compatibilidad con Final Cut Pro y herramientas Apple.
- `prores_metadata` filter NO inyecta metadatos de color de forma confiable — establecer colores directamente en el encode.
- Perfil 5 no ofrece ventaja de bit-depth sobre perfil 4 en FFmpeg actual.

---

### 45. Decodificar ProRes a PNG (sin pérdida)

```bash
# FFmpeg requiere flags explícitos para decodificar ProRes a PNG correctamente
ffmpeg -i input_prores.mov \
  -compression_level 10 \
  -pred mixed \
  -pix_fmt rgba64be \
  -sws_flags "spline+accurate_rnd+full_chroma_int" \
  -frames:v 1 \
  -vf "scale=in_color_matrix=bt709:out_color_matrix=bt709" \
  output_frame.png
# Sin -vf scale con los parámetros de color, FFmpeg no puede leer ProRes correctamente
```

---

## Referencia Rápida

### One-liners cinematográficos

```bash
# Aplicar LUT .cube y exportar a ProRes HQ
ffmpeg -i input.mp4 -vf "lut3d=my.cube" -c:v prores_ks -profile:v 3 -pix_fmt yuv422p10le -vendor apl0 out.mov

# Hald CLUT apply
ffmpeg -i input.mp4 -i grade.png -filter_complex "[0:v][1:v]haldclut" -c:v libx265 -crf 20 out.mp4

# Curvas Photoshop .acv
ffmpeg -i input.mp4 -vf "curves=psfile=grade.acv" -c:v libx264 -crf 20 out.mp4

# HDR10 encode completo (P3-D65)
ffmpeg -i input.mov -c:v libx265 -crf 20 -preset slow -pix_fmt yuv420p10le -color_primaries bt2020 -color_trc smpte2084 -colorspace bt2020nc -x265-params "hdr-opt=1:repeat-headers=1:colorprim=bt2020:transfer=smpte2084:colormatrix=bt2020nc:master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,1):max-cll=1000,400" -c:a copy out_hdr.mp4

# Tone-mapping HDR → SDR (Hable)
ffmpeg -i hdr.mp4 -vf "zscale=t=linear:npl=100,format=gbrpf32le,zscale=p=bt709,tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p" -c:v libx264 -crf 18 out_sdr.mp4

# Quemar subtítulos ASS en 4K (el .ass debe tener PlayResX:3840 PlayResY:2160)
ffmpeg -i 4k.mp4 -vf "ass=subs_4k.ass" -c:v libx265 -crf 20 -pix_fmt yuv420p10le out_subs.mp4

# Transición dissolve entre 2 clips con audio (clip1=10s, trans=1.5s)
ffmpeg -i c1.mp4 -i c2.mp4 -filter_complex "[0:v][1:v]xfade=transition=dissolve:duration=1.5:offset=8.5[v];[0:a][1:a]acrossfade=d=1.5[a]" -map "[v]" -map "[a]" -c:v libx264 -crf 20 -c:a aac out.mp4

# Downmix 5.1 → estéreo profesional (con LFE)
ffmpeg -i input_5_1.mp4 -af "pan=stereo|FL<FL+0.707*FC+0.707*BL+0.5*LFE|FR<FR+0.707*FC+0.707*BR+0.5*LFE" -c:v copy -c:a aac -b:a 256k out_stereo.mp4

# Ensamblar 5.1 desde 6 monos con ac3 640k
ffmpeg -i fl.wav -i fr.wav -i fc.wav -i lfe.wav -i bl.wav -i br.wav -filter_complex "[0:a][1:a][2:a][3:a][4:a][5:a]join=inputs=6:channel_layout=5.1:map=0.0-FL|1.0-FR|2.0-FC|3.0-LFE|4.0-BL|5.0-BR[out]" -map "[out]" -c:a ac3 -b:a 640k out.ac3

# Aberración cromática (VHS)
ffmpeg -i input.mp4 -vf "rgbashift=rh=-6:gh=6" -pix_fmt yuv420p -c:v libx264 -crf 20 out.mp4

# Upscale 1080p → 4K con grano
ffmpeg -i input.mp4 -vf "scale=3840:2160:flags=lanczos+accurate_rnd,cas=strength=0.5,noise=c0s=8:c0f=t+u" -c:v libx265 -crf 22 -preset slow -pix_fmt yuv420p10le out_4k.mp4

# Xfade custom con thread safety
ffmpeg -filter_complex_threads 1 -i c1.mp4 -i c2.mp4 -filter_complex "[0:v][1:v]xfade=transition=custom:duration=1:offset=9:expr='st(0,P^3);A*(1-ld(0))+B*ld(0)'" -c:v libx264 out.mp4
```

### Errores comunes y soluciones

```bash
# ERROR: "lut3d: No such file or directory"
# → Usar ruta absoluta al archivo .cube
ffmpeg -i input.mp4 -vf "lut3d=file=/absolute/path/to/my.cube" output.mp4

# ERROR: Subtítulos ASS pixelados en 4K
# → PlayResX/PlayResY en el .ass no coinciden con la resolución del video
# Editar el .ass: PlayResX: 3840 / PlayResY: 2160

# ERROR: xfade con expresiones custom produce output corrupto
# → Usar -filter_complex_threads 1 cuando el expr usa st()/ld()
ffmpeg -filter_complex_threads 1 -i c1.mp4 -i c2.mp4 -filter_complex "[0:v][1:v]xfade=transition=custom:expr='st(0,P);...'" out.mp4

# ERROR: Downmix 5.1 → stereo pierde los bajos
# → -ac 2 elimina el LFE. Usar pan con +0.5*LFE explícito
ffmpeg -i input_5_1.mp4 -af "pan=stereo|FL<FL+0.707*FC+0.707*BL+0.5*LFE|FR<FR+0.707*FC+0.707*BR+0.5*LFE" ...

# ERROR: "join: unconnected input"
# → inputs=N no coincide con el número de -i. Verificar que inputs=6 para 5.1

# ERROR: HDR metadata no aparece en output
# → Falta -pix_fmt yuv420p10le (obligatorio) o algún flag -color_*
# Verificar: ffprobe -show_streams -show_entries stream=color_transfer,color_primaries output.mp4

# ERROR: prores_videotoolbox falla con color_trc iec61966-2-1 (sRGB)
# → videotoolbox no soporta sRGB TRC — usar -color_trc bt709

# ERROR: Colores incorrectos al aplicar Hald CLUT
# → El .png fue editado con filtros espaciales (blur/sharpen) — regenerar desde haldclutsrc
# O: el PNG no es nivel 8 (512×512 px) — verificar dimensiones

# ERROR: "pan: output channel map does not exist"
# → Canal incorrecto. Para 5.1: FL FR FC LFE BL BR. Para 7.1 añadir SL SR

# ERROR: Grano de película deriva durante panos
# → Framerate del source color= no coincide exactamente con el video fuente
# Usar: color=black:r=FRAMERATE_EXACTO (ej: r=24000/1001 para 23.976)
```

---

*Documento generado: 2026-05-12 | Fuentes: 13 referencias verificadas | Complementa: ffmpeg-reference | Versión: FFmpeg 7.x*
