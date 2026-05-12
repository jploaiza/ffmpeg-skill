# ffmpeg-skill

A comprehensive FFmpeg reference library focused on maximum perceptual quality encoding and advanced cinematographic post-production — structured for use as Claude Code context in AI-assisted video production workflows.

## What's inside

### `docs/ffmpeg-reference.md`

A 1,400+ line, 58 KB reference covering 30 topics from basic to expert level, extracted directly from the [official FFmpeg documentation](https://ffmpeg.org/documentation.html).

| Level | Topics |
|-------|--------|
| **Basic** | Format conversion, remuxing, ffprobe inspection, core flags, precise seeking |
| **Medium** | H.264/H.265 tuning, AAC quality, lossless audio, essential video/audio filters |
| **Advanced** | AV1, VP9, two-pass encoding, VideoToolbox (macOS), HDR passthrough & tone-mapping, filter_complex, grain preservation, subtitles |
| **Expert** | Perceptual tuning (psy-rd, aq-strength, mbtree), VBR/CBR/CRF/CQP decision guide, VMAF measurement, VMAF-guided encoding, mezzanine formats (ProRes 4444/XQ, DNxHR HQX), scene detection, threading, HLS/DASH adaptive streaming, concat without re-encoding, restoration filters, debugging & analysis |
| **Quick Reference** | CRF tables by codec and use case, preset benchmark table, 20 annotated one-liners, common errors + exact fixes, production-critical flags |

---

### `docs/ffmpeg-cinematic.md`

A 1,569-line advanced cinematographic post-production reference covering professional color grading, HDR mastering, animated subtitles, cinematic transitions, and multichannel audio. Sourced from 13 verified technical references including ASWF Encoding Guidelines, FFmpeg wiki, Aegisub ASS spec, and codec engineering handbooks.

| Topic | Coverage |
|-------|----------|
| **LUTs & Color Grading** | `lut3d` (.cube, .3dl, .spi3d, .mga, .csp, .dat, .m3d), `haldclut` (Hald CLUT PNG round-trip), partial LUT intensity blend, `curves` with presets and .acv files |
| **HDR Mastering** | HDR10 full metadata pipeline (master-display chromaticity ×50000, luminance ×0.0001), HDR10+ with `hdr10plus_tool`, HLG broadcast, Dolby Vision (RPU file), Tone-mapping HDR→SDR (Hable/Mobius/ACES/Reinhard) |
| **Subtítulos ASS** | Complete ASS/SSA format spec: all override tags (`\fax`/`\fay` shear, `\xbord`/`\ybord`/`\xshad`/`\yshad`, `\be` vs `\blur`, `\1c`–`\4c` colors, `\1a`–`\4a` alpha, drawing mode `\p1`), karaoke tags (`\k`/`\K`/`\kf`/`\ko` in centiseconds), 3D movement, glow effects, boolean fields as `-1` |
| **Transiciones xfade** | All 58 named transitions (IDs 0–57) with complete numbered table, custom expression variables (X/Y/W/H/A/B/PLANE/P), thread safety (`-filter_complex_threads 1` for `st()`/`ld()`) |
| **Audio Multicanal** | `join`, `channelsplit`, `channelmap`, `pan` with `<` normalized gains, ITU fold-down (0.707 coefficient), 30+ channel name reference, all layouts mono→22.2, `sofalizer` HRTF binaural, `aphasemeter`, LFE volume adjustment, dual-audio MKV |
| **Grano & Textura** | Organic film grain via `geq` + deflate + dilation + eq + scale with luminance bell-curve mask, unsharp, vintage effects (`rgbashift`, chromakey, `colorchannelmixer`, blend screen/overlay) |
| **Escalado Cinematográfico** | `sws_flags` complete reference (accurate_rnd, full_chroma_int, full_chroma_inp, bitexact, sws_dither, param0/Lanczos kernel), cascade-Lanczos methodology (~12.89% BD-Rate improvement) |
| **ProRes & Masterización** | All 4 encoders (prores, prores_ks, prores_aw, prores_videotoolbox), profile matrix, decode-to-PNG exact flags, videotoolbox sRGB TRC gotcha |
| **Common Errors** | 10 documented error patterns with exact fixes |

---

## Usage with Claude Code

Add `docs/ffmpeg-reference.md` for encoding quality work:

```
Use docs/ffmpeg-reference.md as the reference for all FFmpeg commands in this project.
```

Add `docs/ffmpeg-cinematic.md` for post-production / color / HDR / audio work:

```
Use docs/ffmpeg-cinematic.md as the reference for LUTs, HDR, ASS subtitles, xfade transitions, and multichannel audio.
```

Or reference both for full coverage:

```
Based on ffmpeg-reference.md and ffmpeg-cinematic.md, how do I...
```

## Key equivalences: FFmpeg vs Adobe Premiere

| Premiere setting | FFmpeg equivalent |
|---|---|
| ProRes 422 HQ export | `-c:v prores_ks -profile:v 3 -pix_fmt yuv422p10le` |
| ProRes 4444 export | `-c:v prores_ks -profile:v 4 -pix_fmt yuva444p10le` |
| H.264 High Quality VBR | `-c:v libx264 -crf 16 -preset veryslow` |
| H.265 High Quality | `-c:v libx265 -crf 18 -preset slow -tag:v hvc1` |
| Maximum Render Quality | `scale=flags=lanczos` + psy-rd params |
| Audio PCM 24-bit | `-c:a pcm_s24le` |
| Audio AAC max quality | `-c:a libfdk_aac -vbr 5` |

## Quick start examples

### Quality encoding (`ffmpeg-reference.md`)

```bash
# Master archive (ProRes HQ — Premiere-compatible)
ffmpeg -i input.mp4 \
  -c:v prores_ks -profile:v 3 -pix_fmt yuv422p10le -vendor apl0 \
  -c:a pcm_s24le \
  master.mov

# Web delivery — maximum quality H.264
ffmpeg -i input.mp4 \
  -c:v libx264 -crf 16 -preset veryslow -tune film \
  -pix_fmt yuv420p -movflags +faststart \
  -c:a libfdk_aac -vbr 5 \
  output.mp4

# VMAF quality measurement
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -lavfi "[0:v][1:v]libvmaf=log_path=vmaf.json:log_fmt=json:n_threads=8" \
  -f null /dev/null
```

### Cinematographic post-production (`ffmpeg-cinematic.md`)

```bash
# Apply LUT with partial intensity (70%)
ffmpeg -i input.mp4 \
  -filter_complex \
    "[0:v]split[orig][tolut];\
     [tolut]lut3d=file=film_look.cube[luted];\
     [orig][luted]blend=all_expr='A*0.3+B*0.7'" \
  -c:v libx264 -crf 18 output.mp4

# HDR10 full metadata encode
ffmpeg -i input_hdr.mov \
  -c:v libx265 -crf 18 -preset slow -pix_fmt yuv420p10le \
  -color_primaries bt2020 -color_trc smpte2084 -colorspace bt2020nc \
  -x265-params "hdr-opt=1:repeat-headers=1:\
    master-display=G(13250,34500)B(7500,3000)R(34000,16000)WP(15635,16450)L(10000000,50):\
    max-cll=1000,400" \
  -c:a copy output_hdr10.mp4

# 5.1 → stereo downmix (ITU-standard fold-down)
ffmpeg -i input_5_1.mp4 \
  -af "pan=stereo|FL<FL+0.707*FC+0.707*BL+0.5*LFE|FR<FR+0.707*FC+0.707*BR+0.5*LFE" \
  -c:v copy output_stereo.mp4

# xfade transition between two clips
ffmpeg -i clip1.mp4 -i clip2.mp4 \
  -filter_complex "[0:v][1:v]xfade=transition=dissolve:duration=1:offset=4" \
  output.mp4

# Organic film grain overlay
ffmpeg -i input.mp4 \
  -filter_complex \
    "color=black:size=1920x1080:r=24,geq=lum='128+60*sin(X/10)*sin(Y/10+T*3)':cb=128:cr=128[grain];\
     [0:v][grain]blend=all_mode=overlay:all_opacity=0.08" \
  -c:v libx264 -crf 18 output_grain.mp4
```

## Claude Code / Ruflo integration

This project is initialized with [Ruflo](https://github.com/ruvnet/ruflo) (claude-flow v3). The `.mcp.json` configures the MCP server with:

- `agent_spawn`, `swarm_init` — multi-agent orchestration
- `memory_store`, `memory_search` — semantic vector search
- `hooks_route` — intelligent task routing

To activate the MCP server:
```bash
ruflo mcp start
ruflo mcp tools   # list all 40+ available tools
```

## Reference sources

### `ffmpeg-reference.md`
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [FFmpeg CLI Reference](https://ffmpeg.org/ffmpeg.html)
- [FFmpeg Codecs](https://ffmpeg.org/ffmpeg-codecs.html)
- [FFmpeg Filters](https://ffmpeg.org/ffmpeg-filters.html)

### `ffmpeg-cinematic.md`
- [ASWF Encoding Guidelines](https://wiki.aswf.io/display/PRJFAH/Encoding+Guidelines)
- [FFmpeg Wiki — Xfade](https://trac.ffmpeg.org/wiki/Xfade)
- [FFmpeg Wiki — AudioChannelManipulation](https://trac.ffmpeg.org/wiki/AudioChannelManipulation)
- [Aegisub ASS Subtitle Format Specification](http://docs.aegisub.org/3.2/ASS_Tags/)
- [Gabor Heja — Hald CLUT in FFmpeg](https://gabor.heja.hu/blog/2020/04/26/using-hald-clut-in-ffmpeg/)
- [codecalamity.com — FFmpeg Engineering Handbook](https://codecalamity.com)
- [xfade-easing — Custom xfade expressions (GitHub)](https://github.com/scriptituk/xfade-easing)

## License

MIT
