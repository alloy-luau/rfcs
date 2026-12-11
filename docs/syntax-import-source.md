# `import source`: a module's script, not yet run

## Summary

`import source Shop from "./screens/shop"` binds the `ModuleScript` that
the module builds to, and does not run it. The value is an instance,
typed `ModuleSource<T>`, where `T` is what the module gives.
`import(Shop)` runs it later and returns a `T`. The path is checked at
build time, the instance path is the one the build computes, and the
type follows the value through tables, parameters, and messages.

## Motivation

A game often needs a module as a thing to hold before it needs what the
module does:

- A menu loads each screen the first time a player opens it. A table of
  screens by name holds the module of each one.
- A pool of Actors runs one worker module. The script that builds the
  pool sends the worker's `ModuleScript` to each Actor, which requires
  it there.
- A tool keys state by module: a profiler, a hot reload, a registry of
  systems.

The value each one needs is the `ModuleScript`. Today it comes from an
instance path written by hand:

```luau
local screens = {
    shop = script.Parent.screens.shop,
    bag = script.Parent.screens.bag,
}

local function open(name: string)
    local screen = require(screens[name]) -- any
    screen.show()
end
```

The path is not the import path. A file that moves breaks it at run
time, and the `@alias` rewrite does not reach it. `require` of an
instance gives `any`, so `screen.show` is not checked, and a rename of
`show` in the screen's module breaks this call with no error.

Alloy can scope an `import` to the function that uses it, which defers
the run. That covers one call site. It does not give a value to put in a
table, to pass to an Actor, or to use as a key.

## Design

### The form

```alloy
import source Shop from "./screens/shop"
import source Worker from "@shared/worker"
```

`source` follows `import` and comes before one name. The name binds the
module's `ModuleScript`. Nothing runs: the module's code waits for the
first `import()` or `require` of it.

`source` is a word only in that place. `import source from "./m"` is a
default import of a name `source`, as it is today, since no second name
follows the word.

The expression form gives the same value inside an expression:

```alloy
local screens = {
    shop = import.source("./screens/shop"),
    bag = import.source("./screens/bag"),
}
```

The path of either form is a string. It resolves as an import path does:
`./`, `../`, `@self/`, and an alias. It names an Alloy or Luau module. A
data file, a std path, and an `@game/Service` path are errors.

### The type

`ModuleSource<T>` is a std type. It is a `ModuleScript` that carries the
type of the value the module gives, the value a bare `import` binds.
Every member of `ModuleScript` reads on it: `Name`, `Parent`,
`GetFullName`, and so on.

`import(source)` takes a `ModuleSource<T>` and returns `T`. It runs the
module on the first call, and the engine's require cache returns the
same value after that:

```alloy
local function open(name: "shop" | "bag")
    local screen = import(screens[name])
    screen.show() -- checked against the screen's exports
end
```

`screens` is `{ shop: ModuleSource<typeof(shop)>, bag: ... }`, so
`screens[name]` reads as the union of the two, and `screen.show` checks
against both.

A parameter, a field, or a `message` argument may be typed
`ModuleSource<T>`. A `ModuleScript` crosses to an Actor or a client as
an instance, and the declaration gives it the same `T` on the far side:

```alloy
export message Run(worker: ModuleSource<Job>, seed: number)
```

A plain `ModuleScript` passed to `import()` gives `unknown`, as
`import()` of an instance chain the build cannot follow does today.
`import<<T>>(script)` names the type.

### Identity

The value is the instance, so two `import source` lines of one module
give the same value, `==` holds, and it works as a table key. `Clone`
gives a new `ModuleScript` that is not that module: a clone of a module
runs again when it is required, so its type is a plain `ModuleScript`.

### Emit

The ship artifact writes the instance on the import's own line:

```luau
local Shop = script.Parent.screens.shop
local Worker = game:GetService("ReplicatedStorage").Shared.worker
```

The chain is the instance path of the require path the ship artifact
writes today. `./` is the script's parent, each `../` adds a `.Parent`,
`@self/` is the script, and an `@game/...` path starts at its service. A
name that is not a Luau identifier takes brackets: `.["shop-v2"]`. A
missing instance errors on that line, where a require of the same path
would error.

The check artifact casts the instance to the module's type with no
require that runs:

```luau
local Shop = (script.Parent.screens.shop :: any) :: __alloy.ModuleSource<typeof(require("./screens/shop"))>
```

`import(x)` with a `ModuleSource<T>` emits `require(x)` in the ship
artifact and the same call cast to `T` in the check artifact.

`import source` runs no module, so it closes no cycle at run time. In
the check artifact, an `import source` that closes a cycle of requires
is cut as an `import type` is: its `T` reads as `any`, so luau-lsp
reports no cycle.

### Errors

- `ImportError`: `import source binds one name; write import source
  Shop from "./shop"`, for braces or `* as`.
- `ImportError`: `"./levels.json" is a data file; import source takes a
  module`. The same message names a std path and an `@game` service.
- `ImportError`: `import.source takes a string path`, for any other
  argument.
- `UnknownModule`: a path that names no module, as for any import.

### The language server

- A hover on the name shows `Shop: ModuleSource<...>` with the module's
  exports in the export table the module hover shows.
- Go to definition on the name or the path opens the module.
- Find references on a module lists its `import source` lines beside its
  imports, and a rename of the file rewrites both.
- Path completion inside `import.source("` is the completion of an
  import path.

## What this RFC leaves out

- **A source of a script.** A `Script` or `LocalScript` runs when it is
  placed, so there is no point at which to hold it unrun. `.server.aly`
  and `.client.aly` paths are errors.
- **A typed `Clone`.** A clone runs again, as its own module, and the
  engine knows it by a new instance. A typed clone needs its own design.

## Drawbacks

- `source` becomes a word after `import`. Code that names a default
  import `source` keeps working, but a reader has to know that one name
  after it changes the meaning.
- The ship artifact holds instance paths again, where it holds require
  strings today. The build computes both from one tree, so they cannot
  disagree, but a reader of the output sees two forms.
- A `ModuleSource<T>` typed on a `message` relies on the sender to send
  the module the type names. The type is checked where the value is
  made, not where it crosses.

## Alternatives

- **The instance path by hand**, as today. It breaks when files move and
  gives `any`.
- **A lazy import**: `import lazy { show } from "./shop"`, which runs the
  module on the first read of a name. It covers deferred loading. It
  gives no value to store, to send, or to key on, and every read of the
  name pays a check.
- **`import source` with no expression form.** The declaration covers one
  name per line. A registry of modules is a table, and the expression
  form fills one with no name per entry.

## Prior Art

- **ECMAScript source phase imports** give a module's source object
  before it links or runs: `import source m from "./x.wasm"`, with
  `import.source("./x.wasm")` as the dynamic form. Only a default import
  may use the phase. The value keeps identity, so it works as a `Map`
  key.
- **TypeScript 7.1** types the binding as `AbstractModuleSource`, and a
  `.wasm` source as `WebAssembly.Module`. Alloy's `ModuleSource<T>`
  carries the module's type, since `import()` of it gives a value whose
  type the build knows.
- **Roblox's `require`** has always taken a `ModuleScript`. This RFC
  gives that instance a checked path and a type.
- **Alloy** has `import type`, which runs nothing and binds types, and
  `import()` of an instance chain, which types the module when the
  chain is one the build can follow. `import source` is the value
  between the two.
