# std: keyed futures, `get_or_insert_with`, and `Iter` parity

## Summary

Seven members join the std:

- `Future.all_keyed` and `Future.all_settled_keyed` wait on a table of
  Futures by key and give a table of their values by the same keys, each
  with its own type.
- `HashMap:get_or_insert_with` stores a value it builds only when the key
  has none.
- `Iter:zip`, `Iter:chunk`, `Iter:join`, and `Iter:contains` do on a lazy
  iterator what the `Array` members of the same names do on an array.

Each one follows a method that ECMAScript 2026 or a current TC39
proposal adds, and that TypeScript 7.1 types: `Promise.allKeyed`,
`Map.prototype.getOrInsertComputed`, `Iterator.zip`,
`Iterator.prototype.chunks`, `.join`, and `.includes`.

## Motivation

### Futures of different types

A player who joins needs a profile, an inventory, and settings, each
from its own store. The loads run at once. `Future.all` takes one type,
so three types go in as `any` or as three awaits:

```alloy
async function join(player: Player)
    local profile = load_profile(player)
    local bag = load_bag(player)
    local settings = load_settings(player)
    local p, b, s = await profile, await bag, await settings
end
```

Three awaits work, but the order is a trap: a reader moves one line and
asks whether the loads still overlap. A list through `Future.all` gives
`any[]`, and `results[2]` is a number that means nothing.

### A value built once

A map of per-player state builds an entry on the first use:

```alloy
local entry = trails:get(player)
if entry == nil then
    entry = new Trail(player)
    trails:set(player, entry)
end
```

`get_or_insert(key, default)` exists, but it builds the default on every
call, so a `new Trail` with an Instance in it is made and thrown away on
each call after the first.

### An iterator that stops short

`Iter` is the lazy form of `Array`, and four of the array's members have
no lazy form. A chain that needs one collects into an array first, and
that walks every item where the lazy form would stop early:

```alloy
-- walks every part, though the answer is known at the first match
local hit = Iter.from(parts):map(function(p) return p.Name end):collect():contains("Core")
```

## Design

### `Future.all_keyed`

```alloy
async function join(player: Player)
    local data = await Future.all_keyed({
        profile = load_profile(player),
        bag = load_bag(player),
        settings = load_settings(player),
    })
    print(data.profile.level, data.bag:len(), data.settings.music)
end
```

```
Future.all_keyed<T>(futures: T): Future<awaited_keys<T>>
```

`T` is a table whose values are Futures. The result settles with a
table of the same keys, each holding the value of its Future. The first
failure fails the result, and the other Futures keep running, as in
`Future.all`.

`awaited_keys` is a type function in the std. It reads each key of `T`
and gives that key the value type of its Future, so `data.profile` is a
`Profile` and `data.bag` an `Array<Item>`. A wrong use reports on the
key: `data.bag.level` names `bag` and its type.

A value in the table that is not a Future is a type error at the key.
At run time it raises: `all_keyed: the key "bag" holds no Future`.

### `Future.all_settled_keyed`

```
Future.all_settled_keyed<T>(futures: T): Future<settled_keys<T>>
```

The same, with a `Result` for each key in place of the value. No failure
fails it. `settled_keys` gives each key `Result<V, any>`, where
`Future.all_settled` gives a list of `any` today, since a list cannot
hold a type per item.

### `HashMap:get_or_insert_with`

```
HashMap:get_or_insert_with(key: K, make: (key: K) -> V): V
```

The value under `key`. When there is none, the map calls `make` with the
key and stores what it returns. `make` runs at most once per missing
key, and a `make` that returns `nil` raises, since a map holds no `nil`.

```alloy
local entry = trails:get_or_insert_with(player, function(p) return new Trail(p) end)
```

### The `Iter` members

Each one does what the `Array` member of its name does, in the lazy way:
it pulls items only as the chain needs them.

```
Iter:zip<U>(other: Iter<U>): Iter<{ first: T, second: U }>
Iter:chunk(size: number): Iter<T[]>
Iter:join(sep: string?): string
Iter:contains(value: T): boolean
```

- `zip` pairs item `i` of each iterator, and stops when either one ends.
  The pairs have the shape `Array:zip` gives.
- `chunk` gives arrays of `size` items, the last with the rest. A size
  below 1 raises, as in `Array:chunk`.
- `join` pulls every item, passes each through `tostring`, and joins them
  by `sep`.
- `contains` pulls items until one equals `value` and stops there.

```alloy
local hit = Iter.from(parts):map(function(p) return p.Name end):contains("Core")
```

### Emit

The members are std functions. A call emits as a call of the member,
with no new syntax and nothing in the desugar. The two type functions
sit in the std's type file with the types they serve.

### The language server

Each member has an entry in `alloy doc`, with an example that `alloy
check` accepts, as every std member has. Completion and a hover read
those entries. A hover on the value of `all_keyed` shows the table type
with each key, not the name of the type function.

## What this RFC leaves out

TypeScript 7.1 types more of ECMAScript 2026 than this. The rest has an
answer in Alloy or in the engine already:

- **`Iterator.concat`** is `Iter:chain`.
- **`Uint8Array` base64**: `EncodingService:Base64Encode` and
  `Base64Decode` read and give a `buffer`.
- **`Error.isError`**: the RFC `std-errors-and-exceptions` covers what an
  error is.
- **`Math.sumPrecise`**: `Array:sum` adds the numbers a game adds, and a
  sum that needs compensation is rare enough to write by hand.
- **`Array.fromAsync`**: Alloy has no async iterator to read from.

## Drawbacks

- Seven names join the std, each with an entry and an example to keep.
- `Future.all_keyed` and `Future.all` now overlap. A reader has to know
  that the keyed one exists to type a mixed set.
- The type functions need the new Luau solver, which the std needs for
  other types already. A project on the old solver reads both results as
  tables of `any`.

## Alternatives

- **Three awaits** for the futures, as the motivation shows. They work
  and they put the overlap of the loads on the order of the lines.
- **A tuple form**, `Future.all_of(a, b, c)` with three results. It types
  each value too, but a result read by position goes wrong when one is
  added in the middle. A key names the value where it is read.
- **`get_or_insert` taking a function** where it takes a value now. A map
  of functions could then not store a function as the default, so the
  call is a second name.
- **Leave `Iter` short of `Array`.** Then a reader learns which members
  the lazy form lacks, and a chain collects into an array to finish.

## Prior Art

- **ECMAScript 2026** adds `Map.prototype.getOrInsert` and
  `getOrInsertComputed`. The computed form passes the key to its
  callback, as `make` does here.
- **TC39 proposals** add `Promise.allKeyed` and `Promise.allSettledKeyed`,
  `Iterator.zip`, `Iterator.prototype.chunks`, `.join`, and `.includes`.
  TypeScript 7.1 types them under `--lib esnext`.
- **Rust** has `HashMap::entry(..).or_insert_with_key` and the iterator
  adapters `zip` and `chunks`.
- **Alloy** has `get_or_insert`, `Future.all`, and `Future.all_settled`,
  and `Array` has `zip`, `chunk`, `join`, and `contains`. The new names
  follow the ones the std has, `chunk` and `contains` where ECMAScript
  says `chunks` and `includes`.
