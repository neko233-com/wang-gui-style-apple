# wang-gui-style-apple

Original, compact, Apple-inspired desktop UI styling for Wang GUI. Light and dark semantic themes, rounded surfaces, toolbars, title chrome, segmented controls, buttons, icon buttons, text fields, toggles and focus outlines. Pure Wang; actual drawing is delegated to the existing Wang GUI GPU host. This is not Apple's UI kit, not an OS chrome replacement, and redistributes no proprietary Apple fonts, logos, images or screenshots.

![Original sampled GPU glass gallery](docs/liquid-glass-gallery.png)

*Actual M4 CGL rendering: regular and clear material over a colored synthetic scene. Native GPU samples the underlying content; reduced-transparency fallback is explicitly solid. Transparent cached glyph masks show through to sampled glass; clear captions use a translucent contrast scrim. Not Apple's native iOS material.*

![Base native dual-appearance gallery](docs/gallery.png)

*Actual synthetic native gallery (Apple M4, Metal, 1160×700); no private project or OS screenshot. CGL readback is separately verified.*

## Install / 使用

Pin compatible named commits in the consumer `wang.lock`. The current sampled-material style uses `wang-gui` exact main `b2d4d149b8b3fa8e043ce86cc003c1d4d20516af`; consumers that also import `Gui` directly must use the **same GUI commit** so the native `Ui` type has one source identity. Do not independently follow moving branch heads during a reproducible build.

```toml
[dependencies]
Gui = { git = "https://github.com/neko233-com/wang-gui", branch = "main" }
AppleStyle = { git = "https://github.com/neko233-com/wang-gui-style-apple", branch = "main" }
```

Select a reviewed style commit, prepare both exact named sources, verify the lock, and commit it. `wang get .` and normal checks reuse the prepared cache. Use explicit upgrades only when both manifests/locks can be checked together. See [API contract](docs/API.md), [agent skill](.agents/skills/wang-gui-style-apple/SKILL.md) and [plan](PLAN.md).

```wang
import Gui;
import AppleStyle;
@Version("1")

fn main() {
    const theme=AppleStyle.Dark();
    const view=Gui.window_backend("Studio",640,360,false,"metal");
    Gui.poll(view);Gui.begin(view);
    AppleStyle.Panel(view,theme,0,0,view.width,view.height,"window");
    AppleStyle.Toolbar(view,theme,0,0,view.width,36);
    AppleStyle.Button(view,theme,"save",12,6,112,24,"Save","primary",false);
    Gui.present(view);
    Gui.shutdown(view);
}
```

中文：可直接使用 `Light()` / `Dark()` 主题及语义色，制作原生紧凑编辑器。应用仍负责布局、业务数据、输入/IME、事件分发、真正的窗口操作。控件只绘制和注册稳定命中 ID；disabled 控件不注册命中区域。主题默认文字/填充对比度 ≥4.5:1，焦点色对窗口/面板 ≥3:1（数学验收，不代表完整无障碍认证）。无 WebView、独立 GPU 宿主、Apple 专有资源或复制系统图稿。

## Sampled Glass / GPU 液态玻璃近似

`GlassPanel`, `GlassToolbar`, `GlassSegmentedIds`, `GlassIconButton`, `GlassLabel` are original custom GPU material controls inspired by [Apple HIG Materials](https://developer.AppleStyle.com/design/human-interface-guidelines/materials), not Apple's OS API. First draw all content, then floating glass navigation/controls. The base GUI takes one immutable scene snapshot per frame and applies rounded masking, blur, edge lens displacement and a directional rim. Choose `regular` (more tint) or `clear` (more scene color) and pass an explicit `reducedTransparency` preference. Unsupported material (including DX12) returns an explicit solid fallback result, not fake sampling. Use `GlassSegmentedIds` to retain exact app action IDs. Cached transparent caption masks preserve sampled material; clear uses a translucent contrast scrim. Unsupported masks and disabled controls retain explicit readable fallback. Content panels remain standard readable surfaces.

Verified actual Metal and CGL 1160×700 with 14 unique enabled hits, one scene copy and two explicit reduced-transparency fallback panels; a separate reduced-only frame copies zero. Pure style ownership clean and focused semantic tests 4/4 VM/native. `examples/GlassGallery.wang` is the real GPU proof.

中文：真实采样已实现，规则/清透两种玻璃材质，仅用于悬浮导航、工具条和 HUD。内容层不要叠加玻璃；降低透明度时使用显式实色回退，不宣称原生 iOS 27 系统 API。当前标签使用透明缓存字形遮罩，清透材质增加局部半透明对比度衬底；不支持时显式回退。

Actual readability audit (M4 Metal and CGL): `examples/GlassCaptionContrastProbe.wang` pairs a real masked caption against an otherwise identical blank glass pane over black, white and high-detail checker scenes in dark/light and regular/clear. Each sample has 163–178 near-full-coverage glyph-core pixels (within two RGB levels of theme ink). Across 12 sampled cases per renderer, minimum measured WCAG-formula core contrast was 5.037:1 (dark regular on white); clear dark minimum 5.515:1, light minimum 7.680:1. Explicit reduced-only frame minimum 12.457:1 with zero scene copies. Both renderers matched. This is measured glyph-core readability, not anti-aliased edge contrast or OS accessibility certification; no material flattening or palette change was needed.

## Verify locally

Use a compatible native Wang 1.0.9 development compiler. `WANG` is its executable path.

```sh
"$WANG" check src/AppleStyle.wang
"$WANG" test tests/AppleStyle.test.wang -j 1 --strict
"$WANG" test tests/AppleStyle.test.wang --native -j 1 --strict
"$WANG" build-bin examples/StyleGallery.wang --backend native --no-plugins -o build/gallery
"$WANG" build-bin examples/GlassGallery.wang --backend native --no-plugins -o build/glass-gallery
```

Run the gallery executable from an owned scratch directory with arguments `metal gallery.bmp` or `default gallery.bmp` (Mac CGL), or `d3d12 gallery.bmp` on an appropriate Windows host. Relative capture paths respect native FS scoping; the one-shot gallery validates pixels and then closes. Native current glass gate: Metal/CGL 1160×700, eight masked captions, 14 exact hits, one scene copy and two solid fallbacks; reduced-only frame has zero copies. No physical input, Windows/Linux rendering or full accessibility certification is claimed. Actual first gate: pure ownership check, VM/native semantics 3/3 each, native Metal and CGL 1160×700 pixel proof with 22 enabled hits and exact caller segment IDs.

MIT. Apple and macOS names are used descriptively; no affiliation or endorsement is implied.

## Pure stock0 themed draw list

The independently installable [drawlist style subpackage](drawlist/README.md) pins exact pure WGDL, uses the same original palette as the traditional root style and records self-drawn switch/checkbox/radio geometry without OS widget appearance or font. Theme colors alter the paint digest, not hit identity/geometry. Actual stock native GPU/provider evidence remains separate; no implicit mode1.
