# Production plan / 计划

## 0.1.0 scoped first delivery

- [x] Pure Wang public package with MIT, exact reviewed Wang GUI dependency declaration and lock; no native bridge or copied Apple resources.
- [x] Original semantic light/dark tokens, canvas colors, readable default text/focus math with explicit invalid-theme handling.
- [x] Rounded surface/outline, panel, toolbar, app title chrome, button/icon, segmented controls (including exact supplied IDs), visual text field, toggle, disabled/focus/selected states with bounded geometry and no disabled hit.
- [x] Native M4 Metal and CGL synthetic dual-appearance gallery 1160×700: actual pixel assertions for surfaces, selection, focus, disabled and gutter, 22 enabled hits including exact named segments. No private assets.
- [x] Style semantics 3/3 per VM/native, ownership-checked pure library; English-first API and Chinese usage, Agent skill.
- [x] First actual sampled glass API on exact GUI 0b19b25: regular/clear, rounded GPU blur/lens/rim, one immutable scene copy, explicit reduced/unsupported solid fallback, exact caller IDs. Native Metal/CGL sample gallery 1160×700, 14 hits, one sampled frame copy and reduced-only frame zero; strict style, 4/4 VM/native semantics.
- [x] Transparent cached glyph mask on exact GUI 051ff42, clear contrast scrim, regular tint 0.72, explicit fallback/counts and noninteractive GlassLabel. Actual Metal/CGL 1160×700 gallery: eight masked captions, 14 hits, one snapshot, two solid fallbacks, reduced-only zero; 4/4 scoped VM/native semantics.
- [ ] OpenSpine consumer adopts exact shared GUI/style pins and verifies its actual themed editor layout and glass/reduced capture on the texture-proven CGL default.
- [ ] Physical focus/input, keyboard/IME and accessibility integration are application responsibilities; measured interactive proofs separate.
- [ ] Windows DX12/WGL and Linux GLX representative style gallery readback (native hosts implemented by base GUI, not yet retested here).
- [ ] Full release verification/version tag after the above agreed gates and compatible native host cleanup; no blanket production 100% claim.

- [x] Exact GUI d5ec924 repin (native Metal/CGL PNG color/alpha fixes and independent opt-in Dev subpackage); strict style source and actual sampled Metal/CGL gallery both pass eight masked captions/14 hits/one scene copy/two fallbacks. Style does not import Dev.

- [x] Final coherent dependency pin exact GUI 3d10db2: full standalone strict host ownership and separate native Dev supervisor source. Style imports no Dev; strict 17 modules/1101 functions/61 structs, VM/native 4/4 each, real M4 both renderers standard gallery 22 hits and sampled gallery 8 masks/14 hits/1 copy/2 fallbacks. Final OpenSpine consumer pin acceptance tracked separately.

- [x] Actual native full-coverage glyph-core contrast readback: 12 light/dark regular/clear black/white/checker sampled cases each on M4 Metal+CGL, worst measured 5.037:1; clear dark min5.515:1, light min7.680:1, 163–178 near-full coverage core pixels per case. Reduced-only min12.457:1 and zero backdrop capture. No OS certification or edge-pixel claim; current custom glass retained.

- [x] Coherent OpenSpine adoption dependency pin `82a4fc69bb635f1e08c221e98037c5693a2f3dfc` includes verified Dev semantic queries, typed actions, receipt-bound capture, logical focus and stable snapshot optimization. Style still imports no Dev runtime; strict 17 modules/1101 functions/61 structs, scoped VM/native 4/4 each, real M4 Metal/CGL 1160×700 standard gallery 22 hits and sampled gallery 8 masks/14 hits/1 copy/2 fallbacks. Compiler SHA-256 `92faf8a68973c2c1338402b30b0ddc1ccd9add0aa677f4eb79cd293243945b74`. The app-specific adoption and platform acceptance remain separate.

