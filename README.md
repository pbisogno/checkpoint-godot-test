# checkpoint-godot-test

Minimal Godot 4.3 project used as the build target for **CheckPoint** — a
managed build/delivery cloud for Unity/Godot games.

It has a single scene (`Main.tscn`) that draws a label, and a **Web** export
preset (`export_presets.cfg`). CheckPoint boots a disposable VM from a golden
image with the Godot editor + web export templates, clones this repo, runs

```
godot --headless --path . --export-release Web build/web/index.html
```

and uploads the resulting web build as the artifact.

## Build locally

```
godot --headless --import
godot --headless --export-release Web build/web/index.html
```

Load-test source branch: b03 — the Label above carries this marker into the exported .pck.
