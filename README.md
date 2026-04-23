# jackdaw-template-game-static

A [cargo-generate](https://cargo-generate.github.io/cargo-generate/)
template for creating a
[jackdaw](https://github.com/jbuehler23/jackdaw) game project using
the **static-embed** pattern: jackdaw links into your game binary
as a regular library, your game code is a plain Bevy `Plugin`, and
everything builds with one `cargo run`. No dylibs, no
rustc-wrapper, no platform-specific link failures.

## Usage

Via Bevy CLI (preferred):

```sh
bevy new my_game -t https://github.com/jbuehler23/jackdaw_template_game_static
```

Via cargo-generate directly:

```sh
cargo generate --git https://github.com/jbuehler23/jackdaw_template_game_static --name my_game
```

Either command produces a new directory `my_game/` containing a
minimal jackdaw game project ready to build.

## Why static instead of dylib?

The older dylib-based
[`jackdaw_template_game`](https://github.com/jbuehler23/jackdaw_template_game)
supports runtime hot-reload of game code, but the dylib-loading
path is **currently unstable on Windows**: projects scaffolded
from it hit MSVC linker errors (LNK1181 "cannot open input file"
and LNK1189 "library limit of 65535 objects exceeded") that are
non-trivial to fix and may remain flaky as Bevy's API surface
grows.

This static template sidesteps all of that. Trade-off: no runtime
hot-reload — you get a normal `cargo run` incremental rebuild
instead. For most game dev workflows that's more than enough.

Prefer the dylib template only if runtime hot-reload is a hard
requirement and you're on Linux or macOS.

## License

Dual-licensed under MIT and Apache-2.0 to match jackdaw's own
licensing. Scaffolded projects are yours — pick any license you
like.
