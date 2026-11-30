# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/), and the project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.0] - 2026-11-30

### Added
- `Model Bypass` control: takes the NAM model out of the chain while keeping the gate,
  tone stack and cab IR. The GUI's MODEL row gets an Active/Bypassed toggle like the IR row.
  A bypassed or absent model reports zero latency to the host.

### Fixed
- Audio dropouts on hosts that stall the audio thread on parameter or latency changes:
  - Latency changes are reported to the host from the loader thread, never from `run()`.
  - Meters are output-only (no longer automatable) and are published at ~30 Hz instead of
    every block.
  - Replaced models and IRs are handed back through a ring of retire slots, so the audio
    thread never frees anything inline.
- CPU spikes as signals decay to silence: denormals are flushed to zero for the duration
  of the audio callback (x86 and aarch64), and the host's FPU settings are restored on exit.

## [0.3.0] - 2026-06-06

### Added
- `Quality` control for slimmable models (e.g. slimmable WaveNets): trades fidelity for CPU,
  applied off the audio thread. No effect on non-slimmable models.
- Resizable GUI window (uniform scaling, aspect ratio preserved).
- Knob interaction: double-click resets to default, scroll-wheel adjusts.

## [0.2.0] - 2026-06-06

Matches the reference NAM plugin's signal chain.

### Added
- Noise gate (trigger reads the input; gain is applied after the model).
- 3-band tone stack: Bass (low shelf, 150 Hz), Mid (peaking, 425 Hz), Treble (high shelf, 1800 Hz).
- Calibrated output mode and per-model input-level calibration (`Input Calibration`, dBu).
- Functional test suite (`chain_test`) covering the tone stack and noise gate.

### Changed
- Output mode now offers Raw / Normalized / Calibrated.

## [0.1.0] - 2026-06-05

First release: a Linux NAM player with a GUI.

### Added
- Neural amp inference via NeuralAmpModelerCore, validated bit-identical to the upstream `render` tool.
- Automatic host↔model sample-rate conversion.
- Real-time-safe background loading of models and IRs with lock-free hand-off.
- Cabinet IR loader, DC blocker, input/output gain, and Raw/Normalized output modes.
- Custom NanoVG GUI with model/IR file pickers, knobs, and I/O meters.
- LV2, CLAP, VST3, and standalone JACK builds from a single codebase.
- Factory presets, Arch `PKGBUILD`, CPU-headroom benchmark, and CI.
