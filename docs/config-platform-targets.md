# Platform targets: `[target] platform`

**Status**: In development. alloy-luau/alloy#147 builds this text on the
`upstream` branch of the compiler. A project opts in with `[target]
platform`, so the feature has no flag.

## Summary

A project names the runtime it builds for: `[target] platform =
"roblox"`, `"lute"`, `"lune"`, or `"luau"`. Roblox stays the default, so
no project changes. The language splits into a core that every platform
runs and a Roblox layer: remotes, Actors, `@game`, the Instance
operators, and the std modules that call Roblox services. Off Roblox,
that layer is a clear error, the editor does not offer it, and the build
writes plain modules with no Rojo project.

## Motivation

Most of Alloy is not about Roblox: structs, enums, `match`, traits,
Result and Future, the collections, `Iter`, macros, the formatter, and
the lints. People write Luau outside Roblox too, in Lune and Lute: build
scripts, tools, CLIs, and test runners. They have no way to say that a
project is one of those.

A check made for this RFC built a project with no Roblox in it, with
`[flux] roblox_types = false` and `[std] globals = "none"`. It used a
struct, an enum with `match`, `HashMap`, `Iter`, `Result`, and an `async
do` block. The results:

- `alloy build` and `alloy flux` passed with no errors and no Roblox
  types loaded.
- The output ran on the plain `luau` VM. The Futures ran on the
  runtime's coroutine fallback.
- Lune 0.10.4 refused the output. The emit writes `const`, which the
  Luau in that release of Lune does not parse.

So the core already works off Roblox, and the gaps are specific. What is
missing is a way to say what the project runs on:

- Nothing stops a Lune script from writing `remote Fire() from client`.
  It compiles, and it fails when it runs.
- The editor offers `remote`, `@game/Players`, and `Part` in a Lune
  script, and its type check loads the Roblox globals unless a setting
  turns them off.
- The build writes a Rojo project and a sourcemap that a Lune project
  does not use.
- The emit assumes the newest Luau, which a platform may not have yet.

## Design

### The table

```toml
[target]
platform = "lune"
```

| `platform` | The runtime |
| --- | --- |
| `roblox` | Roblox, through Rojo or Argon. The default. |
| `lute` | Lute, the Luau team's runtime. |
| `lune` | Lune. |
| `luau` | The plain `luau` VM, with no scheduler and no host library. |

The table may also hold `luau`, the oldest Luau release the output must
parse. Each platform has a default, and the emit lowers newer syntax for
an older release. The check found one such case: `const`, which lowers
to `local` after the compiler has checked that nothing assigns it.

### The Roblox layer

On every platform but `roblox`, each form below is a `TargetError` on
the token that writes it. The message names the platform:

```
remote is Roblox syntax, and [target] platform is "lune"
```

- `remote` declarations, with `@unreliable`, `@ratelimit`, `@timeout`,
  `@validate`, `@immediate`, and `@wire`.
- `message`, `reply`, and `parallel`, and the `.actor.` file infix.
- The `.server.` and `.client.` file infixes, and the `server`,
  `client`, and `studio` conditions of `@cfg`. Off Roblox a file has no
  side.
- `=>` and `->`, the Instance child lookups.
- `@game` import paths and service imports.
- A markup tag that names a Roblox class. Markup with a factory of the
  project's own still works.
- The std modules `@alloy/std/net` and `@alloy/std/roblox`.

The width types, `delete`, `destroy`, `using`, `after`, `Signal`, and the
rest of the std are core. `after` and `Future.delay` need a scheduler,
so on `luau`, which has none, they raise when they run, with a message
that names the platform.

### Conditional code

`@cfg` takes the platform names. A platform condition is decided at build
time, not at run time as a side is:

```alloy
@cfg(roblox)
local function log(line: string)
    game:GetService("TestService"):Message(line)
end

@cfg(not roblox)
local function log(line: string)
    print(line)
end
```

The build drops the code whose condition fails, from the ship artifact
and from the check artifact both. Code for another platform must still
parse, but it is not type checked against this one. A library that runs
on more than one platform keeps the differences in one place.

### The std and the runtime

