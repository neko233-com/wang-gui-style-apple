# Apple-inspired pure drawlist controls

Independent Wang subpackage using the exact installed wang-gui drawlist
subpackage (v3 lock). It has no platform host, no native Apple widget/style,
no font dependency and no proprietary assets. The old root style's public
Theme values come from the same Palette.wang source; there are no duplicate
light/dark token literals.

New pure apps may declare this subpackage and the same exact reviewed
wang-gui drawlist subpackage as typed Git dependencies:
    style = { git_package = { origin = "https://github.com/neko233-com/wang-gui-style-apple", branch = "main", subdir = "drawlist" } }
    paint = { git_package = { origin = "https://github.com/neko233-com/wang-gui", branch = "main", subdir = "drawlist" } }
Use the same exact paint commit as this package's v3 lock. Explicitly
provision both exact reviewed commits; never choose a floating tip silently.

Use style.Dark() or Light() and paint.Create(...). Record Switch,
Checkbox (off/on/mixed) and Radio using the exact same paint.DrawList model.
The app owns state/actions; disabled controls have no active hit. Palette
changes paint bytes and not geometry or hit identity. A Packet is not a
rendered frame; the final stock0 native provider is a separate gate.

Normal builds/checks/tests explicit CWANG=0; only user-supplied foreign C
ABI/external provider can opt into mode1. Current traditional root GUI
pin remains historical during the stock0 provider migration.

Actual independently installed public typed consumer pinned style
1f013bfc8e28fee3cc7ac7b738b532a206557c16 and paint
be081ad1ece7bcd2bac7c2ed12a6fa6355420965 in an ordinary v3 package. Both
direct aliases and style's transitive paint use one canonical DrawList type:
strict check 6 modules/127 functions/16 structs, ownership zero.
Explicit CWANG=0 compiler f53016a392856729590194a02263f88c58ca3fbe30e0b8d2163335134beb3e18,
actual Apple arm64 Mach-O SHA
a8bacac7b5b9e64d75bd3657305e30ef3a4a9817685991853703c20e8ba75944.
VM/native exactly match dark paint
022fd9a49ce96b634b845364911a9fa83dfd8215465a1b934aef28fae7794bb7,
light paint
4e2f213e1f92aaacb837707ba944f6cf70851902013ebf71a87a1578cd0f4a73,
same semantic hit
ce4ce211e74800ba725a583954477b1132d377dec0952efdd6940742a2e60ec9
(120 commands, 3 hits). This is pure native byte/semantic evidence, not
a displayed GPU screenshot. Reproduce in a new owned ordinary package
using the exact files in examples/ (Main.wang, wang.toml and wang.lock).

## Actual stock0 typed GPU follow-up

`examples/StockSurfaceConsumer.{wang,toml,lock}` ordinary installed typed
consumer: exact style `62d925feb24e33c7b2e7bbaec2182e5a4f5db1ab`,
GUI `7d359bf275413b0fa60e0ee995401f4c50408db3`, separate surface and paint
same-origin v3 lock SHA
`0b181d66f20eb08f620b2458deeda90690781e63d9d006cecc8a350e350b9360`.
Actual strict7 modules/140 funcs/20 types ownership0 and two independent
200×100 native Metal surfaces through Wang's checked provider, not root
legacy host. Dark/light Switch/Checkbox/Radio and disabled switch, exact
14 sampled interior RGBA colors (palette, track, knob, accent, background,
disabled), same 3 stable semantic hits, disabled no hit, close first leaves
second actual framebuffer unchanged. Native full framebuffer SHA:

- Dark `ac65cb5aff28770cfb750150197770e6fd8d197f2be3944ae0b933302991da56`.
- Light `ac9c0e632968c4329602fde9ef004eb12da3b94f4954ee99032215a85b21e7e9`.
- WGDL dark `5412af4174573097f0d523960cf8edb3e503cfe5c7b14e8cca0cc81cedee87a5`,
  light `a542d556ae7b969034f76cbbb4f2ba3f0f6106b8ba9b0350467bf3d3d2df079f`,
  shared semantic `ce4ce211e74800ba725a583954477b1132d377dec0952efdd6940742a2e60ec9`,
  164 commands / 3 hits.

Exact compiler stock0 `0e5cca784e06c41dea1f259b2ca2af40bf61fbf2220c4f8d932457198c9f61b9`,
native Mach-O `e71009febf3c6c0a5ef1a3607a60135e0440045a2b0f643431578a664e23234c`.
Pure updated controls VM/native2/2. No external widgets, raw Ptr, system
font or mode1. This verifies original Apple-inspired solid control tokens
and geometry on the actual stock0 typed GPU. It is not true sampled Liquid
Glass material, visible window, physical interaction, full font/texture or
cross-platform parity. Existing historical material GPU receipts remain
separate; sampled material typed migration is still open.

`MaterialPane(frame:paint.MaterialFrame,tokens,x,y,w,h,variant,reducedTransparency)`
requests original `regular` or `clear` sampled material geometry using
palette tint, blur, refraction and rim; returns `MaterialIntent` with explicit
`SampledRequested`/`SolidRequested`, not GPU capability/receipt. Reduced
transparency is an explicit caller preference and emits only solid Wang
rounded geometry under current clip. Unknown variant refused without
mutation; no fallback or system material. Exact pure GUI lock
`acc59c534adce5744ac3db8d078e9b91f671b7ae`, strict5mod/173fn/23types,
VM/native3/3 including existing controls; material v3 actual native provider
not integrated yet. The earlier real stock0 solid control and isolated
sampled GPU feasibility receipts remain separate; no iOS parity claim.

### Current canonical consumer pin

The active `StockConsumer` / `StockSurfaceConsumer` examples use exact GUI `b2d4d149b8b3fa8e043ce86cc003c1d4d20516af` and style `b7d403c6961c4cc9fb85a6e98091a000f2358d50` (canonical aliases Paint/Style/Surface, normal v3 install). Actual stock0 Apple ARM64 run with compiler `b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b`: pure packet 120 commands/3 hits; independent typed Metal offscreen 164 commands/3 hits and all 14 palette checks, exact dark ac65cb5aff28770cfb750150197770e6fd8d197f2be3944ae0b933302991da56 and light ac9c0e632968c4329602fde9ef004eb12da3b94f4954ee99032215a85b21e7e9. Prior pinned receipts above are historical, not current source pins. No visible/physical UI or full sampled glass claim.
