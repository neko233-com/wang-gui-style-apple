# wang-gui-style-apple

Original, compact, Apple-inspired desktop UI styling for Wang GUI. Light and dark semantic themes, rounded surfaces, toolbars, title chrome, segmented controls, buttons, icon buttons, text fields, toggles and focus outlines. Pure Wang; actual drawing is delegated to the existing Wang GUI GPU host. This is not Apple's UI kit, not an OS chrome replacement, and redistributes no proprietary Apple fonts, logos, images or screenshots.

![Native dual-appearance gallery](docs/gallery.png)

*Actual synthetic native gallery (Apple M4, Metal, 1160×700); no private project or OS screenshot. CGL readback is separately verified.*

## Install / 使用

Pin compatible named commits in the consumer `wang.lock`. This initial style version uses `wang-gui` exact main `ddbe82ade3f33daed60bf03a025114c2869a3dbb`; consumers that also import `gui` directly must use the **same GUI commit** so the native `Ui` type has one source identity. Do not independently follow moving branch heads during a reproducible build.

```toml
[dependencies]
gui = { git = "https://github.com/neko233-com/wang-gui", branch = "main" }
apple = { git = "https://github.com/neko233-com/wang-gui-style-apple", branch = "main" }
```

Select a reviewed style commit, prepare both exact named sources, verify the lock, and commit it. `wang get .` and normal checks reuse the prepared cache. Use explicit upgrades only when both manifests/locks can be checked together. See [API contract](docs/API.md), [agent skill](.agents/skills/wang-gui-style-apple/SKILL.md) and [plan](PLAN.md).

```wang
import gui;
import apple;
@Version("1")

fn main() {
    const theme=apple.Dark();
    const view=gui.window_backend("Studio",640,360,false,"metal");
    gui.poll(view);gui.begin(view);
    apple.Panel(view,theme,0,0,view.width,view.height,"window");
    apple.Toolbar(view,theme,0,0,view.width,36);
    apple.Button(view,theme,"save",12,6,112,24,"Save","primary",false);
    gui.present(view);
    gui.shutdown(view);
}
```

中文：可直接使用 `Light()` / `Dark()` 主题及语义色，制作原生紧凑编辑器。应用仍负责布局、业务数据、输入/IME、事件分发、真正的窗口操作。控件只绘制和注册稳定命中 ID；disabled 控件不注册命中区域。主题默认文字/填充对比度 ≥4.5:1，焦点色对窗口/面板 ≥3:1（数学验收，不代表完整无障碍认证）。无 WebView、独立 GPU 宿主、Apple 专有资源或复制系统图稿。

## Verify locally

Use a compatible native Wang 1.0.9 development compiler. `WANG` is its executable path.

```sh
"$WANG" check src/AppleStyle.wang
"$WANG" test tests/AppleStyle.test.wang -j 1 --strict
"$WANG" test tests/AppleStyle.test.wang --native -j 1 --strict
"$WANG" build-bin examples/StyleGallery.wang --backend native --no-plugins -o build/gallery
```

Run the gallery executable from an owned scratch directory with arguments `metal gallery.bmp` or `default gallery.bmp` (Mac CGL), or `d3d12 gallery.bmp` on an appropriate Windows host. Relative capture paths respect native FS scoping; the one-shot gallery validates pixels and then closes. No physical input, Windows/Linux rendering or full accessibility certification is claimed. Actual first gate: pure ownership check, VM/native semantics 3/3 each, native Metal and CGL 1160×700 pixel proof with 22 enabled hits and exact caller segment IDs.

MIT. Apple and macOS names are used descriptively; no affiliation or endorsement is implied.
