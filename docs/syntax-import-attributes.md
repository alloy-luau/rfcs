# Import attributes: `with { type = "text" }`

**Status**: In development, behind the `AlloyExperimentalImportAttributesSyntax` and `AlloyExperimentalImportAttributesAnalysis` flags

## Summary

An import can name how to read its file: `import readme from
"./README.md" with { type = "text" }`. Four import types are built in:
`text` gives the file as a `string`, `bytes` gives it as a `buffer`, and
`json` and `toml` name the data imports Alloy has today. A
`declare module` in a `.d.aly` adds an import type of the project's
own, read by a decoder module, or puts a type on the files of a path.
An import of a file that is no module, with no import type, is an error
that names the type to write.

## Motivation

A game carries text that is not code: the help pages of a menu, the
lines of a tutorial, patch notes, a word list for a name filter. Today
that text goes into a Luau string by hand:

```luau
-- notes.luau: copied from docs/patch-notes.md, keep in sync
return [[
## 1.4
- The shop sells pets.
...
]]
```

The copy drifts from the file it came from. Nobody edits the Markdown in
a Markdown editor any more, since the copy is the one that ships. A
quote, a `]]`, or a line ending from another OS breaks the string in a
way that only shows at run time.

Rojo reads a `.txt` file as a `StringValue`. That keeps the file as the
source, but the value has no type past `StringValue`, the code reads it
through an instance path written by hand, and only `.txt` works:
`patch-notes.md` has to change its name.

Binary data is worse. A small bitmap font, a sound table, or a
precomputed noise map lives as a string of `\x` escapes that a script
generates and nobody reads.

Alloy already turns a `.json` or `.toml` file into a typed module. The
same path, with one word to say how the file is read, covers text and
bytes. The word goes on the import, so a reader sees how the file is
read where it is read.

## Design

### The form

```alloy
import readme from "./README.md" with { type = "text" }
import font from "../assets/font.bin" with { type = "bytes" }
import limits from "./limits.json" with { type = "json" }
```

`with` follows the path of an `import ... from` and takes a table with
one key, `type`, whose value is a string. It is the attribute clause of
ECMAScript and TypeScript, with Luau's `=` in the table.

`with` is already a keyword in Alloy, where it opens the arms of a
`match`. After the path of an import it can mean nothing else, so the
grammar takes it there with no new reserved word.

The expression form takes the clause as a second argument, as the
dynamic `import()` of ECMAScript does:

```alloy
local readme = import("./README.md", { with = { type = "text" } })
```

`import inline` takes the clause too:

```alloy
import inline greeting from "./greeting.txt" with { type = "text" }
```

### The built-in types

| `type` | The file | The value |
| --- | --- | --- |
| `text` | UTF-8 text | `string` |
| `bytes` | any file | `buffer` |
| `json` | a JSON document | its table, typed from the document |
| `toml` | a TOML document | its table, typed from the document |

`text` reads the file as UTF-8. It drops a byte order mark at the start,
and each line end, `\r\n` or `\n`, reads as `\n`. A file that is not
UTF-8 is an error that names the first bad byte and the `bytes` type.

`bytes` reads the file as it is, with no change.

`json` and `toml` are the data imports of `alloy doc data`, with every
rule they have today. A `.json` or `.toml` import needs no clause, as
today, and the clause only says what the extension says. A clause that
disagrees with the extension is an error: `type = "json"` on a `.toml`
file.

A text or bytes import binds one value, so it takes a bare name. Braces
and `* as` are errors on a text or bytes import. A data import takes
all three forms, as today.

### Emit

The import line emits as a data import does today: `local readme =
require("./README")` in the ship artifact, on the import's own line.

The build writes the module the require names, at the file's place in
the output, with the file's stem: `src/ui/README.md` becomes
`build/ui/README.luau`. A text module returns a long string:

```luau
return [==[
## 1.4
- The shop sells pets.
]==]
```

The build picks the number of `=` signs so that the text cannot close
the string, and puts a line break after the opener, which Luau drops,
so the first line of the file is the first line of the string.

A bytes module returns the file as base64, decoded once when the module
first runs:

```luau
return __alloy.from_base64("iVBORw0KGgoAAAANSUhEUgAA...")
```

`from_base64` calls `EncodingService:Base64Decode` where the engine has
it and a Luau decoder elsewhere. Base64 is a third larger than the file
and stays ASCII, which every tool between the build and the game reads.

