# API / 接口

`import AppleStyle;` aliases this package entry. All draw calls take an existing `Gui.Ui`, use the current origin and scissor, and return `bool` for valid/accepted draw. Coordinates are physical pixels. A failed texture/draw after a valid background was painted does not roll back the GPU frame; invalid dimensions/state/duplicate segmented IDs are rejected before paint. Application code retains input state and decides which action to execute.

## Theme

- `Light()`, `Dark()` → `Theme`. Mutable semantic fields: `IsDark`, `Window`, `Panel`, `Toolbar`, `Field`, `Inset`, `Border`, `CanvasEven`, `CanvasOdd`, `Text`, `Muted`, `Accent`, `AccentText`, `Selected`, `SelectedText`, `Disabled`, `DisabledText`, `Focus`, `Danger`, `DangerText`. Colors are `0xRRGGBB`, no alpha. `CanvasEven/Odd` are independently chosen neutral checkerboard colors.
- `ValidTheme(theme)` admits only RGB24. `ContrastRatio(fg,bg)` computes standard sRGB relative luminance ratio; invalid colors return -1. `ReadableTheme` checks default semantic text pairs ≥4.5 and focus versus window/panel ≥3. Custom themes can be valid but fail readability. These ratios are design aids, not accessibility conformance testing.
- `Resolve(theme,state)` → `ControlColors{Ok,Enabled,Fill,Ink,Border}`. States: `normal`, `primary`, `selected`, `pressed`, `danger`, `disabled`. Unknown is invalid.

## Drawing

- `RoundedRect(v,x,y,w,h,radius,fill)`: bounds w/h 1–4096, radius 0–24 (clamped to half size), x/y ±10^9. Original bounded GPU rectangle strips, no software framebuffer.
- `FocusRing(v,theme,x,y,w,h,radius)`: two-pixel inside outline without filling interior; min width/height 6. Focused/disabled controls never claim actual native focus or accessibility tree status.
- `Panel(v,theme,x,y,w,h,kind)`: `window`, `panel`, `inset`, `grouped`; optional rounded border depending on semantic kind. `Toolbar(v,theme,x,y,w,h)` paints chrome and divider.
- `TitleBar(v,theme,x,y,w,h,title,subtitle)` paints application title chrome, width 48–2048, height 28–80; nonempty subtitle requires ≥44. Actual OS title/window controls remain native; no imitation traffic lights or close controls.
- `Button(v,theme,id,x,y,w,h,title,state,focused)` and `IconButton(v,theme,id,x,y,w,h,kind,state,focused)`: width 24–2048, height 18–40, focus outline for enabled only; exact rectangular hit ID even on rounded chrome, no disabled hit. Icon uses existing `Gui.draw_icon` names (see GUI package docs). Text uses existing compact Wang GUI raster label, not a new font metrics/shaper.
- `Segmented(v,theme,prefix,x,y,w,h,labels:List<string>,selected:int32,enabled:bool,focused:int32)`: 1–12 equal-width segments; width ≥2+20×count, height 18–40, selected/focused index -1 or valid. Exact generated hit IDs `prefix + "segment/" + index`, enabled only.
- `SegmentedIds(v,theme,x,y,w,h,labels,ids:List<string>,selected,enabled,focused)`: same geometry, caller-supplied unique nonempty ID strings (`Len()≤128`) in order. No duplicate generated hits; `ValidSegmentIds(labels,ids)` checks aligned lengths and uniqueness before drawing.
- `TextField(v,theme,id,x,y,w,h,text,placeholder,enabled,focused)`: width 48–2048, height 20–44, visual field only. Empty text uses placeholder; application owns caret, input, IME and validation. No disabled hit.
- `Toggle(v,theme,id,x,y,w,h,on,enabled,focused)`: height 20–32, width h+8..80, visual state with optional focus outline; app handles toggle action.

中文：颜色、控件状态与输入行为分离。绘制 API 不触发业务逻辑，所有命中 ID 必须由应用分发。`SegmentedIds` 适合已有 Agent 调试或编辑器语义 ID，不需要改用新 ID。主题不改变项目资源、字体或原生窗口 API。

## Sampled GPU glass

- `ResolveGlass(theme,variant)` → `GlassPreset{Ok,Tint,Opacity,Blur,Lens}`. `regular` mixes panel tint at 0.72, blur 8 px, lens 8 px; `clear` mixes window tint at 0.18, blur 5 px, lens 10 px; original custom values, not OS-defined settings.
- `GlassPanel(v,theme,x,y,w,h,variant,reducedTransparency)` draws rounded material (radius ≤24 px) with `GlassResult{Ok,Sampled,Fallback,Reason}` (`sampled`, `reduced-transparency`, `gpu-material-unavailable`, or invalid). Reduced preference **never** invokes GPU sampling. If GPU fails/unsupported, draw same-size solid panel fallback. `GlassToolbar` same arguments, bounded 18–80 px height.
- `GlassSegmentedIds(v,theme,x,y,w,h,labels,ids,selected,enabled,focused,variant,reducedTransparency)` uses one glass pane behind bounded segments, unique caller-supplied IDs and cached transparent caption glyph masks with a local translucent scrim on clear. No duplicate hits; disabled means no hits. `GlassIconButton(v,theme,id,x,y,w,h,kind,enabled,focused,variant,reducedTransparency)` uses an independent vector glyph and clear local translucent scrim for legibility; disabled is solid and no hit.
- `GlassLabel(v,theme,x,y,w,h,text,variant,reducedTransparency)` draws a noninteractive material caption badge; `GlassResult.MaskedCaptions/OpaqueCaptions` reports caption quality. `GlassCaptionContrast(theme,variant)` estimates worst-case nominal sRGB contrast against black/white backdrops. Unsupported masks retain readable opaque fallback; disabled/selected pills may remain solid. No full accessibility claim.
- Native order: draw all underlying scene/content first, then the first glass material request; all panes sample that one immutable GPU snapshot. No glass-on-glass, no sampling of separately added foreground, no arbitrary system backdrop import. Use standard solid/opaque content layers, glass only for floating functional chrome. `Gui.glass_snapshot_count` is a measured proof helper.
- Actual M4 Metal and CGL sampled gallery verified; native DX12 material unsupported (solid fallback); WGL/GLX unverified. The effect is an independent bounded approximation with actual GPU blur/lens/rim, not Apple's native iOS27 API or certification. Custom transparent glyph treatment and physical focus/input remain separate. See [Apple HIG Materials](https://developer.AppleStyle.com/design/human-interface-guidelines/materials) for design inspiration only.
