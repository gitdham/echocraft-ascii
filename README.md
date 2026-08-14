# EchoCraft ASCII

EchoCraft ASCII is an interactive TouchDesigner study that reconstructs a logo
as a Data Syntax glyph field and breaks it apart with a mouse-driven color
trail.

The current output compares two GPU-instanced motion systems:

- Left: Data Shatter, with cluster-coherent displacement and snap recovery.
- Right: Glyph Dust, with independent glyph flow, rotation, scaling, and
  staggered recovery.

## Requirements

- TouchDesigner 099, build 2025.33070
- 1280 x 720 output
- 60 FPS project rate

Open `EchoAscii.toe`. The stable final TOP is:

```text
/project1/AI_WORKSPACE/OUTPUT/OUT_FINAL
```

Move the mouse over the output to activate the trail and both shatter
variants.

## Controls

The established logo and trail controls are available at:

```text
/project1/AI_WORKSPACE/CONTROL/CTRL_DATA_BURN
```

Prototype shatter controls are available at:

```text
/project1/AI_WORKSPACE/CONTROL/CTRL_SHATTER_STUDY
```

They expose `Scatter Force`, `Cluster Size`, and `Dust Spread`.

## Repository Layout

- `EchoAscii.toe`: canonical TouchDesigner project.
- `assets/`: source logo images.
- `mcp/`: local TouchDesigner MCP web server component and Python modules.
- `refs/`: TouchDesigner reference projects used during development.
- `AGENTS.md`: project-specific AI development and verification rules.

Numbered `.toe` saves, the `Backup/` directory, Python caches, and local AI
session transcripts are intentionally excluded from version control.
