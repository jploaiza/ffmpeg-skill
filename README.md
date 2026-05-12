# ffmpeg-skill

A comprehensive FFmpeg reference library focused on maximum perceptual quality encoding — structured for use as Claude Code context in AI-assisted video production workflows.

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

## Usage with Claude Code

Add this to your Claude session as context:

```
Use docs/ffmpeg-reference.md as the reference for all FFmpeg commands in this project.
```

Or reference it directly when asking questions:

```
Based on the ffmpeg-reference.md, how do I encode for maximum quality comparable to Adobe Premiere?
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

# HDR10 passthrough (HEVC 10-bit)
ffmpeg -i input_hdr.mov \
  -c:v libx265 -crf 20 -preset slow \
  -pix_fmt yuv420p10le \
  -color_primaries bt2020 -color_trc smpte2084 -colorspace bt2020nc \
  -x265-params "hdr-opt=1:repeat-headers=1" \
  -c:a copy \
  output_hdr.mp4

# VMAF quality measurement
ffmpeg -i encoded.mp4 -i reference.mp4 \
  -lavfi "[0:v][1:v]libvmaf=log_path=vmaf.json:log_fmt=json:n_threads=8" \
  -f null /dev/null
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

- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [FFmpeg CLI Reference](https://ffmpeg.org/ffmpeg.html)
- [FFmpeg Codecs](https://ffmpeg.org/ffmpeg-codecs.html)
- [FFmpeg Filters](https://ffmpeg.org/ffmpeg-filters.html)

## License

MIT
