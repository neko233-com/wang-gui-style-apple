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
