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