The runtime the build writes, `alloy.luau`, holds the core on every
platform. The remote runtime and `net` go in on `roblox` alone, so a
Lune tool does not carry them.

The runtime finds its scheduler by platform: `task` on Roblox, the task
library of Lute or Lune, and on `luau` the coroutine fallback that the
std's tests already run on.

### Types

`[flux] roblox_types` defaults to `true` on `roblox` and `false`
everywhere else. A platform's own definitions go in `[flux]
definitions`, as any definitions file does today. The editor reads the
same settings.

### The build

On `roblox` the build works as it does today. On any other platform:

- It writes no `.alloy/build.project.json` and no sourcemap, and it
  reads no Rojo or Argon file. `[build] out` is a folder of modules
  with the same layout as `[build] in`.
- An `@alias` require stays a string. The build writes a `.luaurc` in
  `[build] out` with the aliases, relative to that folder, so Lute and
  Lune resolve them as the compiler did.
- `alloy test` runs specs with no engine doubles. `[test] shim` defaults
  to `false`.

### Lints

The `roblox` lint group, `service_in_loop`, `prefer_destroy`,
`game_alias`, and the rest, is off by default on every other platform. A
project can still turn one on by name.

### The language server

- Completion offers no form of the Roblox layer off Roblox: not the
  keywords, the remote attributes, the `@game` paths, the Roblox classes,
  or the `net` and `roblox` std names. A name the file declares is never
  removed, even one spelled `message`. This part lands first, with the
  `[target]` table, ahead of the rest of this RFC.
- A `TargetError` lands on the token, as every compile error does.
- A hover on a Roblox-only keyword or std name says that it needs the
  `roblox` target.

## What this RFC leaves out

- **Networking off Roblox.** A `remote` is a Roblox remote. A model of
  messages for Lune servers, or for any other host, needs its own design.
- **More platforms.** A game engine that embeds Luau can be one later,
  with its own definitions and scheduler. The table takes a name, so a
  new platform adds a value, not a key.
- **The order of the work.** Each part above can land on its own, behind
  the table, with Roblox untouched at each step.

## Drawbacks

- Every RFC after this one has a question to answer: which platforms
  does the feature run on? Most core features answer at once, but the
  question costs each proposal a paragraph.
- The compiler grows a matrix: every Roblox form has a check for the
  platform, and the tests run the core on more than one target.
- The Luau level is a promise to track each platform's Luau releases.
  A wrong default emits syntax that the platform cannot parse, as the
  Lune check found.
- A library written for one platform reads `@cfg` blocks for others,
  which is code its reader does not run.

## Alternatives

- **Keep Alloy a Roblox language.** It works today off Roblox by luck:
  nothing stops Roblox syntax in a Lune script, and the editor offers
  it. The core is already general, so the cost of saying so is small.
- **A general language first.** Make every Roblox form a library on a
  host interface, so remotes and Actors run anywhere. Almost every Luau
  user is on Roblox, and the Roblox forms are why Alloy is worth using
  there. An abstraction over them would slow each one down for a small
  audience.
- **Separate settings**: `roblox_types`, `globals`, and a new flag per
  feature. That is how a non-Roblox project works today, and the
  settings do not agree with each other. One name that sets each default
  is easier to get right.

## Prior Art

- **Rust** has targets and `no_std`: the core library runs anywhere, and
  `std` needs an OS. `#[cfg(target_os = "...")]` picks code at build
  time, as `@cfg(roblox)` does here.
- **TypeScript** picks its environment with `lib` and `types`.
  TypeScript 7.1 adds `es2026` to `--target`, which sets the syntax the
  output may use, as `[target] luau` does here.
- **Kotlin Multiplatform** splits common code from code for each
  platform, with `expect` and `actual` between them.
- **darklua** rewrites Luau requires and syntax between Roblox and other
  runtimes. A project that runs on both often keeps a darklua step for
  it. This RFC moves that step into the build.
- **Alloy** already has `[flux] roblox_types`, `[std] globals`, the
  `roblox` lint group, and a runtime that falls back to coroutines. This
  RFC gives them one name and one default.
