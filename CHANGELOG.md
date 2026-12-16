# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.3] - 2026-12-16

### Changed

- **deps:** gg v0.52.10 → v0.52.12 (GPOS/GSUB layout tables parsed once per font, glyph-mask text keeps its atlas pages — #581, by @grant-pairti; carries wgpu v0.35.12 — GLES `CopyTextureToBuffer` gogpu/wgpu#518, Metal point-list gogpu/wgpu#521 — by @samyfodil; goffi v0.6.10, webgpu v0.6.2 indirect); gpucontext v0.32.2 → v0.32.3; gputypes v0.9.3

## [0.2.2] - 2026-12-15

### Changed

- **deps:** gg v0.52.5 → v0.52.10; gpucontext v0.32.2, gputypes v0.9.3
- Requires Go 1.27 or newer (was Go 1.25).
- CI: test suite on the stable Go release plus `test-minimum` on the go.mod floor, `GOTOOLCHAIN: local`, and a README/go.mod Go-version parity check behind a single "Required checks" gate.

## [0.2.1] - 2026-08-26

### Changed

- **deps:** gg v0.52.3 → v0.52.5 (raster device scale fix, recording DrawStringAnchored anchor fix)

## [0.2.0] - 2026-08-25

### Fixed

- **PDF page dimensions** (#3, @besmpl) — `Begin` now honors requested width/height instead of hardcoded values
- **Document page preservation** (#4, @besmpl) — pages are no longer lost during playback
- **PDF y-axis transform** (#2, @besmpl) — corrected coordinate system to match gg's top-left origin
- **Normalized color preservation** (#1, @besmpl) — floating-point colors now map correctly to PDF color space
- **Path API migration** — updated from `Path.Elements()` to `Path.Iterate()` for gg v0.52.3 compatibility

### Changed

- **deps:** gg v0.23.0 → v0.52.3, gpucontext v0.28.0, gputypes v0.5.2

[0.2.0]: https://github.com/gogpu/gg-pdf/releases/tag/v0.2.0

## [0.1.0] - 2026-02-03

### Added

- **PDF Backend** for gg's recording system
  - `Backend` — implements `recording.Backend`, `recording.WriterBackend`, `recording.FileBackend`
  - Auto-registration via blank import (`import _ "github.com/gogpu/gg-pdf"`)
  - Solid color fills and strokes
  - Linear and radial gradients
  - Path operations (fill, stroke, clip)
  - Transformations (matrix)
  - Stroke styles (width, cap, join, dash patterns)
  - State management (Save/Restore)

- **Multi-page Document Support**
  - `Document` — multi-page PDF document
  - `NewPage(width, height)` — add pages with custom dimensions
  - `SetTitle`, `SetAuthor`, `SetSubject`, `SetKeywords` — document metadata

- **Project Infrastructure**
  - LICENSE (MIT)
  - CONTRIBUTING.md
  - CODE_OF_CONDUCT.md
  - SECURITY.md
  - GitHub Actions CI (build, test, lint on Linux/macOS/Windows)
  - golangci-lint configuration

### Notes

- Uses [gxpdf](https://github.com/nicholasq/gxpdf) for PDF generation
- Sweep gradients fallback to first stop color (PDF limitation)
- Text uses Helvetica font only (custom font support planned)
- Clipping cannot be cleared (use Save/Restore instead)
- Part of the [gogpu](https://github.com/gogpu) ecosystem

[0.1.0]: https://github.com/gogpu/gg-pdf/releases/tag/v0.1.0
