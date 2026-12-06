# Audio Box

Offline 48 kHz neural audio restoration desktop application and public release portal.

Website: [https://iamdvincci.github.io/audiobox-downloads/](https://iamdvincci.github.io/audiobox-downloads/)

## Downloads

Latest installers are hosted on [GitHub Releases](https://github.com/iamDVincci/audiobox-downloads/releases):

- **Windows Installer (.exe)** (`v0.1.0`, 198.59 MB): [`AudioBox-0.1.0-windows-x64-setup.exe`](https://github.com/iamDVincci/audiobox-downloads/releases/latest/download/AudioBox-0.1.0-windows-x64-setup.exe)
- **Windows Portable (.zip)** (`v0.1.0`, 260.18 MB): [`AudioBox-0.1.0-windows-x64-portable.zip`](https://github.com/iamDVincci/audiobox-downloads/releases/latest/download/AudioBox-0.1.0-windows-x64-portable.zip)
- **macOS (.dmg)**: Track upcoming builds on [Releases](https://github.com/iamDVincci/audiobox-downloads/releases)

### SHA-256 Checksums (`v0.1.0`)

```text
88930809dd4b4a7d269be142a62739e9d5bf400c8033e557936c838bc879a9e8  AudioBox-0.1.0-windows-x64-setup.exe
7f58f9bfa6e5dbaf7cdc883db0b529ab8e9bba8cb2fa5643e6cd127e89f2c14c  AudioBox-0.1.0-windows-x64-portable.zip
```

## Pipeline

Audio Box runs a multi-stage 48 kHz offline speech restoration pipeline locally on your machine using ONNX Runtime and bundled DSP weights:

- **S0–S1 — Ingest & Loudness Analysis:** Decodes audio, probes sample rate and channel layout, and computes baseline loudness/SNR telemetry.
- **S2–S3 — DPDFNet Denoise & Restore:** Dual-path neural denoising and spectral restoration to suppress steady background noise, hum, and broadband hiss.
- **S4 — WPE Neural Dereverb:** Weighted Prediction Error dereverberation to tighten room echo and early/late reflections.
- **S5 — LavaSR 48 kHz Bandwidth Extension:** Reconstructs high-frequency harmonic detail up to 48 kHz studio bandwidth.
- **S6–S7 — Studio Vocal & R128 Finishing:** De-essing, warm presence shaping, true-peak limiting, and EBU R128 loudness normalization (e.g., `-16.0 LUFS` for podcast/broadcast presets).
- **S8 — Lossless / Studio Export:** Exports restored 48 kHz WAV/audio alongside before/after comparison metrics.

## Installation

### Windows (`AudioBox-0.1.0-windows-x64-setup.exe` or `.zip`)

1. Download either the setup installer (`AudioBox-0.1.0-windows-x64-setup.exe`) or the portable archive (`AudioBox-0.1.0-windows-x64-portable.zip`).
2. Verify the SHA-256 checksum in PowerShell if desired:
   ```powershell
   Get-FileHash -Algorithm SHA256 .\AudioBox-0.1.0-windows-x64-setup.exe
   ```
3. Because the binary is unsigned, Windows Defender SmartScreen may display a prompt on first launch: click **More info**, then **Run anyway**.
4. For the portable build, extract the ZIP folder and launch `Audio Box.exe`. Everything runs 100% offline with zero telemetry or cloud uploads.

### macOS (when `.dmg` builds are published)

If macOS Gatekeeper warns on an unsigned `.dmg` or app bundle, clear the quarantine attribute after moving `Audio Box.app` to `/Applications`:

```bash
xattr -dr com.apple.quarantine "/Applications/Audio Box.app"
```
