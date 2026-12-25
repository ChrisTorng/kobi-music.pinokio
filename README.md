# Kobi Music Toolkit for Pinokio

![Project preview](docs/project-preview.webp)

Actual MIDI quantization results using synthetic test data.

Independent local web UI, CLI and API using Dettato and Copista/Copisteria. Recordings, scores and outputs stay on your machine.

| Workflow | Input → Output |
| --- | --- |
| Transcribe | Audio → performance MIDI, timing suggestions, optional notation/audio. |
| Scan | Staff notation PDF/image → MusicXML, annotated readings, MIDI. |
| Quantize | MIDI → grid-aligned MIDI and optional notation. |
| Convert | MusicXML, MuseScore or MIDI → score/MIDI. |
| Render | Score or MIDI → WAV, FLAC, MP3. |

## Install

In Pinokio, Download from URL: https://github.com/ChrisTorng/kobi-music.pinokio. Select **Install → Start**. Requires Pinokio development bundle (Node, Git, uv, FFmpeg); Python 3.12 and PyTorch run in a private environment. Install MuseScore Studio for native score formats and MIDI-to-MusicXML; set `KOBI_MUSESCORE` for a custom path. Default SoundFont is MuseScore General; optional Kobi Microscopic, uploaded or public HTTPS SF2/SF3.

Performance MIDI preserves actual time, not inferred musical BPM. Use BPM/downbeat or absolute quarter-note beat times for quantization. Notation output requires review; numbered notation, lyric OCR and repeat inference from recordings are not supported.

## CLI and API

```sh
kobi-music transcribe recording.wav -o takes
kobi-music scan score.pdf -o scanned --render
kobi-music quantize performance.mid -o score --bpm 135 --meter 4/4 --downbeat 1.78 --sheet
kobi-music convert score.mscz -o exports
kobi-music render score.musicxml -o listen --soundfont-bank kobi-microscopic
```

Use `app/.venv` binaries. HTTP API: `/docs`, `/openapi.json`, `/v1/capabilities`, `/v1/options-schema`, `POST /v1/jobs` (multipart task/file/options), status and file endpoints under `/v1/jobs/{id}`. Use the loopback URL displayed by Pinokio.

[Upstream model notes](UPSTREAM.md) · [MuseScore General SoundFont](https://ftp.osuosl.org/pub/musescore/soundfont/MuseScore_General/) · [Kobi GM banks and attribution](https://kobi.music/research/a-general-midi-bank-in-20mb).

[MIT License](LICENSE) covers original launcher/glue/documentation only; upstream libraries, weights and SoundFonts retain their own licenses.
