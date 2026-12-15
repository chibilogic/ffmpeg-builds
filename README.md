# ffmpeg-builds

Reproducible, **LGPL-only** builds of [FFmpeg](https://ffmpeg.org/), published as shared libraries for use by
Chibilogic audio applications. The applications load the libraries dynamically and keep them as separate, replaceable
files.

The repository holds the documentation and licence texts. The binaries and the matching sources are attached to each
**GitHub release**.

## What is built

- **Upstream:** the unmodified FFmpeg release tarball, verified against its upstream signature. No source patches are
  applied.
- **Libraries:** `avutil`, `avcodec`, `avformat` and `swresample`, shared only. No programs, no `avdevice`,
  `avfilter` or `swscale`, no network code, and no hardware or external library auto-detection.
- **Licence switches:** `--disable-gpl --disable-nonfree --disable-version3`. The resulting libraries are therefore
  under the GNU Lesser General Public License, version 2.1 or later.
- **Profile `p3`:** a decode-only component set for audio playback and analysis.
  - Decoders: `mp3float`, `alac`, `flac`, `vorbis`, and PCM (`u8`, `s8`, `s16le/be`, `s24le/be`, `s32le/be`,
    `f32le/be`, `f64le/be`).
  - Demuxers: `mp3`, `mov` (MP4 / M4A), `wav`, `flac`, `ogg`, `aiff`.
  - Parsers: `mpegaudio`, `flac`.
  - Protocol: `file` only. No encoders, muxers or bitstream filters; no AAC or WMA.

## Releases

Each release is tagged `ffmpeg-<ffmpeg version>-<profile>` and carries one archive per target and the
corresponding source:

| Asset | Content |
|---|---|
| `ffmpeg-<version>-<profile>-<target>.tar` | The build: `artifact/` with `bin/` (DLLs), `lib/` (MSVC and mingw import libraries, `.def` files), `def/`, `include/`, `licenses/` (FFmpeg's licence texts and the mingw-w64 runtime licence), `BUILDINFO.txt` (the exact configure line and toolchain versions) and `FINALIZE-W1.txt` (how the MSVC import libraries were made), plus `artifact.manifest` (the SHA-256 of every file). |
| `ffmpeg-<version>-<profile>-corresponding-source.tar` | The LGPL corresponding source: the upstream tarball, its signature and FFmpeg's signing key, the build scripts, a test program and the build records; see its `README.txt`. |

The SHA-256 of both assets is given in the release notes.

| Release | FFmpeg | Target | Status |
|---|---|---|---|
| `ffmpeg-8.0.3-p3` | 8.0.3 | Windows x64 (mingw-w64 GCC cross-build; MSVC import libraries) | published |

## Verifying a download

```sh
sha256sum ffmpeg-8.0.3-p3-W1.tar ffmpeg-8.0.3-p3-corresponding-source.tar
```

Compare the output with the SHA-256 values in the release notes. Applications built against these releases pin
the asset's SHA-256. A build fails if the downloaded file differs.

## Rebuilding from source

The corresponding-source archive contains everything needed; its `README.txt` gives the exact steps:
1. `ffmpeg_fetch.sh` checks the upstream tarball, its signature and FFmpeg's key against pinned values and unpacks
   the source.
2. `ffmpeg_build.sh` configures with the line recorded in `BUILDINFO.txt` and builds.

For `W1` the build is a cross-compile with `x86_64-w64-mingw32-gcc`. The MSVC import libraries (`*.lib`) are then
generated from the `.def` files with `ffmpeg_finalize_msvc.py` (`lib.exe /def:<name>.def /machine:x64 /Brepro`).
That step does not change the DLLs.

## Licence

- FFmpeg is free software. The libraries in these releases are licensed under the
  **GNU Lesser General Public License v2.1 or later**; see [`COPYING.LGPLv2.1`](COPYING.LGPLv2.1) and FFmpeg's own
  `LICENSE.md` inside the source tarball.
- FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project. These builds are not produced or
  endorsed by the FFmpeg project.
- The documentation in this repository is provided under the same licence.

If you received these libraries as part of an application, you may replace them with your own build of the same
FFmpeg version, made from the corresponding source above.
