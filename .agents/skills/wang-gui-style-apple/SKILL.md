---
name: wang-gui-style-apple
description: Apply original compact Apple-inspired light/dark native chrome to Wang GUI editors using semantic themes, rounded panels, buttons, exact-ID segmented controls, visual text fields and toggles. Use for Wang GUI styling and theme verification, not for web CSS or native OS replacement.
---

# Wang GUI Style Apple

Import the package as `apple` and the base GUI as `gui`. Read [API contracts](../../../docs/API.md) for exact bounds, theme fields and examples. Keep the consumer's direct GUI dependency at the exact same reviewed commit as the style package lock; a moving or independently pinned `Ui` source may be incompatible. Use `apple.Dark()` or `apple.Light()` and semantic colors, not copied Apple OS art, fonts, images or logos.

Compose existing layout with `Panel`, `Toolbar`, `TitleBar` (application chrome, actual OS controls remain native), `Button`/`IconButton`, `Segmented` or `SegmentedIds`, `TextField`, `Toggle`, `RoundedRect`, `FocusRing`. `SegmentedIds` is required when a consumer already has stable semantic action/debug IDs; do not register duplicate overlay hits. Disabled controls draw but register no hit. App owns selection, focus/input, caret/IME and validation; do not claim styled text fields implement an input engine. Preserve existing hierarchy/timeline and use `CanvasEven/Odd` for preview backgrounds. Colors are RGB24; check custom readability using `ReadableTheme`, `ContrastRatio` (not a blanket accessibility certification).

For floating glass navigation call `GlassPanel`, `GlassToolbar`, `GlassSegmentedIds`, `GlassIconButton` with explicit `regular`/`clear` variant and reduced-transparency setting. Draw all content first; first glass call snapshots actual GPU scene once. Check `GlassResult.Sampled/Fallback`; unsupported or reduced must show solid fallback. Do not stack glass or apply it to dense content panels. Existing compact text is opaque; the first sampled style deliberately uses small readable caption plates. This is a custom GPU material, not native Apple/iOS27 APIs. Verify `examples/GlassGallery.wang` native pixel/hit/snapshot checks on Metal and CGL.

Use the actual named package consumer and ownership-enabled `wang check`; test `tests/AppleStyle.test.wang` in VM/native (`-j 1 --strict`). If painting changes, build `examples/StyleGallery.wang` with `build-bin --backend native --no-plugins`, run real Metal/CGL or an available native host from an owned scratch directory with arguments `metal gallery.bmp` / `default gallery.bmp` / `d3d12 gallery.bmp`. The one-shot probe checks actual pixels and hit IDs. Use relative capture paths, clean only owned files, and report unverified platforms/focus/physical input independently. Do not publish private app captures or push unreviewed changes.
