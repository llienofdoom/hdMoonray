# hdMoonray (macos-houdini fork)

This repo is a **submodule** of `github.com/llienofdoom/openmoonray@macos-houdini`. All
build/dev/test context lives in that superproject's root `CLAUDE.md` and
`docs/macos-houdini/` — work from a recursive clone of openmoonray, not this repo standalone.

Quick orientation: the Hydra delegate. `lib/hydramoonray/` = USD→rdl2 translation
(Light/Camera/Material/Volume/LightFilter, `ValueConverter`); `plugin/hd_moonray/` = the
Arras client (`ArrasRenderer`, `ArrasSettings`). Build via the superproject's `build-houdini`
skill; debug with `HDMOONRAY_RDLA_OUTPUT`.
