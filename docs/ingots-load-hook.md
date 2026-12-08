# Ingots: the `load` hook

## Summary

An ingot can read a file into a module at build time. Its manifest
names the import types it reads, `loads = ["yarn"]`, and an import with
`with { type = "yarn" }` sends the file to the ingot. The ingot answers
with the Luau of the module and a map from that Luau back to the file,
so a mistake in the file, or a type error in what the ingot made of it,
reports on the file's own line.

This builds on the RFC `syntax-import-attributes`, which adds the
clause and the decoder modules that read a file at run time.

## Motivation

Some files are a language of their own: dialogue in Yarn or Ink, a
localization sheet, a sprite atlas from Aseprite, a level from a tile
editor. A game wants each one as a table it can index, with a type.

A decoder module, from `syntax-import-attributes`, parses the file in the
game. That works, and it has three costs:

- The parse runs on every server and client, on each start.
- A mistake in the file shows when the game runs, as an error inside the
  decoder, and not when the project builds.
- The import's type is the decoder's return type, one type for every
  file. Dialogue that names a missing node, or a sprite sheet without
  the frame the code reads, still checks.

An ingot can do this work at build time today only by hand. `transform`
edits Alloy source with the line count held, and `output` edits the
Luau of an Alloy file. Neither one makes a module out of a file that is
not Alloy.

## Design

### The manifest

```toml
name = "yarn"
api = 2
hooks = ["load", "lint"]
loads = ["yarn"]
```

`loads` names the import types the ingot reads. A type an ingot loads
needs no `declare module`. A `.d.aly` declaration with a body may still
put a type on the files of a pattern, as it does for `json`.

Two ingots that load one type are an `IngotError` when the project
loads, naming both. A `declare module ... from` and an ingot for one
type are a `DeclareError` on the declaration. A built-in type, `text`,
`bytes`, `json`, or `toml`, cannot be loaded by an ingot.

The hook raises the protocol to `api = 2`. An ingot at `api = 1` runs as
it does today.

### The request

For each import of a type it loads, the host sends the ingot the file
once per build:

```json
{
  "hook": "load",
  "path": "src/dialogue/intro.yarn",
  "type": "yarn",
  "text": "title: Start\n---\nGuide: Welcome.\n===\n",
  "options": { "strict_nodes": true }
}
```

`text` holds the file as UTF-8. A file that is not UTF-8 goes as
`bytes`, in base64, in its place. `options` are the ingot's options from
`alloy.toml`, as every hook gets them.

### The reply

```json
{
  "module": "return {\n\tStart = { { who = \"Guide\", line = \"Welcome.\" } },\n}\n",
  "type": "{ Start: { { who: string, line: string } } }",
  "map": [ { "line": 2, "span": [0, 33] } ],
  "problems": [
    { "span": [40, 52], "level": "error", "message": "jump to a node no file defines: Shop" }
  ]
}
```

- `module` is the Luau the build writes for the file. It returns the
  value the import binds. The build writes it as `syntax-import-attributes`
  writes any file's module: `src/dialogue/intro.yarn` becomes
  `build/dialogue/intro.luau`.
- `type`, when present, is the type of that value, in Luau. The type
  check reads it in place of the type it would infer from `module`.
- `map` lists lines of `module`, each with the byte span of the file it
  came from. A report on a line of `module` moves to that span.
- `problems` are the ingot's own findings on the file. Each is a span,
  a level, and a message.

### Where a report lands

A problem the ingot names lands on the file, at its span. A type error
inside `module` lands on the file at the span the map gives its line,
and on the nearest mapped line above it when its own line has no entry.

The import line gets one report when the file has errors: `intro.yarn
has 2 errors`. A reader of the importing file sees that the file is
wrong, and the file shows where.

The language server publishes the reports under the file's own URI.
The editor lists them under that file, open or not.

### Build and editor

The build sends each file once and keeps the reply, keyed by the file's
hash, the ingot's version, and its options. A file that has not changed
is not sent again.

The language server sends a file when it opens, when the file changes,
and when an import of it first appears. The reply's `module` goes into
the mirror, so the importing file types against it while the file is
edited.

`alloy ingot run <dir> <file>` runs `load` on one file and prints the
module, the type, and the problems.

### Trust

An ingot is an executable that the project declares in `alloy.toml` and
`alloy ingot install` fetches. The load hook runs that same executable
with no new trust, so it needs no flag of its own.

## What this RFC leaves out

- **Hover and completion inside the file.** A hover on a line of a
  `.yarn` file needs the editor to treat that file as one the server
  answers for. The ingot's existing `hover` and `complete` hooks may
  take those files later.
- **Several modules from one file.** A reply makes one module, the one
  the import names.
- **A load at run time.** A decoder module from `syntax-import-attributes`
  covers that.

## Drawbacks

- A type now has three possible readers: a built-in, a decoder, or an
  ingot. The rules above keep one reader per type, and the error names
  both when two claim it, but a reader has to know the three exist.
- The build depends on the ingot for every file of its type. A project
  that drops the ingot loses every such import at once.
- The map is the ingot's to get right. A wrong map puts an error on the
  wrong line of the file, and the host cannot check it.

## Alternatives

- **A decoder at run time**, as `syntax-import-attributes` has. It needs
  no ingot, and it pays the costs the motivation names.
- **A step before the build** that writes `.luau` files from the source
  files. It works today, but its output is a second copy to keep in
  version control or to ignore, and its errors point at the copy.
- **An `output` hook on a stub module.** An ingot could replace the Luau
  of a one-line Alloy file that names the data file. It needs one stub
  per file and puts every error on the stub.

## Prior Art

- **TypeScript 7.1** adds content mappers. A `contentMappers` entry in
  `tsconfig.json` names a package, the file extensions it reads, and its
  options. The mapper gives TypeScript a virtual file with regions that
  map back to the source, so a `.vue` or `.svelte` file type checks with
  errors on its own lines. `tsc` runs a mapper only with
  `--runExternalCode`. This RFC takes the map back to the source. It
  keys the reader by import type, which the import names, and not by
  extension. It needs no flag, since an ingot is already a declared
  executable.
- **Volar** does the same mapping for editors.
- **Vite and Rollup** have `load` and `transform` hooks that turn any
  file into a module. **webpack** has loaders.
- **Rojo** reads `.csv` into a `LocalizationTable` and `.txt` into a
  `StringValue`, each a built-in reader for one extension.
- **Alloy's ingots** have `transform` and `output`, which edit Alloy and
  its Luau. This hook is the first that reads a file of another kind.