`import inline` puts the value in the importing file, on the import's
line: a quoted string with `\n` escapes for text, and the same
`from_base64` call for bytes. The line count holds, as it does for an
inline data import.

The rules of data files hold for every built-in type. The path is
relative and stays under `[build] in`, and the file's stem must not
collide with a module beside it. A file that two imports read with two
different types is an error at the second import, since the file builds
to one module.

### Declared types

A `.d.aly` declares an import type of the project's own with
`declare module`:

```alloy
-- src/types.d.aly
declare module "*" with { type = "csv" } from "@shared/csv"
```

The pattern is a string. It holds at most one `*`, and it matches the
path of the imported file from the project root, with `/` between the
folders. `*` matches any run of characters, `/` included. `"*"` matches
every file, `"*.csv"` every `.csv` file, and `"src/levels/*.json"` the
JSON files under one folder.

`from` names the decoder: a module that exports `load`.

```alloy
-- src/shared/csv.aly
--- The rows of a CSV file, each a list of its cells.
export function load(text: string, path: string) -> string[][]
    local rows: string[][] = []
    for line in text:gmatch("[^\n]+") do
        rows:push(line:split(","))
    end
    return rows
end
```

The parameter type of `load` picks how the file is read: `string` reads
it as `text`, and `buffer` reads it as `bytes`. The second parameter is
the file's path from the root, for messages. The return type is the type
of the import:

```alloy
import prices from "./prices.csv" with { type = "csv" }
-- prices: string[][]
```

The module the build writes for the file calls the decoder:

```luau
return require("../shared/csv").load([==[
sword,10
pet,25
]==], "src/data/prices.csv")
```

The decoder runs once, on the first require of the file's module, on the
side that requires it. A decoder that raises fails that require, and the
path in its message names the file.

A declaration with a body and no `from` puts a type on the files that
its pattern matches. The import type must be `json` or `toml`, and the
document must fit the type:

```alloy
-- src/types.d.aly
type Level = { name: string, spawns: { { x: number, y: number } } }

declare module "src/levels/*.json" with { type = "json" }
    default: Level
end
```

The body lists members as a `declare class` does. `default` is the value
a bare name binds, and any other member is a name the braces can take.
The type check reads each matching document against the type, so a
level file with a misspelled key fails `alloy flux` on the import that
reads it. A `.json` import with no clause still matches the
declaration, since `json` is how a `.json` file reads.

A declaration is global, as every type in a `.d.aly` is. The editor and
`alloy flux` load the declarations of every `.d.aly` under `[build] in`
and of each file in `[flux] definitions`.

### Which declaration applies

An import looks for the declarations whose pattern matches its file and
whose type is the import's type: the one the clause names, or for a
`.json` or `.toml` file with no clause, `json` or `toml`.

- No declaration: a built-in type reads the file as the table above
  says. Any other type is an error.
- One declaration: it applies.
- More than one: the pattern with the most characters other than `*`
  applies. `"src/levels/*.json"` is ahead of `"*.json"`. Two patterns of
  the same length are an error on the second declaration, since the
  order of two `.d.aly` files means nothing.

A built-in type keeps its name: a `declare module ... from` that names
`text`, `bytes`, `json`, or `toml` is an error.

### Errors

Each message is on the line of the import, under the span that caused
it.

- `ImportError`: `"./README.md" is no module. Import it with
  with { type = "text" }`. The build reads the file to suggest `text`
  for UTF-8 and `bytes` for any other file.
- `ImportError`: `no import type "csv"; declare it in a .d.aly:
  declare module "*" with { type = "csv" } from "<decoder>"`.
- `ImportError`: `with takes one key, type`.
- `ImportError`: `type = "json" reads JSON, and limits.toml is TOML`.
- `ImportError`: `a text import gives one value; bind it with a bare
  name`.
- `ImportError`: `"./gun" is an Alloy module; an import type reads a
  file`.
- `ImportError`: `notes.bin is read as text by ui/help.aly:3 and as
  bytes here; a file builds to one module`.
- `DataError`: `notes.bin is not UTF-8 at byte 412; import it with
  with { type = "bytes" }`.
- `DeclareError`, on the declaration: a pattern with two `*`, a decoder
  with no exported `load`, a `load` whose first parameter is neither
  `string` nor `buffer`, a body on a type other than `json` or `toml`,
  and two declarations of one type with patterns of one length.
