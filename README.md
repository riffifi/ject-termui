# TermUI for Ject

Write a build report, file browser listing, or progress display with ordinary Ject strings and arrays. TermUI is a source-only package for Ject 1.0. It draws inspiration from [Rich](https://github.com/Textualize/rich) and ports selected parts of its spinner and tree implementations.

## Install

In an existing Ject project, run:

```sh
ject add termui --git https://github.com/riffifi/ject-termui --tag v0.2.0
ject install --locked
```

## Build a report

```ject
import "termui" as ui

let terminal = ui.console(width=44)
let jobs = [["Compile extension", "done"], ["Package release", "queued"]]
print(ui.rule(terminal, "Build report"))
print(ui.table(terminal, ["Job", "Status"], jobs))
print(ui.panel(terminal, "Artifacts will be written to dist/", "Output"))
```

Pass the renderers a console configuration as the first argument. They return strings you can print, store, or join. Enable ANSI styling with `ui.console(color=true)`. A nonempty `NO_COLOR` environment variable disables styling. Text passed to renderers is literal, so filenames and log messages can contain brackets and markup-like strings. Layout renderers expect plain text. Apply `style` after rendering.

## Update progress in place

```ject
import "system" as system
import "termui" as ui

let terminal = ui.console(live="--live" in system.args())
let output = ui.region(terminal)
ui.update(output, ui.progress(terminal, 0, 2, "Packaging"))
# Run the packaging steps between updates.
ui.update(output, ui.progress(terminal, 2, 2, "Packaging"))
ui.finish(output)
```

Enable live mode only when writing to an ANSI-capable terminal. A live region redraws its previous frame on update. Keep other writes outside the region while it is active. In plain mode, updates are appended and repeat frames are skipped. Both modes leave the final frame on screen. The library has no background refresh loop. Set a timer in your script if you want to animate a spinner.

## API

- `console(width=nil, color=false, live=false, measure=len)` creates a configuration. Width comes from `COLUMNS` or defaults to 80. In live mode, the automatic width reserves one column to avoid wrapping. An explicit width is the usable number of columns. The default width function counts Unicode scalar values. Supply a cell-width function for wide or combining characters. It should report one cell for printable ASCII.
- `style(terminal, value, styles)` applies a list of style names. Supported names are `bold`, `dim`, `italic`, `underline`, `red`, `green`, `yellow`, `blue`, `magenta`, and `cyan`.
- `clip(terminal, value, width=nil)` sanitizes a single line and truncates it to the given width.
- `rule(terminal, title="")` draws a horizontal divider.
- `panel(terminal, body, title="")` draws a bordered, wrapped block of text.
- `table(terminal, headings, rows, align=[])` renders rows and headings with optional `"left"` or `"right"` alignment for each column. Cells that exceed the available width are truncated with `~`.
- `progress(terminal, completed, total, label="")` draws a progress bar. `total` must be positive.
- `spinner(terminal, elapsed_ms, label="", preset="line")` returns the current frame for the `line`, `dots`, or `arc` preset.
- `branch(label, children=[])` builds a tree node. `tree(terminal, root, unicode=false)` draws the hierarchy.
- `region(terminal)`, `update(region, frame)`, and `finish(region)` manage a single output region. Frames are plain text and clipped to the configured width.

Run the example with `ject examples/build-report.ject`. On a terminal, use `ject examples/build-report.ject --live --color` to see in-place redraws and styling. Run the tests with `ject test`.

This release covers terminal output. Full-screen input, terminal resize detection, and grapheme-aware wrapping are outside the current API.

## Upstream

Spinner frame selection, sample frame data, and tree guides are adapted from Rich at commit [3a109cc](https://github.com/Textualize/rich/tree/3a109ccdffe5b2d0e30684a304fbd388e99ce57b). See [Rich's license](LICENSE-Rich.md) and the [cli-spinners license](LICENSE-cli-spinners.md).
