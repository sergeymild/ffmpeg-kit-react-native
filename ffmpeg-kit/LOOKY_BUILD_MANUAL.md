# LOOKY FFmpeg-Kit Build Manual

This document provides build instructions for ffmpeg-kit used in the LOOKY app.

---

## What LOOKY Uses

The LOOKY app uses FFmpeg for video processing with the following features:

### Video Codecs
- **H.264 encoding** via libx264 (`-c:v libx264`)
- **VP8/VP9** decoding for WebM video support
- **AV1** decoding for modern video formats
- **HEVC/H.265** decoding for HDR video input

### Audio Codecs
- **AAC** encoding/decoding (built-in)
- **MP3** encoding via LAME
- **Vorbis** for WebM audio

### Image Formats
- **WebP** for sticker/overlay support
- **JPEG/PNG/GIF** (built-in)

### Filters
- **zscale** - HDR scaling and tonemapping (requires zimg)
- **tonemap** - HDR to SDR conversion
- **scale, overlay, pad, rotate** - Video transformations
- **palettegen, paletteuse** - GIF optimization
- **amix, volume** - Audio mixing

### Network
- **HTTPS/TLS** support via OpenSSL

---

## Android Build

Run from the `ffmpeg-kit` directory:

```bash
./android.sh \
  --disable-x86-64 \
  --disable-x86 \
  --disable-arm-v7a-neon \
  --enable-gpl \
  --enable-x264 \
  --enable-libvpx \
  --enable-zimg \
  --enable-lame \
  --enable-libaom \
  --enable-openssl \
  --enable-libwebp \
  --enable-libvorbis
```

### Option Explanations

| Option | Why It's Needed |
|--------|-----------------|
| `--disable-x86-64` | Skip Intel 64-bit emulator builds - not needed for production |
| `--disable-x86` | Skip Intel 32-bit emulator builds - not needed for production |
| `--disable-arm-v7a-neon` | Skip 32-bit ARM builds - modern devices use arm64-v8a |
| `--enable-gpl` | Required for GPL-licensed libraries (x264) |
| `--enable-x264` | H.264 video encoding - primary output codec |
| `--enable-libvpx` | VP8/VP9 codec - WebM video support |
| `--enable-zimg` | Enables `zscale` filter for HDR tonemapping |
| `--enable-lame` | MP3 audio encoding |
| `--enable-libaom` | AV1 codec - modern video format support |
| `--enable-openssl` | HTTPS/TLS for network requests |
| `--enable-libwebp` | WebP image format for stickers/overlays |
| `--enable-libvorbis` | Vorbis audio codec for WebM |

### Output Architecture

This builds only for **arm64-v8a** (64-bit ARM), which covers all modern Android devices.

---

## iOS Build

Run from the `ffmpeg-kit` directory:

```bash
./ios.sh \
  --enable-gpl \
  --enable-x264 \
  --enable-libvpx \
  --enable-zimg \
  --enable-lame \
  --enable-libaom \
  --enable-openssl \
  --enable-libwebp \
  --enable-libvorbis \
  --xcframework
```

### Option Explanations

| Option | Why It's Needed |
|--------|-----------------|
| `--enable-gpl` | Required for GPL-licensed libraries (x264) |
| `--enable-x264` | H.264 video encoding - primary output codec |
| `--enable-libvpx` | VP8/VP9 codec - WebM video support |
| `--enable-zimg` | Enables `zscale` filter for HDR tonemapping |
| `--enable-lame` | MP3 audio encoding |
| `--enable-libaom` | AV1 codec - modern video format support |
| `--enable-openssl` | HTTPS/TLS for network requests |
| `--enable-libwebp` | WebP image format for stickers/overlays |
| `--enable-libvorbis` | Vorbis audio codec for WebM |
| `--xcframework` | Build as XCFramework for modern Xcode integration |

### Output Architectures

By default, iOS builds for:
- **arm64** - All modern iPhones/iPads
- **arm64-simulator** - Apple Silicon Mac simulators
- **x86-64** - Intel Mac simulators (can disable with `--disable-x86-64` if not needed)

---

## Troubleshooting

### Library Build Failures

If a specific library fails to build (e.g., corrupted download, incomplete source), use the `--redownload-` flag to force a fresh download:

```bash
# Syntax
--redownload-<library_name>

# Examples
--redownload-x264        # Re-download x264 source
--redownload-libvpx      # Re-download libvpx source
--redownload-zimg        # Re-download zimg source
--redownload-lame        # Re-download lame source
--redownload-libaom      # Re-download libaom source
--redownload-openssl     # Re-download openssl source
--redownload-libwebp     # Re-download libwebp source
--redownload-libvorbis   # Re-download libvorbis source
```

#### Full Android Example with Redownload

```bash
./android.sh \
  --disable-x86-64 \
  --disable-x86 \
  --disable-arm-v7a-neon \
  --enable-gpl \
  --enable-x264 \
  --enable-libvpx \
  --enable-zimg \
  --enable-lame \
  --enable-libaom \
  --enable-openssl \
  --enable-libwebp \
  --enable-libvorbis \
  --redownload-x264
```

### Other Useful Flags

| Flag | Purpose |
|------|---------|
| `--reconf-<library>` | Force reconfigure of a library |
| `--rebuild-<library>` | Force rebuild of a library (keeps source) |
| `--force` or `-f` | Force rebuild of all libraries |
| `--no-archive` | Skip creating the final AAR/framework |

### Checking Build Logs

Build output is saved to `build.log` in the ffmpeg-kit directory. Check this file for detailed error information:

```bash
tail -500 build.log
```

---

## Built-in FFmpeg Features (No External Library Needed)

These are included automatically and don't require `--enable` flags:

- **AAC** audio encoder/decoder
- **H.264/HEVC** decoders
- **GIF/PNG/JPEG** codecs
- **MP4/MOV/GIF** muxers and demuxers
- **scale, overlay, fps, rotate, pad** filters
- **amix, volume, aresample** audio filters
- **palettegen, paletteuse** GIF filters
- **tonemap** HDR filter

---

## Build Output

After a successful build, the compiled library is available in:

```
ffmpeg-kit/prebuilt/
```

The latest build should be copied to `ffmpeg-kit-react-native/android/libs/com/arthenica/ffmpeg-kit-full-gpl/6.0-2/ffmpeg-kit-full-gpl-6.0-2.aar` for it to be used in target app.

---

## Library Size Notes

This custom build is significantly smaller than `--full` because it only includes necessary libraries:

| Build Type | Approximate Size |
|------------|------------------|
| `--full --enable-gpl` | ~50-60 MB |
| LOOKY custom build | ~20-25 MB |