- `TypeError`, on the import: a document that does not fit its declared
  type. The message is the checker's, with the file named in place of
  the module's generated name.

### The language server

- After `with { type = "`, completion lists the built-in types and each
  declared type whose pattern matches the file, with the pattern and
  the decoder beside it.
- A hover on the bound name shows its type and the file: `readme:
  string`, the text of `README.md`, 4.1 KB.
- A hover on the type value shows the declaration it found, and go to
  definition opens it. Go to definition on the path opens the file.
- A change to the file, saved or not, updates the module in the mirror,
  so the type and a hover follow the edit.

### The formatter

The clause stays on the line of the path, with one space inside each
brace: `with { type = "text" }`. A long import breaks before `from`, as
it does today, and never inside the clause.

## What this RFC leaves out

- **Keys other than `type`.** ECMAScript allows any key, and a TypeScript
  declaration matches all of them. No reader here needs a second key
  yet, and a key with no reader would be a silent no-op. A later RFC
  can add one with its meaning.
- **A build-time decoder.** The decoder runs in the game. Turning a file
  into a table at build time, with errors on the file's own lines, needs
  a hook in the ingot protocol, and the RFC `ingots-load-hook` proposes
  it.
- **Instances.** A `.rbxm` model is an instance in the game, not a value
  a module returns. Rojo places it, and an import of it is a separate
  question.

## Drawbacks

- A text or bytes module holds the whole file in memory once it runs,
  on each side that requires it. A large file costs that memory even
  when one line of it is read.
- A module under a shared folder replicates to every client. A text
  file there ships to the client, as a data file there does today. The
  folder decides, and the import does not warn.
- A decoder runs on every server and every client that requires the
  file, on each start. A heavy format costs that time at run time.
- The build now writes a module for a file of any extension, where today
  it writes one for `.json` and `.toml` alone. The output folder holds
  more files, and the stem rule now applies to them.

A project written today does not change. Every import it holds parses
and means what it meant, since a `.json` or `.toml` import needs no
clause.

## Alternatives

- **An extension table in `alloy.toml`**: `"*.md" = "text"`. It reads
  the same at every import, but the import line no longer says how the
  file is read, and a `.txt` that one module wants as bytes needs a
  second rule. The clause is also the syntax the web uses, so a reader
  who knows TypeScript reads it with no new rule.
- **A path suffix**, as Vite's `./notes.md?raw`. The path then names no
  file, and go to definition, the stem rule, and every tool that reads
  a path have to strip it.
- **An intrinsic**: `$include("./notes.md")`. It fits a value in one
  file, and `import inline` with the clause does the same. It gives no
  module that two files share, and no place for a declared type.
- **Rojo's `StringValue`**. It works for `.txt` alone, gives no type
  past `StringValue`, and reads through an instance path.
- **Nothing.** Text stays a copy inside a Luau string, and binary data a
  generated string of escapes.

## Prior Art

- **ECMAScript import attributes**: `import data from "./x.json" with
  { type: "json" }`. Alloy takes the syntax, with `=` for `:`.
- **TypeScript 7.1** adds attributes to ambient modules: `declare module
  "*" with { type: "text" } { ... }` gives the type of an import that
  carries the attribute. An import without it reports. TypeScript does
  not read the file or check it against the type, since a bundler or
  runtime loads it. Alloy's build is the loader, so the built-in types
  need no declaration, a declaration can check a document against a
  type, and a pattern matches the file's path, not the spec as written.
- **Deno** reads `type: "text"` and `type: "bytes"` imports. **Bun**
  reads `type: "text"`, `"toml"`, and `"file"`.
- **Rust** has `include_str!` and `include_bytes!`, and **Go** has
  `//go:embed`, both read at build time, as this is.
- **Alloy** has data imports and `import inline`. This RFC gives them a
  name to write and adds two types beside them. The rules of data files,
  the stem, the path under `[build] in`, and the error on a missing
  file, hold for every type.

## Open questions

- Should a text or bytes file above a size, say 1 MB, draw a warning?
  Roblox puts no small limit on a module's source, but a large string
  costs memory on every client.
- Should `bytes` take a `compress` option, stored with
  `EncodingService:CompressBuffer` and expanded on the first require?
  That needs a second key, which this RFC leaves out.
