# goboscript — Scratch Compiler

Text-based language that compiles to Scratch .sb3 files. By aspizu (github.com/aspizu/goboscript).

## Build

Requires Rust **nightly** toolchain (uses `#![feature(normalize_lexically)]`).

```bash
# IMPORTANT: rustup/cargo are NOT on the default PATH in Claude Code.
# Must export the full toolchain bin directory:
export PATH="/Users/arunk/.rustup/toolchains/nightly-aarch64-apple-darwin/bin:$PATH"

# Build (debug for iteration, release for final output)
cd /Users/arunk/projects/goboscript
cargo build           # debug build (~30s)
cargo build --release # release build (slower, optimized)
```

Binaries:
- Debug: `target/debug/goboscript`
- Release: `target/release/goboscript`

## Usage

```bash
# Build .sb3 from a gs-project directory (run inside the project dir)
cd /path/to/gs-project && /Users/arunk/projects/goboscript/target/debug/goboscript build

# Or specify paths explicitly
goboscript build <project_dir> -o output.sb3
goboscript new <project_dir>
goboscript fmt <project_dir>
```

## Architecture

```
.gs files → Lexer (logos) → Parser (LALRPOP) → AST → 5 Visitor Passes → Codegen → .sb3 ZIP
```

Key source locations:
- `src/blocks.rs` — Block/Repr/BinOp/UnOp enums, opcode mappings, field definitions
- `src/ast/` — AST types: `Project`, `Sprite`, `Stmt`, `Expr`, `Event`, etc.
- `src/codegen/sb3.rs` — Main codegen: streaming JSON into ZIP, extension detection
- `src/codegen/stmt.rs` — Statement code generation
- `src/codegen/expr.rs` — Expression code generation
- `src/parser/grammar.lalrpop` — LALRPOP grammar definition
- `src/config.rs` — `Config` struct for `goboscript.toml` settings
- `gdsl.txt` / `gdsl.py` — DSL that generates `blocks.rs`

## Project Structure (.gs files)

- `stage.gs` — required, defines the stage
- `*.gs` — each file becomes a sprite (filename = sprite name)
- `goboscript.toml` — project config (layers, bitmap_resolution, turbowarp settings)
- `assets/` — costume/sound files referenced from .gs

## Our Changes (2026-03-16)

### 1. Extension auto-detection (`src/blocks.rs`, `src/codegen/sb3.rs`)

Previously `"extensions":[]` was hardcoded. Added:
- `Block::is_pen()` and `Block::is_music()` methods
- `project_uses_extension()` recursive walker in `codegen/sb3.rs`
- Extensions array now auto-populated based on block usage

### 2. Rotation center emission (`src/codegen/sb3.rs`)

Previously costume entries had no `rotationCenterX/Y`, causing Scratch to default incorrectly.
Added:
- `svg_rotation_center_attrs()` — reads `data-rotation-center-x/y` attributes from SVGs (set by sb2gs)
- `png_dimensions()`, `svg_dimensions()`, `compute_rotation_center()` helpers
- `costume_dimensions` cache in `Sb3` struct
- For SVGs: prefers explicit data attributes from sb2gs, falls back to width/2, height/2
- For PNGs: computes width/2/bitmapRes, height/2/bitmapRes
- All 366 costumes in PawPoints game now have correct rotation centers

**How rotation centers work with sb2gs**: sb2gs expands SVGs to 480×360 and removes the
outer `<g transform="translate(-X,-Y)">`. This shifts content, so the rotation center must
shift too: `new_rc = original_rc - translate`. sb2gs embeds this as `data-rotation-center-x/y`
on the `<svg>` element, and goboscript reads it back.

### 3. Key types to know

- `Stmt::Block { block: Block, args, kwargs, span }` — a built-in Scratch block
- `Block` enum — 83 variants (EraseAll, PenDown, Move, Say, etc.)
- `Sprite` struct — costumes, sounds, procs, funcs, events, vars, lists
- `Project` struct — `stage: Sprite`, `sprites: HashMap<SmolStr, Sprite>`
- `Config` struct — `layers: Option<Vec<String>>`, turbowarp settings

## Block Coverage

83 stack blocks, 35 reporters, full operator set. Gaps:
- Music extension: only rest/tempo (no drum/note)
- Video Sensing, Text to Speech, Translate: absent
- Hardware extensions: absent