- [x] Coherent native offscreen/Dev ACL/supervisor dependency pin exact GUI `9b08d1b532e666248d319b879c36805a698fd6e8`; no theme runtime or Dev imports changed. Strict 17 modules/1109 functions/61 structs, VM/native 4/4 each, actual M4 Metal/CGL sampled 1160×700 gallery 8 masks/14 hits/1 snapshot/2 fallbacks. Compiler SHA-256 `8b06b33e5211d05bd7842bdacf2636e573b1da1ab0d7443f9551c50804994b71`. Windows app-specific offscreen gate separate.

- [x] Exact GUI `a94f2792ac331f749fe1e30ca8f4254ae283244a` coherent dependency update for GUID browser, virtual grid, sparse selection and Dev batch selectors. Style imports no Dev. Strict 21 modules/1274 functions/84 structs, focused 4/4 VM/native each and actual M4 Metal/CGL sampled 1160×700 gallery 8 masks/14 hits/1 snapshot/2 fallbacks. Compiler SHA-256 `f9ea0fc28a1f58e8e5eb2f7cd89ec2563f19428b0724673b7f190b3a569d0504`; OpenSpine consumer and other platform gates separate.

- [x] Coherent OpenSpine tint/asset-refactor dependency pin GUI `bfa53d5a4f32a102d3aa1e491e6d6aba77d59864` (actual M4/CGL/DX12 straight-alpha triangle and bounded GUID rename-plan admission). Style imports no Dev. Strict21 modules/1288 functions/85 structs, 4/4 VM/native each and actual M4 Metal/CGL sampled 1160×700 gallery 8 masks/14 hits/1 snapshot/2 fallbacks. Compiler SHA-256 `d7db03dec328b256bb1a60fd5bfcbe4c1893bf5a8288b46ef862dfa3f72b2fcf`; actual app adoption and other platform style galleries separate.


## Self-drawn stock0 theme path
- [x] Independent pure drawlist style subpackage, typed v3 exact wang-gui
  drawlist commit be081ad1ece7bcd2bac7c2ed12a6fa6355420965. Shared original
  light/dark Palette token source used by traditional root theme and pure
  WGDL switch/checkbox/radio, no duplicated token literals or platform
  widget/host. Lighter/darker themes change only paint colors, same geometry
  and semantic hit digest; disabled/invalid/budget refusals. Strict ownership
  zero pure5 modules/126 functions/16 structs and traditional22/1302/86;
  pure VM2/2 + traditional VM4/4. Existing traditional GUI exact lock remains
  unchanged pending typed stock0 host.
- [ ] Final stock0 GPU provider, deterministic own licensed-font layout/raster
  and actual cross-platform pixel/semantic tolerance; no old hosted fallback.
  Explicit SystemNative file picker optional typed OS service only; WangSelfDrawn
  remains independent, not an appearance fallback. First-party optional
  libraries all stock0, mode1 only user-supplied foreign C.

- [x] Initial stock0 typed Metal native style drawlist independent consumer,
  coherent GUI7d359bf/style62d925f exact v3 lock; actual 200×100 dark/light
  controls, 14 palette interior pixel assertions, 164 commands/3 stable hits,
  disabled no hit and closed first leaves second unchanged. Pure2/2 VM/native.
  [Actual receipt and exact fixture](drawlist/README.md). Sampled Liquid
  Glass/material typed extension, visible root UI, input and Win/Linux remain
  open; historical hosted material evidence is not stock0 proof.

- [x] Pure original material intent regular/clear and explicit reduced-solid
  preference, same current clip, palette tint/blur/refraction/rim; exact
  GUIacc59c5 typed pin, source ownership0 and focused VM/native3/3. Distinct
  Requested flags not sampled GPU proof; actual stock0 v3 provider/visible
  OpenSpine still open.

- [x] Canonical module/dependency aliases and exact GUI root/drawlist source upgrade `b2d4d149b8b3fa8e043ce86cc003c1d4d20516af` via normal exact v3 install; strict ownership root33/1795/173 and drawlist5/249/42, focused root VM4/4 and drawlist VM/native3/3 each on compiler `b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b` with CWANG=0. No visible gallery or physical UI claim from this naming-only stage.
